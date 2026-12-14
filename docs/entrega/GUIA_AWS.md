# Guía para replicar KitchenLink en AWS (con Stripe y dominio propio)

Esta guía levanta el mismo entorno `dev` que se usó en la demostración: la aplicación en AWS
(`mx-central-1`), el dominio en Cloudflare y los cobros con Stripe en modo de prueba. Si solo
quieres ver la aplicación funcionando, la demo local de [DEMO.md](DEMO.md) basta y no cuesta nada.

El costo estimado es de $32–41 USD al mes con Aurora en pausa automática
([ADR-0019](../adr/0019-dns-cloudflare-y-dev-economico.md)). El entorno de la demostración gastó
$7.79 USD entre el 8 y el 9 de diciembre de 2026.

> Ningún comando de esta guía lleva llaves, contraseñas ni tokens. Los secretos se escriben solo en
> la terminal o en archivos fuera del repositorio (`~/.config/kitchenlink/`, `terraform.tfvars`).

## 0. Qué necesitas antes de empezar

| Qué | Para qué | Dónde se consigue |
|---|---|---|
| Cuenta de AWS | Todo el despliegue | aws.amazon.com |
| Región `mx-central-1` (México) activada | Es la región del proyecto | Consola → nombre de la cuenta → *Account* → *AWS Regions* → activar *Mexico (Central)* |
| Usuario IAM con perfil de CLI `kitchenlink` | Que Terraform y los scripts puedan crear recursos | IAM → *Users* → crear usuario con `AdministratorAccess` → *Security credentials* → *Create access key*. Luego `aws configure --profile kitchenlink` |
| Dominio administrado en Cloudflare | Subdominios por restaurante (`<restaurante>.tudominio`) y certificados | Cloudflare → *Add a site*. Anota el **Zone ID** (pestaña *Overview*) |
| Token de API de Cloudflare | Que Terraform cree los registros DNS | Cloudflare → *My Profile* → *API Tokens* → *Create Token* con permiso **Zone → DNS → Edit**, limitado a tu zona |
| Cuenta de Stripe en modo de prueba (*sandbox*) | Suscripciones y pago de implementación | dashboard.stripe.com |
| Docker | Compilar las Lambdas y correr Terraform sin instalarlos | docs.docker.com |
| AWS CLI v2, Python 3 y Git | Scripts de carga de datos y publicación del frontend | Gestor de paquetes del sistema |

Para la cuenta de AWS conviene usar créditos o un presupuesto bajo: el paso 3 crea la alarma de costo
antes que cualquier otro recurso.

Guarda el token de Cloudflare en un archivo que solo tú puedas leer:

```sh
mkdir -p ~/.config/kitchenlink && chmod 700 ~/.config/kitchenlink
printf 'CLOUDFLARE_API_TOKEN=%s\n' '<tu token>' > ~/.config/kitchenlink/cloudflare.env
chmod 600 ~/.config/kitchenlink/cloudflare.env
```

## 1. Clonar y preparar las herramientas

```sh
git clone https://github.com/ImAlejovar/KitchenLink-SaaS.git
cd KitchenLink-SaaS
```

Terraform y Rust no se instalan: se usan sus imágenes de Docker. Define esta función en la terminal,
parado en la raíz del repo. Monta el repo, tus credenciales de AWS en solo lectura y el token de
Cloudflare:

```sh
tf() {  # uso: tf <carpeta dentro de infra/terraform> <argumentos de terraform>
  local d=$1 t=; shift
  [ -t 0 ] && [ -t 1 ] && t=-t   # TTY solo si es interactivo, para poder usar $(tf … output)
  docker run --rm -i $t -v "$PWD":/w -v "$HOME/.aws":/root/.aws:ro \
    -e AWS_PROFILE=kitchenlink --env-file ~/.config/kitchenlink/cloudflare.env \
    -w "/w/infra/terraform/$d" hashicorp/terraform:1.12 "$@"
}
```

## 2. Pedir el aumento de concurrencia de Lambda

Una cuenta nueva solo permite 10 ejecuciones simultáneas de Lambda, y la aplicación tiene 18 funciones
que se llaman entre sí. Con ese límite, las Lambdas se saturan con muy poco tráfico. Pide el aumento
a 1,000 desde el principio, porque la aprobación no es inmediata:

```sh
aws service-quotas request-service-quota-increase --profile kitchenlink --region mx-central-1 \
  --service-code lambda --quota-code L-B99A9384 --desired-value 1000
```

