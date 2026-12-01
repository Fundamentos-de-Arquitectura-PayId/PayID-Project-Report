<a id="conclusiones"></a>
# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

El proyecto PayID se planteó como un ecosistema digital para centralizar identidad, documentos, perfiles familiares, billetera y pagos cotidianos, orientado a estudiantes y padres o apoderados. A lo largo del ciclo se avanzó desde la investigación Lean UX y el análisis de requisitos hasta una implementación funcional con evidencia verificable en repositorios y entornos publicados.

En el plano de producto, el equipo elaboró la visión de la startup, el análisis competitivo, entrevistas y artefactos de needfinding (personas, empathy maps y escenarios As-Is), además de un Product Backlog con User Stories y criterios de aceptación en formato Gherkin. En arquitectura, se documentaron principios, drivers de calidad, tácticas y varias iteraciones ADD, junto con diagramas C4 mantenidos en Structurizr.

En implementación, PayID cuenta con backend ASP.NET Core desplegado en Render con Swagger OpenAPI público, aplicación web Vue en GitHub Pages y aplicación móvil Flutter con APK publicado. La API expone 24 operaciones agrupadas por módulos lógicos (Auth, Documents, Family, Notifications, Payments, Support y Wallet), documentadas en el informe con capturas de Swagger y relación endpoint–historia de usuario. El Sprint 4 quedó orientado a la refactorización hacia microservicios, con backlog y Kanban registrados en Trello.

El Student Outcome 7 (aprendizaje continuo y autónomo) se sustentó con los conocimientos que el equipo adquirió y aplicó en cada entregable, desde la investigación de usuarios hasta el despliegue en Azure. No obstante, el cierre TF1 todavía exige completar la separación física de microservicios, el despliegue en un proveedor cloud (Azure/AWS/GCP), la cobertura de pruebas BDD del alcance final, los artefactos To-Be e Impact Map, y el video About-The-Team.

### Recomendaciones

1. **Priorizar la refactorización a microservicios** con evidencia en Git (servicios independientes, contratos y despliegue), porque es el criterio de mayor peso pendiente en la rúbrica TF1.
2. **Completar el despliegue cloud** según el diagrama Azure propuesto (AKS, ACR, Key Vault y MySQL), con capturas y URLs verificables; Render no sustituye este requisito.
3. **Cerrar pruebas unitarias y BDD** del alcance funcional (documentos, pagos, billetera y notificaciones) e insertar resultados de ejecución (`dotnet test`).
4. **Terminar To-Be Scenario Mapping e Impact Map** (ver `GUIA_TOBE_IMPACT_MAP.md`) para cerrar el Capítulo III.
5. **Actualizar el Kanban del Sprint 4** al estado final (mover tarjetas a Done) y registrar responsables/estimaciones de todas las tarjetas.
6. **Publicar el video About-The-Team** con URL, resumen y marcas de tiempo, y actualizar el índice del informe solo cuando el contenido esté estable.

## Video About-The-Team

[Pendiente] URL de YouTube del video About-The-Team, resumen y pauta de secuencias con su hora de inicio (hh:mm:ss). El video no está en los repositorios ni en el documento.
