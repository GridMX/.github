# Gobernanza de GridMX

## Principios

1. **Propiedad compartida:** GridMX pertenece a sus tres cofundadores por igual.
   El código es del equipo, no de una persona.
2. **Revisión entre pares:** nadie mergea su propio trabajo sin revisión.
3. **Decisiones documentadas:** toda decisión relevante queda en un ADR o en la
   documentación de ingeniería.
4. **Mínimo privilegio:** los permisos se otorgan por necesidad y se revisan.
5. **Transparencia:** issues, PRs y decisiones son visibles para todo el equipo.

## Co-fundadores

| Persona | GitHub | Rol |
| --- | --- | --- |
| Carlos Olaya | [@Charly-Dev04](https://github.com/Charly-Dev04) | Cofundador · Owner |
| Enrique Julián | [@EJ-Zaskier](https://github.com/EJ-Zaskier) | Cofundador · Owner |
| Oscar | [@depOscar1zero](https://github.com/depOscar1zero) | Cofundador · Owner |

Los tres tienen **los mismos permisos y la misma voz** en las decisiones. Aún no
hay una asignación formal de áreas o roles operativos: se definirán cuando el
equipo elija los primeros productos y su alcance.

## Roles de acceso

| Rol | Quién | Permisos |
| --- | --- | --- |
| **Owner** | Los tres cofundadores | Administración total de la org, facturación, seguridad y accesos. |
| **Maintainer** | Se asigna cuando exista un proyecto | Merge a `main`, releases, gestión de issues/labels y revisión de PRs. |
| **Contributor** | Invitados y colaboradores | Crear ramas, PRs e issues; sin acceso directo a `main`. |

## Equipos de GitHub

| Equipo | Responsabilidad | Repos |
| --- | --- | --- |
| `core` | Los tres cofundadores; decisiones de producto y arquitectura | Todos |

Los equipos por área (backend, frontend, móvil, datos, QA…) **se crearán cuando
existan proyectos y el equipo decida cómo organizarse**. No hay áreas asignadas
de antemano.

## Toma de decisiones

| Tipo de decisión | Cómo se decide |
| --- | --- |
| Cambio de código rutinario | PR + 1 aprobación de otro cofundador. |
| Nueva dependencia | PR + justificación (tamaño, licencia, mantenimiento, seguridad). |
| Cambio de arquitectura | ADR aprobado por los cofundadores. |
| Nuevo repositorio | Propuesta en un issue + consenso del equipo. |
| Cambio de visibilidad de un repo | Unanimidad de los cofundadores. |
| Acceso de terceros | Consenso + revisión trimestral. |
| Gasto / servicios de pago | Acuerdo del equipo; quien tenga acceso a facturación lo ejecuta. |

**Regla de desempate:** se busca consenso. Si no se alcanza, se discute en la
siguiente sesión con contexto adicional y, si persiste, decide la mayoría. La
decisión y su razonamiento quedan registrados.

## Revisión de accesos

- Revisar miembros, equipos, tokens y deploy keys **cada trimestre**.
- Revocar accesos el mismo día en que alguien deja el equipo.
- Los tokens de despliegue deben tener caducidad y alcance mínimo.

## Cambios a este documento

Cualquier cambio requiere un PR con aprobación de los tres cofundadores.
