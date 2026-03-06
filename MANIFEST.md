# SUNIX V2 - Project Manifest

> Este documento define la arquitectura, estructura, convenciones y patrones del proyecto SUNIX v2.
> Debe usarse como guía de referencia para desarrollo y para instruir agentes de IA.

**Última actualización:** 2026-03-03  
**Versión del manifiesto:** 1.5.0

---

## Tabla de Contenidos

1. [Visión General](#1-visión-general)
2. [Arquitectura](#2-arquitectura)
3. [Estructura del Proyecto](#3-estructura-del-proyecto)
4. [Sistema de Eventos](#4-sistema-de-eventos)
5. [Autenticación](#5-autenticación)
6. [Seguridad](#6-seguridad)
7. [Convenciones de Código](#7-convenciones-de-código)
8. [Servicios y Módulos](#8-servicios-y-módulos)
9. [Base de Datos](#9-base-de-datos)
10. [Infraestructura](#10-infraestructura)
11. [Logging](#11-logging)
12. [Testing](#12-testing)
13. [Documentación](#13-documentación)

---

## 1. Visión General

### 1.1 Descripción del Proyecto

SUNIX es una plataforma de copy trading que conecta usuarios con señales de trading automatizadas mediante integración con MetaCopier y gestión de suscripciones a través de Whop.

### 1.2 Stack Tecnológico

| Capa | Tecnología |
|------|------------|
| **Backend** | NestJS 10+ (Node.js 20+) |
| **Frontend** | Next.js 14+ (React 19+) |
| **Base de Datos** | PostgreSQL 15+ |
| **ORM** | Prisma 5+ |
| **Cache/Colas** | Redis 7+ / BullMQ |
| **Contenedores** | Docker + Docker Compose |
| **Package Manager** | pnpm (workspaces) |

### 1.3 Principios de Diseño

1. **Event-Driven**: Comunicación entre módulos mediante eventos
2. **Desacoplamiento**: Servicios independientes con responsabilidades claras
3. **Monorepo**: Código compartido en packages, servicios independientes
4. **Simplicidad**: Docker Compose sobre Kubernetes mientras no sea necesario
5. **Consistencia**: Un patrón = una forma de hacerlo

---

## 2. Arquitectura

### 2.1 Diagrama de Alto Nivel

```
                              ┌─────────────────┐
                              │   Cloudflare    │
                              └────────┬────────┘
                                       │
                              ┌────────▼────────┐
                              │      nginx      │
                              └────────┬────────┘
                                       │
       ┌───────────────────────────────┼───────────────────────────────┐
       │                     │                     │                   │
       ▼                     ▼                     ▼                   ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐      ┌──────────────┐
│   frontend  │      │ api-gateway │      │    admin    │      │whop-webhooks │
│   (Next.js) │      │   (NestJS)  │      │   (NestJS)  │      │   (NestJS)   │
└─────────────┘      └──────┬──────┘      └─────────────┘      └──────┬───────┘
                            │                                         │
                            └─────────────────┬───────────────────────┘
                                              │
                            ┌─────────────────┴─────────────────┐
                            │         EventBusService           │
                            │  (EventEmitter2 + Redis Streams)  │
                            └─────────────────┬─────────────────┘
                                              │
                 ┌────────────────────────────┼────────────────────────────┐
                 │                            │                            │
                 ▼                            ▼                            ▼
          ┌─────────────┐              ┌─────────────┐              ┌─────────────┐
          │ metacopier  │              │notifications│              │  (futuro)   │
          │   service   │              │   service   │              │             │
          └─────────────┘              └─────────────┘              └─────────────┘

════════════════════════════════════════════════════════════════════════════════
                              HOST SERVICES (externos a Docker)
════════════════════════════════════════════════════════════════════════════════

          ┌─────────────────────────┐          ┌─────────────────────────┐
          │       PostgreSQL        │          │         Redis           │
          │    (instalado en host)  │          │   (instalado en host)   │
          └─────────────────────────┘          └─────────────────────────┘
```

### 2.2 Servicios

| Servicio | Puerto | Descripción |
|----------|--------|-------------|
| `api-gateway` | 4000 | API principal, auth, users, subscriptions |
| `whop-webhooks` | 4001 | Ingesta y procesamiento de webhooks de Whop |
| `metacopier` | 4002 | Gestión de cuentas MT5 y copy trading |
| `notifications` | 4003 | Emails, campañas, notificaciones |
| `admin` | 4004 | Dashboard admin, staging, herramientas internas |
| `frontend` | 3000 | Aplicación web Next.js |

### 2.3 Servicios de Host (Externos a Docker)

| Servicio | Puerto | Descripción |
|----------|--------|-------------|
| `nginx` | 80/443 | Reverse proxy y SSL (instalado en host) |
| `PostgreSQL` | 5432 | Base de datos principal (instalado en host) |
| `Redis` | 6379 | Cache y colas BullMQ (instalado en host) |

> **Nota:** nginx, PostgreSQL y Redis se instalan directamente en el servidor host, no como contenedores Docker. Los microservicios Docker se conectan a ellos mediante la red del host.

### 2.4 Dominios y URLs

| Dominio | Entorno | Servicio |
|---------|---------|----------|
| `sunix.io` | Producción | Frontend |
| `dev.sunix.io` | Desarrollo | Frontend (staging) |
| `api.sunix.io` | Producción | API Gateway + Webhooks |
| `dev.api.sunix.io` | Desarrollo | API Gateway + Webhooks (staging) |

La configuración de nginx en el host maneja:
- SSL/TLS con certificados (Let's Encrypt o similar)
- Routing a los diferentes microservicios por path
- Proxy pass a los contenedores Docker

> **Importante:** La configuración de nginx NO está incluida en este manifiesto. Se gestiona directamente en el servidor host.

### 2.5 Comunicación Entre Servicios

- **Intra-servicio**: Inyección de dependencias (NestJS DI)
- **Inter-servicio (eventos)**: `EventBusService` con Redis Streams
  - `@DistributedEvent()` → Solo otros microservicios
  - `@BroadcastEvent()` → Local + otros microservicios
- **Intra-servicio (eventos)**: `EventBusService` con `EventEmitter2`
  - Eventos sin decorador → Solo proceso local
- **Jobs asíncronos**: BullMQ (Redis en host)
- **API externa**: HTTP/REST
- **Webhooks entrantes**: `whop-webhooks` recibe, valida y emite eventos distribuidos

---

## 3. Estructura del Proyecto

### 3.1 Estructura de Carpetas

```
sunix/
├── docker-compose.yml
├── docker-compose.dev.yml
├── pnpm-workspace.yaml
├── package.json
├── MANIFEST.md                      # Este archivo
├── .env.example
│
├── packages/                        # Código compartido
│   ├── shared/                      # Tipos, utils, eventos, auth, seguridad, logger
│   │   ├── src/
│   │   │   ├── auth/                # Autenticación y seguridad compartida
│   │   │   │   ├── index.ts
│   │   │   │   ├── auth.module.ts   # Configura JwtModule
│   │   │   │   ├── jwt-auth.guard.ts
│   │   │   │   ├── user.decorator.ts
│   │   │   │   ├── public.decorator.ts
│   │   │   │   ├── types.ts         # JwtPayload
│   │   │   │   └── ownership/       # ⚠️ Seguridad de ownership
│   │   │   │       ├── index.ts
│   │   │   │       ├── auto-ownership.guard.ts
│   │   │   │       └── skip-ownership.decorator.ts
│   │   │   ├── events/              # Eventos DISTRIBUIDOS (con decorador)
│   │   │   │   ├── index.ts
│   │   │   │   ├── decorators.ts    # @DistributedEvent, @BroadcastEvent
│   │   │   │   ├── types.ts         # EventEnvelope, EventMetadata
│   │   │   │   ├── whop/
│   │   │   │   │   ├── index.ts
│   │   │   │   │   └── whop-membership-activated.event.ts
│   │   │   │   ├── subscriptions/
│   │   │   │   │   ├── index.ts
│   │   │   │   │   └── subscription-activated.event.ts
│   │   │   │   └── metacopier/
│   │   │   │       ├── index.ts
│   │   │   │       └── metacopier-account-created.event.ts
│   │   │   ├── logger/              # Logger personalizado
│   │   │   │   ├── index.ts
│   │   │   │   └── custom-logger.ts
│   │   │   ├── types/
│   │   │   ├── constants/
│   │   │   └── utils/
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── event-bus/                   # EventBusService (local + Redis Streams)
│   │   ├── src/
│   │   │   ├── event-bus.service.ts
│   │   │   ├── event-bus.module.ts
│   │   │   └── index.ts
│   │   └── package.json
│   │
│   └── database/                    # Prisma schema y cliente
│       ├── prisma/
│       │   ├── schema.prisma
│       │   └── migrations/
│       ├── src/
│       │   ├── prisma.service.ts
│       │   ├── prisma.module.ts
│       │   └── index.ts
│       └── package.json
│
├── services/                        # Microservicios
│   ├── api-gateway/
│   │   └── src/
│   │       ├── events/              # Eventos LOCALES del servicio
│   │       ├── listeners/           # Listeners del servicio
│   │       └── modules/
│   │           └── auth/
│   │               ├── events/      # Eventos LOCALES del dominio
│   │               └── listeners/   # Listeners del dominio
│   ├── whop-webhooks/               # Ingesta de webhooks de Whop
│   ├── metacopier/
│   ├── notifications/
│   └── admin/
│
├── frontend/                        # Next.js app
│
└── infrastructure/                  # Docker, nginx, scripts
    ├── nginx/
    └── scripts/
```

### 3.2 Estructura de un Servicio

```
services/{service-name}/
├── Dockerfile
├── package.json
├── tsconfig.json
└── src/
    ├── main.ts                      # Bootstrap
    ├── app.module.ts                # Root module
    ├── config/
    │   └── configuration.ts
    │
    ├── events/                      # Eventos LOCALES a nivel de servicio
    │   └── {service}-{action}.event.ts
    │
    ├── listeners/                   # Listeners a nivel de servicio
    │   └── {domain}.listener.ts
    │
    ├── common/                      # Solo en api-gateway
    │   ├── decorators/
    │   ├── guards/
    │   ├── filters/
    │   └── interceptors/
    │
    └── modules/
        └── {domain}/
            ├── {domain}.module.ts
            ├── {domain}.controller.ts   # Si expone HTTP
            ├── {domain}.service.ts
            ├── dto/
            │   └── {action}.dto.ts
            ├── events/                  # Eventos LOCALES del dominio (opcional)
            │   └── {domain}-{action}.event.ts
            └── listeners/               # Listeners del dominio (opcional)
                └── {domain}.listener.ts
```

> **Nota:** Los eventos locales pueden ubicarse en `src/events/` (nivel servicio) o en `modules/{domain}/events/` (nivel dominio). Lo mismo aplica para listeners.

### 3.3 Nomenclatura de Archivos

| Tipo | Patrón | Ejemplo |
|------|--------|---------|
| Módulo | `{domain}.module.ts` | `subscriptions.module.ts` |
| Controlador | `{domain}.controller.ts` | `subscriptions.controller.ts` |
| Servicio | `{domain}.service.ts` | `subscriptions.service.ts` |
| DTO | `{action}.dto.ts` | `create-checkout.dto.ts` |
| Evento | `{domain}-{action}.event.ts` | `subscription-activated.event.ts` |
| Listener | `{domain}.listener.ts` | `subscription.listener.ts` |
| Guard | `{name}.guard.ts` | `jwt-auth.guard.ts` |
| Decorator | `{name}.decorator.ts` | `user.decorator.ts` |
| Test | `{file}.spec.ts` | `subscriptions.service.spec.ts` |
| Test E2E | `{domain}.e2e-spec.ts` | `subscriptions.e2e-spec.ts` |

---

## 4. Sistema de Eventos

### 4.1 Arquitectura de Eventos Híbrida

El sistema de eventos soporta dos tipos:

| Tipo | Ubicación | Decorador | Alcance |
|------|-----------|-----------|---------|
| **Distribuido** | `packages/shared/events/` | `@DistributedEvent()` o `@BroadcastEvent()` | Se replica a otros microservicios via Redis Streams |
| **Local** | `services/{service}/src/events/` o `modules/{domain}/events/` | Ninguno | Solo dentro del proceso Node.js |

**Regla principal:** Todo evento en `packages/shared/events/` DEBE tener decorador y será distribuido. Los eventos sin decorador viven en el servicio que los emite y son locales.

### 4.2 Decoradores de Eventos

```typescript
// packages/shared/src/events/decorators.ts

import 'reflect-metadata';

const EVENT_SCOPE_KEY = Symbol('EVENT_SCOPE');

export enum EventScope {
  LOCAL = 'local',
  DISTRIBUTED = 'distributed',
  BROADCAST = 'broadcast',
}

/**
 * Marca el evento para ser publicado SOLO a Redis Streams.
 * Otros microservicios lo reciben, pero NO se emite localmente con send().
 */
export function DistributedEvent(): ClassDecorator {
  return (target) => {
    Reflect.defineMetadata(EVENT_SCOPE_KEY, EventScope.DISTRIBUTED, target);
  };
}

/**
 * Marca el evento para ser publicado a Redis Y emitido localmente.
 * Todos los microservicios (incluido el emisor) lo procesan con send().
 */
export function BroadcastEvent(): ClassDecorator {
  return (target) => {
    Reflect.defineMetadata(EVENT_SCOPE_KEY, EventScope.BROADCAST, target);
  };
}

/**
 * Obtiene el scope del evento según su decorador.
 * Retorna LOCAL si no tiene decorador.
 */
export function getEventScope(event: object): EventScope {
  const scope = Reflect.getMetadata(EVENT_SCOPE_KEY, event.constructor);
  return scope ?? EventScope.LOCAL;
}
```

### 4.3 EventBusService

```typescript
// packages/event-bus/src/event-bus.service.ts

import { Injectable, OnModuleInit, OnModuleDestroy, Logger } from '@nestjs/common';
import { EventEmitter2 } from '@nestjs/event-emitter';
import { ConfigService } from '@nestjs/config';
import Redis from 'ioredis';
import { v4 as uuid } from 'uuid';
import { getEventScope, EventScope, EventEnvelope } from '@sunix/shared';

@Injectable()
export class EventBusService implements OnModuleInit, OnModuleDestroy {
  private readonly logger = new Logger(EventBusService.name);
  private redis: Redis;
  private consumer: Redis;
  private readonly streamName = 'sunix:events';
  private readonly serviceName: string;
  private readonly groupName: string;
  private isConsuming = false;

  constructor(
    private readonly config: ConfigService,
    private readonly localEmitter: EventEmitter2,
  ) {
    this.serviceName = config.getOrThrow<string>('SERVICE_NAME');
    this.groupName = `${this.serviceName}-group`;

    const redisConfig = {
      host: config.get('REDIS_HOST', 'localhost'),
      port: config.get('REDIS_PORT', 6379),
      password: config.get('REDIS_PASSWORD'),
      db: config.get('REDIS_DB', 0),
    };

    this.redis = new Redis(redisConfig);
    this.consumer = new Redis(redisConfig);
  }

  // ============================================================
  // API PRINCIPAL - Lee el decorador
  // ============================================================

  /**
   * Envía un evento según su decorador:
   * - Sin decorador (LOCAL)      → emit local
   * - @DistributedEvent()        → publish a Redis (sin local)
   * - @BroadcastEvent()          → emit local + publish a Redis
   */
  async send<T extends object>(event: T): Promise<void> {
    const scope = getEventScope(event);
    const eventName = event.constructor.name;

    switch (scope) {
      case EventScope.LOCAL:
        this.logger.debug(`[LOCAL] ${eventName}`);
        this.emitToLocal(event);
        break;

      case EventScope.DISTRIBUTED:
        this.logger.debug(`[DISTRIBUTED] ${eventName}`);
        await this.publishToRedis(event);
        break;

      case EventScope.BROADCAST:
        this.logger.debug(`[BROADCAST] ${eventName}`);
        this.emitToLocal(event);
        await this.publishToRedis(event);
        break;
    }
  }

  // ============================================================
  // API EXPLÍCITA - Ignora el decorador
  // ============================================================

  /**
   * Emite SOLO localmente (ignora decorador).
   * El evento NO sale de este proceso Node.js.
   */
  emit<T extends object>(event: T): void {
    this.emitToLocal(event);
  }

  /**
   * Publica SOLO a Redis (ignora decorador).
   * Solo otros microservicios lo procesan.
   * NO se emite localmente.
   */
  async publish<T extends object>(event: T): Promise<string> {
    return this.publishToRedis(event);
  }

  /**
   * Emite local + publica a Redis (ignora decorador).
   * Todos los microservicios lo procesan (incluido este).
   */
  async broadcast<T extends object>(event: T): Promise<string> {
    this.emitToLocal(event);
    return this.publishToRedis(event);
  }

  // ============================================================
  // INTERNOS
  // ============================================================

  private emitToLocal<T extends object>(event: T): void {
    this.localEmitter.emit(event.constructor.name, event);
  }

  private async publishToRedis<T extends object>(event: T): Promise<string> {
    const envelope: EventEnvelope<T> = {
      id: uuid(),
      type: event.constructor.name,
      timestamp: new Date().toISOString(),
      source: this.serviceName,
      payload: event,
    };

    const streamId = await this.redis.xadd(
      this.streamName,
      '*',
      'data',
      JSON.stringify(envelope),
    );

    this.logger.debug(`Published to Redis: ${envelope.type} [${streamId}]`);
    return streamId;
  }

  // ... consumer implementation para recibir eventos de otros servicios
}
```

### 4.4 API del EventBusService

> **⚠️ IMPORTANTE:** Todos los métodos requieren `EventContext` como segundo parámetro. Ver sección 6.12 para detalles del contexto.

| Método | Decorador | Local | Redis | Uso |
|--------|-----------|-------|-------|-----|
| `send(event, context)` | **Lee** el decorador | Depende | Depende | Automático según decorador |
| `emit(event, context)` | **Ignora** | ✅ | ❌ | Forzar solo local |
| `publish(event, context)` | **Ignora** | ❌ | ✅ | Forzar solo Redis |
| `broadcast(event, context)` | **Ignora** | ✅ | ✅ | Forzar ambos |

**Tabla de comportamiento:**

| Método | Sin decorador | `@DistributedEvent` | `@BroadcastEvent` |
|--------|---------------|---------------------|-------------------|
| `send()` | Local | Redis | Local + Redis |
| `emit()` | Local | Local | Local |
| `publish()` | Redis | Redis | Redis |
| `broadcast()` | Local + Redis | Local + Redis | Local + Redis |

### 4.5 Tipos de Eventos

```typescript
// packages/shared/src/events/types.ts

/**
 * Contexto OBLIGATORIO para todos los eventos.
 * Ver sección 6.12 para detalles completos.
 */
export interface EventContext {
  actorType: 'USER' | 'ADMIN' | 'SYSTEM' | 'WEBHOOK';
  actorId: string | null;
  ip?: string;
  userAgent?: string;
  targetUserId?: string;
  resourceType?: string;
  resourceId?: string;
  extra?: Record<string, unknown>;
}

export interface EventEnvelope<T = unknown> {
  id: string;
  type: string;
  timestamp: string;
  source: string;
  context: EventContext;  // ⚠️ SIEMPRE presente (ver sección 6.11)
  payload: T;
}

export interface EventMetadata {
  id: string;
  timestamp: string;
  source: string;
  streamId: string;
}
```

### 4.6 Estructura de Eventos

```
packages/
└── shared/
    └── src/
        └── events/                     # SOLO eventos distribuidos
            ├── index.ts
            ├── decorators.ts           # @DistributedEvent, @BroadcastEvent
            ├── types.ts                # EventEnvelope, EventMetadata
            │
            ├── whop/                   # Eventos de Whop webhooks
            │   ├── index.ts
            │   ├── whop-membership-activated.event.ts
            │   ├── whop-membership-cancelled.event.ts
            │   └── whop-payment-received.event.ts
            │
            ├── subscriptions/          # Eventos de suscripciones
            │   ├── index.ts
            │   ├── subscription-activated.event.ts
            │   ├── subscription-cancelled.event.ts
            │   └── plan-upgraded.event.ts
            │
            ├── metacopier/             # Eventos de MetaCopier
            │   ├── index.ts
            │   ├── metacopier-account-created.event.ts
            │   └── metacopier-account-failed.event.ts
            │
            └── notifications/          # Eventos de notificaciones
                ├── index.ts
                └── email-sent.event.ts

services/
├── api-gateway/
│   └── src/
│       ├── events/                     # Eventos LOCALES del servicio
│       │   └── cache-invalidated.event.ts
│       ├── listeners/                  # Listeners del servicio
│       │   └── whop.listener.ts
│       │
│       └── modules/
│           └── auth/
│               ├── events/             # Eventos LOCALES del dominio
│               │   └── user-logged-in.event.ts
│               └── listeners/          # Listeners del dominio
│                   └── auth.listener.ts
│
├── metacopier/
│   └── src/
│       ├── events/                     # Eventos LOCALES del servicio
│       │   └── job-progress.event.ts
│       └── listeners/
│           └── subscription.listener.ts
│
└── notifications/
    └── src/
        ├── events/
        │   └── email-queued.event.ts
        └── listeners/
            └── subscription.listener.ts
```

### 4.7 Ubicación de Eventos Locales

Los eventos locales pueden ubicarse en dos lugares según preferencia:

**Opción A: Nivel de servicio** (para eventos transversales del servicio)
```
services/{service}/src/events/{event-name}.event.ts
services/{service}/src/listeners/{domain}.listener.ts
```

**Opción B: Nivel de dominio** (para eventos específicos de un módulo)
```
services/{service}/src/modules/{domain}/events/{event-name}.event.ts
services/{service}/src/modules/{domain}/listeners/{domain}.listener.ts
```

### 4.8 Definición de Eventos

#### Evento Distribuido (en `packages/shared`)

```typescript
// packages/shared/src/events/subscriptions/subscription-activated.event.ts

import { DistributedEvent } from '../decorators';

@DistributedEvent()
export class SubscriptionActivatedEvent {
  constructor(
    public readonly subscriptionId: string,
    public readonly userId: string,
    public readonly planId: string,
    public readonly whopMembershipId: string,
  ) {}
}
```

#### Evento Broadcast (en `packages/shared`)

```typescript
// packages/shared/src/events/metacopier/metacopier-account-created.event.ts

import { BroadcastEvent } from '../decorators';

@BroadcastEvent()
export class MetaCopierAccountCreatedEvent {
  constructor(
    public readonly accountId: string,
    public readonly userId: string,
    public readonly login: string,
  ) {}
}
```

#### Evento Local (en el servicio)

```typescript
// services/api-gateway/src/modules/auth/events/user-logged-in.event.ts

// Sin decorador = LOCAL por defecto
export class UserLoggedInEvent {
  constructor(
    public readonly userId: string,
    public readonly ip: string,
    public readonly userAgent: string,
    public readonly timestamp: Date = new Date(),
  ) {}
}
```

### 4.9 Emitir Eventos

```typescript
import { EventBusService } from '@sunix/event-bus';
import { SubscriptionActivatedEvent } from '@sunix/shared';  // Tiene @DistributedEvent
import { UserLoggedInEvent } from './events/user-logged-in.event';  // Sin decorador

@Injectable()
export class AuthService {
  constructor(private readonly eventBus: EventBusService) {}

  async login(credentials: LoginDto) {
    const user = await this.validateUser(credentials);
    
    // LOCAL - no tiene decorador, no sale del proceso
    await this.eventBus.send(new UserLoggedInEvent(user.id, credentials.ip, credentials.userAgent));
    
    return user;
  }
}

@Injectable()
export class SubscriptionsService {
  constructor(private readonly eventBus: EventBusService) {}

  async activate(userId: string, planId: string) {
    const subscription = await this.prisma.subscription.create({ ... });
    
    // DISTRIBUTED - tiene @DistributedEvent, va a Redis
    await this.eventBus.send(new SubscriptionActivatedEvent(
      subscription.id,
      userId,
      planId,
      subscription.whopMembershipId,
    ));
    
    return subscription;
  }
}
```

### 4.10 Forzar Comportamiento (Ignorar Decorador)

```typescript
@Injectable()
export class SpecialService {
  constructor(private readonly eventBus: EventBusService) {}

  async doSomething() {
    const event = new SomeSharedEvent(...);  // Tiene @DistributedEvent
    
    // Forzar solo local (aunque tenga @DistributedEvent)
    this.eventBus.emit(event);
    
    // Forzar solo Redis (aunque no tenga decorador)
    await this.eventBus.publish(event);
    
    // Forzar ambos (siempre)
    await this.eventBus.broadcast(event);
  }
}
```

### 4.11 Escuchar Eventos

**Reglas:**
- Un listener por dominio que escucha
- Usar `@OnEvent(EventClass.name)` con el nombre de la clase
- El listener es un `@Injectable()` registrado en el módulo
- Funciona igual para eventos locales y distribuidos

```typescript
// services/metacopier/src/listeners/subscription.listener.ts

import { Injectable } from '@nestjs/common';
import { OnEvent } from '@nestjs/event-emitter';
import { SubscriptionActivatedEvent, EventMetadata } from '@sunix/shared';
import { AccountsService } from '../services/accounts.service';

@Injectable()
export class SubscriptionListener {
  constructor(private readonly accountsService: AccountsService) {}

  @OnEvent(SubscriptionActivatedEvent.name)
  async handleSubscriptionActivated(
    event: SubscriptionActivatedEvent,
    metadata?: EventMetadata,  // Solo presente si viene de Redis
  ) {
    const { subscriptionId, userId, planId } = event;
    
    if (metadata) {
      // Evento recibido de otro microservicio
      console.log(`Event from ${metadata.source} at ${metadata.timestamp}`);
    }
    
    if (this.planIncludesMetaCopier(planId)) {
      await this.accountsService.createForUser(userId, planId);
    }
  }

  private planIncludesMetaCopier(planId: string): boolean {
    return ['STARTER', 'PROFESSIONAL', 'ELITE'].includes(planId);
  }
}
```

### 4.12 Catálogo de Eventos

#### Eventos Distribuidos (en `packages/shared`)

| Evento | Decorador | Emitido por | Escuchado por |
|--------|-----------|-------------|---------------|
| **Whop** | | | |
| `WhopMembershipActivatedEvent` | `@DistributedEvent` | whop-webhooks | api-gateway |
| `WhopMembershipCancelledEvent` | `@DistributedEvent` | whop-webhooks | api-gateway |
| `WhopMembershipExpiredEvent` | `@DistributedEvent` | whop-webhooks | api-gateway |
| `WhopPaymentReceivedEvent` | `@DistributedEvent` | whop-webhooks | api-gateway |
| `WhopPaymentFailedEvent` | `@DistributedEvent` | whop-webhooks | api-gateway |
| **Subscriptions** | | | |
| `SubscriptionActivatedEvent` | `@DistributedEvent` | api-gateway | metacopier, notifications |
| `SubscriptionCancelledEvent` | `@DistributedEvent` | api-gateway | metacopier, notifications |
| `PlanUpgradedEvent` | `@DistributedEvent` | api-gateway | metacopier |
| **MetaCopier** | | | |
| `MetaCopierAccountCreatedEvent` | `@BroadcastEvent` | metacopier | metacopier, notifications |
| `MetaCopierAccountFailedEvent` | `@BroadcastEvent` | metacopier | metacopier, notifications |
| **Notifications** | | | |
| `EmailSentEvent` | `@DistributedEvent` | notifications | admin |
| `CampaignCompletedEvent` | `@DistributedEvent` | notifications | admin |

#### Eventos Locales (en cada servicio)

| Evento | Servicio | Propósito |
|--------|----------|-----------|
| `UserLoggedInEvent` | api-gateway | Auditoría de acceso |
| `CacheInvalidatedEvent` | api-gateway | Sincronización de cache |
| `JobProgressEvent` | metacopier | Tracking de progreso interno |
| `EmailQueuedEvent` | notifications | Estado interno de cola |

### 4.13 EventBusModule

```typescript
// packages/event-bus/src/event-bus.module.ts

import { Global, Module } from '@nestjs/common';
import { EventEmitterModule } from '@nestjs/event-emitter';
import { EventBusService } from './event-bus.service';

@Global()
@Module({
  imports: [
    EventEmitterModule.forRoot({
      wildcard: false,
      maxListeners: 20,
      verboseMemoryLeak: true,
    }),
  ],
  providers: [EventBusService],
  exports: [EventBusService],
})
export class EventBusModule {}
```

### 4.14 Resumen de Reglas

1. **`packages/shared/events/`** → Eventos con decorador (`@DistributedEvent` o `@BroadcastEvent`)
2. **`services/{service}/src/events/`** → Eventos sin decorador (locales al servicio)
3. **`services/{service}/modules/{domain}/events/`** → Eventos sin decorador (locales al dominio)
4. **`send()`** → Lee el decorador y actúa según corresponda
5. **`emit()` / `publish()` / `broadcast()`** → Ignoran el decorador, comportamiento explícito

---

## 5. Autenticación

### 5.1 Estrategia de Auth

Todos los microservicios validan JWT de forma independiente usando código compartido en `@sunix/shared`. Esto permite:

- **Autonomía**: Cada servicio valida sin depender de otro
- **Resiliencia**: Si api-gateway muere, metacopier sigue autenticando
- **Consistencia**: Un solo código de auth, sin duplicación

```
Frontend (JWT en Authorization header)
    ↓
nginx
    ├─── /api/v1/metacopier/* ──► metacopier service (valida JWT)
    ├─── /api/v1/users/*      ──► api-gateway (valida JWT)
    └─── /api/v1/auth/*       ──► api-gateway (emite JWT)
```

### 5.2 Estructura de Auth en Shared

```
packages/
└── shared/
    └── src/
        └── auth/
            ├── index.ts
            ├── auth.module.ts       # Configura JwtModule globalmente
            ├── jwt-auth.guard.ts    # Guard compartido
            ├── user.decorator.ts    # @User() decorator
            └── types.ts             # JwtPayload interface
```

### 5.3 AuthModule

```typescript
// packages/shared/src/auth/auth.module.ts

import { Global, Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { JwtAuthGuard } from './jwt-auth.guard';

@Global()
@Module({
  imports: [
    JwtModule.registerAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        secret: config.getOrThrow<string>('JWT_SECRET'),
        signOptions: {
          expiresIn: config.get('JWT_EXPIRES_IN', '15m'),
        },
      }),
    }),
  ],
  providers: [JwtAuthGuard],
  exports: [JwtModule, JwtAuthGuard],
})
export class AuthModule {}
```

### 5.4 JwtAuthGuard

```typescript
// packages/shared/src/auth/jwt-auth.guard.ts

import {
  Injectable,
  CanActivate,
  ExecutionContext,
  UnauthorizedException,
} from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { JwtPayload } from './types';

@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private readonly jwtService: JwtService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const token = this.extractToken(request);

    if (!token) {
      throw new UnauthorizedException('Token no proporcionado');
    }

    try {
      const payload = this.jwtService.verify<JwtPayload>(token);
      request.user = payload;
      return true;
    } catch (error) {
      throw new UnauthorizedException('Token inválido o expirado');
    }
  }

  private extractToken(request: any): string | null {
    const [type, token] = request.headers.authorization?.split(' ') ?? [];
    return type === 'Bearer' ? token : null;
  }
}
```

### 5.5 User Decorator

```typescript
// packages/shared/src/auth/user.decorator.ts

import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import { JwtPayload } from './types';

export const User = createParamDecorator(
  (data: keyof JwtPayload | undefined, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    const user = request.user as JwtPayload;

    return data ? user?.[data] : user;
  },
);
```

### 5.6 JwtPayload Type

```typescript
// packages/shared/src/auth/types.ts

export interface JwtPayload {
  sub: string;        // userId
  email: string;
  role: 'USER' | 'ADMIN';
  iat?: number;
  exp?: number;
}

// Alias para claridad en código
export type UserId = string;
```

### 5.7 Uso en Servicios

**Importar AuthModule en el servicio:**

```typescript
// services/metacopier/src/app.module.ts

import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { AuthModule } from '@sunix/shared';
import { EventBusModule } from '@sunix/event-bus';
import { DatabaseModule } from '@sunix/database';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    AuthModule,       // ← Importar AuthModule compartido
    EventBusModule,
    DatabaseModule,
    // ... otros módulos
  ],
})
export class AppModule {}
```

**Usar en controladores:**

```typescript
// services/metacopier/src/controllers/accounts.controller.ts

import { Controller, Get, Param, UseGuards, ForbiddenException } from '@nestjs/common';
import { JwtAuthGuard, User } from '@sunix/shared';
import { PrismaService } from '@sunix/database';
import { MetaCopierApiService } from '../services/metacopier-api.service';

@Controller('accounts')
@UseGuards(JwtAuthGuard)
export class AccountsController {
  constructor(
    private readonly prisma: PrismaService,
    private readonly metacopierApi: MetaCopierApiService,
  ) {}

  @Get(':accountId/positions')
  async getPositions(
    @User('sub') userId: string,
    @Param('accountId') accountId: string,
  ) {
    // Verificar que la cuenta pertenece al usuario
    const account = await this.prisma.metaCopierAccount.findFirst({
      where: { id: accountId, userId },
    });

    if (!account) {
      throw new ForbiddenException('No tienes acceso a esta cuenta');
    }

    return this.metacopierApi.getPositions(account.externalId);
  }

  @Get()
  async getMyAccounts(@User('sub') userId: string) {
    return this.prisma.metaCopierAccount.findMany({
      where: { userId },
    });
  }
}
```

### 5.8 Generación de Tokens (Solo api-gateway)

Solo `api-gateway` genera tokens JWT (login, registro, refresh):

```typescript
// services/api-gateway/src/modules/auth/auth.service.ts

import { Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { ConfigService } from '@nestjs/config';
import { PrismaService } from '@sunix/database';
import { JwtPayload } from '@sunix/shared';
import * as bcrypt from 'bcrypt';

@Injectable()
export class AuthService {
  constructor(
    private readonly prisma: PrismaService,
    private readonly jwtService: JwtService,
    private readonly config: ConfigService,
  ) {}

  async login(email: string, password: string) {
    const user = await this.prisma.user.findUnique({ where: { email } });

    if (!user || !(await bcrypt.compare(password, user.password))) {
      throw new UnauthorizedException('Credenciales inválidas');
    }

    const payload: JwtPayload = {
      sub: user.id,
      email: user.email,
      role: user.role,
    };

    return {
      accessToken: this.jwtService.sign(payload),
      refreshToken: this.jwtService.sign(payload, {
        expiresIn: this.config.get('JWT_REFRESH_EXPIRES_IN', '7d'),
      }),
    };
  }

  async refresh(refreshToken: string) {
    try {
      const payload = this.jwtService.verify<JwtPayload>(refreshToken);
      const user = await this.prisma.user.findUnique({
        where: { id: payload.sub },
      });

      if (!user) throw new UnauthorizedException();

      const newPayload: JwtPayload = {
        sub: user.id,
        email: user.email,
        role: user.role,
      };

      return {
        accessToken: this.jwtService.sign(newPayload),
      };
    } catch {
      throw new UnauthorizedException('Refresh token inválido');
    }
  }
}
```

### 5.9 Guard Opcional (Endpoints Públicos/Privados)

```typescript
// Para endpoints que pueden ser públicos o privados
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

```typescript
// Guard que respeta @Public()
import { Injectable, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { JwtAuthGuard as BaseJwtAuthGuard } from './jwt-auth.guard';
import { IS_PUBLIC_KEY } from './public.decorator';

@Injectable()
export class JwtAuthGuard extends BaseJwtAuthGuard {
  constructor(
    jwtService: JwtService,
    private readonly reflector: Reflector,
  ) {
    super(jwtService);
  }

  canActivate(context: ExecutionContext): boolean {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (isPublic) return true;

    return super.canActivate(context);
  }
}
```

```typescript
// Uso
@Controller('plans')
@UseGuards(JwtAuthGuard)
export class PlansController {
  @Get()
  @Public()  // ← Este endpoint es público
  async getPlans() {
    return this.plansService.findAll();
  }

  @Post('checkout')  // ← Este requiere auth
  async createCheckout(@User('sub') userId: string) {
    return this.plansService.createCheckout(userId);
  }
}
```

### 5.10 Variables de Entorno de Auth

```env
# JWT
JWT_SECRET=tu-secret-muy-seguro-min-32-chars
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
JWT_PASSWORD_RESET_SECRET=otro-secret-para-reset
```

### 5.11 Resumen de Responsabilidades

| Servicio | Genera Token | Valida Token | Refresca Token |
|----------|--------------|--------------|----------------|
| api-gateway | ✅ | ✅ | ✅ |
| metacopier | ❌ | ✅ | ❌ |
| notifications | ❌ | ✅ | ❌ |
| whop-webhooks | ❌ | ❌ (usa API key) | ❌ |
| admin | ❌ | ✅ | ❌ |

---

## 6. Seguridad

> **⚠️ SECCIÓN CRÍTICA:** Esta sección define las medidas de seguridad obligatorias para proteger recursos de usuarios. Todo desarrollador y agente de IA DEBE seguir estas reglas sin excepción.

### 6.1 Principio de Doble Verificación

**OBLIGATORIO:** Toda operación sobre recursos de usuario debe pasar por DOS capas de verificación:

```
┌─────────────────────────────────────────────────────────────────┐
│                    DOBLE VERIFICACIÓN                           │
│                                                                 │
│   Request                                                       │
│      │                                                          │
│      ▼                                                          │
│   ┌──────────────────────────────────────────────────────┐     │
│   │  CAPA 1: AutoOwnershipGuard (Guard Global)           │     │
│   │  - Verifica automáticamente por patrón de ruta       │     │
│   │  - Si :accountId en URL → verifica ownership         │     │
│   └──────────────────────────────────────────────────────┘     │
│      │                                                          │
│      ▼                                                          │
│   ┌──────────────────────────────────────────────────────┐     │
│   │  CAPA 2: Service Method (Verificación en código)     │     │
│   │  - SIEMPRE filtrar por userId en queries             │     │
│   │  - NUNCA confiar solo en el guard                    │     │
│   └──────────────────────────────────────────────────────┘     │
│      │                                                          │
│      ▼                                                          │
│   Response (solo si ambas capas pasan)                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 Guards Globales

Configuración en `main.ts` de cada servicio:

```typescript
// services/{service}/src/main.ts

import { NestFactory, Reflector } from '@nestjs/core';
import { JwtService } from '@nestjs/jwt';
import { JwtAuthGuard, AutoOwnershipGuard } from '@sunix/shared';
import { PrismaService } from '@sunix/database';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const reflector = app.get(Reflector);
  const jwtService = app.get(JwtService);
  const prisma = app.get(PrismaService);

  // ⚠️ OBLIGATORIO: Guards globales en este orden
  app.useGlobalGuards(
    new JwtAuthGuard(jwtService, reflector),       // 1. Auth por defecto
    new AutoOwnershipGuard(reflector, prisma),     // 2. Ownership automático
  );

  await app.listen(3000);
}
bootstrap();
```

### 6.3 AutoOwnershipGuard

```typescript
// packages/shared/src/auth/ownership/auto-ownership.guard.ts

import {
  Injectable,
  CanActivate,
  ExecutionContext,
  NotFoundException,
  Logger,
} from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { PrismaService } from '@sunix/database';
import { IS_PUBLIC_KEY } from '../public.decorator';
import { SKIP_OWNERSHIP_KEY } from './skip-ownership.decorator';

interface ResourceConfig {
  model: string;
  userField: string;
}

@Injectable()
export class AutoOwnershipGuard implements CanActivate {
  private readonly logger = new Logger(AutoOwnershipGuard.name);

  /**
   * ⚠️ IMPORTANTE: Agregar aquí cada nuevo tipo de recurso con ownership
   * 
   * Formato: paramName → { model: 'prismaModel', userField: 'campoUserId' }
   */
  private readonly resourceMap: Record<string, ResourceConfig> = {
    // MetaCopier
    accountId: { model: 'metaCopierAccount', userField: 'userId' },
    
    // Subscriptions
    subscriptionId: { model: 'subscription', userField: 'userId' },
    
    // Users (el userId en param debe coincidir con el del token)
    userId: { model: 'user', userField: 'id' },
  };

  constructor(
    private readonly reflector: Reflector,
    private readonly prisma: PrismaService,
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    // Si es público, no verificar
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) return true;

    // Si tiene @SkipOwnership(), no verificar (para admin)
    const skipOwnership = this.reflector.getAllAndOverride<boolean>(SKIP_OWNERSHIP_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (skipOwnership) return true;

    const request = context.switchToHttp().getRequest();
    const userId = request.user?.sub;

    // Si no hay usuario autenticado, dejar que JwtAuthGuard lo maneje
    if (!userId) return true;

    // Verificar cada recurso conocido en los params
    for (const [paramName, config] of Object.entries(this.resourceMap)) {
      const resourceId = request.params[paramName] || request.body[paramName];

      if (resourceId) {
        this.logger.debug(`Checking ownership: ${paramName}=${resourceId} for user=${userId}`);

        const resource = await (this.prisma[config.model] as any).findFirst({
          where: {
            id: resourceId,
            [config.userField]: userId,
          },
          select: { id: true },
        });

        if (!resource) {
          this.logger.warn(`Ownership denied: ${paramName}=${resourceId} for user=${userId}`);
          // ⚠️ Retornar 404, NO 403 (no revelar si el recurso existe)
          throw new NotFoundException('Recurso no encontrado');
        }

        this.logger.debug(`Ownership verified: ${paramName}=${resourceId}`);
      }
    }

    return true;
  }
}
```

### 6.4 Decorators de Seguridad

```typescript
// packages/shared/src/auth/ownership/skip-ownership.decorator.ts

import { SetMetadata } from '@nestjs/common';

export const SKIP_OWNERSHIP_KEY = 'skipOwnership';

/**
 * Omite la verificación de ownership.
 * ⚠️ SOLO usar en endpoints de admin con @Roles('ADMIN')
 */
export const SkipOwnership = () => SetMetadata(SKIP_OWNERSHIP_KEY, true);
```

```typescript
// Uso correcto de @SkipOwnership
@Controller('admin/accounts')
@UseGuards(RolesGuard)
@Roles('ADMIN')
export class AdminAccountsController {
  @Get(':accountId')
  @SkipOwnership()  // ✅ OK: Admin puede ver cualquier cuenta
  async getAccount(@Param('accountId') accountId: string) { ... }
}

// ❌ PROHIBIDO: @SkipOwnership sin @Roles('ADMIN')
@Controller('accounts')
export class AccountsController {
  @Get(':accountId')
  @SkipOwnership()  // ❌ NUNCA hacer esto
  async getAccount() { ... }
}
```

### 6.5 Verificación en Services (CAPA 2 - OBLIGATORIA)

> **⚠️ MUY IMPORTANTE:** Aunque el `AutoOwnershipGuard` verifica ownership, los services DEBEN verificar nuevamente. Esta es la defensa en profundidad que previene errores si el guard falla o es bypasseado.

#### 6.5.1 Servicios Críticos

Los siguientes servicios DEBEN implementar verificación de ownership en TODOS sus métodos:

| Servicio | Microservicio | Recursos |
|----------|---------------|----------|
| **UsersService** | api-gateway | User profile, settings |
| **MetaCopierService** | metacopier | MetaCopierAccount, positions, config |
| **AccountsService** | metacopier | MetaCopierAccount |
| **SubscriptionsService** | api-gateway | Subscription |

#### 6.5.2 Patrón de Métodos Seguros

```typescript
// services/metacopier/src/services/accounts.service.ts

import { Injectable, NotFoundException, Logger } from '@nestjs/common';
import { PrismaService } from '@sunix/database';

@Injectable()
export class AccountsService {
  private readonly logger = new Logger(AccountsService.name);

  constructor(private readonly prisma: PrismaService) {}

  /**
   * ⚠️ MÉTODO SEGURO: Siempre filtra por userId
   * NUNCA crear un método findOne() sin userId
   */
  async findOneOwned(accountId: string, userId: string) {
    const account = await this.prisma.metaCopierAccount.findFirst({
      where: { 
        id: accountId, 
        userId,  // ⚠️ SIEMPRE incluir userId en el where
      },
    });

    if (!account) {
      this.logger.warn(`Account ${accountId} not found for user ${userId}`);
      throw new NotFoundException('Cuenta no encontrada');
    }

    return account;
  }

  /**
   * ⚠️ MÉTODO SEGURO: Primero verifica ownership, luego actualiza
   */
  async updateOwned(accountId: string, userId: string, data: UpdateAccountDto) {
    // Verificar ownership ANTES de actualizar
    await this.findOneOwned(accountId, userId);

    return this.prisma.metaCopierAccount.update({
      where: { id: accountId },
      data,
    });
  }

  /**
   * ⚠️ MÉTODO SEGURO: Primero verifica ownership, luego elimina
   */
  async deleteOwned(accountId: string, userId: string) {
    // Verificar ownership ANTES de eliminar
    await this.findOneOwned(accountId, userId);

    return this.prisma.metaCopierAccount.delete({
      where: { id: accountId },
    });
  }

  /**
   * ⚠️ MÉTODO SEGURO: Lista solo recursos del usuario
   */
  async findAllOwned(userId: string) {
    return this.prisma.metaCopierAccount.findMany({
      where: { userId },  // ⚠️ SIEMPRE filtrar por userId
    });
  }

  // ════════════════════════════════════════════════════════════
  // ❌ MÉTODOS PROHIBIDOS - NUNCA CREAR ESTOS
  // ════════════════════════════════════════════════════════════
  
  // ❌ PROHIBIDO: Método sin filtro de userId
  // async findOne(accountId: string) { ... }
  
  // ❌ PROHIBIDO: Método que confía en que el guard ya verificó
  // async update(accountId: string, data: UpdateDto) { ... }
  
  // ❌ PROHIBIDO: Listado sin filtro
  // async findAll() { ... }
}
```

#### 6.5.3 UsersService (api-gateway)

```typescript
// services/api-gateway/src/modules/users/users.service.ts

@Injectable()
export class UsersService {
  constructor(private readonly prisma: PrismaService) {}

  /**
   * ⚠️ MÉTODO SEGURO: Un usuario solo puede ver/editar su propio perfil
   */
  async findOneOwned(requestedUserId: string, authenticatedUserId: string) {
    // El userId solicitado DEBE coincidir con el autenticado
    if (requestedUserId !== authenticatedUserId) {
      throw new NotFoundException('Usuario no encontrado');
    }

    return this.prisma.user.findUnique({
      where: { id: authenticatedUserId },
    });
  }

  /**
   * ⚠️ MÉTODO SEGURO: Solo puede actualizar su propio perfil
   */
  async updateOwned(
    requestedUserId: string,
    authenticatedUserId: string,
    data: UpdateUserDto,
  ) {
    if (requestedUserId !== authenticatedUserId) {
      throw new NotFoundException('Usuario no encontrado');
    }

    return this.prisma.user.update({
      where: { id: authenticatedUserId },
      data,
    });
  }
}
```

### 6.6 Uso en Controllers

```typescript
// services/metacopier/src/controllers/accounts.controller.ts

@Controller('accounts')
export class AccountsController {
  constructor(private readonly accountsService: AccountsService) {}

  @Get(':accountId')
  async getAccount(
    @Param('accountId') accountId: string,
    @User('sub') userId: string,
  ) {
    // ⚠️ DOBLE VERIFICACIÓN:
    // 1. AutoOwnershipGuard ya verificó (guard global)
    // 2. Service verifica nuevamente (defensa en profundidad)
    return this.accountsService.findOneOwned(accountId, userId);
  }

  @Patch(':accountId')
  async updateAccount(
    @Param('accountId') accountId: string,
    @User('sub') userId: string,
    @Body() dto: UpdateAccountDto,
  ) {
    // ⚠️ DOBLE VERIFICACIÓN
    return this.accountsService.updateOwned(accountId, userId, dto);
  }

  @Delete(':accountId')
  async deleteAccount(
    @Param('accountId') accountId: string,
    @User('sub') userId: string,
  ) {
    // ⚠️ DOBLE VERIFICACIÓN
    return this.accountsService.deleteOwned(accountId, userId);
  }

  @Get()
  async getMyAccounts(@User('sub') userId: string) {
    // Lista filtrada por userId
    return this.accountsService.findAllOwned(userId);
  }
}
```

### 6.7 Resumen de Seguridad

| Capa | Mecanismo | Cuándo actúa | Falla si |
|------|-----------|--------------|----------|
| **Guard 1** | `JwtAuthGuard` | Antes del controller | No hay token o es inválido |
| **Guard 2** | `AutoOwnershipGuard` | Antes del controller | userId no es dueño del recurso |
| **Service** | `findOneOwned()` | Durante ejecución | userId no es dueño (DOBLE CHECK) |

### 6.8 Checklist de Seguridad para Nuevos Endpoints

- [ ] ¿El endpoint tiene un resourceId en params/body? → Agregar al `resourceMap` si es nuevo
- [ ] ¿El service usa métodos `*Owned()`? → OBLIGATORIO para recursos de usuario
- [ ] ¿Se pasa `userId` del token al service? → OBLIGATORIO, nunca confiar solo en guards
- [ ] ¿Es endpoint de admin? → Usar `@Roles('ADMIN')` + `@SkipOwnership()`

### 6.9 Tests de Seguridad (PENDIENTE - IMPORTANTE)

> **TODO:** Implementar tests de seguridad automatizados antes de producción.

```typescript
// test/security/ownership.e2e-spec.ts

describe('Ownership Security', () => {
  it('should NOT allow user A to access user B account', async () => {
    const userA = await createTestUser();
    const userB = await createTestUser();
    const accountB = await createTestAccount(userB.id);

    const response = await request(app.getHttpServer())
      .get(`/accounts/${accountB.id}`)
      .set('Authorization', `Bearer ${userA.token}`);

    expect(response.status).toBe(404);
  });

  it('should NOT allow user A to update user B account', async () => {
    const userA = await createTestUser();
    const userB = await createTestUser();
    const accountB = await createTestAccount(userB.id);

    const response = await request(app.getHttpServer())
      .patch(`/accounts/${accountB.id}`)
      .set('Authorization', `Bearer ${userA.token}`)
      .send({ name: 'hacked' });

    expect(response.status).toBe(404);
    
    // Verificar que NO se modificó
    const account = await prisma.metaCopierAccount.findUnique({
      where: { id: accountB.id },
    });
    expect(account.name).not.toBe('hacked');
  });
});
```

### 6.10 Estructura de Archivos de Seguridad

```
packages/
└── shared/
    └── src/
        └── auth/
            ├── index.ts
            ├── auth.module.ts
            ├── jwt-auth.guard.ts
            ├── user.decorator.ts
            ├── public.decorator.ts
            ├── types.ts
            └── ownership/
                ├── index.ts
                ├── auto-ownership.guard.ts
                └── skip-ownership.decorator.ts
```

### 6.11 Sistema de Auditoría

> **⚠️ IMPORTANTE:** Todos los eventos incluyen información de auditoría por defecto. El contexto de auditoría es OBLIGATORIO al emitir eventos.

#### Arquitectura de Auditoría

```
┌─────────────────────────────────────────────────────────────────┐
│                      FLUJO DE AUDITORÍA                         │
│                                                                 │
│   Controller                                                    │
│      │  ← Extrae: userId, role, ip, userAgent del Request      │
│      ▼                                                          │
│   Service.method(data, context)                                 │
│      │  ← Context es OBLIGATORIO                                │
│      ▼                                                          │
│   EventBusService.send(event, context)                         │
│      │  ← Construye EventEnvelope con audit info               │
│      ▼                                                          │
│   Redis Streams                                                 │
│      │                                                          │
│      ▼                                                          │
│   AuditListener (escucha TODOS los eventos)                     │
│      │                                                          │
│      ▼                                                          │
│   PostgreSQL: audit_logs                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 6.12 EventContext (Obligatorio)

```typescript
// packages/shared/src/events/types.ts

/**
 * Contexto OBLIGATORIO para todos los eventos.
 * Contiene información de quién ejecutó la acción.
 */
export interface EventContext {
  // ═══════════════════════════════════════════════════════════
  // CAMPOS OBLIGATORIOS
  // ═══════════════════════════════════════════════════════════
  
  /** Tipo de actor que ejecuta la acción */
  actorType: 'USER' | 'ADMIN' | 'SYSTEM' | 'WEBHOOK';
  
  /** ID del actor (userId). Obligatorio excepto para SYSTEM */
  actorId: string | null;

  // ═══════════════════════════════════════════════════════════
  // CAMPOS OPCIONALES (pero recomendados)
  // ═══════════════════════════════════════════════════════════
  
  /** IP del request */
  ip?: string;
  
  /** User-Agent del request */
  userAgent?: string;
  
  /** Usuario afectado (si es diferente al actor, ej: admin modifica cuenta de user) */
  targetUserId?: string;
  
  /** Tipo de recurso afectado */
  resourceType?: string;
  
  /** ID del recurso afectado */
  resourceId?: string;
  
  /** Datos adicionales para auditoría (cambios before/after, etc.) */
  extra?: Record<string, unknown>;
}

/**
 * EventEnvelope incluye el evento + contexto de auditoría
 */
export interface EventEnvelope<T = unknown> {
  id: string;
  type: string;           // Nombre del evento (reemplaza "action")
  timestamp: string;
  source: string;         // Microservicio origen
  context: EventContext;  // ⚠️ SIEMPRE presente
  payload: T;
}
```

### 6.13 EventBusService con Auditoría

```typescript
// packages/event-bus/src/event-bus.service.ts

@Injectable()
export class EventBusService {
  /**
   * Envía evento con contexto de auditoría (OBLIGATORIO).
   * El contexto se incluye automáticamente en el envelope.
   */
  async send<T extends object>(event: T, context: EventContext): Promise<void> {
    // Validar campos obligatorios
    this.validateContext(context);
    
    const scope = getEventScope(event);
    const envelope = this.createEnvelope(event, context);
    
    switch (scope) {
      case EventScope.LOCAL:
        this.emitToLocal(envelope);
        break;
      case EventScope.DISTRIBUTED:
        await this.publishToRedis(envelope);
        break;
      case EventScope.BROADCAST:
        this.emitToLocal(envelope);
        await this.publishToRedis(envelope);
        break;
    }
  }

  private validateContext(context: EventContext): void {
    if (!context.actorType) {
      throw new Error('EventContext.actorType is required');
    }
    if (context.actorType !== 'SYSTEM' && !context.actorId) {
      throw new Error('EventContext.actorId is required for non-SYSTEM actors');
    }
  }

  private createEnvelope<T extends object>(
    event: T,
    context: EventContext,
  ): EventEnvelope<T> {
    return {
      id: uuid(),
      type: event.constructor.name,
      timestamp: new Date().toISOString(),
      source: this.serviceName,
      context,
      payload: event,
    };
  }
}
```

### 6.14 Modelo de Auditoría (PostgreSQL)

```prisma
// packages/database/prisma/schema.prisma

model AuditLog {
  id          String   @id @default(uuid())
  
  // ═══════════════════════════════════════════════════════════
  // Información del evento
  // ═══════════════════════════════════════════════════════════
  eventType   String        // Nombre del evento (ej: 'SubscriptionActivatedEvent')
  eventId     String        // ID único del evento
  service     String        // Microservicio que emitió
  
  // ═══════════════════════════════════════════════════════════
  // Quién ejecutó (Actor)
  // ═══════════════════════════════════════════════════════════
  actorType   ActorType
  actorId     String?       // userId del actor
  actorIp     String?
  actorAgent  String?
  
  // ═══════════════════════════════════════════════════════════
  // Sobre quién/qué (Target)
  // ═══════════════════════════════════════════════════════════
  targetUserId    String?   // Usuario afectado
  resourceType    String?   // 'MetaCopierAccount', 'Subscription', etc.
  resourceId      String?
  
  // ═══════════════════════════════════════════════════════════
  // Datos adicionales
  // ═══════════════════════════════════════════════════════════
  payload     Json          // Payload completo del evento
  extra       Json?         // Datos extra (before/after, etc.)
  
  // ═══════════════════════════════════════════════════════════
  // Metadata
  // ═══════════════════════════════════════════════════════════
  timestamp   DateTime      @default(now())
  
  // ═══════════════════════════════════════════════════════════
  // Índices para queries rápidos
  // ═══════════════════════════════════════════════════════════
  @@index([actorId])
  @@index([actorType])
  @@index([targetUserId])
  @@index([resourceType, resourceId])
  @@index([eventType])
  @@index([timestamp])
  @@index([actorId, timestamp])
  @@index([targetUserId, timestamp])
  @@index([service])
  
  @@map("audit_logs")
}

enum ActorType {
  USER
  ADMIN
  SYSTEM
  WEBHOOK
}
```

### 6.15 AuditListener (Persiste en DB)

```typescript
// services/api-gateway/src/listeners/audit.listener.ts
// (o en un microservicio dedicado de auditoría)

import { Injectable, Logger } from '@nestjs/common';
import { OnEvent } from '@nestjs/event-emitter';
import { PrismaService } from '@sunix/database';
import { EventEnvelope } from '@sunix/shared';

@Injectable()
export class AuditListener {
  private readonly logger = new Logger(AuditListener.name);

  constructor(private readonly prisma: PrismaService) {}

  /**
   * Escucha TODOS los eventos y los persiste en audit_logs.
   * Usa wildcard '*' para capturar todos los eventos.
   */
  @OnEvent('**')
  async handleAllEvents(envelope: EventEnvelope<unknown>): Promise<void> {
    try {
      await this.prisma.auditLog.create({
        data: {
          eventType: envelope.type,
          eventId: envelope.id,
          service: envelope.source,
          
          actorType: envelope.context.actorType,
          actorId: envelope.context.actorId,
          actorIp: envelope.context.ip,
          actorAgent: envelope.context.userAgent,
          
          targetUserId: envelope.context.targetUserId,
          resourceType: envelope.context.resourceType,
          resourceId: envelope.context.resourceId,
          
          payload: envelope.payload as any,
          extra: envelope.context.extra as any,
          
          timestamp: new Date(envelope.timestamp),
        },
      });

      this.logger.debug(`Audit logged: ${envelope.type} by ${envelope.context.actorId}`);
    } catch (error) {
      // No fallar el evento principal si falla la auditoría
      this.logger.error(`Failed to log audit: ${error.message}`, error.stack);
    }
  }
}
```

### 6.16 Uso en Controllers y Services

```typescript
// services/metacopier/src/controllers/accounts.controller.ts

@Controller('accounts')
export class AccountsController {
  constructor(
    private readonly accountsService: AccountsService,
    private readonly eventBus: EventBusService,
  ) {}

  @Patch(':accountId')
  async updateAccount(
    @Param('accountId') accountId: string,
    @User() user: JwtPayload,
    @Req() request: Request,
    @Body() dto: UpdateAccountDto,
  ) {
    // Construir contexto de auditoría
    const context: EventContext = {
      actorType: user.role === 'ADMIN' ? 'ADMIN' : 'USER',
      actorId: user.sub,
      ip: request.ip,
      userAgent: request.headers['user-agent'],
      resourceType: 'MetaCopierAccount',
      resourceId: accountId,
    };

    // Obtener estado anterior para auditoría
    const before = await this.accountsService.findOneOwned(accountId, user.sub);
    
    // Ejecutar actualización
    const after = await this.accountsService.updateOwned(accountId, user.sub, dto);

    // Si el admin modifica cuenta de otro usuario
    if (user.role === 'ADMIN' && before.userId !== user.sub) {
      context.targetUserId = before.userId;
    }

    // Agregar cambios al contexto
    context.extra = { before, after };

    // Emitir evento CON contexto (obligatorio)
    await this.eventBus.send(new AccountUpdatedEvent(after), context);

    return after;
  }
}
```

### 6.17 Helper para Construir Contexto

```typescript
// packages/shared/src/events/context.helper.ts

import { Request } from 'express';
import { JwtPayload, EventContext } from './types';

/**
 * Helper para construir EventContext desde request.
 */
export function buildContext(
  user: JwtPayload,
  request: Request,
  options?: Partial<EventContext>,
): EventContext {
  return {
    actorType: user.role === 'ADMIN' ? 'ADMIN' : 'USER',
    actorId: user.sub,
    ip: request.ip,
    userAgent: request.headers['user-agent'] as string,
    ...options,
  };
}

/**
 * Contexto para eventos del sistema (jobs, crons, etc.)
 */
export function systemContext(options?: Partial<EventContext>): EventContext {
  return {
    actorType: 'SYSTEM',
    actorId: null,
    ...options,
  };
}

/**
 * Contexto para webhooks entrantes
 */
export function webhookContext(
  source: string,
  options?: Partial<EventContext>,
): EventContext {
  return {
    actorType: 'WEBHOOK',
    actorId: source,  // ej: 'whop', 'stripe'
    ...options,
  };
}
```

### 6.18 Queries de Auditoría Comunes

```typescript
// Servicio de consultas de auditoría

@Injectable()
export class AuditService {
  constructor(private readonly prisma: PrismaService) {}

  /**
   * ¿Qué acciones hizo un admin sobre un usuario específico?
   */
  async getAdminActionsOnUser(targetUserId: string, adminId?: string) {
    return this.prisma.auditLog.findMany({
      where: {
        actorType: 'ADMIN',
        targetUserId,
        ...(adminId && { actorId: adminId }),
      },
      orderBy: { timestamp: 'desc' },
    });
  }

  /**
   * Historial de un recurso específico
   */
  async getResourceHistory(resourceType: string, resourceId: string) {
    return this.prisma.auditLog.findMany({
      where: { resourceType, resourceId },
      orderBy: { timestamp: 'desc' },
    });
  }

  /**
   * Todas las acciones de un usuario
   */
  async getUserActions(actorId: string, from?: Date, to?: Date) {
    return this.prisma.auditLog.findMany({
      where: {
        actorId,
        ...(from && to && {
          timestamp: { gte: from, lte: to },
        }),
      },
      orderBy: { timestamp: 'desc' },
    });
  }

  /**
   * Eventos de un tipo específico
   */
  async getEventsByType(eventType: string, limit = 100) {
    return this.prisma.auditLog.findMany({
      where: { eventType },
      orderBy: { timestamp: 'desc' },
      take: limit,
    });
  }
}
```

### 6.19 Resumen del Sistema de Auditoría

| Aspecto | Implementación |
|---------|----------------|
| **Por defecto** | Todos los eventos incluyen auditoría |
| **Contexto** | `EventContext` obligatorio en `send()` |
| **Campos obligatorios** | `actorType`, `actorId` (excepto SYSTEM) |
| **Campos opcionales** | `ip`, `userAgent`, `targetUserId`, `resourceType`, `resourceId`, `extra` |
| **Persistencia** | `AuditListener` escucha todos los eventos y guarda en `audit_logs` |
| **Queries** | `AuditService` con métodos para consultas comunes |
| **Helpers** | `buildContext()`, `systemContext()`, `webhookContext()` |

---

## 7. Convenciones de Código

### 5.1 TypeScript

```typescript
// ✅ Correcto
export class SubscriptionActivatedEvent {
  constructor(
    public readonly subscription: Subscription,
    public readonly planId: string,
  ) {}
}

// ❌ Incorrecto - no usar interfaces para eventos
export interface SubscriptionActivatedEvent {
  subscription: Subscription;
  planId: string;
}
```

### 5.2 Imports

**Orden de imports:**
1. Librerías externas (node_modules)
2. Packages internos (@sunix/*)
3. Imports relativos del mismo servicio

```typescript
// 1. Externos
import { Injectable } from '@nestjs/common';
import { OnEvent } from '@nestjs/event-emitter';

// 2. Packages internos
import { EventBusService } from '@sunix/event-bus';
import { SubscriptionActivatedEvent } from '@sunix/shared';
import { PrismaService } from '@sunix/database';

// 3. Relativos
import { UserLoggedInEvent } from './events/user-logged-in.event';
import { AccountsService } from '../services/accounts.service';
```

### 5.3 Naming Conventions

| Elemento | Convención | Ejemplo |
|----------|------------|---------|
| Clases | PascalCase | `SubscriptionsService` |
| Interfaces | PascalCase con prefijo I (opcional) | `ISubscription` o `Subscription` |
| Tipos | PascalCase | `PlanType` |
| Funciones | camelCase | `createCheckout()` |
| Variables | camelCase | `subscriptionStatus` |
| Constantes | SCREAMING_SNAKE_CASE | `MAX_RETRY_ATTEMPTS` |
| Archivos | kebab-case | `subscription-activated.event.ts` |
| Carpetas | kebab-case | `api-gateway` |
| Eventos (clase) | PascalCase + Event suffix | `SubscriptionActivatedEvent` |
| Listeners (clase) | PascalCase + Listener suffix | `SubscriptionListener` |

### 5.4 DTOs

```typescript
// services/api-gateway/src/modules/subscriptions/dto/create-checkout.dto.ts

import { IsString, IsNotEmpty, IsOptional } from 'class-validator';
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';

export class CreateCheckoutDto {
  @ApiProperty({ description: 'ID del plan a comprar' })
  @IsString()
  @IsNotEmpty()
  planId: string;

  @ApiPropertyOptional({ description: 'Código de descuento' })
  @IsString()
  @IsOptional()
  discountCode?: string;
}
```

### 5.5 Servicios

```typescript
@Injectable()
export class SubscriptionsService {
  private readonly logger = new Logger(SubscriptionsService.name);

  constructor(
    private readonly prisma: PrismaService,
    private readonly eventBus: EventBusService,
    private readonly whopService: WhopService,
  ) {}

  // Métodos públicos primero
  async createCheckout(userId: string, dto: CreateCheckoutDto) {
    // ...
  }

  async getStatus(userId: string) {
    // ...
  }

  // Métodos privados al final
  private validatePlan(planId: string): boolean {
    // ...
  }
}
```

### 5.6 Controladores

```typescript
@ApiTags('Subscriptions')
@Controller('subscriptions')
export class SubscriptionsController {
  constructor(private readonly subscriptionsService: SubscriptionsService) {}

  @Post('checkout')
  @ApiOperation({ summary: 'Crear sesión de checkout' })
  @ApiResponse({ status: 201, description: 'Checkout creado' })
  async createCheckout(
    @User('id') userId: string,
    @Body() dto: CreateCheckoutDto,
  ) {
    return this.subscriptionsService.createCheckout(userId, dto);
  }

  @Get('status')
  @ApiOperation({ summary: 'Obtener estado de suscripción' })
  async getStatus(@User('id') userId: string) {
    return this.subscriptionsService.getStatus(userId);
  }
}
```

---

## 8. Servicios y Módulos

### 8.1 Estructura de Módulo

```typescript
// services/api-gateway/src/modules/subscriptions/subscriptions.module.ts

import { Module } from '@nestjs/common';
import { SubscriptionsController } from './subscriptions.controller';
import { SubscriptionsService } from './subscriptions.service';
import { SubscriptionsListener } from './listeners/subscriptions.listener';
import { WhopModule } from '../whop/whop.module';

@Module({
  imports: [WhopModule],
  controllers: [SubscriptionsController],
  providers: [
    SubscriptionsService,
    SubscriptionsListener,
  ],
  exports: [SubscriptionsService],
})
export class SubscriptionsModule {}
```

### 8.2 App Module Principal

```typescript
// services/api-gateway/src/app.module.ts

import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { EventBusModule } from '@sunix/event-bus';
import { DatabaseModule } from '@sunix/database';
import { AuthModule as SharedAuthModule } from '@sunix/shared';

import { AuthModule } from './modules/auth/auth.module';
import { UsersModule } from './modules/users/users.module';
import { SubscriptionsModule } from './modules/subscriptions/subscriptions.module';
import { WebhooksModule } from './modules/webhooks/webhooks.module';

import configuration from './config/configuration';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [configuration],
    }),
    EventBusModule,     // Sistema de eventos (global)
    DatabaseModule,     // Prisma (global)
    SharedAuthModule,   // JWT validation compartido (global)
    AuthModule,         // Login, registro, refresh (solo api-gateway)
    UsersModule,
    SubscriptionsModule,
    WebhooksModule,
  ],
})
export class AppModule {}
```

### 8.3 Inyección de Dependencias

**Reglas:**
- Usar constructor injection siempre
- Declarar dependencias como `private readonly`
- No usar `@Inject()` a menos que sea necesario (tokens personalizados)

```typescript
// ✅ Correcto
constructor(
  private readonly prisma: PrismaService,
  private readonly eventBus: EventBusService,
) {}

// ❌ Incorrecto
constructor(
  @Inject(PrismaService) private prisma: PrismaService,
) {}
```

---

## 9. Base de Datos

### 9.1 Prisma Schema Location

```
packages/database/prisma/schema.prisma
```

### 9.2 Convenciones de Modelos

```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String?
  role      Role     @default(USER)
  status    UserStatus @default(PENDING)
  
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  // Relaciones
  subscriptions Subscription[]
  accounts      MetaCopierAccount[]
  
  @@map("users")
}

enum Role {
  USER
  ADMIN
}

enum UserStatus {
  PENDING
  ACTIVE
  INACTIVE
}
```

### 9.3 Migraciones

```bash
# Crear migración
pnpm --filter @sunix/database prisma migrate dev --name add_user_status

# Aplicar migraciones en producción
pnpm --filter @sunix/database prisma migrate deploy

# Generar cliente
pnpm --filter @sunix/database prisma generate
```

### 9.4 PrismaService

```typescript
// packages/database/src/prisma.service.ts

import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

---

## 10. Infraestructura

### 10.1 Docker Compose

> **Nota:** nginx, PostgreSQL y Redis NO están incluidos en Docker Compose.  
> Están instalados directamente en el servidor host. Los microservicios Docker se conectan via `host.docker.internal` o IP del host.

> **Importante:** Todos los servicios exponen puertos solo a `127.0.0.1` (localhost) porque nginx en el host actúa como reverse proxy. Esto mejora la seguridad al no exponer puertos directamente a la red.

```yaml
# docker-compose.yml
version: '3.8'

services:
  # ============ MICROSERVICIOS ============
  
  api-gateway:
    build:
      context: .
      dockerfile: services/api-gateway/Dockerfile
    container_name: sunix-api-gateway
    ports:
      - "127.0.0.1:4000:3000"
    env_file:
      - .env
    environment:
      - NODE_ENV=production
      - PORT=3000
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  whop-webhooks:
    build:
      context: .
      dockerfile: services/whop-webhooks/Dockerfile
    container_name: sunix-whop-webhooks
    ports:
      - "127.0.0.1:4001:3000"
    env_file:
      - .env
    environment:
      - NODE_ENV=production
      - PORT=3000
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  metacopier:
    build:
      context: .
      dockerfile: services/metacopier/Dockerfile
    container_name: sunix-metacopier
    ports:
      - "127.0.0.1:4002:3000"
    env_file:
      - .env
    environment:
      - NODE_ENV=production
      - PORT=3000
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  notifications:
    build:
      context: .
      dockerfile: services/notifications/Dockerfile
    container_name: sunix-notifications
    ports:
      - "127.0.0.1:4003:3000"
    env_file:
      - .env
    environment:
      - NODE_ENV=production
      - PORT=3000
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  admin:
    build:
      context: .
      dockerfile: services/admin/Dockerfile
    container_name: sunix-admin
    ports:
      - "127.0.0.1:4004:3000"
    env_file:
      - .env
    environment:
      - NODE_ENV=production
      - PORT=3000
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        # Variables NEXT_PUBLIC_* necesarias en BUILD TIME
        - NEXT_PUBLIC_API_URL=${API_URL}
        - NEXT_PUBLIC_MIXPANEL_TOKEN=${MIXPANEL_TOKEN}
        - NEXT_PUBLIC_GA_MEASUREMENT_ID=${GA_MEASUREMENT_ID}
        - NEXTAUTH_URL=${FRONTEND_URL}
        - NEXTAUTH_SECRET=${NEXTAUTH_SECRET}
    container_name: sunix-frontend
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    environment:
      - NODE_ENV=production
      - NEXT_PUBLIC_API_URL=${API_URL}
      - NEXT_PUBLIC_MIXPANEL_TOKEN=${MIXPANEL_TOKEN}
      - NEXT_PUBLIC_GA_MEASUREMENT_ID=${GA_MEASUREMENT_ID}
      - NEXTAUTH_URL=${FRONTEND_URL}
      - NEXTAUTH_SECRET=${NEXTAUTH_SECRET}
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

# nginx está en el host, no en Docker
# No hay volumes porque PostgreSQL y Redis también están en el host
```

### 10.2 Exposición de Puertos (Solo localhost)

Todos los servicios exponen puertos **solo a `127.0.0.1`** por seguridad:

```yaml
ports:
  - "127.0.0.1:4000:3000"  # Host:Container - Solo accesible desde localhost
```

Esto significa:
- Los servicios NO son accesibles directamente desde internet
- nginx (en el host) hace proxy pass a `localhost:puerto`
- Mayor seguridad: solo nginx expone puertos 80/443 al mundo

### 10.3 Build Args para Frontend (NEXT_PUBLIC_*)

Las variables `NEXT_PUBLIC_*` de Next.js deben estar disponibles en **build time** porque se incrustan en el bundle JavaScript:

```yaml
build:
  args:
    - NEXT_PUBLIC_API_URL=${API_URL}
    - NEXT_PUBLIC_MIXPANEL_TOKEN=${MIXPANEL_TOKEN}
    - NEXT_PUBLIC_GA_MEASUREMENT_ID=${GA_MEASUREMENT_ID}
```

También se pasan como `environment` para runtime (SSR):

```yaml
environment:
  - NEXT_PUBLIC_API_URL=${API_URL}
  - NEXTAUTH_URL=${FRONTEND_URL}
  - NEXTAUTH_SECRET=${NEXTAUTH_SECRET}
```

### 10.4 Conexión a Servicios del Host

Los servicios Docker se conectan a PostgreSQL y Redis del host usando `host.docker.internal`:

```env
DATABASE_URL=postgresql://user:pass@host.docker.internal:5432/sunix
REDIS_HOST=host.docker.internal
REDIS_PORT=6379
```

La directiva `extra_hosts` en cada servicio mapea `host.docker.internal` al gateway del host:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

nginx (en el host) hace proxy pass a los puertos localhost de los contenedores Docker:

| Dominio | Proxy Pass | Servicio |
|---------|------------|----------|
| `sunix.io` | `localhost:3000` | frontend |
| `api.sunix.io/v1/*` | `localhost:4000` | api-gateway |
| `api.sunix.io/v1/webhooks/*` | `localhost:4001` | whop-webhooks |
| `admin.sunix.io` | `localhost:4004` | admin |

### 10.5 Dockerfile Template

```dockerfile
# services/{service}/Dockerfile

FROM node:20-alpine AS builder

WORKDIR /app

# Copiar configs de monorepo
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/shared/package.json ./packages/shared/
COPY packages/database/package.json ./packages/database/
COPY packages/event-bus/package.json ./packages/event-bus/
COPY services/{service}/package.json ./services/{service}/

RUN npm install -g pnpm && pnpm install --frozen-lockfile

COPY packages ./packages
COPY services/{service} ./services/{service}

RUN pnpm --filter @sunix/shared build
RUN pnpm --filter @sunix/database build
RUN pnpm --filter @sunix/event-bus build
RUN pnpm --filter @sunix/{service} build

FROM node:20-alpine AS runner

WORKDIR /app

COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages/shared/dist ./packages/shared/dist
COPY --from=builder /app/packages/database/dist ./packages/database/dist
COPY --from=builder /app/packages/event-bus/dist ./packages/event-bus/dist
COPY --from=builder /app/services/{service}/dist ./services/{service}/dist

ENV NODE_ENV=production

CMD ["node", "services/{service}/dist/main.js"]
```

### 10.6 Variables de Entorno

```env
# .env.example

# ============ SERVICE ============
SERVICE_NAME=api-gateway           # Requerido para EventBusService
LOG_LEVEL=log                      # error | warn | log | debug | verbose

# ============ DATABASE (Host) ============
DATABASE_URL=postgresql://user:password@host.docker.internal:5432/sunix

# ============ REDIS (Host) ============
REDIS_HOST=host.docker.internal
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0                         # 0 para producción, 1 para staging

# ============ JWT ============
JWT_SECRET=
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
JWT_PASSWORD_RESET_SECRET=

# ============ URLS ============
FRONTEND_URL=https://sunix.io
API_URL=https://api.sunix.io

# ============ WHOP ============
WHOP_API_KEY=
WHOP_COMPANY_ID=
WHOP_WEBHOOK_SECRET=
WHOP_REDIRECT_SUCCESS_URL=https://sunix.io/app/plans/success
WHOP_REDIRECT_CANCEL_URL=https://sunix.io/app/plans

# ============ METACOPIER ============
METACOPIER_API_KEY=
METACOPIER_MASTER_ACCOUNT_ID=
METACOPIER_PROJECT_ID=
MAX_METACOPIER_INSTANCES=10

# ============ MAIL (SMTP) ============
SMTP_HOST=
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=
SMTP_PASS=

# ============ INTEGRATIONS ============
INTEGRATIONS_API_KEY=

# ============ ANALYTICS (Frontend) ============
GA_MEASUREMENT_ID=
MIXPANEL_TOKEN=

# ============ AUTH (Frontend - NextAuth) ============
NEXTAUTH_SECRET=
```

### 10.7 Entornos: Producción vs Staging

El proyecto soporta dos entornos ejecutándose simultáneamente en el mismo servidor:

| Aspecto | Producción | Staging |
|---------|------------|---------|
| **Dominio Frontend** | `sunix.io` | `dev.sunix.io` |
| **Dominio API** | `api.sunix.io` | `dev.api.sunix.io` |
| **Archivo Docker Compose** | `docker-compose.yml` | `docker-compose.staging.yml` |
| **Archivo .env** | `.env` | `.env.staging` |
| **Puerto Frontend** | `5555` | `5666` |
| **Puerto API** | `3555` | `3666` |
| **Redis DB** | `0` | `1` |
| **Prefijo Containers** | `sunix-` | `sunix-*-staging` |
| **Red Docker** | `sunix-network` | `sunix-staging-network` |

### 10.8 Estructura de Docker Compose por Entorno

```
sunix/
├── docker-compose.yml          # Producción
├── docker-compose.staging.yml  # Staging
├── .env                        # Variables producción
└── .env.staging                # Variables staging
```

### 10.9 Puertos y Container Names

**Producción:**

| Servicio | Container Name | Puerto Host | Puerto Interno |
|----------|----------------|-------------|----------------|
| Frontend | `sunix-frontend` | `5555` | `3000` |
| API Gateway | `sunix-api` | `3555` | `3000` |
| Whop Webhooks | `sunix-whop-webhooks` | `3556` | `3000` |
| MetaCopier | `sunix-metacopier` | `3557` | `3000` |
| Notifications | `sunix-notifications` | `3558` | `3000` |
| Admin | `sunix-admin` | `3559` | `3000` |

**Staging:**

| Servicio | Container Name | Puerto Host | Puerto Interno |
|----------|----------------|-------------|----------------|
| Frontend | `sunix-frontend-staging` | `5666` | `3000` |
| API Gateway | `sunix-api-staging` | `3666` | `3000` |
| Whop Webhooks | `sunix-whop-webhooks-staging` | `3667` | `3000` |
| MetaCopier | `sunix-metacopier-staging` | `3668` | `3000` |
| Notifications | `sunix-notifications-staging` | `3669` | `3000` |
| Admin | `sunix-admin-staging` | `3670` | `3000` |

> **Nota:** Los puertos de producción usan el rango `35XX` y `5555`. Staging usa `36XX` y `5666`.

### 10.10 Separación de Redis

Producción y staging comparten el mismo servidor Redis pero usan diferentes databases:

```env
# Producción (.env)
REDIS_DB=0

# Staging (.env.staging)
REDIS_DB=1
```

Esto permite:
- Colas BullMQ separadas
- Sin interferencia entre entornos
- Fácil limpieza de datos de staging

### 10.11 Variables por Entorno

| Variable | Producción | Staging |
|----------|------------|---------|
| `FRONTEND_URL` | `https://sunix.io` | `https://dev.sunix.io` |
| `API_URL` | `https://api.sunix.io` | `https://dev.api.sunix.io` |
| `NEXTAUTH_URL` | `https://sunix.io` | `https://dev.sunix.io` |
| `WHOP_REDIRECT_SUCCESS_URL` | `https://sunix.io/app/plans/success` | `https://dev.sunix.io/app/plans/success` |
| `WHOP_REDIRECT_CANCEL_URL` | `https://sunix.io/app/plans` | `https://dev.sunix.io/app/plans` |
| `REDIS_DB` | `0` | `1` |
| `LOG_LEVEL` | `log` | `debug` |
| `NODE_ENV` | `production` | `production` |
| `NEXT_PUBLIC_ENVIRONMENT` | - | `staging` |

### 10.12 Comandos de Deploy

```bash
# Producción
docker compose -f docker-compose.yml up -d --build

# Staging
docker compose -f docker-compose.staging.yml up -d --build

# Ver logs producción
docker compose -f docker-compose.yml logs -f

# Ver logs staging
docker compose -f docker-compose.staging.yml logs -f

# Rebuild solo un servicio (producción)
docker compose -f docker-compose.yml up -d --build api-gateway

# Rebuild solo un servicio (staging)
docker compose -f docker-compose.staging.yml up -d --build api-gateway-staging
```

### 10.13 Healthchecks

Todos los servicios incluyen healthchecks para monitoreo y auto-recovery:

```yaml
healthcheck:
  test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 10s
```

**Endpoint de health requerido en cada servicio:**

```typescript
// src/app.controller.ts
@Controller()
export class AppController {
  @Get('health')
  health() {
    return { status: 'ok', timestamp: new Date().toISOString() };
  }
}
```

**Verificar estado de healthchecks:**

```bash
# Ver estado de todos los containers
docker ps --format "table {{.Names}}\t{{.Status}}"

# Ver detalles de health de un container específico
docker inspect --format='{{json .State.Health}}' sunix-api-gateway | jq

# Ver logs de healthcheck
docker inspect sunix-api-gateway | jq '.[0].State.Health.Log'
```

**Estados posibles:**
- `healthy` - El servicio responde correctamente
- `unhealthy` - El servicio no responde (Docker puede reiniciarlo)
- `starting` - El servicio está iniciando (dentro de `start_period`)

---

## 11. Logging

### 11.1 Estrategia de Logging

**Problema común:** Crear un `Logger` custom que compite con `Logger` de NestJS, causando que desarrolladores y agentes usen la clase incorrecta.

**Solución:** Extender `ConsoleLogger` de NestJS. Así se mantiene el patrón estándar `new Logger(ClassName.name)` pero con personalización.

### 11.2 CustomLogger

```typescript
// packages/shared/src/logger/custom-logger.ts

import { ConsoleLogger, LogLevel } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

export class CustomLogger extends ConsoleLogger {
  private configService?: ConfigService;

  private static readonly colors = {
    reset: '\x1b[0m',
    bold: '\x1b[1m',
    log: '\x1b[32m',      // Verde
    error: '\x1b[31m',    // Rojo
    warn: '\x1b[33m',     // Amarillo
    debug: '\x1b[35m',    // Magenta
    verbose: '\x1b[36m',  // Cyan
    yellow: '\x1b[33m',
    green: '\x1b[32m',
    gray: '\x1b[90m',
  };

  constructor(context?: string, configService?: ConfigService) {
    super(context);
    this.configService = configService;
  }

  /**
   * Configura el ConfigService después de que el container DI esté listo.
   */
  setConfigService(configService: ConfigService): void {
    this.configService = configService;
  }

  protected formatPid(pid: number): string {
    return `${CustomLogger.colors.green}[Nest] ${pid}${CustomLogger.colors.reset}`;
  }

  protected formatTimestamp(): string {
    const now = new Date();
    const timestamp = now.toLocaleString('es-CL', {
      day: '2-digit',
      month: '2-digit',
      year: 'numeric',
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit',
      hour12: false,
    });
    return `${CustomLogger.colors.gray}${timestamp}${CustomLogger.colors.reset}`;
  }

  protected formatContext(context: string): string {
    return `${CustomLogger.colors.yellow}[${context}]${CustomLogger.colors.reset}`;
  }

  protected formatLevel(level: string): string {
    const colorMap: Record<string, string> = {
      LOG: CustomLogger.colors.log,
      ERROR: CustomLogger.colors.error,
      WARN: CustomLogger.colors.warn,
      DEBUG: CustomLogger.colors.debug,
      VERBOSE: CustomLogger.colors.verbose,
    };
    const color = colorMap[level] || '';
    return `${color}${level.padEnd(7)}${CustomLogger.colors.reset}`;
  }

  protected printMessages(
    messages: unknown[],
    context?: string,
    logLevel: LogLevel = 'log',
  ): void {
    const pid = process.pid;
    const timestamp = this.formatTimestamp();
    const formattedPid = this.formatPid(pid);
    const formattedLevel = this.formatLevel(logLevel.toUpperCase());
    const formattedContext = context ? this.formatContext(context) : '';

    messages.forEach((message) => {
      const output = `${formattedPid} - ${timestamp}  ${formattedLevel} ${formattedContext} ${message}`;
      
      if (logLevel === 'error') {
        process.stderr.write(output + '\n');
      } else {
        process.stdout.write(output + '\n');
      }
    });
  }

  /**
   * Obtiene los log levels habilitados desde configuración.
   */
  getLogLevels(): LogLevel[] {
    const level = this.configService?.get<string>('LOG_LEVEL', 'log') ?? 'log';
    
    const levels: LogLevel[] = ['error', 'warn', 'log', 'debug', 'verbose'];
    const levelIndex = levels.indexOf(level as LogLevel);
    
    if (levelIndex === -1) {
      return ['error', 'warn', 'log'];
    }
    
    return levels.slice(0, levelIndex + 1);
  }
}
```

### 11.3 Configuración Global

```typescript
// services/api-gateway/src/main.ts

import { NestFactory } from '@nestjs/core';
import { ConfigService } from '@nestjs/config';
import { CustomLogger } from '@sunix/shared';
import { AppModule } from './app.module';

async function bootstrap() {
  // Crear logger temporal sin ConfigService
  const logger = new CustomLogger('Bootstrap');
  
  const app = await NestFactory.create(AppModule, {
    logger,
    bufferLogs: true,
  });

  // Obtener ConfigService y configurar el logger
  const configService = app.get(ConfigService);
  logger.setConfigService(configService);
  
  // Configurar niveles de log
  app.useLogger(logger);
  
  // ... resto de configuración
  
  const port = configService.get('PORT', 3000);
  await app.listen(port);
  
  logger.log(`Service running on port ${port}`);
}
bootstrap();
```

### 11.4 Uso en Servicios

**IMPORTANTE:** Usar SIEMPRE `Logger` de NestJS, NO crear loggers custom por servicio.

```typescript
// ✅ Correcto - Usar Logger de NestJS
import { Injectable, Logger } from '@nestjs/common';

@Injectable()
export class SubscriptionsService {
  private readonly logger = new Logger(SubscriptionsService.name);

  async activate(userId: string, planId: string) {
    this.logger.log(`Activating subscription for user ${userId}`);
    
    try {
      // ... lógica
      this.logger.debug(`Subscription created with plan ${planId}`);
    } catch (error) {
      this.logger.error(`Failed to activate subscription`, error.stack);
      throw error;
    }
  }
}
```

```typescript
// ❌ Incorrecto - NO crear loggers custom
import { Logger } from '../utils/custom-logger';  // NO hacer esto

@Injectable()
export class SubscriptionsService {
  private readonly logger = new Logger('SubscriptionsService');  // Confuso
}
```

### 11.5 Log Levels

| Nivel | Prioridad | Uso |
|-------|-----------|-----|
| `error` | 0 | Errores que requieren atención inmediata |
| `warn` | 1 | Situaciones anómalas pero manejables |
| `log` | 2 | Información importante de flujo normal |
| `debug` | 3 | Información detallada para desarrollo |
| `verbose` | 4 | Información muy detallada (solo dev local) |

**Configuración por entorno:**

```env
# Producción
LOG_LEVEL=log

# Staging
LOG_LEVEL=debug

# Desarrollo local
LOG_LEVEL=verbose
```

### 11.6 Buenas Prácticas

```typescript
// ✅ Incluir contexto útil
this.logger.log(`User ${userId} activated plan ${planId}`);

// ✅ Usar el nivel correcto
this.logger.debug(`Cache hit for key: ${cacheKey}`);
this.logger.warn(`Rate limit approaching for user ${userId}`);
this.logger.error(`Payment failed for user ${userId}`, error.stack);

// ✅ Errores con stack trace
try {
  await this.processPayment(payment);
} catch (error) {
  this.logger.error(`Payment processing failed: ${error.message}`, error.stack);
  throw error;
}

// ❌ No loggear datos sensibles
this.logger.log(`User password: ${password}`);  // NUNCA
this.logger.log(`API Key: ${apiKey}`);          // NUNCA

// ❌ No usar console.log
console.log('Something happened');  // NO usar

// ❌ Logs sin contexto útil
this.logger.log('Error');           // ¿Qué error?
this.logger.log('Done');            // ¿Qué se completó?
```

### 11.7 Formato de Output

```
[Nest] 12345 - 03-03-2026, 14:30:45  LOG     [SubscriptionsService] User usr_123 activated plan STARTER
[Nest] 12345 - 03-03-2026, 14:30:45  DEBUG   [MetaCopierService] Creating account for user usr_123
[Nest] 12345 - 03-03-2026, 14:30:46  ERROR   [PaymentService] Payment failed: Card declined
```

### 11.8 Estructura de Archivos

```
packages/
└── shared/
    └── src/
        └── logger/
            ├── index.ts
            └── custom-logger.ts
```

> **Nota:** `CustomLogger` vive en `@sunix/shared` pero los servicios NUNCA lo importan directamente. Solo se configura una vez en `main.ts` de cada servicio. Los servicios usan `Logger` de `@nestjs/common`.

---

## 12. Testing

### 12.1 Estructura de Tests

```
services/{service}/
├── src/
│   └── modules/
│       └── subscriptions/
│           ├── subscriptions.service.ts
│           └── subscriptions.service.spec.ts    # Unit test junto al archivo
├── test/
│   ├── jest-e2e.json
│   └── subscriptions.e2e-spec.ts                # E2E tests
```

### 12.2 Unit Tests

```typescript
// services/api-gateway/src/modules/subscriptions/subscriptions.service.spec.ts

import { Test, TestingModule } from '@nestjs/testing';
import { SubscriptionsService } from './subscriptions.service';
import { PrismaService } from '@sunix/database';
import { EventBusService } from '@sunix/event-bus';

describe('SubscriptionsService', () => {
  let service: SubscriptionsService;
  let prisma: jest.Mocked<PrismaService>;
  let eventBus: jest.Mocked<EventBusService>;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        SubscriptionsService,
        {
          provide: PrismaService,
          useValue: {
            subscription: {
              create: jest.fn(),
              findUnique: jest.fn(),
            },
          },
        },
        {
          provide: EventBusService,
          useValue: {
            send: jest.fn(),
            emit: jest.fn(),
            publish: jest.fn(),
            broadcast: jest.fn(),
          },
        },
      ],
    }).compile();

    service = module.get<SubscriptionsService>(SubscriptionsService);
    prisma = module.get(PrismaService);
    eventBus = module.get(EventBusService);
  });

  it('should send SubscriptionActivatedEvent on activation', async () => {
    // Arrange
    const mockSubscription = { id: '1', userId: 'user-1', planId: 'STARTER' };
    prisma.subscription.create.mockResolvedValue(mockSubscription);

    // Act
    await service.activate('user-1', 'STARTER');

    // Assert
    expect(eventBus.send).toHaveBeenCalledWith(
      expect.objectContaining({
        subscriptionId: mockSubscription.id,
        planId: 'STARTER',
      }),
    );
  });
});
```

### 12.3 Comandos de Testing

```bash
# Unit tests
pnpm --filter @sunix/api-gateway test

# Watch mode
pnpm --filter @sunix/api-gateway test:watch

# Coverage
pnpm --filter @sunix/api-gateway test:cov

# E2E tests
pnpm --filter @sunix/api-gateway test:e2e
```

---

## 13. Documentación

### 13.1 Swagger/OpenAPI

Cada servicio que expone HTTP debe tener documentación Swagger.

```typescript
// services/api-gateway/src/main.ts

import { NestFactory } from '@nestjs/core';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('v1');

  const config = new DocumentBuilder()
    .setTitle('SUNIX API')
    .setDescription('API principal de SUNIX')
    .setVersion('2.0')
    .addBearerAuth()
    .build();

  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api/docs', app, document);

  await app.listen(4000);
}
bootstrap();
```

### 13.2 Comentarios en Código

**No comentar lo obvio:**

```typescript
// ❌ Incorrecto
// Obtiene el usuario por ID
async getUserById(id: string) {
  return this.prisma.user.findUnique({ where: { id } });
}

// ✅ Correcto - comentar solo lo no obvio
/**
 * Busca usuario incluyendo suscripciones activas.
 * Retorna null si el usuario está INACTIVE (soft-deleted).
 */
async getUserWithSubscriptions(id: string) {
  return this.prisma.user.findFirst({
    where: { id, status: { not: 'INACTIVE' } },
    include: { subscriptions: { where: { status: 'ACTIVE' } } },
  });
}
```

---

## Anexo A: Checklist para Nuevas Features

- [ ] Identificar si los eventos son distribuidos o locales
- [ ] Crear eventos distribuidos en `packages/shared/events/{domain}/` con `@DistributedEvent` o `@BroadcastEvent`
- [ ] Crear eventos locales en `services/{service}/src/events/` o `modules/{domain}/events/` sin decorador
- [ ] Crear listeners en servicios que deben reaccionar
- [ ] Agregar DTOs con validación
- [ ] Documentar endpoints con Swagger
- [ ] Escribir unit tests
- [ ] Actualizar catálogo de eventos en este documento
- [ ] Verificar que no hay dependencias circulares

## Anexo B: Checklist para Nuevo Servicio

- [ ] Crear estructura de carpetas (`src/events/`, `src/listeners/`)
- [ ] Crear `package.json` con dependencias
- [ ] Crear `Dockerfile`
- [ ] Agregar al `docker-compose.yml` y `docker-compose.staging.yml`
- [ ] Configurar `EventBusModule` y `DatabaseModule`
- [ ] Agregar variable `SERVICE_NAME` en configuración
- [ ] Crear listeners para eventos distribuidos relevantes
- [ ] Implementar endpoint `/health`
- [ ] Documentar en este manifiesto