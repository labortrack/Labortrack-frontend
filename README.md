# LaborTrack — Frontend

Gestor integral de RR.HH. y operaciones para obras civiles. Este repositorio contiene el **frontend web** (SPA). Proyecto final de la carrera Ingeniería en Sistemas de Información, UTN FRM, 2026.

**Autores:** Roberto García Nieto, Luciano Giacomelli, Gonzalo Moyano, Juan Cruz Yanardi.

## Links

| Recurso | URL |
| --- | --- |
| Landing | https://labortrack-landing.vercel.app/ |
| Aplicación | https://labortrack-frontend.vercel.app/ |
| Repositorio del backend | (https://github.com/labortrack/Labortrack-backend) |

## Qué hace

LaborTrack centraliza la gestión del personal de una constructora: legajos digitales, obras y cuadrillas, control de asistencia mediante QR, jornadas, ausencias, elementos de protección personal (EPP), recibos de sueldo, reportes y auditoría. La interfaz está en español y se adapta según el rol del usuario (`ROLE_ADMIN`, `ROLE_RRHH`, `ROLE_CONTADOR`, `ROLE_OPERARIO`).

## Capturas

### Dashboard
![Dashboard con indicadores: porcentaje de asistencia del día, empleados activos, obras activas y ausencias, gráfico de cuadrillas por estado, barras de personal por obra y tendencia de asistencia](docs/screenshots/dashboard.png)

Indicadores clave del sistema con filtros por día y por obra, y gráficos de cuadrillas por estado, personal por obra y tendencia de asistencia.

### Registro de asistencia con QR
![Pantalla de registro de asistencia de una obra con un código QR grande, un contador de renovación automática y botones para volver a la obra y pasar a pantalla completa](docs/screenshots/asistencia-qr.png)

Pantalla de una obra que muestra un código QR que se renueva automáticamente para que el personal registre su ingreso o egreso.

### Legajos
![Listado de legajos digitales con buscador, filtros por categoría UOCRA y estado, y una tabla con nombre, categoría, estado, fecha de ingreso y acciones, con paginación](docs/screenshots/legajos.png)

Gestión de legajos: búsqueda, filtros por categoría y estado, acceso a la ficha de cada empleado y paginación. Los DNI aparecen ocultos.

### Obras
![Tablero de obras y frentes de trabajo en tarjetas, con código, ubicación, capataz, estado y fecha de inicio de cada obra, y contadores por estado](docs/screenshots/obras.png)

Obras y frentes de trabajo con búsqueda, contador por estado y acciones por tarjeta.

### Asistente virtual
![Chat con el asistente virtual Tracky: consulta sobre el equipo de protección personal obligatorio en obra y respuesta en formato de lista](docs/screenshots/asistente-virtual.png)

Chat con "Tracky", que responde consultas sobre normativas y documentación institucional.

## Funcionalidades

Relevadas a partir de las rutas y páginas existentes en `src/`:

- **Autenticación:** login tradicional y con Google, recuperación y restablecimiento de contraseña, sesión con access token en memoria y renovación automática.
- **Dashboard** con indicadores, gráficos (Recharts) y filtros.
- **Legajos** de empleados y configuración de estructura laboral.
- **Obras:** listado, detalle, configuración de estados, QR de asistencia por obra y gestión de terminales.
- **Cuadrillas** por obra, planes de trabajo y "Mi cuadrilla".
- **Asistencias:** listado y detalle, registro mediante escaneo de QR con cámara (`@zxing/browser`), "Mis asistencias".
- **Jornadas** y "Mis jornadas".
- **Ausencias:** solicitudes, tipos de solicitud, "Mis ausencias".
- **Higiene y seguridad / EPP:** inventario, historial de entregas, "Mis EPP".
- **Recibos de sueldo,** períodos de liquidación, cuadro tarifario, deducciones y conceptos adicionales.
- **Usuarios** (alta, edición, baja lógica, filtros y paginación), **Mi empresa**, **Mis datos**.
- **Documentación** institucional y **asistente virtual**.
- **Reportes**, **auditoría** y **notificaciones** (con administración).

[COMPLETAR] Confirmar qué módulos están terminados y cuáles son parciales; la lista refleja lo que existe en el código, no su grado de avance.

## Stack

Versiones tomadas de `package.json` (rangos declarados):

| Área | Tecnología |
| --- | --- |
| Framework | React ^19.2.8, React DOM ^19.2.8 |
| Lenguaje | TypeScript ~6.0.2 |
| Bundler | Vite ^8.2.0 |
| Estilos | Tailwind CSS ^4.3.3, Radix UI, class-variance-authority, lucide-react |
| Estado remoto | TanStack Query ^5.101.4, Axios ^1.19.0 |
| Estado local | Zustand ^5.0.15 |
| Formularios | React Hook Form ^7.86.0, Zod ^4.4.3 |
| Ruteo | React Router DOM ^7.18.2 |
| Gráficos | Recharts ^3.10.1 |
| QR | qrcode.react ^4.2.0, @zxing/browser ^0.2.1 |
| Login con Google | @react-oauth/google ^0.13.5 |
| Tests y lint | Vitest ^5.0.5, ESLint ^10.8.0 |
| Gestor de paquetes | pnpm |
| Despliegue | Vercel (`vercel.json` reescribe todas las rutas a `index.html`) |

## Estructura

```text
src/
├─ app/          # Proveedores, router, configuración (env) y layouts
├─ features/     # Un módulo por dominio: auth, legajos, obra, asistencia, recibos, etc.
│  └─ <feature>/ #   api, components, hooks, pages, schemas, store, types, utils
├─ shared/       # UI base, componentes, hooks, utilidades e infraestructura HTTP
└─ styles/       # Entrada CSS, tokens del sistema y estilos globales
```

Las reglas visuales están en [DESIGN.md](./DESIGN.md).

## Cómo correrlo en local

Requisitos: Node.js 20 o superior [COMPLETAR: confirmar versión mínima], [pnpm](https://pnpm.io/) y el backend de LaborTrack en ejecución ([COMPLETAR: link al repositorio del backend]).

1. Clonar el repositorio e instalar dependencias:
   ```bash
   pnpm install
   ```
2. Crear el archivo de entorno a partir del ejemplo:
   ```bash
   cp .env.example .env.local
   ```
3. Completar `.env.local` (ver tabla siguiente). Si el backend corre en otro puerto, ajustar `VITE_API_BASE_URL`.
4. Levantar el servidor de desarrollo:
   ```bash
   pnpm dev
   ```
5. Abrir la URL que muestra Vite (normalmente http://localhost:5173).

### Variables de entorno

| Variable | Descripción |
| --- | --- |
| `VITE_API_BASE_URL` | URL base de la API del backend, sin barra final. Si no se define, usa `http://localhost:8081`. |
| `VITE_APP_NAME` | Nombre de la aplicación mostrado en la interfaz. Por defecto `LaborTrack`. |
| `VITE_GOOGLE_CLIENT_ID` | Client ID de OAuth de Google. Si queda vacío, se deshabilita el login con Google. El origen del frontend debe estar autorizado en el cliente OAuth. |

Los archivos `.env*` están excluidos por `.gitignore`, salvo `.env.example`.

### Scripts

| Comando | Acción |
| --- | --- |
| `pnpm dev` | Servidor de desarrollo |
| `pnpm build` | Chequeo de tipos y build de producción |
| `pnpm preview` | Sirve el build localmente |
| `pnpm lint` | ESLint |
| `pnpm test` | Tests con Vitest |

## Decisiones técnicas

- Axios centraliza peticiones y errores, con un único refresh ante varios `401` simultáneos.
- TanStack Query administra datos remotos, caché, paginación y mutaciones.
- Zustand conserva el estado mínimo de sesión en el cliente.
- React Hook Form y Zod gestionan formularios y validaciones.
- React Router define rutas públicas, protegidas y autorizadas por rol mediante layouts y guards.
- Los tokens CSS expuestos a Tailwind evitan repetir decisiones visuales en JSX.

## Licencia

[COMPLETAR]
