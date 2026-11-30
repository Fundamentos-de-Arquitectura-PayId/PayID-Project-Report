# PayID — Puntos parciales y pendientes

Lista de tareas que el informe o su matriz de rúbrica marcan como **parciales o pendientes**, según el repositorio consultado al **22/11/2026**. No incluye secciones que aparecen completas.

- **[~] Parcial:** existe avance, pero falta completarlo o adjuntar evidencia.
- **[ ] Pendiente:** falta desarrollar o incorporar el punto.

## Avance 4 — TB4 / Sprint 3 (02/11–15/11/2026)

**Para empezar con TB4, son 7 puntos del índice del Sprint 3: 5 parciales y 2 pendientes.** Cada número corresponde a una subsección de 5.3.3; la subsección 5.3.3.2 (Development Evidence) ya está documentada y por eso no se cuenta aquí.

1. [x] **5.3.3.1 Sprint Backlog 3 — completo.** Tabla T3-01…T3-21 con los 21 títulos leídos de Trello (30/11/2026).
2. [~] **5.3.3.3 Testing Suite Evidence — Parcial.** Completar y evidenciar pruebas unitarias y BDD para documentos, pagos, billetera y notificaciones. La matriz indica que la cobertura BDD no alcanzaba el 65 % solicitado para TB4.
3. [~] **5.3.3.4 Execution Evidence — Parcial.** Insertar capturas de la aplicación móvil, web y backend funcionando.
4. [x] **5.3.3.5 / 5.3.4.5 Microservices Documentation Evidence — Avance.** Capturas Swagger (6) + inventario por módulo y US en 5.3.4.5. Sigue pendiente la separación física en microservicios (criterio de refactorización).
5. [~] **5.3.3.6 Software Deployment Evidence — Parcial.** Agregar capturas verificables de los despliegues registrados. La matriz de TB4 también pide el diagrama de arquitectura cloud, que debe añadirse en el punto 5.4.1. El despliegue en AWS, Azure o Google Cloud corresponde al cierre TF1, no se cuenta como un punto adicional de Sprint 3.
6. [~] **5.3.3.7 Team Collaboration Insights — Parcial.** Completar evidencia de contribuciones y registrar la participación oral en la exposición TB4, según lo que realmente ocurrió.
7. [x] **5.3.3.8 Kanban Board — documentado.** Captura `sprint-3-backlog.png` + tabla de backlog.

## Trabajo final — TF1 / Sprint 4 y cierre

Al corte del **22/11/2026**, el Sprint 4 (programado del 16/11 al 06/12/2026) estaba en curso. El informe marcaba los siguientes puntos como pendientes:

