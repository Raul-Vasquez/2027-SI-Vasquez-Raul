# Graph Report - 2027-SI-Vasquez-Raul  (2026-12-02)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 38 nodes · 32 edges · 10 communities (4 shown, 6 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `5037fc8a`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8

## God Nodes (most connected - your core abstractions)
1. `Proyecto - Seguridad Informática` - 10 edges
2. `Guía Paso a Paso: Configuración Base del Proyecto de Seguridad Informática (UEA)` - 9 edges
3. `6. Paso 5 — Instalar Memoria Persistente con Graphify` - 4 edges
4. `5. Paso 4 — Guardar el Primer Avance en GitHub` - 3 edges
5. `3. Paso 2 — Analizar la Guía PDF sin Ejecutar Aún la Tarea` - 2 edges
6. `4. Paso 3 — Crear la Estructura para 4 Entregas Parciales e Incrementales` - 2 edges
7. `Identificación` - 1 edges
8. `Estado del proyecto` - 1 edges
9. `Objetivo` - 1 edges
10. `Restricciones éticas y legales` - 1 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities (10 total, 6 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.20
Nodes (10): Checklist de las nueve secciones, Entrega final esperada, Estado del proyecto, Guía oficial, Herramientas sugeridas, Identificación, Metodología incremental, Objetivo (+2 more)

### Community 1 - "Community 1"
Cohesion: 0.22
Nodes (9): 1. Requisitos Previos, 2. Paso 1 — Crear y Clonar tu Repositorio, 3. Paso 2 — Analizar la Guía PDF sin Ejecutar Aún la Tarea, 4. Paso 3 — Crear la Estructura para 4 Entregas Parciales e Incrementales, 7. Resultado Esperado (Estructura Base Completa), 8. ¿Cuál es el Siguiente Paso?, Guía Paso a Paso: Configuración Base del Proyecto de Seguridad Informática (UEA), Prompt 1 (Copiar y pegar) (+1 more)

### Community 2 - "Community 2"
Cohesion: 0.50
Nodes (4): 6.1 Instalar Graphify en tu computador (solo la primera vez), 6.2 Configurar e inicializar Graphify en tu proyecto, 6. Paso 5 — Instalar Memoria Persistente con Graphify, Prompt 3 (Copiar y pegar)

### Community 3 - "Community 3"
Cohesion: 0.67
Nodes (3): 5. Paso 4 — Guardar el Primer Avance en GitHub, Opción A — Desde el chat del agente, Opción B — Desde la terminal

## Knowledge Gaps
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía Paso a Paso: Configuración Base del Proyecto de Seguridad Informática (UEA)` connect `Community 1` to `Community 9`, `Community 2`, `Community 3`?**
  _High betweenness centrality (0.411) - this node is a cross-community bridge._
- **Why does `Proyecto - Seguridad Informática` connect `Community 0` to `Community 9`?**
  _High betweenness centrality (0.297) - this node is a cross-community bridge._
- **Why does `6. Paso 5 — Instalar Memoria Persistente con Graphify` connect `Community 2` to `Community 1`?**
  _High betweenness centrality (0.113) - this node is a cross-community bridge._