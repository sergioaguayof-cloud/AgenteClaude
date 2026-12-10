---
name: gestionar-issues
description: Lee, busca y crea issues en el tracker del proyecto (GitHub con `gh`, GitLab con `glab` o su API REST, según `git remote -v`). Una issue por diseño, sin duplicados, solo labels existentes, sin tiempos estimados, y asignación consultada al usuario. Usar antes de diseñar (leer contexto) y al cerrar un diseño (crear o enriquecer la issue).
---

# Skill: issues del tracker

## Detectar el tracker
`git remote -v`: GitHub → `gh`; GitLab → `glab` o API REST. Sin CLI, pedirle la issue al usuario. El token vive solo en `.env` (cargado con `. bin/cargar-env <NOMBRE>`), nunca en `argv`, URLs ni archivos versionados, y nunca se imprime.

## Leer
Por URL o número: título, estado, labels, descripción y comentarios (preservando el Markdown). Es el insumo del requerimiento y de sus criterios.

## Crear o enriquecer (al cerrar el diseño)
- **Una issue por diseño**, no por change. Buscar duplicados por título antes; si existe, mostrarla y preguntar.
- Título: `[Módulo]: descripción en imperativo`, sin enumerar los changes.
- Descripción: `## Solicitud` · `## Objetivo` · `## Contexto` · `## Alcance esperado` · `## Solicitante` · `## Spec de referencia` (lista de changes con enlace a su `design.md` y `proposal.md`).
- **Solo labels ya existentes**: listarlas antes (algunos trackers crean silenciosamente una label inexistente) y usar la grafía exacta; si falta la necesaria, omitirla y avisar.
- **Sin tiempos estimados** (`weight`, `time_estimate`).
- **Asignación**: preguntar a quién; no decidirla ni inventarla.

## Estados de un change según la issue
Diseño (propuesto) → aprobado (listo para implementar) → en curso → en pausa → cerrada (completado, debería estar archivado). Es disciplina operativa; si una issue viene mal clasificada manda lo que el requerimiento realmente es, y se dice.
