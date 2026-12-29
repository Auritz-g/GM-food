# Stack tecnológico — GM-Foodz

App mobile first (móvil y tablet) para la familia GM, con cuatro funcionalidades: Almacén, Lista de la compra, Recetas GM y Menú. Seis perfiles al estilo Netflix: cada perfil solo ve lo suyo, y lo común se comparte.

---

## 1. Stack definitivo

| Capa | Tecnología | Por qué encaja |
|---|---|---|
| **Framework** | Next.js (App Router) + TypeScript | Un solo proyecto para frontend y backend. App Router con Server Components y Server Actions |
| **Base de datos** | PostgreSQL (Supabase o Neon) | Datos muy relacionales: el mismo ingrediente específico se reutiliza en almacén, compra, recetas y menú |
| **ORM** | Prisma | Cliente type-safe, esquema declarativo, migraciones automáticas. Control total sobre la base de datos |
| **API / Mutaciones** | Server Actions + API Routes | Lógica de servidor desde el cliente sin exponer la base de datos |
| **Tiempo real** | Supabase Realtime | Sincronización de la lista de la compra entre dispositivos de un mismo perfil |
| **Archivos** | Supabase Storage | Fotos de tickets y de recetas |
| **Estilos** | Tailwind CSS | Framework utility-first. Configuración centralizada en `tailwind.config.ts`. Modo oscuro nativo con clase `dark` |
| **Formularios** | React Hook Form + Zod | Validación de formularios de recetas, ingredientes, unidades |
| **Despliegue** | Vercel | Plataforma nativa de Next.js |

---

## 2. Decisiones de diseño

| Tema | Decisión | Motivo |
|---|---|---|
| Usuarios y Auth | Un único login familiar + tabla `perfiles`; el perfil activo se guarda en el dispositivo y cada consulta filtra por `perfil_id` | Los perfiles funcionan como los de Netflix, no son cuentas con contraseña |
| Seguridad entre perfiles | Separación de interfaz, no de seguridad estricta; PIN opcional por perfil en el futuro | Suficiente para una app familiar |
| Estado global | Context basta para el perfil activo (guardado en localStorage) | El estado del servidor se gestiona con Prisma + Server Actions |
| Tiempo real | Suscripciones filtradas por `perfil_id` | Cada dispositivo recibe solo los cambios de su perfil |

---

*Última actualización: 2026-12-14*
