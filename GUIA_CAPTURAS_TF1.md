# Guía de capturas reales para el TF1

Cada captura reemplaza un marcador `[Pendiente captura]` del capítulo V. Guarden las imágenes en `assets/report/cap-5/` con el nombre indicado y reemplacen el marcador por `![descripción](../../assets/report/cap-5/<archivo>)`. En el `README.md` raíz, la ruta es `assets/report/cap-5/<archivo>`.

## A. Pruebas — 5.3.4.3 (10 minutos)

1. Abran Docker Desktop y esperen a que diga *Engine running*.
2. En la raíz de `PayID-Backend-Microservices`, ejecuten `dotnet test PayID.sln`.
3. Tomen la captura de la terminal con las 9 líneas `Passed!` → `sprint-4-dotnet-test.png`.
4. En GitHub, abran **Actions → CI** y el último run de `main`, con los jobs `build-test`, `docker-images` y `bicep` en verde → `sprint-4-ci-run.png`.

## B. Ejecución local — 5.3.4.5 y 5.3.4.6 (15 minutos)

1. Ejecuten `cp .env.example .env` y luego `docker compose up -d --build`.
2. Ejecuten `docker compose ps` y capturen los 14 contenedores → `sprint-4-compose-ps.png`.
3. En Git Bash, ejecuten `./scripts/smoke-test.sh http://localhost:8080` y capturen el resultado `10 correctas` → `sprint-4-smoke-local.png`.
4. Abran el Swagger UI de Identity (`http://localhost:5101/swagger`), Documents (`:5104/swagger`) y Payments (`:5105/swagger`). En cada uno, prueben un endpoint con **Try it out** → `swagger-ms-identity.png`, `swagger-ms-documents.png`, `swagger-ms-payments.png`. Los demás puertos son: Users 5102, Security 5103, Notifications 5106, Compliance 5107, Academic 5108 y Audit 5109.
5. Opcional: Jaeger en `http://localhost:16686` con una traza que cruce el gateway y un servicio → `sprint-4-jaeger.png`.

## C. Despliegue en Azure — 5.4.2 (1 a 2 horas la primera vez)

1. Antes de desplegar, cambien `eventHubsSku` de `'Premium'` a `'Standard'` en `deploy/azure/main.bicep`. El plan Premium puede consumir el crédito de Azure for Students en pocos días.
2. Sigan `docs/despliegue-azure.md`: creen el grupo de recursos, registren la aplicación con credencial federada (OIDC) y configuren los secretos y variables en GitHub.
3. Ejecuten **Actions → Deploy Azure → Run workflow** y capturen el run en verde → `tf1-deploy-azure-run.png`.
4. En el portal de Azure, capturen el grupo de recursos con todos sus recursos → `tf1-azure-resource-group.png`.
5. Capturen la lista de Container Apps con el estado *Running* → `tf1-azure-container-apps.png`.
6. Abran `https://<gatewayUrl>/health` y Swagger desde la URL pública → `tf1-azure-gateway.png`.
7. Ejecuten `./scripts/smoke-test.sh https://<gatewayUrl>` → `tf1-smoke-azure.png`.
8. Anoten la URL real del gateway en 5.4.2.
9. Al terminar la evaluación, borren el grupo de recursos para no seguir consumiendo crédito.

## D. Colaboración — 5.3.4.7 (5 minutos)

1. **Insights → Contributors** de `PayID-Backend-Microservices` y `PayID-Project-Report` → `sprint-4-contributors-ms.png`, `sprint-4-contributors-report.png`.
2. **Pull requests → Closed** del repositorio de microservicios → `sprint-4-prs.png`.

## E. Kanban final — 5.3.4.8

Muevan las tarjetas de Trello a su estado real al cierre y capturen el tablero → `sprint-4-backlog-final.png`.

> Todas las capturas deben salir de una ejecución real. Si algo no se pudo desplegar, el informe debe decirlo así, como ya lo hace 5.4.2.
