# Guía rápida — To-Be Scenario Mapping e Impact Map (PayID)

Instrucciones para completar las secciones **3.1** y **3.3** del informe.

## Contexto PayID (ya lo tienen)

Si las **User Personas** ya están en **UXPressia**, no las rehagas. Reutilízalas:

| Persona (Cap. II) | Segmento | Para qué sirve ahora |
|---|---|---|
| Estudiante universitario | 18–29 años | 1 mapa **To-Be** |
| Padre / apoderado | 30–55 años | 1 mapa **To-Be** |

También ya tienen (en el informe / UX): Empathy Maps y **As-Is**. El trabajo nuevo es solo:

1. **To-Be** por cada persona (escenario deseado con PayID).
2. **1 Impact Map** del producto (Goal SMART → actores → impactos → US).
3. Exportar PNG e insertar en Cap. III.

### Qué necesito de ti cuando termines (mínimo)
- PNG del To-Be Estudiante  
- PNG del To-Be Padre/Apoderado  
- PNG del Impact Map  
- (Opcional) link público/compartible de UXPressia  

Con eso se documenta 3.1 y 3.3 en el informe. No hace falta reenviar las personas.

---

## 1. To-Be Scenario Mapping (sección 3.1)

### ¿Qué es?
Mapa del escenario **deseado** (cómo debería vivir el usuario PayID), contrastado con el **As-Is** (cómo lo hace hoy sin la app).

### Filas que pide la rúbrica
| Fila | Qué poner |
|---|---|
| **Phases** | Etapas del recorrido (ej. Descubrir → Registrarse → Registrar DNI → Recargar transporte → Recibir alerta) |
| **Doing** | Acciones concretas del usuario en cada fase |
| **Thinking** | Qué piensa (“¿será seguro?”, “¿cuánto saldo me queda?”) |
| **Feeling** | Emoción (confianza, alivio, duda, frustración) |

### ¿En qué aplicación hacerlo?
**Para ustedes: [UXPressia](https://uxpressia.com/)** (ya tienen personas ahí — úsenla).

1. Abre el proyecto PayID en UXPressia.
2. Entra a la persona **Luis (estudiante)** / **Patricia (padre)** (o los nombres que usaron).
3. Crea un **Journey / Scenario map tipo To-Be** (no copies el As-Is: es el escenario *con* PayID).
4. Filas mínimas: **Phases · Doing · Thinking · Feeling**.
5. Repite para la segunda persona.
6. Exporta PNG de cada To-Be.

**Alternativa: [Miro](https://miro.com/) — template Scenario Mapping**  
Solo si UXPressia se complica; mismo contenido de filas.

### Contenido mínimo sugerido (PayID)

**Persona 1 — Estudiante universitario**
- Phases ejemplo: Descubrir PayID → Crear cuenta → Validar DNI → Guardar carné → Recargar tarjeta → Consultar offline → Recibir alerta de vencimiento.
- Doing: usa la app móvil, login JWT, sube documento, recarga desde Wallet.
- Feeling: de “desordenado / con prisa” (As-Is) a “ordenado / control” (To-Be).

**Persona 2 — Padre / apoderado**
- Phases ejemplo: Crear cuenta → Agregar perfil familiar → Registrar documentos del hijo → Pagar servicio → Ver notificaciones.
- Doing: perfiles familiares, documentos vinculados, pagos, centro de alertas.
- Feeling: de “ansiedad por fechas y papeles” a “seguimiento centralizado”.

### Qué entregar al informe
1. Captura completa de cada To-Be (PNG).
2. Guardar en `assets/report/cap-3/` con nombres claros, por ejemplo:
   - `tobe-estudiante.png`
   - `tobe-padre.png`
3. En el README, debajo de 3.1: 1 párrafo de cómo se elaboró + contraste As-Is vs To-Be + las imágenes.

---

## 2. Impact Map (sección 3.3)

### ¿Qué es?
Mapa que conecta **objetivo de negocio → actores → impactos → entregables / User Stories**.

### Estructura (de izquierda a derecha)
1. **Goal (SMART)** — un objetivo medible  
2. **Actors / Personas** — quién ayuda a lograrlo  
3. **Impacts** — cambios de comportamiento deseados  
4. **Deliverables** — epics, features o **User Stories** (US1, US3, US5…)

### ¿En qué aplicación hacerlo?
**Opción A (recomendada en el curso): [Miro](https://miro.com/) — Impact Mapping**
1. Templates → **Impact Mapping** (o dibuja 4 columnas).
2. Coloca sticky notes en cada columna.
3. Une con flechas Goal → Actor → Impact → Deliverable.

**Opción B: [UXPressia](https://uxpressia.com/) — Impact Map**  
Misma lógica, más “formal” para exportar PNG.

**Opción C rápida: PowerPoint / draw.io**  
Solo si Miro no está disponible; exporta a PNG igual.

### Ejemplo SMART para PayID (ajusten números si tienen métricas reales)
> Para el cierre del ciclo 2026-20, PayID permitirá que un usuario autenticado registre documentos, gestione perfiles familiares y realice al menos una operación de billetera/recarga desde la app o la API, con documentación Swagger publicada y evidencia en el informe TF1.

### Ejemplo de ramas
| Actor | Impacto | Entregable / US |
|---|---|---|
| Estudiante | Centraliza DNI/carné y consulta offline | US3, US11 |
| Estudiante | Recarga transporte sin otra app | US5, US19 |
| Padre/apoderado | Administra documentos de la familia | US2 |
| Padre/apoderado | Recibe alertas de vencimiento | US9, US21 |
| Desarrollador / sistema | API autenticada y documentada | US1, US16, US22, Swagger |

### Qué entregar al informe
1. Captura del Impact Map completo (`assets/report/cap-3/impact-map.png`).
2. En 3.3: explicar el Goal SMART, listar actores/impactos y decir cómo se derivaron las US del Product Backlog.

---

## 3. Checklist (equipo)

- [ ] To-Be Estudiante en Miro/UXPressia (Phases, Doing, Thinking, Feeling)
- [ ] To-Be Padre/Apoderado
- [ ] Párrafo contraste As-Is vs To-Be por persona
- [ ] Impact Map con Goal SMART + actores + impactos + US
- [ ] PNG en `assets/report/cap-3/`
- [ ] Insertar imágenes en `capitulos/capitulo-iii/README.md` y en el `README.md` raíz
- [ ] Actualizar índice solo al final

### Tiempo estimado
- To-Be (2 personas): ~45–90 min en equipo  
- Impact Map: ~30–45 min  
- Insertar en el informe: ~15 min

Cuando tengas las capturas, pásalas y se insertan en el Capítulo III.