También se puede pedir en la consola: *Service Quotas* → *AWS Lambda* → *Concurrent executions*.

## 3. Estado de Terraform y alarma de costo

**3.1 Bucket del estado.** Terraform guarda su estado en un bucket S3 que se crea una sola vez:

```sh
cp infra/terraform/bootstrap/terraform.tfvars.example infra/terraform/bootstrap/terraform.tfvars
# editar: state_bucket_name = "kl-tfstate-<algo único>"  (el nombre debe ser único en todo S3)
tf bootstrap init
tf bootstrap apply
```

El estado de este paso queda en `infra/terraform/bootstrap/terraform.tfstate`, en tu equipo. No lo
borres: se necesita al final para destruir el bucket.

**3.2 Variables del entorno dev.**

```sh
cp infra/terraform/envs/dev/terraform.tfvars.example infra/terraform/envs/dev/terraform.tfvars
```

Edita `infra/terraform/envs/dev/terraform.tfvars` (no se versiona):

| Variable | Valor |
|---|---|
| `notification_email` | Tu correo; ahí llegan las alertas de presupuesto y de CloudWatch |
| `monthly_budget_usd` | Límite del presupuesto (la demo usó `50`) |
| `domain` | Tu dominio, por ejemplo `midominio.com` |
| `cloudflare_zone_id` | El Zone ID de Cloudflare |
| `dns_manage_apex` | `true` si el dominio raíz debe mostrar la página comercial; `false` si ya apunta a otro servidor |
| `enable_cognito_triggers` | `false` en el primer despliegue (ver paso 5) |
| `stripe_prices`, `stripe_setup_prices` | Déjalos vacíos (`{}`) por ahora; se llenan en el paso 8 |

**3.3 Inicializar dev y crear primero el presupuesto.**

```sh
tf envs/dev init -backend-config="bucket=kl-tfstate-<algo único>" \
  -backend-config="key=dev/terraform.tfstate" -backend-config="region=mx-central-1" \
  -backend-config="use_lockfile=true"
tf envs/dev apply -target=module.budgets
```

Confirma la suscripción en el correo que te manda Amazon SNS. Sin esa confirmación no llegan las alertas.

## 4. Compilar las Lambdas

Las 18 Lambdas están en Rust y corren en `arm64`. La imagen de `cargo-lambda` compila todo sin
instalar Rust (la primera vez tarda varios minutos):

```sh
cargo_lambda() {
  docker run --rm -v "$PWD":/w -v kl-cargo-registry:/usr/local/cargo/registry -w /w \
    --entrypoint sh ghcr.io/cargo-lambda/cargo-lambda:latest -c "cargo lambda build --release --arm64 --output-format zip $*"
  docker run --rm -v "$PWD":/w alpine chown -R "$(id -u):$(id -g)" /w/target   # devolver los archivos a tu usuario
}
cargo_lambda
ls target/lambda/*/bootstrap.zip | wc -l   # 21: las 18 Lambdas más kl-agent, kl-devserver y kl-routes, que Terraform no usa
```

El mapa de rutas del API ya está versionado en `infra/terraform/routes.generated.json`. Si cambias
rutas en el código, regenéralo con `cargo run -q -p kl-routes > infra/terraform/routes.generated.json`.

## 5. Desplegar la infraestructura

```sh
tf envs/dev plan -out=plan.tfplan   # revisar: son unos 500 recursos
tf envs/dev apply plan.tfplan
```

Es el paso más lento: Aurora, CloudFront y la validación de los certificados tardan varios minutos cada uno.
Terraform crea los registros DNS en Cloudflare: el comodín `*.midominio.com`, `api-c1`, `ws-c1`,
la validación de los certificados y, si lo activaste, el dominio raíz. Todos quedan en modo
*DNS only*, porque CloudFront ya termina TLS.

Cuando termine, activa los disparadores de Cognito y aplica otra vez. En el primer despliegue van
apagados porque Cognito exige que la Lambda `kl-auth` ya exista:

```sh
# en terraform.tfvars: enable_cognito_triggers = true
tf envs/dev apply
```

## 6. Cargar el esquema y los datos de demostración

Aurora no tiene acceso público ni bastión. El esquema y la semilla se cargan con la RDS Data API:

