# Registro de trabajo

Este archivo reúne los cambios implementados y mantenidos en GM-Foodz. Se actualizará automáticamente al realizar cambios en el proyecto e incluirá el resumen de la implementación, los archivos modificados y la evolución de la aplicación.

## Documentación inicial de requisitos

- **Resumen de la implementación:** Se definieron las reglas de implementación del proyecto, incluyendo HTML semántico, JavaScript limitado a la lógica necesaria, CSS local, reutilización, ausencia de frameworks y prioridad de accesibilidad.
- **Archivos modificados:** `agente/AGENTS.md` (creado).
- **Evolución de la aplicación:** El proyecto pasa de documentar su visión funcional a establecer criterios comunes para orientar futuras implementaciones.

## Perfiles familiares y selección inicial

- **Resumen de la implementación:** Se documentaron seis perfiles familiares (JA, AA, DnA, DJ, GA y AnT), una pantalla inicial para dispositivos sin perfil seleccionado, un carrusel horizontal con el perfil central destacado y la persistencia del perfil elegido en el dispositivo hasta seleccionar otro.
- **Archivos modificados:** `README.md` (actualizado).
- **Evolución de la aplicación:** La visión funcional ahora contempla la selección y permanencia de perfiles por dispositivo.

## Stack tecnológico definido

- **Resumen de la implementación:** Se definió el stack tecnológico completo del proyecto: React 19 + Vite + TypeScript para el frontend, Supabase (Postgres) como base de datos, Supabase Realtime para sincronización, TanStack Query para gestión de datos, y CSS local para estilos. Se detallaron los modelos de privacidad (perfiles estilo Netflix), persistencia de estado, PWA y hosting estático.
- **Archivos modificados:** `agente/STACK.md` (creado).
- **Evolución de la aplicación:** El proyecto cuenta con una guía tecnológica clara que servirá de referencia para todas las decisiones de implementación futuras.

## Flujo de trabajo SDD

- **Resumen de la implementación:** Se estableció el flujo de trabajo SDD (Spec-Driven Development) de 6 pasos: preparar espacio, revisar proyecto, especificación, plan, tareas, y aprobación + implementación. Cada fase requiere aprobación explícita antes de avanzar.
- **Archivos modificados:** `agente/rules/flow.md` (creado).
- **Evolución de la aplicación:** Se incorpora una metodología de trabajo disciplinada que separa la planificación de la implementación.

## Regla de ramas por funcionalidad

- **Resumen de la implementación:** Se estableció que cada funcionalidad debe trabajarse en su rama correspondiente: `menu`, `almacen`, `lista-de-compra` o `recetas`. Se verificó que la rama activa es `Agente` y que las ramas funcionales aún no existen.
- **Archivos modificados:** `agente/rules/branch.md` (creado); `agente/AGENTS.md` (actualizado); `agente/progress.md` (actualizado).
- **Evolución de la aplicación:** Se añadió una regla de control de ramas por funcionalidad. La implementación deberá detenerse si no está disponible la rama correspondiente.

## Decisiones de diseño visual

- **Resumen de la implementación:** Se registraron las decisiones de diseño visual: modo oscuro como predeterminado, colores acordados (`#7D9CAA` fondo de página, `#243847` tarjetas), carrusel horizontal para selección de perfiles, enfoque mobile-first y tipografía sans serif.
- **Archivos modificados:** `agente/DESIGNS.md` (creado).
- **Evolución de la aplicación:** Las decisiones visuales quedan documentadas y servirán de referencia para todas las funcionalidades.

## Reglas tecnológicas unificadas

- **Resumen de la implementación:** Se creó `agente/rules/tecnologias.md` unificando todo el stack técnico, las reglas de implementación, el flujo SDD, la política de ramas y las normas de persistencia de estado. Se estableció que el agente actúa como «ask & plan» y el usuario como implementador. Se definió CSS local como sistema de estilos principal durante el desarrollo (con migración futura a Tailwind CSS + shadcn/ui prevista). Se añadió el protocolo de inicio de sesión para que el agente lea siempre este archivo antes de proponer cambios.
- **Archivos modificados:** `agente/rules/tecnologias.md` (creado); `agente/progress.md` (actualizado).
- **Evolución de la aplicación:** El proyecto consolida todas sus reglas tecnológicas y de proceso en un único archivo de referencia. Queda establecido el flujo de trabajo definitivo entre agente (planificación) y usuario (implementación).

## Revisión completa del stack y dinámica de trabajo

