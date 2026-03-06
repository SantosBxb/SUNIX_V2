<div align="center">

# SUNIX

### High-Performance Trading Ecosystem

[![Production](https://img.shields.io/badge/Production-sunix.io-gold?style=for-the-badge)](https://sunix.io)
[![Staging](https://img.shields.io/badge/Staging-dev.sunix.io-gray?style=for-the-badge)](https://dev.sunix.io)
[![Docs](https://img.shields.io/badge/Docs-docs.sunix.io-blue?style=for-the-badge)](https://docs.sunix.io)

**Plataforma de copy trading automatizado que conecta inversores con estrategias estructuradas y transparentes.**

[Documentación](https://docs.sunix.io) · [Reportes en Vivo](https://sunix.io/app/report) · [Planes](https://sunix.io/app/plans)

</div>

---

## Qué es SUNIX

SUNIX es un ecosistema de alto rendimiento diseñado para democratizar el acceso a estrategias de trading profesional. La plataforma permite a los usuarios:

- **Ejecutar estrategias automatizadas** mediante copy trading con MetaCopier
- **Acceder a señales en tiempo real** validadas por traders expertos  
- **Seguir un proceso estructurado** de 8+ semanas con reportes claros
- **Aprender trading** mientras ejecutan, sin improvisar ni tomar decisiones emocionales

### Propuesta de Valor

| Problema | Solución SUNIX |
|----------|----------------|
| Decisiones emocionales en trading | Sistema automatizado con reglas claras |
| Falta de transparencia en resultados | Reportes públicos y desempeño verificable |
| Curva de aprendizaje compleja | Configuración guiada + educación integrada |
| Dependencia de una fuente de ingreso | Sistema que trabaja 24/7 |

---

## Arquitectura del Sistema

SUNIX v2 está construido como un **ecosistema de microservicios event-driven** diseñado para escalabilidad, resiliencia y mantenibilidad.

```
                              ┌─────────────────┐
                              │   Cloudflare    │
                              │     (CDN)       │
                              └────────┬────────┘
                                       │
                              ┌────────▼────────┐
                              │      nginx      │
                              │   (SSL/Proxy)   │
                              └────────┬────────┘
                                       │
       ┌───────────────────────────────┼───────────────────────────────┐
       │                     │                     │                   │
       ▼                     ▼                     ▼                   ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐      ┌──────────────┐
│   Frontend  │      │ API Gateway │      │    Admin    │      │Whop Webhooks │
│   Next.js   │      │   NestJS    │      │   NestJS    │      │    NestJS    │
└─────────────┘      └──────┬──────┘      └─────────────┘      └──────┬───────┘
                            │                                         │
                            └─────────────────┬───────────────────────┘
                                              │
                            ┌─────────────────▼─────────────────┐
                            │          Event Bus               │
                            │      (EventEmitter2)             │
                            └─────────────────┬─────────────────┘
                                              │
                 ┌────────────────────────────┼────────────────────────────┐
                 │                            │                            │
                 ▼                            ▼                            ▼
          ┌─────────────┐              ┌─────────────┐              ┌─────────────┐
          │ MetaCopier  │              │Notifications│              │   Future    │
          │   Service   │              │   Service   │              │  Services   │
          └─────────────┘              └─────────────┘              └─────────────┘
```

### Microservicios

| Servicio | Descripción | Puerto |
|----------|-------------|--------|
| **Frontend** | Aplicación web Next.js 14+ con React 19 | 3000 |
| **API Gateway** | API principal: auth, users, subscriptions | 4000 |
| **Whop Webhooks** | Ingesta y procesamiento de pagos (Whop) | 4001 |
| **MetaCopier Service** | Gestión de cuentas MT5 y copy trading | 4002 |
| **Notifications** | Emails transaccionales y campañas | 4003 |
| **Admin** | Dashboard interno y herramientas | 4004 |

---

## Stack Tecnológico

<table>
<tr>
<td>

### Backend
- **Runtime:** Node.js 20+
- **Framework:** NestJS 10+
- **ORM:** Prisma 5+
- **Queue:** BullMQ
- **Events:** EventEmitter2

</td>
<td>

### Frontend
- **Framework:** Next.js 14+
- **UI:** React 19+
- **Styling:** Tailwind CSS
- **Auth:** NextAuth.js
- **Analytics:** Mixpanel, GA4

</td>
</tr>
<tr>
<td>

### Infrastructure
- **Database:** PostgreSQL 15+
- **Cache/Queue:** Redis 7+
- **Proxy:** nginx
- **Containers:** Docker Compose
- **CDN:** Cloudflare

</td>
<td>

### Integraciones
- **Payments:** Whop
- **Copy Trading:** MetaCopier API
- **Email:** SMTP (transaccional)
- **Broker:** Exness (partner)

</td>
</tr>
</table>

---

## Integraciones Clave

### Whop (Pagos y Suscripciones)

SUNIX utiliza [Whop](https://whop.com) como plataforma de pagos y gestión de membresías:

- Checkout integrado para planes (Observer, Builder, Master, Hex)
- Webhooks para eventos de membresía y pagos
- Gestión automática de accesos según plan

### MetaCopier (Copy Trading)

Integración con [MetaCopier](https://metacopier.io) para automatización de trading:

- Creación automática de cuentas MT5
- Configuración de copy trading (copier/follower)
- Estadísticas en tiempo real de posiciones y trades
- Signal provider integration

### Exness (Broker)

[Exness](https://exness.com) actúa como broker regulado que respalda todas las operaciones:

- Cuentas MT5 para usuarios
- Ejecución de órdenes
- Fondeo y retiros

---

## Planes de Suscripción

| Plan | Descripción | Precio Anual |
|------|-------------|--------------|
| **Observer** | Acceso básico: lives grabados, curso básico, grupo VIP | $660 USD |
| **Builder** | Trading activo: bot MetaCopier, reportes, contenido avanzado | $1,380 USD |
| **Master** | Acceso completo: todos los cursos, asistente AI, beneficios exclusivos | $3,000 USD |
| **Hex** | Experiencia premium: sesiones con fundador, acceso presencial | $60,000 USD |

---

## Estructura del Proyecto

```
sunix-v2/
├── packages/                    # Código compartido (monorepo)
│   ├── shared/                  # Tipos, eventos, utilidades
│   ├── database/                # Prisma schema y cliente
│   └── logger/                  # Logger unificado
│
├── services/                    # Microservicios
│   ├── api-gateway/             # API principal
│   ├── whop-webhooks/           # Procesamiento de webhooks
│   ├── metacopier/              # Integración copy trading
│   ├── notifications/           # Emails y notificaciones
│   └── admin/                   # Panel administrativo
│
├── frontend/                    # Aplicación Next.js
│
├── docker-compose.yml           # Producción
├── docker-compose.staging.yml   # Staging
├── MANIFEST.md                  # Especificación técnica completa
└── README.md                    # Este archivo
```

---

## Entornos

El sistema soporta dos entornos ejecutándose simultáneamente:

| Entorno | Frontend | API | Uso |
|---------|----------|-----|-----|
| **Producción** | [sunix.io](https://sunix.io) | [api.sunix.io](https://api.sunix.io) | Usuarios reales |
| **Staging** | [dev.sunix.io](https://dev.sunix.io) | [dev.api.sunix.io](https://dev.api.sunix.io) | Testing y desarrollo |

---

## Quick Start

### Prerrequisitos

- Node.js 20+
- pnpm 8+
- Docker & Docker Compose
- PostgreSQL 15+ (host)
- Redis 7+ (host)

### Desarrollo Local

```bash
# Clonar repositorio
git clone https://github.com/sunix/sunix-v2.git
cd sunix-v2

# Instalar dependencias
pnpm install

# Configurar variables de entorno
cp .env.example .env

# Generar cliente Prisma
pnpm --filter @sunix/database prisma generate

# Ejecutar migraciones
pnpm --filter @sunix/database prisma migrate dev

# Iniciar servicios en desarrollo
pnpm dev
```

### Deploy con Docker

```bash
# Producción
docker compose -f docker-compose.yml up -d --build

# Staging
docker compose -f docker-compose.staging.yml up -d --build

# Ver logs
docker compose logs -f
```

---

## Documentación

| Documento | Descripción |
|-----------|-------------|
| [MANIFEST.md](./MANIFEST.md) | Especificación técnica completa: arquitectura, convenciones, patrones |
| [docs.sunix.io](https://docs.sunix.io) | Documentación para usuarios finales |
| [API Docs](https://api.sunix.io/api/docs) | Swagger/OpenAPI de la API |

---

## Sistema de Eventos

SUNIX utiliza un sistema de eventos inspirado en Bukkit API para comunicación desacoplada entre servicios:

```typescript
// Emitir evento
this.events.emit(new SubscriptionActivatedEvent(subscription, user, planId));

// Escuchar evento
@OnEvent(SubscriptionActivatedEvent.name)
async handleSubscriptionActivated(event: SubscriptionActivatedEvent) {
  // Reaccionar al evento
}
```

Ver [MANIFEST.md - Sistema de Eventos](./MANIFEST.md#4-sistema-de-eventos) para documentación completa.

---

## Principios de Diseño

1. **Event-Driven** — Comunicación asíncrona entre servicios mediante eventos
2. **Desacoplamiento** — Cada servicio tiene responsabilidades claras y definidas
3. **Monorepo** — Código compartido en packages, servicios independientes
4. **Simplicidad** — Docker Compose sobre Kubernetes mientras no sea necesario
5. **Consistencia** — Un patrón = una forma de hacerlo
6. **Transparencia** — Reportes públicos, código documentado, procesos claros

---

## Links Útiles

- **Producción:** https://sunix.io
- **Staging:** https://dev.sunix.io
- **Documentación:** https://docs.sunix.io
- **Reportes:** https://sunix.io/app/report
- **Planes:** https://sunix.io/app/plans
- **Soporte:** https://t.me/soportesunix

---

<div align="center">

**SUNIX** — *El objetivo no es que estés pendiente del mercado. Es que tengas un sistema que funcione mientras tú sigues con tu vida.*

</div>
