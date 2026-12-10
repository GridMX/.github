# Contribuir a GridMX

¡Gracias por querer construir con nosotros! Este documento describe cómo
trabajamos para que el código sea seguro, legible y fácil de mantener.

> Al participar aceptas nuestro [Código de Conducta](CODE_OF_CONDUCT.md).

## 1. Antes de empezar

- Instala Git, Node.js 24+ (o la versión que pida el repo), Python 3.12+, Go o
  Flutter según el proyecto.
- Configura tu identidad:

  ```bash
  git config --global user.name "Tu Nombre"
  git config --global user.email "tu@correo.com"
  ```

- Activa **2FA** en tu cuenta de GitHub (obligatorio en la organización).
- Instala y autentica GitHub CLI: `gh auth login`.
- Lee la [guía de onboarding](https://github.com/GridMX/engineering/blob/main/docs/07-onboarding.md).

## 2. Flujo de trabajo

1. **Toma un issue** del tablero del proyecto. Si no existe, créalo con la
   plantilla correspondiente.
2. **Crea una rama** desde `main` actualizado:

   ```bash
   git switch main && git pull
   git switch -c feat/reserva-de-citas
   ```

   Prefijos permitidos: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
   `test/`, `perf/`, `ci/`, `hotfix/`.

3. **Haz commits pequeños** con [Conventional Commits](https://www.conventionalcommits.org/es/):

   ```
   feat(agenda): permitir reservar sin cuenta
   fix(pagos): evitar doble cobro al reintentar
   docs(api): documentar el endpoint de salud
   ```

4. **Abre un Pull Request** temprano (draft) y describe el cambio con la
   plantilla. Un PR debe resolver **un solo tema**.
5. **Pasa el CI** y solicita revisión a un CODEOWNER.
6. **Squash merge** a `main`. La rama se elimina automáticamente.

## 3. Reglas de Pull Request

- Tamaño recomendado: **menos de 400 líneas** modificadas (sin contar lockfiles).
- Mínimo **1 aprobación** de alguien distinto al autor.
- CI en verde: lint, typecheck, pruebas y build.
- Sin `console.log`, `print()` ni código comentado.
- Sin secretos, tokens ni credenciales.
- Incluye pruebas para lógica nueva o comportamiento corregido.
- Actualiza documentación y `.env.example` si aplica.
- Si hay migraciones de base de datos, inclúyelas y documéntalas.

## 4. Estándares de código

- **TypeScript** en modo `strict`; evita `any` sin justificación.
- Formatea con Prettier/ESLint (o `ruff`/`gofmt`/`dart format` según el stack).
- Nombres en inglés para el código; documentación y UI en español.
- Funciones pequeñas, errores explícitos y logs estructurados.
- Consulta los [estándares completos](https://github.com/GridMX/engineering/blob/main/docs/03-estandares-codigo.md).

## 5. Pruebas

| Nivel | Qué cubre | Herramienta sugerida |
| --- | --- | --- |
| Unitaria | Lógica pura, validaciones | Vitest / Jest / pytest / `go test` |
| Integración | API + base de datos | Supertest / pgTAP |
| E2E | Flujos críticos de usuario | Playwright |

Los flujos de dinero, autenticación e inventario requieren pruebas obligatorias.

## 6. Seguridad

- Nunca subas `.env`, llaves o tokens. Usa `.env.example`.
- Reporta vulnerabilidades según [SECURITY.md](SECURITY.md), no en issues públicos.
- No desactives validaciones ni protecciones "temporalmente".
- Revisa dependencias nuevas antes de agregarlas.

## 7. Releases

- Versionado [SemVer](https://semver.org/lang/es/): `MAJOR.MINOR.PATCH`.
- Las releases se etiquetan en `main` (`v1.2.0`) y generan changelog.
- Solo los cofundadores pueden publicar releases y desplegar a producción.

## 8. ¿Dudas?

Abre una discusión en el repositorio o consulta [SUPPORT.md](SUPPORT.md).