- **Resumen de la implementación:** Se actualizó todo el stack tecnológico del proyecto: migración de React + Vite a Next.js (App Router) + TypeScript, incorporación de Prisma como ORM, Server Actions para mutaciones, y PostgreSQL como base de datos. Se eliminó TanStack Query, PWA/offline, Tailwind CSS, shadcn/ui y las funciones SQL/RPC de Supabase. Se definió la nueva dinámica de roles en `agente/rules/dinamica.md`, donde el agente actúa como guía y planificador (nunca escribe código) y el usuario como único implementador. Se actualizó `flow.md` para reflejar que el usuario implementa. Se eliminaron todas las referencias a Tailwind CSS de `DESIGNS.md` y `AGENTS.md`.
- **Archivos modificados:**
  - `agente/rules/dinamica.md` (creado)
  - `agente/rules/flow.md` (actualizado)
  - `agente/rules/tecnologias.md` (reescrito)
  - `agente/STACK.md` (reescrito)
  - `agente/AGENTS.md` (actualizado)
  - `agente/DESIGNS.md` (actualizado)
  - `agente/progress.md` (actualizado)
- **Evolución de la aplicación:** El proyecto redefine completamente su base tecnológica y su metodología de trabajo. Se pasa de un stack SPA con Supabase como centro a un stack unificado Next.js + Prisma + PostgreSQL. La dinámica de colaboración queda claramente definida: el agente planifica y guía, el usuario escribe el código. El proyecto está listo para comenzar la fase de especificación de la primera funcionalidad.

## Limpieza de contenido duplicado

- **Resumen de la implementación:** Se eliminó el contenido duplicado entre los archivos de documentación para que cada archivo tenga una responsabilidad única y no se repita información:
  - `DESIGNS.md`: Se eliminó la sección "Layout y tecnología" que repetía reglas de implementación ya definidas en `tecnologias.md`. Se mantuvo solo la información de layout visual (CSS local con transición futura a Tailwind, carrusel de perfiles, colores).
  - `STACK.md`: Se eliminó la sección 2 "Privacidad y perfiles (modelo Netflix)", que estaba duplicada en `tecnologias.md` sección 4. Ahora `STACK.md` contiene solo la tabla de stack con razonamiento y las decisiones de diseño.
  - `AGENTS.md`: Se simplificó de 10 reglas detalladas a un resumen con enlaces directos a cada archivo de reglas (`tecnologias.md`, `flow.md`, `dinamica.md`, `branch.md`, `DESIGNS.md`, `progress.md`). Cada tema se documenta una sola vez en su archivo correspondiente.
  - Unificación del término `almacen` para la rama Git (antes `stock`): actualizado en `tecnologias.md` sección 6, `branch.md`, `STACK.md` (etiqueta de funcionalidad) y referencias históricas en `progress.md`.
- **Archivos modificados:**
  - `agente/DESIGNS.md` (limpiado)
  - `agente/STACK.md` (limpiado y reordenado)
  - `agente/AGENTS.md` (simplificado)
  - `agente/rules/tecnologias.md` (rama actualizada a `almacen`)
  - `agente/rules/branch.md` (etiqueta y rama actualizadas)
  - `agente/progress.md` (actualizado)
- **Evolución de la aplicación:** La documentación del proyecto queda más limpia y mantenible. Cada archivo tiene una responsabilidad única y no hay información duplicada. La nomenclatura de ramas Git es consistente en toda la documentación usando `almacen`.

## Migración a Tailwind CSS

- **Resumen de la implementación:** Se sustituyó CSS local por Tailwind CSS como sistema de estilos del proyecto. Se actualizaron todos los archivos de documentación que referenciaban CSS plano:
  - `tecnologias.md`: Fila de estilos en el stack técnico (sección 3) y regla de implementación (sección 7) actualizadas a Tailwind CSS.
  - `STACK.md`: Fila de estilos en la tabla de stack actualizada.
  - `DESIGNS.md`: Se eliminó la nota sobre "transición futura a Tailwind" ya que ahora es el sistema actual. Se añadió referencia al modo oscuro mediante clase `dark` de Tailwind.
  - `AGENTS.md`: Resumen del stack actualizado (CSS local → Tailwind CSS).
- **Archivos modificados:**
  - `agente/rules/tecnologias.md` (actualizado)
  - `agente/STACK.md` (actualizado)
  - `agente/DESIGNS.md` (actualizado)
  - `agente/AGENTS.md` (actualizado)
  - `agente/progress.md` (actualizado)
- **Evolución de la aplicación:** El proyecto abandona el CSS plano y adopta Tailwind CSS como framework de estilos utility-first. Esto permite un desarrollo más rápido, diseño consistente con configuración centralizada (`tailwind.config.ts`), y modo oscuro nativo mediante clases `dark:`.