[README.md](https://github.com/user-attachments/files/36077552/README.md)
<div align="center">

# JCL MEDIA

**Portal de clientes y panel administrativo para una empresa de aplicaciones y sistemas a medida.**

Los clientes solicitan proyectos, conversan con el equipo, reciben cotizaciones y siguen el avance.
El equipo administra todo desde un solo lugar.

</div>

---

## Características

### Portal de clientes (`index.html`)
- Registro e inicio de sesión reales.
- Solicitud de proyectos con descripción, presupuesto de referencia e imágenes o PDF adjuntos.
- Seguimiento del estado de cada proyecto, con aviso en tiempo real cuando cambia.
- Cotizaciones con botones para **aceptar** o **rechazar**.
- Chat privado con el equipo (solo texto e imágenes).

### Panel administrativo (`admin.html`)
- Acceso privado con roles **Administrador** y **Empleado**.
- Panel con estadísticas: clientes registrados, nuevas solicitudes, en conversación, cotizaciones enviadas, en desarrollo y completados.
- Gestión de clientes: búsqueda por nombre o correo, perfil con proyectos, conversaciones, archivos e imágenes.
- Chat tipo WhatsApp: tiempo real, fecha y hora, enviado (✓) y leído (✓✓), historial.
- Gestión de proyectos con 7 estados:
  Nueva solicitud · En revisión · Conversando con el cliente · Cotización enviada · En desarrollo · Proyecto completado · Cancelado.
- Cotizaciones en **RD$** con descripción, tiempo de entrega y detalles adicionales.
- Gestión del equipo (solo administradores).

> No incluye llamadas, videollamadas ni mensajes de voz.

## Tecnologías

- HTML, CSS y JavaScript (sin compilación)
- [Supabase](https://supabase.com): autenticación, PostgreSQL, Storage y Realtime
- [Lucide](https://lucide.dev) para los iconos

## Estructura

```
jcl-media/
├── index.html          Portal de clientes
├── admin.html          Panel administrativo
├── config.js           URL y clave pública de Supabase
├── css/styles.css      Estilos (blanco, azul claro y azul marino)
├── js/
│   ├── shared.js       Utilidades, archivos y chat en tiempo real
│   ├── portal.js       Lógica del portal de clientes
│   └── admin.js        Lógica del panel administrativo
└── supabase/schema.sql Tablas, seguridad (RLS), almacenamiento y tiempo real
```

## Instalación

1. **Crea un proyecto** en [supabase.com](https://supabase.com).
2. **Ejecuta la base de datos:** en *SQL Editor → New query*, pega todo `supabase/schema.sql` y presiona *Run*.
3. **Configura las claves:** en *Project Settings → API* copia la **Project URL** y la clave **anon public** dentro de `config.js`.
   Nunca uses la clave `service_role` en el frontend.
4. **Correo:** en *Authentication → Providers → Email*, desactiva "Confirm email" para pruebas; en producción déjalo activo.
5. **Primer administrador:** regístrate en `index.html` y luego ejecuta en el SQL Editor:
   ```sql
   update public.profiles set role = 'admin' where email = 'tu@correo.com';
   ```
6. Entra a `admin.html`. Desde **Equipo** puedes dar acceso a empleados (deben registrarse antes en el portal).

Para probarlo en local: `npx serve` dentro de la carpeta del proyecto.

## Publicar con GitHub Pages

1. Sube el contenido del proyecto a un repositorio (con `index.html` en la raíz).
2. *Settings → Pages → Deploy from a branch →* rama `main`, carpeta `/ (root)`.
3. Copia la URL que te da GitHub (`https://TU-USUARIO.github.io/NOMBRE-REPO/`).
4. En Supabase, *Authentication → URL Configuration*, agrégala como **Site URL** y en **Redirect URLs**.
5. El panel queda en `…/admin.html`.

## Seguridad

- Todo usuario nuevo se crea como **cliente**; solo un administrador puede cambiar roles.
- Cada cliente ve únicamente sus propios proyectos, mensajes, cotizaciones y archivos (reglas RLS en cada tabla y en Storage).
- Los clientes no pueden cambiar estados, crear cotizaciones ni responder las de otro cliente.
- `admin.html` expulsa a cualquier cuenta que no sea administrador o empleado; la protección real está en la base de datos.
- Archivos en un bucket **privado** con enlaces temporales; máximo 5 MB, solo imágenes y PDF.
- En `config.js` solo va información pública. **Nunca subas claves secretas al repositorio.**

## Flujo de trabajo

```
Cliente envía solicitud
        ↓
Aparece en el panel (aviso en tiempo real)
        ↓
El equipo revisa, conversa y envía cotización
        ↓
El cliente acepta o rechaza
        ↓
En desarrollo → Proyecto completado
```

---

<div align="center">

© JCL MEDIA · Aplicaciones y sistemas personalizados desde cero

</div>
