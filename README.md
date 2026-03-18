# Cotizador Courier — Andesmar Cargas

Sistema web interno para cotizar envíos courier internacionales en 4 rutas:
**EEUU ↔ Argentina** y **Chile ↔ Argentina**.

---

## Requisitos previos

Antes de empezar, necesitás tener instalado:

| Herramienta | Versión mínima | Cómo instalar |
|---|---|---|
| Node.js | 18+ | https://nodejs.org |
| npm | 9+ | Viene con Node.js |
| PostgreSQL | 14+ | https://www.postgresql.org/download |

---

## Instalación paso a paso

### 1. Clonar el repositorio

```bash
git clone <url-del-repo>
cd andesmar-courier-cotizador
```

### 2. Instalar todas las dependencias

```bash
# Desde la raíz del monorepo — instala todo (backend + frontend + shared)
npm install
```

### 3. Configurar la base de datos

Crear una base de datos en PostgreSQL:

```sql
CREATE DATABASE andesmar_courier;
```

### 4. Configurar variables de entorno del backend

```bash
# Ir a la carpeta del backend
cd apps/backend

# Copiar el archivo de ejemplo
cp .env.example .env

# Abrir .env con cualquier editor y completar los valores
```

Contenido del `.env` a completar:

```env
DATABASE_URL="postgresql://TU_USUARIO:TU_CONTRASEÑA@localhost:5432/andesmar_courier?schema=public"
JWT_SECRET="pone-aqui-una-cadena-larga-y-secreta"
JWT_EXPIRES_IN="8h"
PORT=3000
FRONTEND_URL="http://localhost:5173"
```

Reemplazá `TU_USUARIO` y `TU_CONTRASEÑA` con los de tu instalación de PostgreSQL.

### 5. Crear las tablas en la base de datos

```bash
# Desde apps/backend (o desde la raíz con npm run db:migrate)
cd apps/backend
npx prisma migrate dev --name init
```

### 6. Cargar datos iniciales (seed)

```bash
# Desde apps/backend (o desde la raíz con npm run db:seed)
npm run db:seed
```

Esto crea:
- Usuario **admin**: `admin` / `admin2024`
- Usuario **cotizador**: `cotizador` / `cot2024`
- Las 4 rutas configuradas
- Tarifas iniciales para EEUU → Argentina (del Excel original)

### 7. Levantar el sistema

```bash
# Volver a la raíz y arrancar todo en paralelo
cd ../..
npm run dev
```

Ahora podés abrir:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3000/api

---

## Usuarios por defecto

| Rol | Usuario | Contraseña |
|---|---|---|
| Administrador | `admin` | `admin2024` |
| Cotizador | `cotizador` | `cot2024` |

⚠️ **Importante**: cambiá las contraseñas apenas ingreses al sistema por primera vez.

---

## Estructura del proyecto

```
andesmar-courier-cotizador/
│
├── apps/
│   ├── backend/                   ← Servidor NestJS
│   │   ├── prisma/
│   │   │   ├── schema.prisma      ← Definición de tablas
│   │   │   └── seed.ts            ← Datos iniciales
│   │   └── src/
│   │       ├── auth/              ← Login + JWT
│   │       ├── users/             ← CRUD usuarios
│   │       ├── routes/            ← Rutas courier
│   │       ├── tariffs/           ← Tarifas + versionado
│   │       ├── quotes/            ← Cotizaciones
│   │       └── calculation/       ← 🔑 Motor de cálculo (AQUÍ están las fórmulas)
│   │
│   └── frontend/                  ← Aplicación React
│       └── src/
│           ├── api/               ← Llamadas al backend
│           ├── components/        ← Componentes reutilizables
│           ├── context/           ← Estado de sesión (AuthContext)
│           └── pages/             ← Pantallas de la app
│
└── packages/
    └── shared/                    ← Tipos TypeScript compartidos
```

---

## Comandos útiles

```bash
# Desarrollo (desde la raíz)
npm run dev              # Levanta backend (3000) + frontend (5173) en paralelo
npm run dev:backend      # Solo backend
npm run dev:frontend     # Solo frontend

# Base de datos (desde la raíz)
npm run db:migrate       # Aplica migraciones pendientes
npm run db:seed          # Carga datos iniciales
npm run db:studio        # Abre GUI visual de la base de datos (Prisma Studio)

# Build de producción
npm run build
```

---

## ¿Qué archivo toco si quiero cambiar...?

| Qué quiero cambiar | Archivo a editar |
|---|---|
| **Una fórmula de cálculo** | `apps/backend/src/calculation/calculation.service.ts` |
| **Los parámetros de una ruta** (% IVA, % arancel, etc.) | Panel Admin → pestaña Tarifas → editar y guardar |
| **La tabla de tarifas por kg** de una ruta | Panel Admin → pestaña Tarifas → tabla de tramos |
| **Crear un usuario nuevo** | Panel Admin → pestaña Usuarios → Nuevo usuario |
| **Cambiar contraseña de un usuario** | Panel Admin → pestaña Usuarios → botón 🔑 |
| **Los datos iniciales del seed** | `apps/backend/prisma/seed.ts` |
| **Los tipos TypeScript** (si cambia la estructura de datos) | `packages/shared/src/types/index.ts` |
| **Las rutas del frontend** (páginas) | `apps/frontend/src/App.tsx` |
| **Colores y estilos** | `apps/frontend/tailwind.config.js` + `apps/frontend/src/index.css` |

---

## Cómo agregar una nueva ruta courier

1. Ejecutar en la base de datos:
   ```sql
   INSERT INTO routes (id, code, label, active)
   VALUES (gen_random_uuid(), 'mx-ar', 'México → Argentina', true);
   ```
2. Entrar al Panel Admin → Tarifas → seleccionar la nueva ruta → configurar parámetros y tabla de kg.

---

## Notas sobre el motor de cálculo

La lógica de cálculo replica fielmente el Excel de Andesmar Cargas:

- **Peso facturable** = `max(pesoVolumetrico, pesoReal)`
- **Peso volumétrico** = `(alto × ancho × largo) / divisorVolumetrico`
- **CIF** = `FOB + fleteAduanero + seguroAduanero`
- **Aduana Comercial**: base = CIF completo
- **Pequeños Envíos**: base = `max(FOB - franquicia, 0)`

Hay una inconsistencia en el Excel original respecto al seguro aduanero (la nota dice "1% FOB" pero la fórmula aplica el porcentaje sobre FOB+flete). Se dejó como parámetro configurable desde el panel admin para que cada instalación lo ajuste según necesidad.

---

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | React 18 + Vite + TypeScript + Tailwind CSS |
| Backend | NestJS + TypeScript |
| Base de datos | PostgreSQL |
| ORM | Prisma |
| Autenticación | JWT (JSON Web Tokens) |
| Tipos compartidos | npm workspace local (`@andesmar/shared`) |
