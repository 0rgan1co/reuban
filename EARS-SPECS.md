# ReuBan - Especificaciones EARS (Easy Approach to Requirements Syntax)

## Contexto
ReuBan transforma reuniones (Granola) en un tablero Kanban con trazabilidad via Supabase.
Estado actual: app single-page HTML sin autenticacion, sin tablas en Supabase, datos en data.json.

---

## REQ-01: Autenticacion con Google OAuth

**Ubiquitous:**
El sistema **siempre** requiere autenticacion via Google OAuth (Supabase Auth) antes de mostrar cualquier dato.

**When** el usuario accede a ReuBan sin sesion activa,
**the system shall** mostrar una pantalla de login con boton "Iniciar sesion con Google".

**When** el usuario hace click en "Iniciar sesion con Google",
**the system shall** iniciar el flujo OAuth de Google via Supabase Auth y redirigir al usuario de vuelta a la app tras autenticarse.

**When** el usuario tiene una sesion activa valida,
**the system shall** mostrar el header con nombre, foto y email del usuario, y un boton de cerrar sesion.

**When** el usuario hace click en "Cerrar sesion",
**the system shall** destruir la sesion de Supabase Auth y redirigir a la pantalla de login.

---

## REQ-02: Base de datos Supabase

**Ubiquitous:**
El sistema **siempre** persiste datos en tablas Supabase con Row Level Security (RLS) habilitado.

**When** la app se inicializa por primera vez en Supabase,
**the system shall** tener las siguientes tablas creadas:
- `reuban_initiatives` (id, name, description, color, stage, created_at, user_id)
- `reuban_items` (id, title, type, status, owner, importance, initiative_id, source_meeting_id, context, description, labels, due_date, completed_at, created_at, user_id)
- `reuban_meetings` (id, title, date, granola_url, initiative_id, created_at, user_id)
- `reuban_participants` (id, name, created_at, user_id)
- `reuban_meeting_participants` (id, meeting_id, participant_name, created_at, user_id)
- `reuban_comments` (id, item_id, author, content, created_at, user_id)

**Ubiquitous:**
Las politicas RLS **siempre** restringen lectura y escritura al user_id del usuario autenticado.

---

## REQ-03: Creacion de items desde la UI

**When** el usuario esta en la vista Kanban,
**the system shall** mostrar un boton "+" en cada columna para crear un item nuevo.

**When** el usuario hace click en "+",
**the system shall** abrir un formulario inline con campos: titulo (requerido), tipo (task/decision/followup), iniciativa, y responsable.

**When** el usuario completa el formulario y confirma,
**the system shall** crear el item en Supabase con el status correspondiente a la columna y renderizar la tarjeta inmediatamente.

---

## REQ-04: Perfil de usuario en header

**When** el usuario esta autenticado,
**the system shall** mostrar en el header: foto de perfil de Google (24px, circular), nombre, y boton de logout.

**If** la foto de perfil no esta disponible,
**then the system shall** mostrar las iniciales del nombre del usuario como avatar.

---

## REQ-05: Indicador de conexion Supabase

**Ubiquitous:**
El sistema **siempre** muestra el estado de conexion a Supabase en el header (conectado/error/cargando).

**When** la conexion a Supabase falla,
**the system shall** intentar cargar datos desde data.json como fallback y mostrar "Modo offline" en el indicador.

---

## REQ-06: Responsive y mobile-first

**Ubiquitous:**
El sistema **siempre** adapta su layout a pantallas moviles (< 768px) con columnas apiladas, header compacto, y modal full-width.

**When** el usuario accede desde un dispositivo movil,
**the system shall** mostrar las vistas correctamente sin scroll horizontal forzado.

---

## REQ-07: Deploy en GitHub Pages

**Ubiquitous:**
El sistema **siempre** funciona como sitio estatico deployable en GitHub Pages sin build step.

**When** se hace push a la rama main del repo https://github.com/0rgan1co/reuban,
**the system shall** ser publicable automaticamente via GitHub Pages desde la raiz del repositorio.

---

## REQ-08: Uso de Supabase JS Client

**Ubiquitous:**
El sistema **siempre** usa la libreria oficial `@supabase/supabase-js` (via CDN) para todas las operaciones de auth y datos, reemplazando las llamadas fetch manuales.

---

## Resumen de cambios a implementar
1. Migrar de fetch manual a Supabase JS Client (CDN)
2. Agregar Google OAuth login/logout
3. Crear tablas + RLS en Supabase
4. Agregar boton crear item en Kanban
5. Mostrar perfil de usuario en header
6. Push a GitHub + GitHub Pages