- [x] **Sprint Backlog 4 — completo:** 23 tarjetas T4-01…T4-23 con responsables y estimaciones (leídas de Trello 30/11/2026).
- [x] **Evidencia de desarrollo — documentada (30/11):** 5.3.4.2 con los PR #1–#12 y 39 commits de PayID-Backend-Microservices.
- [x] **Pruebas del producto — documentadas (30/11):** 5.3.4.3 con 146/146 pruebas en CI, 16 .feature y 56 escenarios. Ejecución local real del 30/11 (146/146) incluida.
- [x] **Evidencia de ejecución — documentada (30/11):** `docker compose ps` (14 contenedores), prueba de humo 10/10, Swagger de los 9 servicios, `/health` del gateway y traza en Jaeger. Opcional: la app web/móvil apuntando al gateway.
- [x] **Documentación de microservicios — documentada (30/11):** 46 operaciones OpenAPI de 9 microservicios en 5.3.4.5; Render se conserva como referencia histórica. Incluye capturas de Swagger UI de los 9 servicios.
- [~] **Evidencia de despliegue — parcial:** CI (build, imágenes Docker, Bicep) y ejecución local documentados en 5.3.4.6. El run *Deploy Azure* falló por falta de credenciales OIDC.
- [~] **Colaboración del equipo — datos reales en 5.3.4.7:** Diego 0, Dhilsen 13, Giussepe 58, Raul 2 commits en el sprint. Falta la captura de Insights y que todos aporten al repo de microservicios.
- [x] **Kanban del Sprint 4 — documentado:** captura `sprint-4-backlog.png` en 5.3.4.8 (estado intermedio; actualizar al cierre).
- [x] **Refactorización a microservicios — hecha:** PayID-Backend-Microservices (9 servicios + gateway, base por servicio, Kafka); release 1.0.0 en `main` (PR #12, 27/11). Registrada en 5.1.4 y 5.3.4.2.
- [x] **Diagrama cloud (5.4.1) — actualizado (30/11):** Azure Container Apps según `deploy/azure/main.bicep` (ACR, MySQL Flexible, Event Hubs, Redis, Key Vault, Log Analytics).
- [~] **Despliegue cloud (5.4.2) — parcial (30/11):** infraestructura creada en Azure (`rg-payid`, Central US) con Azure CLI; Kafka y MySQL van como Container Apps porque MySQL Flexible no se puede crear en Azure for Students. Faltan las Container Apps de los servicios, la URL pública del gateway, la prueba de humo y las capturas del portal. Al terminar la evaluación, borrar `rg-payid` para no gastar crédito.
- [x] **Conclusiones y recomendaciones — redactadas** (cierre parcial; actualizar al terminar microservicios/cloud/video).
- [x] **To-Be / Impact Map — documentados** en 3.1 y 3.3 (UXPressia: estudiante, padre/apoderado, impact map).
- [ ] **Video About-The-Team — pendiente:** agregar URL, resumen y secuencia con marcas de tiempo.

## Pendientes de hitos anteriores que siguen abiertos

Estos puntos no corresponden al Sprint 3 o 4, pero la matriz del informe también los mantiene incompletos:

- [~] **Perfiles del equipo (1.1.2) — parcial:** agregar carrera y código universitario de los integrantes en la tabla de perfiles.
- [~] **Entrevistas (2.2) — parcial:** completar al menos una entrevista más del segmento 1 (la matriz registra dos y pide mínimo tres); añadir minuto de inicio, duración y evidencia audiovisual de las entrevistas.
- [~] **Análisis de entrevistas (2.2.3) — parcial:** agregar porcentajes de resultados por segmento.
- [x] **To-Be Scenario Mapping (3.1) — listo:** mapas UXPressia estudiante y padre/apoderado + contraste As-Is.
- [x] **Impact Map (3.3) — listo:** Business Goal → personas → impacts → deliverables → US.
- [~] **ADD Iteration 4 — parcial:** agregar la captura del Architectural Design Backlog 4.
- [~] **ADD Iteration 5 — parcial:** agregar la captura del Architectural Design Backlog 5.
- [~] **Sprint Backlog 1 — parcial:** completar estimaciones y responsables, y agregar la captura del tablero.
- [~] **Sprint 1 — parcial:** ya están `dotnet test` (17/17, commit `72df77c`), la ejecución de la landing page y de la API de cuentas, y Swagger UI (5.3.1.3 a 5.3.1.5). Faltan la evidencia de despliegue y las capturas de Trello/Kanban, que debe aportar el equipo.
- [~] **Sprint 2 — parcial:** agregar capturas de pruebas, Postman y pantallas de la app/web, Swagger, pipeline, AKS, APK, contribuciones del equipo y Kanban con las 18 tarjetas T2-01 a T2-18.
- [x] **Refactorización de TP1/TB3 — listo:** separación en microservicios (5.1.4), diagramas de base de datos de los 9 microservicios (4.1.5) y vista de capas (4.1.4).
- [~] **Comunicación oral de hitos — parcial:** registrar la participación en las exposiciones de acuerdo con la rúbrica.
- [~] **Anexos de desempeño — parcial:** completar sección, responsabilidades, evidencias y evaluaciones de TB1, TP1 y TF1 con información confirmada por el equipo y el coordinador.
- [x] **Referencias — listo:** 24 referencias en APA 7, en orden alfabético; todas las citas del texto (PCM, ATU, Ley 29733, DS 016-2024-JUS, GitFlow, SemVer, Conventional Commits, Gherkin, Reqnroll, Testcontainers, OpenAPI, Azure Container Apps, Fowler) tienen su entrada.

## Prioridad sugerida

1. Recuperar evidencias reales del Sprint 3: backlog, pruebas, ejecución y Kanban.
2. Confirmar si el backend ya fue separado en microservicios; la rúbrica señala este punto como brecha de TB4 y TF1.
3. Completar la arquitectura y el despliegue cloud exigidos para TF1.
4. Ejecutar Sprint 4 y documentar sus ocho evidencias antes del cierre.
5. Cerrar los pendientes anteriores de entrevistas, Capítulo III, ADD 4–5 y Sprint 1–2.
6. Completar conclusiones, video y anexos de desempeño.

> La lista refleja el estado que se pudo comprobar en el informe y sus anexos al 22/11/2026. Actualicen un punto cuando lo hayan completado o añadido evidencia verificable.

## Seguridad del repositorio (30/11/2026)

- [ ] **Malware en `.vscode/`:** `.vscode/ini` y `.vscode/ink` son JavaScript ofuscado que `.vscode/tasks.json` ejecuta con `runOn: folderOpen` y `task.allowAutomaticTasks: true` (terminal oculta) al abrir la carpeta en VS Code. Está presente en PayID-Project-Report, PayID-Backend, PayID-Mobile-App, PayID-Landing-Page y KapakID-Project-Report. Hay que eliminarlo en todos los repositorios y cada integrante debe revisar su equipo.
