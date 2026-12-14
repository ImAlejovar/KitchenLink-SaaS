# Demostración reproducible (proyecto final)

Esta carpeta acompaña al informe `Informe_KitchenLink_Migracion_Nube.pdf`. Tiene las instrucciones
para repetir la demostración y, en `evidencias/`, las capturas originales.

## Qué es real y qué es propuesta

| Parte | Estado |
|---|---|
| Entorno `dev` en AWS (`mx-central-1`): CloudFront, S3, API Gateway HTTP y WebSocket, 18 Lambdas en Rust, Aurora Serverless v2, DynamoDB, Cognito, EventBridge/SQS, KMS, Secrets Manager, 46 alarmas y presupuesto de $50 USD | **Real**, desplegado con Terraform. Se destruye después de la presentación (16/12/2026) |
| Demo local con Docker (`http://127.0.0.1:3000`) | **Real**, se puede repetir en cualquier equipo con Docker |
| Suscripciones con Stripe en modo de prueba (planes por sucursal, pago de implementación, portal de pago) | **Real** en el entorno `dev` |
| Agente local offline, Stripe en modo real, entornos `staging` y `prod`, región secundaria | **Propuesta**: diseñado y documentado, no desplegado |

## Requisitos

- Docker con Docker Compose v2.
- Node.js 22 o superior y Python 3 (solo para las pruebas automáticas).
- La primera vez, Docker compila el código de Rust; tarda unos 3 minutos.

## 1. Iniciar el servicio

```sh
git clone https://github.com/ImAlejovar/KitchenLink-SaaS.git
cd KitchenLink-SaaS
docker compose -f local/docker-compose.yml --profile demo up -d --build
docker compose -f local/docker-compose.yml --profile demo ps   # app (healthy), mysql (healthy), dynamodb
```

## 2. Acceder

Abrir <http://127.0.0.1:3000/login> y pulsar "Usar usuario y contraseña".

| Usuario | Rol | Pantalla |
|---|---|---|
| `gerente` | Gerente | Monitoreo de mesas, menú, usuarios, reportes |
| `mesero1` | Mesero | Mesas y comandas |
| `cocina` | Cocina | Órdenes de cocina en tiempo real |
| `caja` | Caja | Cobros y turno |

La contraseña de todos es `test1234`. Son datos de prueba **solo locales** (`db/seed/dev_seed.sql`);
en AWS la semilla usa contraseñas aleatorias que no están en el repositorio.

Pruebas automáticas:

```sh
BASE=http://127.0.0.1:3000 node tests/e2e/smoke.mjs        # 7 pasos: login, comanda, cocina en tiempo real, sesión única
python3 tests/security/cross_tenant_probe.py              # aislamiento entre restaurantes: 0 fugas esperadas
```

## 3. Detener y reiniciar

```sh
docker compose -f local/docker-compose.yml --profile demo stop    # el sistema deja de responder
docker compose -f local/docker-compose.yml --profile demo start   # vuelve en ~10 s con los mismos datos
```

`stop`/`start` conserva los datos. `down` borra los contenedores y la base regresa a la semilla
inicial: la demo usa un volumen temporal a propósito, para que cada demostración empiece limpia.
Si se quisieran conservar los datos entre `down` y `up`, habría que declarar un volumen con nombre
para MySQL.

## 4. Entorno en AWS (solo durante el periodo de la demo)

| URL | Qué es |
|---|---|
| <https://kitchenlink.site> | Página comercial y registro de prueba gratis |
| <https://kitchenlink.site/equipo/> | Cotizador de equipo |
| <https://jacaranda.kitchenlink.site> | Restaurante de demostración |
| <https://admin.kitchenlink.site/admin/> | Consola de la plataforma |

Comprobaciones sin credenciales:

```sh
curl -s -o /dev/null -w "%{http_code}\n" https://kitchenlink.site                      # 200
curl -s -w " %{http_code}\n" https://jacaranda.kitchenlink.site/v1/orders/tables       # 401: la API exige token
```

Para levantar una copia propia en AWS, con dominio y Stripe, seguir la [guía de AWS](GUIA_AWS.md).
El regreso a la versión anterior está en `docs/runbooks/rollback.md`.
