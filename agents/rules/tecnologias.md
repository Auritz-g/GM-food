# Reglas tecnológicas — GM-Foodz

> **Enlace directo al stack completo:** [`agente/STACK.md`](../STACK.md)

Este archivo define las reglas tecnológicas y de implementación del proyecto. **Debe leerse al inicio de cada sesión** y antes de empezar cualquier tarea de implementación.

---

## 1. Arquitectura general

- **App web:** Sin necesidad de instalación. Se abre en el navegador del móvil o la tablet.
- **Mobile first:** Diseñada y desarrollada primero para móvil, adaptada a tablet.
- **Next.js App Router:** Enrutamiento basado en el sistema de archivos (cada carpeta en `app/` es una ruta). Combinación de Server Components y Client Components según se necesite interactividad.
- **Sin PWA:** No se implementa instalación ni funcionamiento offline. La app requiere conexión a internet.
- **Despliegue:** Vercel (plataforma nativa de Next.js).

---

## 2. Persistencia de estado — «nunca se pierde nada al cerrar la app»

- **Datos de la base de datos (almacén, listas, recetas, menú):** Gestionados con **Prisma** + **Server Actions**. Las escrituras se ejecutan en el servidor y se confirman en PostgreSQL.
- **Estado del dispositivo (perfil activo, tema, preferencias):** Guardado en **localStorage / sessionStorage** (según el caso). Al iniciar la app se restaura automáticamente.
- **CIERRE SEGURO:** Si el usuario cierra la pestaña del navegador, los cambios realizados se conservan porque:
  - Los datos ya están persistidos en PostgreSQL vía Server Actions.
  - El estado local está escrito en localStorage.
  - No se requiere ninguna acción adicional por parte del usuario.

---

## 3. Stack técnico

| Capa | Tecnología | Uso |
|---|---|---|
| **Framework** | Next.js (App Router) + TypeScript | Frontend y backend en un mismo proyecto |
| **Estilos** | **Tailwind CSS** | Framework utility-first. Configuración mediante `tailwind.config.ts`. Modo oscuro nativo con clase `dark`. Sin CSS plano manual. |
| **Base de datos** | PostgreSQL (Supabase o Neon) | Modelo relacional: ingredientes, recetas, almacén, listas, menú |
| **ORM** | Prisma | Cliente type-safe para la base de datos. Esquema declarativo, migraciones automáticas |
| **API / Mutaciones** | Server Actions + API Routes | Lógica de servidor llamada desde el cliente sin exponer la base de datos |
| **Tiempo real** | Supabase Realtime | Sincronización de la lista de la compra entre dispositivos del mismo perfil |
| **Archivos** | Supabase Storage | Fotos de tickets y recetas |
| **Formularios** | React Hook Form + Zod | Validación de formularios de recetas, ingredientes, unidades |
| **Auth** | Sin autenticación por usuario | Login familiar único + tabla `perfiles`. El perfil activo se guarda en el dispositivo |

---

## 4. Privacidad y perfiles (modelo Netflix)

- **Almacén, lista de la compra, menú semanal e historial de compras** → privado por perfil (filtrado por `perfil_id`).
- **Recetas GM y catálogo de ingredientes** → compartidos (sin `perfil_id`).
- **Avisos de «receta nueva»** → compartidos, pero el estado «visto» se guarda por perfil.
- **Seguridad entre perfiles:** solo separación de interfaz. PIN opcional en el futuro.
- **Suscripciones Realtime:** filtradas por `perfil_id` para que cada dispositivo reciba solo los cambios de su perfil.

---

## 5. Flujo de trabajo (SDD)

Seguir estrictamente el flujo SDD definido en [`agente/rules/flow.md`](../flow.md) y la dinámica de roles en [`agente/rules/dinamica.md`](../dinamica.md):

1. **Paso 0 — Preparar el espacio SDD:** Crear la carpeta SDD de la funcionalidad. Explicar al usuario qué se propone hacer y esperar su aprobación.
2. **Paso 1 — Revisar el proyecto:** Analizar estructura y archivos existentes. No implementar.
3. **Paso 2 — Especificación:** Crear `001-specs.md` con requisitos y alcance. No implementar.
4. **Paso 3 — Plan:** Crear `002-plan.md` con el plan de implementación. No implementar.
5. **Paso 4 — Tareas:** Crear `003-tasks.md` con las tareas ordenadas. No implementar.
6. **Paso 5 — Aprobación e implementación:** El usuario implementa siguiendo las tareas. El agente resuelve dudas pero **no escribe código**.

> **Rol:** El agente actúa como «guía y planificador» (propone, especifica, planifica, explica y resuelve dudas). El usuario actúa como implementador del código (escribe todo el código tras la aprobación).

---

## 6. Ramas por funcionalidad

- Cada funcionalidad en su rama: `menu`, `almacen`, `lista-de-compra`, `recetas`.
- Verificar la rama activa antes de implementar. No implementar en rama incorrecta.
- Si la rama prevista no existe o no se puede cambiar, informar al usuario y detenerse.
- Detalles completos en [`agente/rules/branch.md`](../branch.md).

---

## 7. Reglas de implementación

- **HTML semántico** en toda la app.
- **Tailwind CSS como sistema de estilos.** Framework utility-first. Configuración centralizada en `tailwind.config.ts`. Modo oscuro gestionado con la clase `dark`. No se escribe CSS plano manual.
- **JavaScript solo para la lógica necesaria** (lo justo para que funcione).
- **Código reutilizable:** no duplicar variables ni lógica.
- **Accesibilidad prioritaria** sobre cualquier otro criterio.
- **Código completo, sencillo, rápido y eficiente.**
- **Actualizar `agente/progress.md`** tras cada cambio, con resumen, archivos modificados y evolución.
- **Decisiones de diseño** registradas en [`agente/DESIGNS.md`](../DESIGNS.md) (colores, temas, layout).

---

## 8. Inicio de sesión y contexto

Al comenzar una sesión, realizar los siguientes pasos antes de proponer cualquier cambio:

1. Leer este archivo (`tecnologias.md`) para recordar el stack y las reglas.
2. Consultar también `STACK.md`, `flow.md`, `branch.md`, `dinamica.md`, `AGENTS.md`, `DESIGNS.md` y `progress.md` para tener contexto completo.
3. Revisar el estado actual del proyecto (archivos, rama Git, cambios pendientes).
4. Proceder según el flujo SDD.

---

*Última actualización: 2026-12-14*