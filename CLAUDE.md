# CLAUDE.md — Cotizador Courier Andesmar Cargas

Contexto del proyecto para Claude Code.

## Qué es este proyecto

Sistema web interno de Andesmar Cargas para cotizar envíos courier internacionales en 4 rutas:
- EEUU → Argentina
- Argentina → EEUU
- Chile → Argentina
- Argentina → Chile

## Arquitectura

Monorepo con npm workspaces:
- `apps/backend` — NestJS + Prisma + PostgreSQL + JWT
- `apps/frontend` — React 18 + Vite + TypeScript + Tailwind CSS
- `packages/shared` — Tipos TypeScript y DTOs compartidos

## Roles

- `admin`: CRUD usuarios, gestión de tarifas, historial completo
- `cotizador`: solo puede iniciar sesión y realizar cotizaciones

## Motor de cálculo

**Todas las fórmulas viven en `apps/backend/src/calculation/calculation.service.ts`**.
El frontend NUNCA calcula: solo envía datos al backend y muestra el resultado.

Parámetros por ruta (todos configurables desde panel admin):
- `divisorVolumetrico` (default: 6000)
- `factorFleteAduanero` (default: 1.5)
- `porcentajeSeguroAduanero` (default: 0.001 = 0.1%)
- `porcentajeArancel` (default: 0.20 = 20%)
- `porcentajeTE` — tasa estadística (default: 0.03 = 3%)
- `porcentajeIVA` (default: 0.21 = 21%)
- `franquiciaUSD` — para modalidad pequeños envíos (default: 400)
- `seguroLogistico` — cargo fijo USD (default: 10)
- `handling` — cargo fijo USD (default: 25)
- `entrega` — cargo fijo USD (default: 10)
- tabla de tarifas por tramos de kg (USD/kg)

## Base de datos

PostgreSQL. ORM: Prisma.
Schema en `apps/backend/prisma/schema.prisma`.
Seeds en `apps/backend/prisma/seed.ts`.

Usuarios por defecto del seed:
- admin: `admin` / `admin2024`
- cotizador: `cotizador` / `cot2024`

## Comandos útiles

```bash
# Desde la raíz del monorepo:
npm run dev              # Levanta backend + frontend en paralelo
npm run dev:backend      # Solo backend (puerto 3000)
npm run dev:frontend     # Solo frontend (puerto 5173)
npm run db:migrate       # Ejecuta migraciones Prisma
npm run db:seed          # Carga datos iniciales
npm run db:studio        # Abre Prisma Studio (GUI de BD)
```

## Reglas para Claude

- NO hardcodear tarifas en el frontend.
- NO duplicar lógica de cálculo en frontend.
- Toda fórmula debe vivir en `calculation.service.ts`.
- Las tarifas se cargan desde la base de datos.
- Mantener compatibilidad con la lógica del Excel original.
- Si hay una inconsistencia en el Excel (ej: seguro aduanero), dejarla como parámetro configurable.
- Código limpio, modular, con nombres claros en español (variables de negocio) e inglés (código).

## Archivos clave para cambiar tarifas o fórmulas

| Qué cambiar | Archivo |
|---|---|
| Fórmulas de cálculo | `apps/backend/src/calculation/calculation.service.ts` |
| Parámetros por ruta | Panel admin → BD → `RouteConfig` |
| Tabla tarifas kg | Panel admin → BD → `TariffBracket` |
| Nuevos usuarios | Panel admin → BD → `User` |
| Seed inicial | `apps/backend/prisma/seed.ts` |
| Tipos compartidos | `packages/shared/src/types/index.ts` |