```sh
AWS_PROFILE=kitchenlink python3 infra/scripts/seed_aws.py \
  --cluster-arn "$(tf envs/dev output -raw db_cluster_arn)" \
  --secret-arn "$(tf envs/dev output -raw db_secret_arn)" \
  --directory-table "$(tf envs/dev output -raw directory_table)"
```

El script:

- crea las tablas a partir de `db/migrations/0001_schema.sql`;
- carga dos restaurantes de demostración y el superadministrador de la consola;
- genera contraseñas aleatorias y las guarda en `~/.config/kitchenlink/demo-credentials.txt`
  (permisos 600), sin imprimirlas.

Si lo corres dos veces no duplica nada: detecta que la tabla `tenants` ya existe. Si la primera
llamada falla con un *timeout*, es Aurora saliendo de la pausa; espera 30 segundos y repite.

Para cambiar el subdominio y el nombre de un restaurante (la demo usó `jacaranda` y `casaambar`):

```sh
AWS_PROFILE=kitchenlink python3 infra/scripts/rename_tenant.py demo jacaranda "Maison Jacaranda" --dry-run
# si la salida es correcta, repetir sin --dry-run
```

## 7. Publicar el frontend

Las páginas son estáticas y se sirven desde S3 a través de CloudFront. El archivo `config.json` de
cada restaurante no se sube: lo genera la Lambda `kl-directory` según el subdominio.

```sh
BUCKET=$(tf envs/dev output -raw frontend_bucket)
DIST=$(tf envs/dev output -raw frontend_distribution_id)
export AWS_PROFILE=kitchenlink
aws s3 sync frontend/public "s3://$BUCKET" --delete --exclude "*.html" --cache-control "public,max-age=300"
aws s3 sync frontend/public "s3://$BUCKET" --delete --exclude "*" --include "*.html" \
  --cache-control "no-cache" --content-type "text/html; charset=utf-8"
aws cloudfront create-invalidation --distribution-id "$DIST" --paths "/*"
```

En este punto ya funcionan:

| URL | Qué es |
|---|---|
| `https://midominio.com` | Página comercial, registro de prueba gratis y cotizador (`/equipo/`) |
| `https://<restaurante>.midominio.com` | El sistema de cada restaurante |
| `https://admin.midominio.com/admin/` | Consola de la plataforma (usuario `ops` del restaurante `platform`) |

## 8. Stripe (modo de prueba)

Los precios son por sucursal, en MXN más IVA. El detalle de cada plan y de los casos especiales está en
[runbooks/stripe.md](../runbooks/stripe.md).

**8.1 En el dashboard de Stripe** (con el interruptor de modo de prueba encendido):

1. *Product catalog* → crea tres productos (Esencial, Pro y Cadena). Cada uno con dos precios
   recurrentes en MXN: mensual y anual. Tipo *per unit* e impuesto *exclusive*.

   | Plan | Mensual | Anual |
   |---|---|---|
   | Esencial | $699 | $6,990 |
   | Pro | $1,499 | $14,990 |
   | Cadena | $1,199 | $11,990 |

2. Crea tres productos de implementación, cada uno con un precio **único** en MXN: Esencial $3,500,
   Pro $6,500 y sucursal adicional $2,500.
3. *Developers* → *Webhooks* → *Add endpoint*: `https://midominio.com/v1/billing/stripe/webhook` con los
   eventos `checkout.session.completed`, `customer.subscription.created`,
   `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid` e
   `invoice.payment_failed`. Copia el *Signing secret* (`whsec_…`).
4. *Settings* → *Billing* → *Customer portal* → actívalo. Es la pantalla donde el gerente cambia de
   plan o de tarjeta.
5. *Developers* → *API keys* → copia la *Secret key* de prueba (`sk_test_…`).

**8.2 En AWS.** La llave y el secreto del webhook van a Secrets Manager. Escríbelos tú en la terminal;
nunca en el repositorio, en Terraform ni en un chat:

```sh
aws secretsmanager put-secret-value --profile kitchenlink --region mx-central-1 \
  --secret-id kl-dev-stripe --secret-string '{"api_key":"sk_test_…","webhook_secret":"whsec_…"}'
```

Los identificadores de precio (`price_…`) no son secretos. Ponlos en `terraform.tfvars`:

```hcl
stripe_prices = {
  starter_monthly = "price_…", starter_annual = "price_…",
  pro_monthly = "price_…", pro_annual = "price_…",
  enterprise_monthly = "price_…", enterprise_annual = "price_…"
}
stripe_setup_prices = { starter = "price_…", pro = "price_…", branch = "price_…" }
setup_fee_since     = "2026-12-09"   # los restaurantes creados antes no pagan implementación
```

