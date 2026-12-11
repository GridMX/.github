# GridMX/.github

Este repositorio concentra los **archivos de comunidad y automatización de toda
la organización**. GitHub los aplica por defecto a los repositorios de GridMX que
no tengan su propia versión.

## Contenido

| Archivo / carpeta | Para qué sirve |
| --- | --- |
| `profile/README.md` | Portada pública de la organización en GitHub. |
| `CONTRIBUTING.md` | Cómo contribuir: ramas, commits, PRs y revisiones. |
| `CODE_OF_CONDUCT.md` | Normas de convivencia del equipo y colaboradores. |
| `SECURITY.md` | Cómo reportar vulnerabilidades y política de soporte. |
| `SUPPORT.md` | Dónde pedir ayuda y abrir cada tipo de solicitud. |
| `GOVERNANCE.md` | Roles, equipos y toma de decisiones. |
| `CODEOWNERS` | Revisores de **este** repositorio. GitHub no lo hereda: copia el archivo a cada repo nuevo. |
| `ISSUE_TEMPLATE/` | Formularios de bug, feature y tarea. |
| `pull_request_template.md` | Plantilla de descripción de PR. |
| `.github/workflows/` | Workflows **reutilizables** de CI (Node, Python, Go, Flutter, CodeQL). |

## Cómo se usan los workflows reutilizables

Desde cualquier repositorio de la organización:

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  node:
    uses: GridMX/.github/.github/workflows/ci-node.yml@main
    with:
      package-manager: pnpm
```

> Los workflows reutilizables deben vivir en `.github/workflows/` **dentro de este
> repositorio**, por eso la ruta completa incluye `.github` dos veces.

## Reglas para editar este repositorio

1. Crea una rama: `docs/…`, `chore/…` o `feat/…`.
2. Abre un PR y solicita revisión a otro cofundador.
3. Verifica que los workflows de ejemplo sigan siendo válidos (YAML lint).
4. Al mergear a `main`, los cambios aplican a toda la organización.

## Enlaces

- [Documentación de ingeniería](https://github.com/GridMX/engineering)
- [Perfil de la organización](https://github.com/GridMX)
- [Guía de contribución](CONTRIBUTING.md)
