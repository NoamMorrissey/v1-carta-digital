# Backlog — V1. - Carta digital

5 epics · 16 stories · 70 tasks · 40 AC · 19 validation tasks

## EPIC-001 — Interfaz web responsive optimizada para uso desde móvil Android. Permite al propietario crear, editar y eliminar platos de la carta, modificar precios, declarar alérgenos por plato, marcar platos como agotados con un toque, y gestionar el orden de los platos en cada sección. Optimizado para cumplir con los tiempos máximos del PS: marcar agotado en menos de 1 toque (menos de 10 segundos), cambios normales (precio, descripción) en menos de 2 minutos, añadir plato nuevo en menos de 5 minutos. Interfaz sin diálogos anidados ni navegación profunda.
Components: CMP-E9C9GK · technical: false
Problem: La distancia entre dónde están los restaurantes hoy y dónde queremos llegar se concreta en cuatro brechas:Brecha de latencia. De casi 9 horas a menos de 5 minut…
Stories:
- `EPIC-001-S01`: Sistema de gestión de platos con disponibilidad en tiempo real _(qa→architect→dev→ux)_ — 5 tasks
- `EPIC-001-S02`: Sistema de gestión de alérgenos con compliance RD 126/2015 _(qa→architect→dev→ux)_ — 5 tasks
- `EPIC-001-S03`: Dashboard principal responsive con vista previa y métricas básicas _(qa→dev→ux)_ — 4 tasks

## EPIC-002 — Vista pública de carta
Components: CMP-Q6VL5G · technical: false
Problem: La distancia entre dónde están los restaurantes hoy y dónde queremos llegar se concreta en cuatro brechas:Brecha de latencia. De casi 9 horas a menos de 5 minut…
Stories:
- `EPIC-002-S01`: Renderizado y navegación de la carta pública _(qa→dev)_ — 5 tasks
- `EPIC-002-S02`: Sistema de traducción multilingüe con fallback _(qa→dev)_ — 5 tasks
- `EPIC-002-S03`: Gestión de disponibilidad en tiempo real _(qa→dev)_ — 5 tasks

## EPIC-003 — Servicio de traducción automática de platos españoles al inglés y francés. Combina un modelo de lenguaje (LLM) fine-tuneado con una base de datos de 150+ términos gastronómicos españoles (callos, cocido, rabo de toro, criadillas, oreja, manitas, mollejas, asadurillas) donde la traducción literal falla. El propietario revisa y edita manualmente cada traducción antes de publicarla, permitiendo correcciones iterativas y mejora continua de la base de datos. Validación mediante corpus de 50 platos evaluado por traductores profesionales, con target mínimo de 4.0/5 en calidad.
Components: CMP-R58JGJ · technical: false
Problem: La distancia entre dónde están los restaurantes hoy y dónde queremos llegar se concreta en cuatro brechas:Brecha de latencia. De casi 9 horas a menos de 5 minut…
Stories:
- `EPIC-003-S01`: Sistema de traducción automática con base de datos gastronómica _(qa→architect→dev)_ — 4 tasks
- `EPIC-003-S02`: Interface de revisión manual de traducciones para propietarios _(qa→architect→dev→ux)_ — 5 tasks
- `EPIC-003-S03`: Sistema de validación de calidad y métricas de traducción _(qa→dev→ux)_ — 4 tasks

## EPIC-004 — Gestor de alérgenos con sincronización automática y auditoría regulatoria
Components: CMP-S41H3Y · technical: false
Problem: La distancia entre dónde están los restaurantes hoy y dónde queremos llegar se concreta en cuatro brechas:Brecha de latencia. De casi 9 horas a menos de 5 minut…
Stories:
- `EPIC-004-S01`: Estructura base del gestor de alérgenos con autenticación _(qa→dev)_ — 4 tasks
- `EPIC-004-S02`: Gestión CRUD de platos con alérgenos y validación RD 126/2015 _(qa→dev)_ — 5 tasks
- `EPIC-004-S03`: Sincronización automática y propagación de cambios en tiempo real _(qa→architect→dev)_ — 4 tasks
- `EPIC-004-S04`: Sistema de auditoría regulatoria y métricas de uso _(qa→dev)_ — 5 tasks

## EPIC-005 — Contador de eventos para analytics mínimo
Components: CMP-SUI68H · technical: false
Problem: La distancia entre dónde están los restaurantes hoy y dónde queremos llegar se concreta en cuatro brechas:Brecha de latencia. De casi 9 horas a menos de 5 minut…
Stories:
- `EPIC-005-S01`: Estructura base de eventos para analytics de restaurante _(qa→architect→dev)_ — 4 tasks
- `EPIC-005-S02`: Dashboard de métricas y visualización de analytics para propietarios _(qa→dev)_ — 3 tasks
- `EPIC-005-S03`: Integración de eventos con carta pública y detección automática de idioma _(qa→dev)_ — 3 tasks