Aplica de nuevo (`tf envs/dev apply`). Las Lambdas `kl-billing` y `kl-stripe-egress` leen el secreto
al arrancar: si lo cambias después, vuelve a aplicar o espera a que se reciclen.

**8.3 Probar el cobro.** Entra como gerente → *Suscripción* → elige un plan → paga con la tarjeta de
prueba `4242 4242 4242 4242`, cualquier fecha futura y cualquier CVC. Debes regresar a
`/app/manager_billing?billing=ok` y ver la suscripción en estado **Activa** en unos segundos.

Las llamadas a Stripe salen por `kl-stripe-egress`, una Lambda fuera de la VPC
([ADR-0027](../adr/0027-salida-a-stripe.md)). Así, el resto de las Lambdas no necesita salida a
internet ni un NAT Gateway.

## 9. Comprobar que todo funciona

```sh
curl -s -o /dev/null -w "%{http_code}\n" https://midominio.com                         # 200
curl -s -w " %{http_code}\n" https://<restaurante>.midominio.com/v1/orders/tables       # 401: la API exige token
```

Después, en el navegador:

1. Inicia sesión en un restaurante con las credenciales de `demo-credentials.txt`.
2. Levanta una comanda como mesero y revisa que aparezca en la pantalla de cocina sin recargar.

En la consola de AWS revisa:

- *CloudWatch* → *Alarms*: las 46 alarmas deben estar en *OK* o *Insufficient data*.
- *Budgets*: el gasto del mes.

## 10. Problemas encontrados en el despliegue

| Síntoma | Causa | Solución |
|---|---|---|
| Las Lambdas se saturan con poco tráfico | Límite de 10 ejecuciones simultáneas en una cuenta nueva | Paso 2: pedir el aumento a 1,000 |
| La primera petición tarda ~15 s o da *timeout* | Aurora sale de la pausa automática | Normal en dev; reintentar |
| El botón de pago se quedaba esperando 30 s | Sin NAT, la Lambda de cobro no llegaba a `api.stripe.com` | Ya resuelto en el código: las llamadas salen por `kl-stripe-egress` (ADR-0027) |
| `terraform apply` falla al crear los disparadores de Cognito | `enable_cognito_triggers = true` en el primer despliegue | Ponerlo en `false`, aplicar y luego activarlo (paso 5) |
| Un gerente recién registrado no puede entrar | Corregido en el código (`CreateCognitoAdmin`); aparece solo con versiones anteriores de `kl-tenants` | Recompilar y desplegar la versión actual |
| Los cambios del frontend no se ven | Caché de CloudFront | Invalidación del paso 7 |

La lista completa, con los errores que ya quedaron corregidos en Terraform, está en la sección 7.1
del informe y en [ADR-0019](../adr/0019-dns-cloudflare-y-dev-economico.md).

## 11. Destruir todo al terminar

El entorno cobra mientras exista. Para borrarlo:

```sh
# 1. Vaciar los buckets con versiones (Terraform no borra buckets con objetos)
export AWS_PROFILE=kitchenlink
for b in $(aws s3api list-buckets --query "Buckets[?starts_with(Name,'kl-dev-')].Name" --output text); do
  aws s3 rm "s3://$b" --recursive
  aws s3api delete-objects --bucket "$b" --delete "$(aws s3api list-object-versions --bucket "$b" \
    --query '{Objects: [Versions, DeleteMarkers][][].{Key: Key, VersionId: VersionId}}' --output json)" >/dev/null 2>&1
done
# 2. Destruir el entorno y, al final, el bucket de estado
tf envs/dev destroy
tf bootstrap destroy
```

Además, a mano:

- **Bucket de auditoría:** tiene Object Lock en modo GOVERNANCE. Si `destroy` no puede vaciarlo,
  borra los objetos con `--bypass-governance-retention` (requiere el permiso
  `s3:BypassGovernanceRetention`).
- **Clúster de prueba de restauración** (si lo creaste con [runbooks/restauracion.md](../runbooks/restauracion.md)):
  no lo maneja Terraform. Bórralo con la CLI, primero la instancia y luego el clúster.
- **Credenciales:** borra el token de Cloudflare (no expira solo) y la llave de acceso del usuario IAM.
- **Stripe:** el modo de prueba no cobra, pero puedes borrar el webhook.
