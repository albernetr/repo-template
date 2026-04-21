# Contributing

Gracias por contribuir. Esta guía rápida muestra las reglas de trabajo, naming y validaciones mínimas.

1) Flujo de trabajo
- Crear Issue (bug/feature) y asignar labels.
- Crear branch siguiendo la convención (ver abajo).
- Abrir Pull Request apuntando al Issue y la spec (si existe).

2) Branch naming
- Feature: `feat/<ISSUE>-short-desc` (ej: `feat/123-add-login`)
- Fix: `fix/<ISSUE>-short-desc`
- Chore: `chore/<short-desc>`
- Hotfix: `hotfix/<short-desc>`

3) Pull Request
- Title: `[<type>] Short description — refs #<issue>`
- Body: resumen, link a `docs/specs/<id>/spec.md` si aplica, pasos de validación y checklist.
- No merges directos a `main`. Usar PR y solicitar revisión.

4) Commits
- Mensajes claros, imperativos: `feat: add authentication middleware`.
- Un cambio lógico por commit.

5) Validación local
- Ejecuta pruebas y linters antes de abrir PR:

```bash
npm ci
npm test
npm run lint
```

6) CI y checks
- `main` está protegido: PRs requieren que el workflow `ci` pase y al menos 1 approve.

7) Uso de Copilot / Agentes
- Antes de dejar que un agente edite código automáticamente, añade un plan en el issue y apruébalo manualmente.
- Los PR generados por Copilot deben incluir referencia al Issue y a la spec.

8) Escalar decisiones
- Si un cambio afecta la arquitectura o la seguridad, crea una spec en `docs/specs/` y coordina con los owners listados en `CODEOWNERS`.

9) Contacto
- Para dudas sobre el proceso, menciona `@your-org/devex`.
