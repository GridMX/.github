# Política de seguridad

## Versiones soportadas

Solo los repositorios y versiones desplegados activamente reciben parches de
seguridad. Como la organización es privada y está en etapa temprana, aplicamos la
última versión de `main` en todos los entornos.

| Versión | Soporte |
| --- | --- |
| `main` (última) | ✅ Soportada |
| Versiones anteriores | ❌ Sin soporte |

## Reportar una vulnerabilidad

**No abras un issue público.** Envía un reporte privado por cualquiera de estas vías:

1. **GitHub Security Advisories** del repositorio afectado
   (`Security → Report a vulnerability`), o
2. Correo a `security@gridmx.dev` _(sustituir por el correo oficial)_.

Incluye, si es posible:

- Repositorio, rama y commit afectado.
- Descripción del problema y su impacto.
- Pasos para reproducirlo (prueba de concepto).
- Versión/entorno donde lo observaste.
- Mitigación sugerida, si la conoces.

## Qué esperar

| Etapa | Tiempo objetivo |
| --- | --- |
| Acuse de recibo | ≤ 48 h |
| Evaluación inicial y severidad | ≤ 5 días hábiles |
| Plan de corrección | Según severidad |
| Divulgación coordinada | Acordada contigo |

Te mantendremos informado del avance. Daremos crédito público si lo deseas y
coordinaremos la divulgación después de publicar el parche.

## Alcance

Aplica a todo el código, infraestructura y servicios de GridMX. Quedan fuera:

- Ataques de fuerza bruta o denegación de servicio.
- Ingeniería social contra el equipo.
- Reportes generados automáticamente sin impacto demostrable.
- Vulnerabilidades en dependencias sin ruta de explotación en nuestro código
  (repórtalas igualmente; las evaluaremos).

## Prácticas obligatorias del equipo

- 2FA en GitHub y en todos los servicios críticos.
- Mínimo privilegio para tokens, llaves y miembros.
- Secretos en GitHub Environments / gestores de secretos, nunca en el repo.
- Escaneo de dependencias (Dependabot) y de código (CodeQL) activo.
- Revisión obligatoria de PRs y rama `main` protegida.
- Rotación de credenciales ante cualquier sospecha de filtración.

## Divulgación responsable

Pedimos a quien reporte que no publique detalles antes de que exista un parche.
Nos comprometemos a no tomar acciones legales contra investigadores que actúen de
buena fe, respeten la privacidad de los usuarios y no degraden el servicio.
