# Sistema Multi-Tenant de Trazabilidad y Control de Entregas en Campo

## Documentación Técnica Completa - Versión Robustecida

---

## 📋 Tabla de Contenidos

1. [Resumen Ejecutivo](#resumen-ejecutivo)
2. [Arquitectura Multi-Tenant](#arquitectura-multi-tenant)
3. [Modelo de Dominio Generalizado](#modelo-de-dominio-generalizado)
4. [Gestión de Usuarios y Roles](#gestión-de-usuarios-y-roles)
5. [Catálogo de Materiales e Inventario](#catálogo-de-materiales-e-inventario)
6. [Evidencia Digital y Optimización](#evidencia-digital-y-optimización)
7. [Seguridad y Autenticación](#seguridad-y-autenticación)
8. [Reportes y Visualización](#reportes-y-visualización)
9. [Stack Técnico](#stack-técnico)
10. [Implementación Offline-First](#implementación-offline-first)
11. [Plan de Implementación](#plan-de-implementación)
12. [Infraestructura y Despliegue](#infraestructura-y-despliegue)

---

## Resumen Ejecutivo

### Visión del Producto

Sistema SaaS multi-tenant para gestión de entregas en campo, diseñado para ser agnóstico del dominio de negocio. Soporta múltiples casos de uso:

- **Construcción Rural**: Entrega de materiales para viviendas
- **Salud Pública**: Distribución de vacunas y medicamentos
- **Brigadas Médicas**: Registro de atención en campo
- **Logística Humanitaria**: Distribución de ayudas
- **Agricultura**: Entrega de insumos y semillas
- **Educación**: Distribución de kits escolares

### Características Universales

Todos estos casos de uso comparten:

| Característica | Por qué importa |
|----------------|-----------------|
| **Actores en campo** | Personal móvil sin internet confiable |
| **Evidencia múltiple** | Fotos, firmas, GPS, timestamps |
| **Alto riesgo de disputa** | Alguien puede negar que recibió |
| **Auditoría obligatoria** | Fondos públicos, regulaciones, compliance |
| **Reportes agregados** | Dashboards para supervisores y directivos |

### Enfoque Arquitectónico

- **Multi-Tenant**: Schema por cliente en PostgreSQL
- **Event Sourcing**: Auditoría inmutable de todas las operaciones
- **CQRS**: Separación de escritura y lectura para performance
- **DDD**: Modelo de dominio flexible y extensible
- **Offline-First**: Operación completa sin conectividad

---

## Arquitectura Multi-Tenant

### Estrategia: Schema per Tenant

**Decisión**: Cada cliente (tenant) tiene su propio schema en la misma base de datos PostgreSQL.

**Ventajas**:
- Aislamiento lógico completo de datos
- Facilita backups por cliente
- Permite personalizaciones por schema
- Balance entre aislamiento y costo (vs DB per tenant)

**Estructura de Base de Datos**:
```sql
-- Database: field_delivery_system

-- Schema público (shared)
CREATE SCHEMA public;

-- Tablas compartidas entre todos los tenants
CREATE TABLE public.tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL UNIQUE,
  schema_name VARCHAR(63) NOT NULL UNIQUE,
  display_name VARCHAR(255) NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'active', -- active, suspended, deleted
  settings JSONB NOT NULL DEFAULT '{}',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE public.tenant_subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES public.tenants(id),
  plan VARCHAR(100) NOT NULL, -- basic, professional, enterprise
  max_users INTEGER,
  max_monthly_deliveries INTEGER,
  features JSONB NOT NULL DEFAULT '{}',
  starts_at TIMESTAMPTZ NOT NULL,
  ends_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Schema por tenant (ejemplo: tenant_acme)
CREATE SCHEMA tenant_acme;

-- Cada schema tiene estas tablas (Event Store + Projections)
CREATE TABLE tenant_acme.events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  aggregate_id UUID NOT NULL,
  aggregate_type VARCHAR(255) NOT NULL,
  event_type VARCHAR(255) NOT NULL,
  data JSONB NOT NULL,
  metadata JSONB NOT NULL,
  version INTEGER NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT unique_version UNIQUE (aggregate_id, version)
);

CREATE INDEX idx_events_aggregate_id ON tenant_acme.events(aggregate_id);
CREATE INDEX idx_events_type ON tenant_acme.events(event_type);
CREATE INDEX idx_events_created_at ON tenant_acme.events(created_at);
```

### Tenant Resolution Middleware

**Flujo de Request**:
```
Mobile/Web Client
    ↓
    Headers: { "X-Tenant-ID": "acme" }
    ↓
Backend API
    ↓
Tenant Resolution Middleware
    ↓
Set PostgreSQL search_path = tenant_acme
    ↓
Event Store / Query Handler
```

**Implementación**:
```typescript
// backend/src/middleware/tenantResolver.ts
import { Request, Response, NextFunction } from 'express';

interface TenantRequest extends Request {
  tenant?: {
    id: string;
    schemaName: string;
    settings: Record<string, any>;
  };
}

export async function resolveTenant(
  req: TenantRequest,
  res: Response,
  next: NextFunction
): Promise<void> {
  const tenantId = req.headers['x-tenant-id'] as string;

  if (!tenantId) {
    return res.status(400).json({
      error: 'Missing X-Tenant-ID header',
    });
  }

  // Buscar tenant en schema público
  const tenant = await db.query(
    `SELECT id, schema_name, display_name, settings, status 
     FROM public.tenants 
     WHERE name = $1 AND status = 'active'`,
    [tenantId]
  );

  if (!tenant.rows[0]) {
    return res.status(404).json({
      error: 'Tenant not found or inactive',
    });
  }

  // Adjuntar tenant info al request
  req.tenant = {
    id: tenant.rows[0].id,
    schemaName: tenant.rows[0].schema_name,
    settings: tenant.rows[0].settings,
  };

  // Configurar search_path para este request
  await db.query(`SET search_path = ${tenant.rows[0].schema_name}, public`);

  next();
}

// Uso en rutas
app.use('/api', resolveTenant);
app.post('/api/commands', async (req: TenantRequest, res) => {
  // Aquí ya tenemos req.tenant disponible
  // Todas las queries irán al schema correcto automáticamente
});
```

### Provisioning de Nuevos Tenants
```typescript
// backend/src/services/TenantProvisioningService.ts
export class TenantProvisioningService {
  async createTenant(params: {
    name: string;
    displayName: string;
    adminEmail: string;
    plan: string;
  }): Promise<Tenant> {
    const schemaName = `tenant_${params.name.toLowerCase().replace(/[^a-z0-9]/g, '_')}`;

    await db.transaction(async (trx) => {
      // 1. Crear registro en public.tenants
      const tenant = await trx.query(
        `INSERT INTO public.tenants (name, schema_name, display_name)
         VALUES ($1, $2, $3)
         RETURNING *`,
        [params.name, schemaName, params.displayName]
      );

      // 2. Crear schema
      await trx.query(`CREATE SCHEMA ${schemaName}`);

      // 3. Ejecutar migrations en el nuevo schema
      await this.runMigrations(schemaName);

      // 4. Crear usuario administrador
      await this.createAdminUser(schemaName, params.adminEmail);

      // 5. Crear configuración inicial
      await this.seedInitialData(schemaName);

      return tenant.rows[0];
    });
  }

  private async runMigrations(schemaName: string): Promise<void> {
    await db.query(`SET search_path = ${schemaName}`);

    // Events table
    await db.query(`
      CREATE TABLE events (
        id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        aggregate_id UUID NOT NULL,
        aggregate_type VARCHAR(255) NOT NULL,
        event_type VARCHAR(255) NOT NULL,
        data JSONB NOT NULL,
        metadata JSONB NOT NULL,
        version INTEGER NOT NULL,
        created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
        CONSTRAINT unique_version UNIQUE (aggregate_id, version)
      )
    `);

    // Users table
    await db.query(`
      CREATE TABLE users (
        id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        email VARCHAR(255) NOT NULL UNIQUE,
        password_hash VARCHAR(255) NOT NULL,
        full_name VARCHAR(255) NOT NULL,
        role VARCHAR(100) NOT NULL,
        status VARCHAR(50) NOT NULL DEFAULT 'active',
        created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
        updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
      )
    `);

    // Projections...
    await db.query(`
      CREATE TABLE delivery_read_model (
        id UUID PRIMARY KEY,
        delivery_number VARCHAR(100) NOT NULL UNIQUE,
        project_id UUID NOT NULL,
        project_name VARCHAR(255) NOT NULL,
        recipient_id UUID NOT NULL,
        recipient_name VARCHAR(255) NOT NULL,
        status VARCHAR(50) NOT NULL,
        items JSONB NOT NULL,
        evidence JSONB NOT NULL,
        assigned_to UUID,
        created_at TIMESTAMPTZ NOT NULL,
        finalized_at TIMESTAMPTZ,
        updated_at TIMESTAMPTZ NOT NULL
      )
    `);

    // Más tablas...
  }
}
```

---

## Modelo de Dominio Generalizado

### Entidades Core (Domain Agnostic)

#### 1. Project (Proyecto/Campaña/Programa)
```typescript
// shared/src/domain/entities/Project.ts
export interface Project {
  id: string;
  code: string; // Código único alfanumérico
  name: string;
  description: string;
  type: ProjectType; // 'construction' | 'health' | 'humanitarian' | 'agriculture' | 'education' | 'custom'
  status: ProjectStatus; // 'planning' | 'active' | 'on_hold' | 'completed' | 'cancelled'
  
  // Estructura de fases/etapas
  phases: ProjectPhase[];
  
  // Ubicación
  location: {
    region: string;
    locality: string;
    coordinates?: GeoCoordinate;
    boundaryPolygon?: GeoCoordinate[]; // Para validar que entregas estén dentro del área
  };
  
  // Configuración específica del proyecto
  settings: {
    requirePhotos: number; // Cantidad de fotos obligatorias (configurable)
    requireSignatures: boolean;
    requireGPS: boolean;
    allowOfflineMode: boolean;
    photoWatermark: boolean;
    maxDeliveryRadius: number; // km desde ubicación del proyecto
  };
  
  // Temporal
  startDate: Date;
  endDate?: Date;
  
  // Auditoría
  createdBy: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface ProjectPhase {
  id: string;
  name: string;
  description: string;
  sequence: number;
  status: 'pending' | 'active' | 'completed';
  startDate?: Date;
  endDate?: Date;
}

export type ProjectType = 
  | 'construction'
  | 'health'
  | 'humanitarian'
  | 'agriculture'
  | 'education'
  | 'custom';

export type ProjectStatus = 
  | 'planning'
  | 'active'
  | 'on_hold'
  | 'completed'
  | 'cancelled';
```

#### 2. Recipient (Beneficiario/Receptor)
```typescript
// shared/src/domain/entities/Recipient.ts
export interface Recipient {
  id: string;
  
  // Identificación
  identificationNumber: string; // Cédula, ID nacional, etc.
  identificationType: string; // 'national_id' | 'passport' | 'tax_id' | 'custom'
  
  // Información personal
  fullName: string;
  dateOfBirth?: Date;
  gender?: 'male' | 'female' | 'other' | 'prefer_not_to_say';
  
  // Contacto
  contact: ContactInformation;
  
  // Contexto del proyecto
  associatedProjects: string[]; // IDs de proyectos
  category?: string; // Categoría específica del proyecto (ej: 'vulnerable', 'priority', etc.)
  
  // Metadata adicional (flexible por tipo de proyecto)
  customFields: Record<string, any>;
  
  // Auditoría
  createdBy: string;
  createdAt: Date;
  updatedAt: Date;
}

// Estructura separada para datos de contacto
export interface ContactInformation {
  primaryPhone?: string;
  secondaryPhone?: string;
  email?: string;
  address: Address;
}

export interface Address {
  street?: string;
  houseNumber?: string;
  neighborhood?: string;
  city: string;
  region: string;
  postalCode?: string;
  country: string;
  coordinates?: GeoCoordinate;
  additionalInfo?: string; // "Al lado de la escuela", etc.
}

export interface GeoCoordinate {
  latitude: number;
  longitude: number;
  accuracy?: number; // metros
}
```

#### 3. Material (Insumo/Producto/Recurso)
```typescript
// shared/src/domain/entities/Material.ts
export interface Material {
  id: string;
  code: string; // Código SKU o interno
  name: string;
  description: string;
  category: string; // 'construction' | 'medical' | 'food' | 'educational' | 'agricultural' | 'custom'
  
  // Unidades de medida
  unit: MeasurementUnit;
  
  // Control de lotes
  trackByBatch: boolean;
  trackBySerial: boolean;
  
  // Metadata adicional
  specifications: Record<string, any>; // Peso, dimensiones, componentes, etc.
  
  // Estado
  status: 'active' | 'discontinued' | 'restricted';
  
  // Auditoría
  createdAt: Date;
  updatedAt: Date;
}

export type MeasurementUnit = 
  | 'unit'        // unidades
  | 'kg'          // kilogramos
  | 'g'           // gramos
  | 'lb'          // libras
  | 'l'           // litros
  | 'ml'          // mililitros
  | 'm'           // metros
  | 'cm'          // centímetros
  | 'm2'          // metros cuadrados
  | 'm3'          // metros cúbicos
  | 'dozen'       // docenas
  | 'box'         // cajas
  | 'pack'        // paquetes
  | 'custom';     // personalizado

export interface MaterialBatch {
  id: string;
  materialId: string;
  batchNumber: string;
  serialNumber?: string;
  manufacturingDate?: Date;
  expirationDate?: Date;
  supplier?: string;
  quantity: number;
  status: 'available' | 'allocated' | 'depleted' | 'expired';
}
```

#### 4. Delivery (Entrega - Agregado Principal)
```typescript
// shared/src/domain/aggregates/DeliveryAggregate.ts
export interface DeliveryState {
  id: string;
  deliveryNumber: string; // Número correlativo único
  
  // Contexto
  projectId: string;
  projectPhaseId?: string;
  
  // Actores (todos son usuarios del sistema)
  recipientId: string;
  assignedToId: string; // Operador de campo asignado
  deliveredById?: string; // Quien realmente entregó (puede ser diferente)
  reviewedById?: string; // Supervisor que revisó
  
  // Items entregados
  items: DeliveryItem[];
  
  // Estado
  status: DeliveryStatus;
  
  // Evidencia
  evidence: DeliveryEvidence;
  
  // Observaciones
  notes?: string;
  
  // Temporal
  scheduledAt?: Date;
  startedAt?: Date;
  finalizedAt?: Date;
  
  // Versión (para control de concurrencia)
  version: number;
}

export interface DeliveryItem {
  materialId: string;
  materialName: string;
  quantity: number;
  unit: MeasurementUnit;
  batchId?: string;
  batchNumber?: string;
  serialNumbers?: string[]; // Para items serializados
}

export type DeliveryStatus = 
  | 'scheduled'        // Programada, aún no iniciada
  | 'in_progress'      // En proceso de registro
  | 'pending_review'   // Completada por operador, pendiente revisión supervisor
  | 'completed'        // Finalizada y aprobada
  | 'rejected'         // Rechazada por supervisor
  | 'cancelled';       // Cancelada

export interface DeliveryEvidence {
  photos: PhotoEvidence[];
  signatures: SignatureEvidence[];
  geolocation?: GeolocationEvidence;
  timestamp: Date;
}

export interface PhotoEvidence {
  id: string;
  url: string;
  thumbnailUrl: string;
  type: 'general' | 'detail' | 'recipient' | 'custom';
  watermarked: boolean;
  metadata: {
    capturedAt: Date;
    coordinates?: GeoCoordinate;
    fileSize: number; // bytes
    dimensions: { width: number; height: number };
  };
}

export interface SignatureEvidence {
  id: string;
  role: 'deliverer' | 'recipient' | 'reviewer';
  signatureDataUrl: string; // SVG path data o PNG base64
  signedBy: string; // User ID
  signedAt: Date;
}

export interface GeolocationEvidence {
  coordinates: GeoCoordinate;
  capturedAt: Date;
  withinProjectBoundary: boolean;
  distanceFromProject?: number; // km
}
```

### Comandos (Commands)
```typescript
// shared/src/domain/commands/DeliveryCommands.ts

export interface ScheduleDeliveryCommand {
  type: 'ScheduleDeliveryCommand';
  aggregateId: string;
  payload: {
    projectId: string;
    projectPhaseId?: string;
    recipientId: string;
    assignedToId: string;
    items: Array<{
      materialId: string;
      quantity: number;
      batchId?: string;
    }>;
    scheduledAt?: Date;
  };
  metadata: CommandMetadata;
}

export interface StartDeliveryCommand {
  type: 'StartDeliveryCommand';
  aggregateId: string;
  payload: {
    deliveredById: string; // Quien realmente está entregando
    startLocation?: GeoCoordinate;
  };
  metadata: CommandMetadata;
}

export interface CapturePhotoEvidenceCommand {
  type: 'CapturePhotoEvidenceCommand';
  aggregateId: string;
  payload: {
    photoUrl: string; // Ya subida a S3
    photoType: 'general' | 'detail' | 'recipient' | 'custom';
    capturedAt: Date;
    coordinates?: GeoCoordinate;
  };
  metadata: CommandMetadata;
}

export interface CaptureSignatureCommand {
  type: 'CaptureSignatureCommand';
  aggregateId: string;
  payload: {
    role: 'deliverer' | 'recipient';
    signatureDataUrl: string; // SVG path o PNG base64
    signedBy: string; // User ID
  };
  metadata: CommandMetadata;
}

export interface RecordGeolocationCommand {
  type: 'RecordGeolocationCommand';
  aggregateId: string;
  payload: {
    coordinates: GeoCoordinate;
  };
  metadata: CommandMetadata;
}

export interface CompleteDeliveryCommand {
  type: 'CompleteDeliveryCommand';
  aggregateId: string;
  payload: {
    notes?: string;
    finalLocation?: GeoCoordinate;
  };
  metadata: CommandMetadata;
}

export interface ReviewDeliveryCommand {
  type: 'ReviewDeliveryCommand';
  aggregateId: string;
  payload: {
    reviewedById: string;
    approved: boolean;
    reviewNotes?: string;
  };
  metadata: CommandMetadata;
}

export interface CancelDeliveryCommand {
  type: 'CancelDeliveryCommand';
  aggregateId: string;
  payload: {
    reason: string;
    cancelledBy: string;
  };
  metadata: CommandMetadata;
}

// Metadata común para todos los comandos
export interface CommandMetadata {
  timestamp: Date;
  userId: string;
  deviceId?: string;
  tenantId: string;
  correlationId?: string;
}
```

### Eventos (Events)
```typescript
// shared/src/domain/events/DeliveryEvents.ts

export interface DeliveryScheduledEvent {
  type: 'DeliveryScheduledEvent';
  aggregateId: string;
  data: {
    deliveryNumber: string;
    projectId: string;
    projectPhaseId?: string;
    recipientId: string;
    assignedToId: string;
    items: DeliveryItem[];
    scheduledAt?: Date;
  };
  metadata: EventMetadata;
}

export interface DeliveryStartedEvent {
  type: 'DeliveryStartedEvent';
  aggregateId: string;
  data: {
    deliveredById: string;
    startedAt: Date;
    startLocation?: GeoCoordinate;
  };
  metadata: EventMetadata;
}

export interface PhotoEvidenceCapturedEvent {
  type: 'PhotoEvidenceCapturedEvent';
  aggregateId: string;
  data: {
    photoId: string;
    photoUrl: string;
    photoType: string;
    capturedAt: Date;
    coordinates?: GeoCoordinate;
  };
  metadata: EventMetadata;
}

export interface SignatureCapturedEvent {
  type: 'SignatureCapturedEvent';
  aggregateId: string;
  data: {
    signatureId: string;
    role: 'deliverer' | 'recipient';
    signatureUrl: string;
    signedBy: string;
    signedAt: Date;
  };
  metadata: EventMetadata;
}

export interface GeolocationRecordedEvent {
  type: 'GeolocationRecordedEvent';
  aggregateId: string;
  data: {
    coordinates: GeoCoordinate;
    recordedAt: Date;
    withinProjectBoundary: boolean;
    distanceFromProject?: number;
  };
  metadata: EventMetadata;
}

export interface GeographicAnomalyDetectedEvent {
  type: 'GeographicAnomalyDetectedEvent';
  aggregateId: string;
  data: {
    recordedCoordinates: GeoCoordinate;
    expectedCoordinates: GeoCoordinate;
    distance: number; // km
    threshold: number; // km
  };
  metadata: EventMetadata;
}

export interface DeliveryCompletedEvent {
  type: 'DeliveryCompletedEvent';
  aggregateId: string;
  data: {
    completedAt: Date;
    notes?: string;
    finalLocation?: GeoCoordinate;
    durationMinutes: number;
  };
  metadata: EventMetadata;
}

export interface DeliveryReviewedEvent {
  type: 'DeliveryReviewedEvent';
  aggregateId: string;
  data: {
    reviewedById: string;
    reviewedAt: Date;
    approved: boolean;
    reviewNotes?: string;
  };
  metadata: EventMetadata;
}

export interface DeliveryCancelledEvent {
  type: 'DeliveryCancelledEvent';
  aggregateId: string;
  data: {
    cancelledAt: Date;
    cancelledBy: string;
    reason: string;
  };
  metadata: EventMetadata;
}

export interface EventMetadata {
  version: number;
  timestamp: Date;
  userId: string;
  correlationId?: string;
}
```

### Invariantes del Dominio (Reglas de Negocio)
```typescript
// backend/src/domain/aggregates/DeliveryAggregate.ts
export class DeliveryAggregate {
  private state: DeliveryState;
  private uncommittedEvents: DomainEvent[] = [];

  // Invariante: No se puede completar sin evidencia suficiente
  handleCompleteDelivery(command: CompleteDeliveryCommand): void {
    this.ensureDeliveryInProgress();
    
    const requiredPhotos = this.getRequiredPhotosCount();
    const actualPhotos = this.state.evidence.photos.length;
    
    if (actualPhotos < requiredPhotos) {
      throw new InvariantViolationError(
        `Delivery requires ${requiredPhotos} photos, but only ${actualPhotos} were captured`
      );
    }
    
    if (this.projectRequiresSignatures()) {
      const hasDelivererSignature = this.state.evidence.signatures.some(
        s => s.role === 'deliverer'
      );
      const hasRecipientSignature = this.state.evidence.signatures.some(
        s => s.role === 'recipient'
      );
      
      if (!hasDelivererSignature || !hasRecipientSignature) {
        throw new InvariantViolationError(
          'Delivery requires both deliverer and recipient signatures'
        );
      }
    }
    
    if (this.projectRequiresGPS() && !this.state.evidence.geolocation) {
      throw new InvariantViolationError(
        'Delivery requires geolocation evidence'
      );
    }
    
    // Emitir evento
    this.apply(new DeliveryCompletedEvent({
      aggregateId: this.state.id,
      data: {
        completedAt: new Date(),
        notes: command.payload.notes,
        finalLocation: command.payload.finalLocation,
        durationMinutes: this.calculateDuration(),
      },
      metadata: {
        version: this.state.version + 1,
        timestamp: new Date(),
        userId: command.metadata.userId,
      },
    }));
  }

  // Invariante: No se puede capturar más fotos de las configuradas
  handleCapturePhoto(command: CapturePhotoEvidenceCommand): void {
    this.ensureDeliveryInProgress();
    
    const maxPhotos = this.getRequiredPhotosCount();
    const currentPhotos = this.state.evidence.photos.length;
    
    if (currentPhotos >= maxPhotos) {
      throw new InvariantViolationError(
        `Maximum of ${maxPhotos} photos allowed for this delivery`
      );
    }
    
    // Emitir evento...
  }

  private getRequiredPhotosCount(): number {
    // Obtener configuración del proyecto desde estado o contexto
    return this.projectSettings.requirePhotos || 2;
  }

  private projectRequiresSignatures(): boolean {
    return this.projectSettings.requireSignatures !== false;
  }

  private projectRequiresGPS(): boolean {
    return this.projectSettings.requireGPS !== false;
  }
}
```

---

## Gestión de Usuarios y Roles

### Modelo de Usuarios
```typescript
// shared/src/domain/entities/User.ts
export interface User {
  id: string;
  email: string;
  fullName: string;
  
  // Identificación
  identificationNumber?: string;
  identificationType?: string;
  
  // Contacto
  contact: ContactInformation;
  
  // Rol y permisos
  role: UserRole;
  permissions: Permission[];
  
  // Estado
  status: 'active' | 'inactive' | 'suspended';
  
  // Metadata
  lastLoginAt?: Date;
  createdAt: Date;
  updatedAt: Date;
}

export interface UserRole {
  id: string;
  name: RoleName;
  displayName: string;
  description: string;
  permissions: Permission[];
}

export type RoleName = 
  | 'field_operator'   // Operador de campo
  | 'supervisor'       // Supervisor
  | 'administrator'    // Administrador
  | 'custom';          // Rol personalizado

export interface Permission {
  resource: ResourceType;
  actions: Action[];
  conditions?: PermissionCondition[];
}

export type ResourceType = 
  | 'delivery'
  | 'material'
  | 'project'
  | 'recipient'
  | 'user'
  | 'report';

export type Action = 
  | 'create'
  | 'read'
  | 'update'
  | 'delete'
  | 'approve'
  | 'export';

export interface PermissionCondition {
  field: string;
  operator: 'equals' | 'in' | 'contains';
  value: any;
}
```

### Roles Predefinidos
```typescript
// backend/src/domain/roles/DefaultRoles.ts
export const DEFAULT_ROLES: UserRole[] = [
  {
    id: 'role-field-operator',
    name: 'field_operator',
    displayName: 'Field Operator',
    description: 'Operador de campo que registra entregas',
    permissions: [
      {
        resource: 'delivery',
        actions: ['create', 'read', 'update'],
        conditions: [
          { field: 'assignedToId', operator: 'equals', value: '$userId' }
        ]
      },
      {
        resource: 'material',
        actions: ['read']
      },
      {
        resource: 'recipient',
        actions: ['read']
      },
      {
        resource: 'project',
        actions: ['read']
      }
    ]
  },
  {
    id: 'role-supervisor',
    name: 'supervisor',
    displayName: 'Supervisor',
    description: 'Supervisor que revisa y aprueba entregas',
    permissions: [
      {
        resource: 'delivery',
        actions: ['create', 'read', 'update', 'approve']
      },
      {
        resource: 'material',
        actions: ['read']
      },
      {
        resource: 'recipient',
        actions: ['create', 'read', 'update']
      },
      {
        resource: 'project',
        actions: ['read']
      },
      {
        resource: 'report',
        actions: ['read', 'export']
      },
      {
        resource: 'user',
        actions: ['read'],
        conditions: [
          { field: 'role', operator: 'equals', value: 'field_operator' }
        ]
      }
    ]
  },
  {
    id: 'role-administrator',
    name: 'administrator',
    displayName: 'Administrator',
    description: 'Administrador con acceso completo',
    permissions: [
      {
        resource: 'delivery',
        actions: ['create', 'read', 'update', 'delete', 'approve']
      },
      {
        resource: 'material',
        actions: ['create', 'read', 'update', 'delete']
      },
      {
        resource: 'recipient',
        actions: ['create', 'read', 'update', 'delete']
      },
      {
        resource: 'project',
        actions: ['create', 'read', 'update', 'delete']
      },
      {
        resource: 'report',
        actions: ['read', 'export']
      },
      {
        resource: 'user',
        actions: ['create', 'read', 'update', 'delete']
      }
    ]
  }
];
```

### Middleware de Autorización
```typescript
// backend/src/middleware/authorization.ts
import { TenantRequest } from './tenantResolver';

export function requirePermission(
  resource: ResourceType,
  action: Action
) {
  return async (req: TenantRequest, res: Response, next: NextFunction) => {
    const user = req.user; // Del JWT
    
    if (!user) {
      return res.status(401).json({ error: 'Unauthorized' });
    }

    const hasPermission = await checkPermission(
      user.id,
      user.role,
      resource,
      action,
      req.body // Para evaluar conditions
    );

    if (!hasPermission) {
      return res.status(403).json({
        error: 'Forbidden',
        message: `User does not have permission to ${action} ${resource}`
      });
    }

    next();
  };
}

async function checkPermission(
  userId: string,
  userRole: UserRole,
  resource: ResourceType,
  action: Action,
  context: any
): Promise<boolean> {
  const permission = userRole.permissions.find(
    p => p.resource === resource && p.actions.includes(action)
  );

  if (!permission) {
    return false;
  }

  // Evaluar condiciones si existen
  if (permission.conditions) {
    for (const condition of permission.conditions) {
      const contextValue = context[condition.field];
      const expectedValue = condition.value === '$userId' 
        ? userId 
        : condition.value;

      switch (condition.operator) {
        case 'equals':
          if (contextValue !== expectedValue) return false;
          break;
        case 'in':
          if (!expectedValue.includes(contextValue)) return false;
          break;
        case 'contains':
          if (!contextValue.includes(expectedValue)) return false;
          break;
      }
    }
  }

  return true;
}

// Uso en rutas
app.post(
  '/api/deliveries',
  requireAuth,
  requirePermission('delivery', 'create'),
  async (req, res) => {
    // Handler...
  }
);
```

### Auditoría de Acceso
```typescript
// Schema por tenant
CREATE TABLE user_activity_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  action VARCHAR(100) NOT NULL, -- 'login', 'logout', 'create_delivery', 'approve_delivery', etc.
  resource_type VARCHAR(100),
  resource_id UUID,
  ip_address INET,
  user_agent TEXT,
  metadata JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_user_activity_user_id ON user_activity_log(user_id);
CREATE INDEX idx_user_activity_created_at ON user_activity_log(created_at);

// Middleware de logging
export function logActivity(action: string) {
  return async (req: TenantRequest, res: Response, next: NextFunction) => {
    const userId = req.user?.id;
    
    if (userId) {
      await db.query(
        `INSERT INTO user_activity_log (user_id, action, ip_address, user_agent, metadata)
         VALUES ($1, $2, $3, $4, $5)`,
        [
          userId,
          action,
          req.ip,
          req.headers['user-agent'],
          JSON.stringify({
            method: req.method,
            path: req.path,
            query: req.query,
          })
        ]
      );
    }
    
    next();
  };
}

// Uso
app.post(
  '/api/commands',
  requireAuth,
  logActivity('submit_command'),
  async (req, res) => {
    // Handler...
  }
);
```

---

## Catálogo de Materiales e Inventario

### Gestión de Catálogo con Event Sourcing

El catálogo de materiales también se maneja con Event Sourcing para mantener historial completo de cambios.
```typescript
// Agregado de Catálogo
export interface MaterialCatalogState {
  materials: Map<string, Material>;
  version: number;
}

// Comandos
export interface ImportMaterialsFromExcelCommand {
  type: 'ImportMaterialsFromExcelCommand';
  payload: {
    fileUrl: string; // Excel ya subido a S3
    importedBy: string;
    overwriteExisting: boolean; // false = solo actualizar, true = reemplazar
  };
  metadata: CommandMetadata;
}

export interface CreateMaterialCommand {
  type: 'CreateMaterialCommand';
  payload: {
    code: string;
    name: string;
    description: string;
    category: string;
    unit: MeasurementUnit;
    trackByBatch: boolean;
    trackBySerial: boolean;
    specifications: Record<string, any>;
  };
  metadata: CommandMetadata;
}

export interface UpdateMaterialCommand {
  type: 'UpdateMaterialCommand';
  materialId: string;
  payload: {
    name?: string;
    description?: string;
    status?: string;
    specifications?: Record<string, any>;
  };
  metadata: CommandMetadata;
}

export interface CreateBatchCommand {
  type: 'CreateBatchCommand';
  payload: {
    materialId: string;
    batchNumber: string;
    serialNumber?: string;
    quantity: number;
    manufacturingDate?: Date;
    expirationDate?: Date;
    supplier?: string;
  };
  metadata: CommandMetadata;
}

// Eventos
export interface MaterialsImportedEvent {
  type: 'MaterialsImportedEvent';
  data: {
    importId: string;
    fileUrl: string;
    importedBy: string;
    materialsCreated: number;
    materialsUpdated: number;
    errors: Array<{ row: number; error: string }>;
    importedAt: Date;
  };
  metadata: EventMetadata;
}

export interface MaterialCreatedEvent {
  type: 'MaterialCreatedEvent';
  data: {
    materialId: string;
    code: string;
    name: string;
    description: string;
    category: string;
    unit: MeasurementUnit;
    trackByBatch: boolean;
    trackBySerial: boolean;
  };
  metadata: EventMetadata;
}

export interface MaterialUpdatedEvent {
  type: 'MaterialUpdatedEvent';
  data: {
    materialId: string;
    changes: Record<string, { from: any; to: any }>;
    updatedBy: string;
    updatedAt: Date;
  };
  metadata: EventMetadata;
}

export interface BatchCreatedEvent {
  type: 'BatchCreatedEvent';
  data: {
    batchId: string;
    materialId: string;
    batchNumber: string;
    serialNumber?: string;
    quantity: number;
    manufacturingDate?: Date;
    expirationDate?: Date;
  };
  metadata: EventMetadata;
}
```

### Formato de Excel para Importación
```typescript
// backend/src/services/MaterialImportService.ts
export interface MaterialExcelRow {
  // Columnas obligatorias
  code: string;              // Código SKU/interno
  name: string;              // Nombre del material
  description: string;       // Descripción
  category: string;          // Categoría
  unit: MeasurementUnit;     // Unidad de medida
  
  // Columnas opcionales
  trackByBatch?: 'yes' | 'no';
  trackBySerial?: 'yes' | 'no';
  
  // Control de lotes (si trackByBatch = 'yes')
  batchNumber?: string;
  serialNumber?: string;
  manufacturingDate?: string; // YYYY-MM-DD
  expirationDate?: string;    // YYYY-MM-DD
  
  // Inventario inicial
  initialQuantity?: number;
  supplier?: string;
  
  // Especificaciones adicionales (columnas dinámicas)
  weight?: string;
  dimensions?: string;
  color?: string;
  brand?: string;
  model?: string;
  [key: string]: any; // Permite columnas adicionales
}

export class MaterialImportService {
  async importFromExcel(
    fileUrl: string,
    tenantId: string,
    importedBy: string,
    overwriteExisting: boolean = false
  ): Promise<ImportResult> {
    // 1. Descargar Excel desde S3
    const fileBuffer = await this.downloadFile(fileUrl);
    
    // 2. Parsear con XLSX
    const workbook = XLSX.read(fileBuffer, { type: 'buffer' });
    const worksheet = workbook.Sheets[workbook.SheetNames[0]];
    const rows: MaterialExcelRow[] = XLSX.utils.sheet_to_json(worksheet);
    
    const results = {
      created: 0,
      updated: 0,
      errors: [] as Array<{ row: number; error: string }>
    };
    
    // 3. Procesar cada fila
    for (let i = 0; i < rows.length; i++) {
      const row = rows[i];
      
      try {
        // Validar fila
        this.validateRow(row, i + 2); // +2 porque Excel empieza en 1 y tiene header
        
        // Verificar si material ya existe
        const existing = await this.findMaterialByCode(row.code, tenantId);
        
        if (existing) {
          if (overwriteExisting) {
            // Actualizar
            await this.updateMaterial(existing.id, row, importedBy);
            results.updated++;
          } else {
            // Solo actualizar ciertos campos permitidos
            await this.updateMaterialPartial(existing.id, row, importedBy);
            results.updated++;
          }
        } else {
          // Crear nuevo
          await this.createMaterial(row, tenantId, importedBy);
          results.created++;
        }
        
        // Si tiene info de lote, crear batch
        if (row.batchNumber) {
          await this.createBatch(row, tenantId);
        }
        
      } catch (error) {
        results.errors.push({
          row: i + 2,
          error: error.message
        });
      }
    }
    
    // 4. Emitir evento de importación
    await this.eventStore.append({
      type: 'MaterialsImportedEvent',
      aggregateId: `import-${Date.now()}`,
      data: {
        importId: `import-${Date.now()}`,
        fileUrl,
        importedBy,
        materialsCreated: results.created,
        materialsUpdated: results.updated,
        errors: results.errors,
        importedAt: new Date()
      },
      metadata: {
        version: 1,
        timestamp: new Date(),
        userId: importedBy
      }
    });
    
    return results;
  }

  private validateRow(row: MaterialExcelRow, rowNumber: number): void {
    const required = ['code', 'name', 'category', 'unit'];
    
    for (const field of required) {
      if (!row[field]) {
        throw new Error(`Missing required field: ${field} at row ${rowNumber}`);
      }
    }
    
    // Validar unidad de medida
    const validUnits: MeasurementUnit[] = [
      'unit', 'kg', 'g', 'lb', 'l', 'ml', 'm', 'cm', 'm2', 'm3',
      'dozen', 'box', 'pack', 'custom'
    ];
    
    if (!validUnits.includes(row.unit)) {
      throw new Error(`Invalid unit: ${row.unit} at row ${rowNumber}`);
    }
    
    // Validar fechas si existen
    if (row.manufacturingDate && !this.isValidDate(row.manufacturingDate)) {
      throw new Error(`Invalid manufacturing date at row ${rowNumber}`);
    }
    
    if (row.expirationDate && !this.isValidDate(row.expirationDate)) {
      throw new Error(`Invalid expiration date at row ${rowNumber}`);
    }
  }
}
```

### Proyección de Inventario
```sql
-- Read model para inventario
CREATE TABLE inventory_read_model (
  id UUID PRIMARY KEY,
  material_id UUID NOT NULL,
  material_code VARCHAR(100) NOT NULL,
  material_name VARCHAR(255) NOT NULL,
  unit VARCHAR(50) NOT NULL,
  
  -- Stock
  total_quantity DECIMAL(15,3) NOT NULL DEFAULT 0,
  allocated_quantity DECIMAL(15,3) NOT NULL DEFAULT 0,
  available_quantity DECIMAL(15,3) NOT NULL DEFAULT 0,
  
  -- Lotes activos
  active_batches INTEGER NOT NULL DEFAULT 0,
  expiring_soon_batches INTEGER NOT NULL DEFAULT 0, -- Expiran en < 30 días
  
  -- Metadata
  last_updated_at TIMESTAMPTZ NOT NULL,
  
  UNIQUE(material_id)
);

CREATE INDEX idx_inventory_material_code ON inventory_read_model(material_code);
CREATE INDEX idx_inventory_available ON inventory_read_model(available_quantity);
```

---

## Evidencia Digital y Optimización

### Gestión de Fotografías

#### Compresión y Optimización

**Recomendación**: Usar Sharp (Node.js) para compresión en backend y react-native-image-resizer en móvil.
```typescript
// mobile/src/services/PhotoService.ts
import ImageResizer from 'react-native-image-resizer';
import { launchCamera } from 'react-native-image-picker';

export class PhotoService {
  async captureAndOptimizePhoto(
    type: 'general' | 'detail' | 'recipient'
  ): Promise<OptimizedPhoto> {
    // 1. Capturar foto
    const result = await launchCamera({
      mediaType: 'photo',
      quality: 0.9, // Calidad inicial alta
      includeBase64: false,
      includeExtra: true, // Para EXIF con GPS
    });

    if (result.didCancel || !result.assets?.[0]) {
      throw new Error('Photo capture cancelled');
    }

    const photo = result.assets[0];

    // 2. Redimensionar y comprimir
    const optimized = await ImageResizer.createResizedImage(
      photo.uri,
      1920, // Max width (recomendado para evidencia)
      1080, // Max height
      'JPEG',
      80, // Calidad 80% (balance entre tamaño y claridad)
      0, // Rotación
      null, // Output path
      true // Keep metadata (EXIF con GPS)
    );

    // 3. Generar thumbnail para lista
    const thumbnail = await ImageResizer.createResizedImage(
      photo.uri,
      400,
      300,
      'JPEG',
      60,
      0
    );

    return {
      fullImage: {
        uri: optimized.uri,
        width: optimized.width,
        height: optimized.height,
        size: optimized.size, // ~200-500 KB típico
      },
      thumbnail: {
        uri: thumbnail.uri,
        width: thumbnail.width,
        height: thumbnail.height,
        size: thumbnail.size, // ~20-50 KB típico
      },
      metadata: {
        capturedAt: new Date(),
        coordinates: photo.exif?.GPSLatitude && photo.exif?.GPSLongitude
          ? {
              latitude: this.exifToDecimal(photo.exif.GPSLatitude, photo.exif.GPSLatitudeRef),
              longitude: this.exifToDecimal(photo.exif.GPSLongitude, photo.exif.GPSLongitudeRef),
            }
          : undefined,
      },
    };
  }

  private exifToDecimal(dms: number[], ref: string): number {
    const decimal = dms[0] + dms[1] / 60 + dms[2] / 3600;
    return (ref === 'S' || ref === 'W') ? -decimal : decimal;
  }
}
```

#### Marca de Agua (Watermark)

**Implementación en Backend**:
```typescript
// backend/src/services/WatermarkService.ts
import sharp from 'sharp';
import { format } from 'date-fns';

export class WatermarkService {
  async addWatermark(
    imageBuffer: Buffer,
    metadata: {
      deliveryNumber: string;
      capturedAt: Date;
      coordinates?: GeoCoordinate;
      capturedBy: string;
    }
  ): Promise<Buffer> {
    // 1. Preparar texto de marca de agua
    const watermarkText = this.buildWatermarkText(metadata);

    // 2. Crear imagen SVG con el texto
    const svgWatermark = `
      <svg width="600" height="100">
        <style>
          .text {
            font-family: Arial, sans-serif;
            font-size: 14px;
            fill: white;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
          }
        </style>
        <text x="10" y="20" class="text">${watermarkText.line1}</text>
        <text x="10" y="40" class="text">${watermarkText.line2}</text>
        <text x="10" y="60" class="text">${watermarkText.line3}</text>
        <text x="10" y="80" class="text">${watermarkText.line4}</text>
      </svg>
    `;

    // 3. Aplicar watermark con Sharp
    const watermarked = await sharp(imageBuffer)
      .composite([
        {
          input: Buffer.from(svgWatermark),
          gravity: 'southwest', // Esquina inferior izquierda
          blend: 'over'
        }
      ])
      .jpeg({ quality: 85 })
      .toBuffer();

    return watermarked;
  }

  private buildWatermarkText(metadata: any) {
    return {
      line1: `Delivery: ${metadata.deliveryNumber}`,
      line2: `Date: ${format(metadata.capturedAt, 'yyyy-MM-dd HH:mm:ss')}`,
      line3: metadata.coordinates
        ? `GPS: ${metadata.coordinates.latitude.toFixed(6)}, ${metadata.coordinates.longitude.toFixed(6)}`
        : 'GPS: Not available',
      line4: `By: ${metadata.capturedBy}`,
    };
  }
}
```

**Flujo Completo**:
```
Móvil captura foto
    ↓
Redimensiona a 1920x1080, 80% quality (~300KB)
    ↓
Upload a S3 (foto original SIN watermark)
    ↓
Backend recibe comando CapturePhotoEvidence
    ↓
Descarga foto de S3
    ↓
Aplica watermark con metadata
    ↓
Sube versión con watermark a S3
    ↓
Guarda URLs (original + watermarked) en evento
```

**Beneficios**:
- Original sin marca de agua se conserva para análisis forense
- Versión con marca de agua se usa para reportes/disputas
- Marca de agua incluye info inmutable del evento

### Gestión de Firmas Digitales

#### Formato Recomendado: SVG Path

**Razón**: SVG es vectorial, escalable, y muy liviano (~2-5 KB por firma).
```typescript
// mobile/src/components/SignatureCapture.tsx
import Signature, { SignatureViewRef } from 'react-native-signature-canvas';

export function SignatureCapture({ onSigned }: Props) {
  const ref = useRef<SignatureViewRef>(null);

  const handleOK = (signature: string) => {
    // signature es un SVG path como: "M 10 10 L 100 100 ..."
    onSigned({
      signatureData: signature,
      format: 'svg-path',
      capturedAt: new Date(),
    });
  };

  return (
    <Signature
      ref={ref}
      onOK={handleOK}
      descriptionText="Sign above"
      clearText="Clear"
      confirmText="Confirm"
      webStyle={`.m-signature-pad { border: 1px solid #000; }`}
    />
  );
}
```

#### Almacenamiento de Firmas

**Opción 1: Almacenar SVG directamente en evento** (Recomendado)
```typescript
export interface SignatureCapturedEvent {
  type: 'SignatureCapturedEvent';
  aggregateId: string;
  data: {
    signatureId: string;
    role: 'deliverer' | 'recipient';
    
    // SVG path guardado directamente
    signatureSvgPath: string; // "M 10 10 L 100 100 ..."
    
    signedBy: string;
    signedAt: Date;
  };
  metadata: EventMetadata;
}
```

**Ventajas**:
- Tamaño muy pequeño (~2-5 KB)
- No requiere S3 para firmas
- Fácil de renderizar en frontend

**Opción 2: Convertir SVG a PNG y subir a S3** (Para casos con muchas firmas)
```typescript
// backend/src/services/SignatureService.ts
import { createCanvas } from 'canvas';
import { parseSVG, makeAbsolute } from 'svg-path-parser';

export class SignatureService {
  async svgPathToPng(svgPath: string): Promise<Buffer> {
    const canvas = createCanvas(400, 200);
    const ctx = canvas.getContext('2d');
    
    // Fondo transparente
    ctx.clearRect(0, 0, 400, 200);
    
    // Parsear SVG path y dibujar
    const path = new Path2D(svgPath);
    ctx.strokeStyle = '#000';
    ctx.lineWidth = 2;
    ctx.stroke(path);
    
    return canvas.toBuffer('image/png');
  }
  
  async uploadSignature(
    svgPath: string,
    signatureId: string
  ): Promise<string> {
    const pngBuffer = await this.svgPathToPng(svgPath);
    
    const key = `signatures/${signatureId}.png`;
    await s3.upload({
      Bucket: process.env.S3_BUCKET,
      Key: key,
      Body: pngBuffer,
      ContentType: 'image/png',
      ServerSideEncryption: 'AES256', // Encriptar firmas en reposo
    }).promise();
    
    return `s3://${process.env.S3_BUCKET}/${key}`;
  }
}
```

**Recomendación Final**: 
- **Usar SVG path directamente** para la mayoría de casos (más eficiente)
- **Convertir a PNG solo si** se requiere imprimir reportes con firmas en alta calidad

---

## Seguridad y Autenticación

### Autenticación con Usuario y Contraseña
```typescript
// backend/src/services/AuthService.ts
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';

export class AuthService {
  async login(
    tenantId: string,
    email: string,
    password: string,
    ipAddress: string,
    userAgent: string
  ): Promise<LoginResult> {
    // 1. Buscar usuario en schema del tenant
    await db.query(`SET search_path = ${tenantId}, public`);
    
    const user = await db.query(
      `SELECT id, email, password_hash, full_name, role, status
       FROM users
       WHERE email = $1`,
      [email]
    );

    if (!user.rows[0]) {
      throw new UnauthorizedError('Invalid credentials');
    }

    const userData = user.rows[0];

    // 2. Verificar status
    if (userData.status !== 'active') {
      throw new UnauthorizedError('User account is inactive');
    }

    // 3. Verificar contraseña
    const isValidPassword = await bcrypt.compare(password, userData.password_hash);

    if (!isValidPassword) {
      // Log intento fallido
      await this.logFailedLogin(userData.id, ipAddress, userAgent);
      throw new UnauthorizedError('Invalid credentials');
    }

    // 4. Generar JWT
    const token = this.generateToken({
      userId: userData.id,
      email: userData.email,
      role: userData.role,
      tenantId,
    });

    // 5. Registrar login exitoso
    await this.logSuccessfulLogin(userData.id, ipAddress, userAgent);

    // 6. Actualizar last_login_at
    await db.query(
      `UPDATE users SET last_login_at = NOW() WHERE id = $1`,
      [userData.id]
    );

    return {
      token,
      user: {
        id: userData.id,
        email: userData.email,
        fullName: userData.full_name,
        role: userData.role,
      },
    };
  }

  private generateToken(payload: JwtPayload): string {
    const expiresIn = process.env.NODE_ENV === 'development'
      ? process.env.JWT_EXPIRY_DEV || '30d' // 30 días para desarrollo
      : process.env.JWT_EXPIRY_PROD || '7d'; // 7 días para producción

    return jwt.sign(
      payload,
      process.env.JWT_SECRET!,
      {
        expiresIn,
        issuer: 'field-delivery-system',
        audience: payload.tenantId,
      }
    );
  }

  private async logSuccessfulLogin(
    userId: string,
    ipAddress: string,
    userAgent: string
  ): Promise<void> {
    await db.query(
      `INSERT INTO user_activity_log (user_id, action, ip_address, user_agent)
       VALUES ($1, 'login_success', $2, $3)`,
      [userId, ipAddress, userAgent]
    );
  }

  private async logFailedLogin(
    userId: string,
    ipAddress: string,
    userAgent: string
  ): Promise<void> {
    await db.query(
      `INSERT INTO user_activity_log (user_id, action, ip_address, user_agent, metadata)
       VALUES ($1, 'login_failed', $2, $3, $4)`,
      [userId, ipAddress, userAgent, JSON.stringify({ reason: 'invalid_password' })]
    );
  }
}
```

### Configuración de JWT
```typescript
// .env.development
JWT_SECRET=dev_secret_key_change_in_production
JWT_EXPIRY_DEV=30d  # 30 días para pruebas

// .env.production
JWT_SECRET=<strong_random_secret>
JWT_EXPIRY_PROD=7d  # 7 días para producción
```

**Recomendación de Expiración**:
- **Desarrollo**: 30 días (para no tener que re-autenticar constantemente)
- **Producción**: 7 días (balance entre seguridad y UX)
- **Refresh Tokens** (futuro): 90 días con rotación

### Middleware de Autenticación
```typescript
// backend/src/middleware/authentication.ts
export async function requireAuth(
  req: TenantRequest,
  res: Response,
  next: NextFunction
): Promise<void> {
  const authHeader = req.headers.authorization;

  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing or invalid authorization header' });
  }

  const token = authHeader.substring(7);

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as JwtPayload;

    // Verificar que el token sea para el tenant correcto
    if (decoded.tenantId !== req.tenant?.id) {
      return res.status(401).json({ error: 'Token tenant mismatch' });
    }

    // Cargar info completa del usuario
    const user = await db.query(
      `SELECT id, email, full_name, role, status FROM users WHERE id = $1`,
      [decoded.userId]
    );

    if (!user.rows[0] || user.rows[0].status !== 'active') {
      return res.status(401).json({ error: 'User not found or inactive' });
    }

    req.user = {
      id: user.rows[0].id,
      email: user.rows[0].email,
      fullName: user.rows[0].full_name,
      role: user.rows[0].role,
    };

    next();
  } catch (error) {
    if (error instanceof jwt.TokenExpiredError) {
      return res.status(401).json({ error: 'Token expired' });
    } else if (error instanceof jwt.JsonWebTokenError) {
      return res.status(401).json({ error: 'Invalid token' });
    }

    return res.status(500).json({ error: 'Authentication error' });
  }
}
```

---

## Reportes y Visualización

### Exportación a Excel
```typescript
// backend/src/services/ReportService.ts
import ExcelJS from 'exceljs';

export class ReportService {
  async generateDeliveryReport(
    filters: ReportFilters,
    format: 'excel' | 'pdf'
  ): Promise<Buffer> {
    // 1. Query data from read model
    const deliveries = await this.queryDeliveries(filters);

    if (format === 'excel') {
      return this.generateExcel(deliveries);
    } else {
      return this.generatePDF(deliveries);
    }
  }

  private async generateExcel(deliveries: DeliveryReportRow[]): Promise<Buffer> {
    const workbook = new ExcelJS.Workbook();
    const worksheet = workbook.addWorksheet('Deliveries');

    // Definir columnas
    worksheet.columns = [
      { header: 'Delivery Number', key: 'deliveryNumber', width: 20 },
      { header: 'Project', key: 'projectName', width: 30 },
      { header: 'Recipient', key: 'recipientName', width: 30 },
      { header: 'Status', key: 'status', width: 15 },
      { header: 'Items', key: 'itemsSummary', width: 40 },
      { header: 'Delivered By', key: 'deliveredBy', width: 25 },
      { header: 'Date', key: 'finalizedAt', width: 20 },
      { header: 'Location', key: 'location', width: 30 },
    ];

    // Estilo del header
    worksheet.getRow(1).font = { bold: true };
    worksheet.getRow(1).fill = {
      type: 'pattern',
      pattern: 'solid',
      fgColor: { argb: 'FF4472C4' }
    };

    // Agregar datos
    deliveries.forEach(delivery => {
      worksheet.addRow({
        deliveryNumber: delivery.deliveryNumber,
        projectName: delivery.projectName,
        recipientName: delivery.recipientName,
        status: delivery.status,
        itemsSummary: delivery.items.map(i => `${i.quantity} ${i.unit} ${i.materialName}`).join(', '),
        deliveredBy: delivery.deliveredByName,
        finalizedAt: delivery.finalizedAt ? format(delivery.finalizedAt, 'yyyy-MM-dd HH:mm') : '',
        location: delivery.geolocation 
          ? `${delivery.geolocation.latitude.toFixed(6)}, ${delivery.geolocation.longitude.toFixed(6)}`
          : 'N/A',
      });
    });

    // Auto-filtros
    worksheet.autoFilter = {
      from: 'A1',
      to: `H1`,
    };

    // Generar buffer
    return await workbook.xlsx.writeBuffer() as Buffer;
  }
}

// API Endpoint
app.get(
  '/api/reports/deliveries',
  requireAuth,
  requirePermission('report', 'export'),
  async (req: TenantRequest, res) => {
    const filters: ReportFilters = {
      projectId: req.query.projectId as string,
      startDate: req.query.startDate ? new Date(req.query.startDate as string) : undefined,
      endDate: req.query.endDate ? new Date(req.query.endDate as string) : undefined,
      status: req.query.status as DeliveryStatus,
    };

    const format = req.query.format === 'pdf' ? 'pdf' : 'excel';

    const reportBuffer = await reportService.generateDeliveryReport(filters, format);

    const filename = `deliveries_${format(new Date(), 'yyyyMMdd_HHmmss')}.${format === 'excel' ? 'xlsx' : 'pdf'}`;

    res.setHeader('Content-Type', format === 'excel' 
      ? 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
      : 'application/pdf'
    );
    res.setHeader('Content-Disposition', `attachment; filename="${filename}"`);
    res.send(reportBuffer);
  }
);
```

### Exportación a PDF
```typescript
import PDFDocument from 'pdfkit';

private async generatePDF(deliveries: DeliveryReportRow[]): Promise<Buffer> {
  return new Promise((resolve, reject) => {
    const doc = new PDFDocument({ size: 'A4', margin: 50 });
    const chunks: Buffer[] = [];

    doc.on('data', chunk => chunks.push(chunk));
    doc.on('end', () => resolve(Buffer.concat(chunks)));
    doc.on('error', reject);

    // Header
    doc.fontSize(20).text('Delivery Report', { align: 'center' });
    doc.moveDown();
    doc.fontSize(10).text(`Generated: ${format(new Date(), 'yyyy-MM-dd HH:mm')}`, { align: 'right' });
    doc.moveDown();

    // Table header
    const tableTop = 150;
    doc.fontSize(10).font('Helvetica-Bold');
    doc.text('Delivery #', 50, tableTop);
    doc.text('Project', 150, tableTop);
    doc.text('Recipient', 300, tableTop);
    doc.text('Status', 450, tableTop);

    // Table rows
    doc.font('Helvetica');
    let y = tableTop + 20;

    deliveries.forEach(delivery => {
      if (y > 700) { // Nueva página si llegamos al final
        doc.addPage();
        y = 50;
      }

      doc.text(delivery.deliveryNumber, 50, y, { width: 90 });
      doc.text(delivery.projectName, 150, y, { width: 140 });
      doc.text(delivery.recipientName, 300, y, { width: 140 });
      doc.text(delivery.status, 450, y);

      y += 20;
    });

    // Footer
    const pageCount = doc.bufferedPageRange().count;
    for (let i = 0; i < pageCount; i++) {
      doc.switchToPage(i);
      doc.fontSize(8).text(
        `Page ${i + 1} of ${pageCount}`,
        50,
        doc.page.height - 50,
        { align: 'center' }
      );
    }

    doc.end();
  });
}
```

### Visualización de Mapas

**Frontend con React + Leaflet** (panel web):
```typescript
// frontend/src/components/DeliveryMap.tsx
import { MapContainer, TileLayer, Marker, Popup, Circle } from 'react-leaflet';
import { Icon } from 'leaflet';

const deliveryIcon = new Icon({
  iconUrl: '/markers/delivery-marker.png',
  iconSize: [25, 41],
  iconAnchor: [12, 41]
});

export function DeliveryMap({ deliveries, project }: Props) {
  return (
    <MapContainer
      center={[project.location.coordinates.latitude, project.location.coordinates.longitude]}
      zoom={13}
      style={{ height: '600px', width: '100%' }}
    >
      <TileLayer
        url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
        attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
      />

      {/* Proyecto (centro) */}
      {project.location.coordinates && (
        <>
          <Marker
            position={[
              project.location.coordinates.latitude,
              project.location.coordinates.longitude
            ]}
          >
            <Popup>
              <strong>{project.name}</strong><br />
              Project Center
            </Popup>
          </Marker>
          
          {/* Radio del proyecto */}
          <Circle
            center={[
              project.location.coordinates.latitude,
              project.location.coordinates.longitude
            ]}
            radius={project.settings.maxDeliveryRadius * 1000} // km a metros
            pathOptions={{ color: 'blue', fillColor: 'blue', fillOpacity: 0.1 }}
          />
        </>
      )}

      {/* Entregas */}
      {deliveries.map(delivery => (
        delivery.evidence.geolocation && (
          <Marker
            key={delivery.id}
            position={[
              delivery.evidence.geolocation.coordinates.latitude,
              delivery.evidence.geolocation.coordinates.longitude
            ]}
            icon={deliveryIcon}
          >
            <Popup>
              <strong>{delivery.deliveryNumber}</strong><br />
              Recipient: {delivery.recipientName}<br />
              Status: {delivery.status}<br />
              Date: {format(delivery.finalizedAt!, 'yyyy-MM-dd HH:mm')}
            </Popup>
          </Marker>
        )
      ))}
    </MapContainer>
  );
}
```

**Mobile con React Native Maps**:
```typescript
// mobile/src/screens/DeliveryMapScreen.tsx
import MapView, { Marker, Circle, PROVIDER_GOOGLE } from 'react-native-maps';

export function DeliveryMapScreen({ route }: Props) {
  const { deliveries, project } = route.params;

  return (
    <MapView
      provider={PROVIDER_GOOGLE}
      style={styles.map}
      initialRegion={{
        latitude: project.location.coordinates.latitude,
        longitude: project.location.coordinates.longitude,
        latitudeDelta: 0.05,
        longitudeDelta: 0.05,
      }}
    >
      {/* Project boundary */}
      <Circle
        center={{
          latitude: project.location.coordinates.latitude,
          longitude: project.location.coordinates.longitude,
        }}
        radius={project.settings.maxDeliveryRadius * 1000}
        strokeColor="rgba(0,112,255,0.5)"
        fillColor="rgba(0,112,255,0.1)"
      />

      {/* Deliveries */}
      {deliveries.map(delivery => (
        delivery.evidence.geolocation && (
          <Marker
            key={delivery.id}
            coordinate={{
              latitude: delivery.evidence.geolocation.coordinates.latitude,
              longitude: delivery.evidence.geolocation.coordinates.longitude,
            }}
            title={delivery.deliveryNumber}
            description={delivery.recipientName}
          />
        )
      ))}
    </MapView>
  );
}
```

---

## Manejo de Errores en Sincronización

### Clasificación de Errores
```typescript
// shared/src/errors/SyncErrors.ts
export class CommandSyncError extends Error {
  constructor(
    message: string,
    public readonly type: ErrorType,
    public readonly commandId: string,
    public readonly retryable: boolean
  ) {
    super(message);
    this.name = 'CommandSyncError';
  }
}

export type ErrorType =
  | 'network'           // Error de red (reintentable)
  | 'server'            // Error 500 del servidor (reintentable)
  | 'invariant'         // Violación de regla de negocio (NO reintentable)
  | 'validation'        // Datos inválidos (NO reintentable)
  | 'authentication'    // Token expirado (requiere re-login)
  | 'authorization';    // Sin permisos (NO reintentable)
```

### Estrategia de Reintentos
```typescript
// mobile/src/services/SyncService.ts (continuación)
async syncCommand(command: PendingCommand): Promise<SyncResult> {
  const maxRetries = 5;
  let lastError: Error | null = null;

  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      const response = await fetch(`${this.apiUrl}/api/commands`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${await this.getAuthToken()}`,
          'X-Tenant-ID': await this.getTenantId(),
        },
        body: command.commandJson,
        timeout: 30000, // 30 segundos
      });

      if (response.ok) {
        // ✅ Éxito
        return { status: 'success', commandId: command.id };
      }

      // Clasificar error según status code
      const errorBody = await response.json().catch(() => ({}));

      switch (response.status) {
        case 400: // Validación
          throw new CommandSyncError(
            errorBody.message || 'Invalid command data',
            'validation',
            command.id,
            false // NO reintentable
          );

        case 401: // No autenticado
          throw new CommandSyncError(
            'Authentication required',
            'authentication',
            command.id,
            false // Requiere re-login
          );

        case 403: // No autorizado
          throw new CommandSyncError(
            errorBody.message || 'Insufficient permissions',
            'authorization',
            command.id,
            false // NO reintentable
          );

        case 409: // Conflicto (violación de invariante)
          throw new CommandSyncError(
            errorBody.message || 'Business rule violation',
            'invariant',
            command.id,
            false // NO reintentable
          );

        case 500: // Error del servidor
        case 502:
        case 503:
          throw new CommandSyncError(
            'Server error',
            'server',
            command.id,
            true // Reintentable
          );

        default:
          throw new CommandSyncError(
            `Unexpected status: ${response.status}`,
            'server',
            command.id,
            true
          );
      }
    } catch (error) {
      lastError = error;

      if (error instanceof CommandSyncError) {
        if (!error.retryable) {
          // Error NO reintentable, fallar inmediatamente
          return { status: 'failed', error };
        }

        // Error reintentable, continuar con reintentos
        if (attempt < maxRetries - 1) {
          const delay = Math.min(1000 * Math.pow(2, attempt), 30000); // Exponencial hasta 30s
          await this.sleep(delay);
          continue;
        }
      } else if (error.name === 'AbortError' || error.message.includes('network')) {
        // Error de red, reintentar
        if (attempt < maxRetries - 1) {
          const delay = Math.min(1000 * Math.pow(2, attempt), 30000);
          await this.sleep(delay);
          continue;
        }
      }

      // Llegamos al máximo de reintentos
      break;
    }
  }

  // Falló después de todos los reintentos
  return {
    status: 'failed',
    error: lastError || new Error('Max retries exceeded'),
  };
}
```

### Notificación al Usuario
```typescript
// mobile/src/services/NotificationService.ts
export class NotificationService {
  async notifySyncError(error: CommandSyncError): Promise<void> {
    let title: string;
    let message: string;
    let actionable: boolean = false;

    switch (error.type) {
      case 'invariant':
        title = 'Delivery Validation Error';
        message = error.message;
        actionable = true; // Usuario puede corregir
        break;

      case 'validation':
        title = 'Invalid Data';
        message = 'Please check the delivery information and try again.';
        actionable = true;
        break;

      case 'authentication':
        title = 'Session Expired';
        message = 'Please log in again to continue.';
        actionable = true; // Usuario debe re-autenticarse
        break;

      case 'authorization':
        title = 'Permission Denied';
        message = 'You do not have permission to perform this action.';
        actionable = false;
        break;

      case 'network':
      case 'server':
        title = 'Sync Failed';
        message = 'The delivery will be retried automatically when connection is restored.';
        actionable = false; // Se reintentará automáticamente
        break;
    }

    // Mostrar notificación local
    await Notifications.scheduleNotificationAsync({
      content: {
        title,
        body: message,
        data: { commandId: error.commandId, errorType: error.type },
      },
      trigger: null, // Inmediato
    });

    // Si es actionable, también mostrar alert
    if (actionable) {
      Alert.alert(title, message, [
        { text: 'View Details', onPress: () => this.navigateToErrorDetails(error.commandId) },
        { text: 'OK', style: 'cancel' },
      ]);
    }
  }
}
```

### Logging de Errores en Backend
```sql
-- Tabla para logs de errores de aplicación
CREATE TABLE application_error_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  error_type VARCHAR(100) NOT NULL,
  error_message TEXT NOT NULL,
  stack_trace TEXT,
  
  -- Contexto
  command_type VARCHAR(255),
  command_data JSONB,
  user_id UUID,
  aggregate_id UUID,
  
  -- Request info
  ip_address INET,
  user_agent TEXT,
  request_id VARCHAR(100),
  
  -- Metadata
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_error_log_type ON application_error_log(error_type);
CREATE INDEX idx_error_log_created_at ON application_error_log(created_at);
CREATE INDEX idx_error_log_user_id ON application_error_log(user_id);
```
```typescript
// backend/src/middleware/errorHandler.ts
export function errorHandler(
  error: Error,
  req: TenantRequest,
  res: Response,
  next: NextFunction
): void {
  // Log del error
  logger.error('Request error', {
    error: error.message,
    stack: error.stack,
    path: req.path,
    method: req.method,
    userId: req.user?.id,
  });

  // Guardar en DB para análisis
  db.query(
    `INSERT INTO application_error_log 
     (error_type, error_message, stack_trace, command_data, user_id, ip_address, user_agent)
     VALUES ($1, $2, $3, $4, $5, $6, $7)`,
    [
      error.name,
      error.message,
      error.stack,
      JSON.stringify(req.body),
      req.user?.id,
      req.ip,
      req.headers['user-agent'],
    ]
  ).catch(err => logger.error('Failed to log error to DB', err));

  // Responder al cliente
  if (error instanceof InvariantViolationError) {
    res.status(409).json({
      error: 'Business rule violation',
      message: error.message,
    });
  } else if (error instanceof ValidationError) {
    res.status(400).json({
      error: 'Validation error',
      message: error.message,
      details: error.details,
    });
  } else {
    res.status(500).json({
      error: 'Internal server error',
      message: process.env.NODE_ENV === 'development' 
        ? error.message 
        : 'An unexpected error occurred',
    });
  }
}

app.use(errorHandler);
```

---

## Plan de Implementación Actualizado

### Fase 1: Fundamentos Multi-Tenant y Dominio (3 semanas)

**Semana 1: Infraestructura Multi-Tenant**
- Setup de monorepo con Turborepo
- Configuración de PostgreSQL con schema público + schemas por tenant
- Implementación de tenant provisioning service
- Middleware de tenant resolution
- Tests de aislamiento entre tenants

**Semana 2: Modelo de Dominio Core**
- Definir entidades en `@proyecto/shared`: Project, Recipient, Material, Delivery
- Implementar ContactInformation y Address como estructuras separadas
- Crear comandos y eventos para DeliveryAggregate
- Implementar invariantes básicas del dominio
- Tests unitarios extensivos

**Semana 3: Sistema de Usuarios y Roles**
- Tabla de usuarios con roles
- Implementación de roles predefinidos (field_operator, supervisor, admin)
- Sistema de permisos basado en recursos y acciones
- Middleware de autorización
- Auditoría de acceso (user_activity_log)

### Fase 2: Catálogo y Backend API (3 semanas)

**Semana 4: Gestión de Catálogo con ES**
- Agregado de MaterialCatalog con Event Sourcing
- Comandos y eventos para CRUD de materiales
- Importación de Excel con validación
- Control de lotes y números de serie
- Proyección de inventario en tiempo real

**Semana 5: API REST y Proyecciones**
- Endpoints de comandos con validación Zod
- Inline projections con Emmett (delivery_read_model, inventory_status)
- Async projections (audit_log)
- Error handling centralizado
- Logging de errores de aplicación

**Semana 6: Autenticación y Seguridad**
- Login con usuario/contraseña + bcrypt
- Generación de JWT con expiración configurable
- Refresh tokens (opcional)
- Rate limiting
- HTTPS/TLS configuration

### Fase 3: Aplicación Móvil Offline-First (4 semanas)

**Semana 7: Setup Mobile**
- Inicializar React Native con Expo
- Configurar TypeScript compartido con backend
- SQLite con schema local (pending_commands, materials_cache)
- Navigation structure (React Navigation)

**Semana 8: UI del Flujo de Entrega**
- Pantalla de listado de proyectos y entregas asignadas
- Formulario de inicio de entrega (selección de beneficiario, materiales)
- Captura de fotos con optimización (1920x1080, 80% quality)
- Generación de thumbnails
- Componente de captura de firmas (SVG path)

**Semana 9: Evidencia Digital**
- Upload de fotos a S3 con URLs firmadas
- Aplicación de watermark en backend
- Almacenamiento de firmas (SVG path en evento)
- Captura de GPS con accuracy validation
- Detección de anomalías geográficas

**Semana 10: Sincronización**
- Command queue en SQLite
- Sync service con background fetch
- Clasificación de errores (network, invariant, validation)
- Estrategia de reintentos exponenciales
- Notificaciones de errores al usuario

### Fase 4: Panel Web Administrativo (3 semanas)

**Semana 11: Dashboard y Listados**
- Setup de React + Vite
- Dashboard con métricas clave
- Listado de entregas con filtros y búsqueda
- Vista de detalle de entrega (timeline de eventos)
- Responsive design para móvil

**Semana 12: Gestión de Catálogo**
- Formulario de carga de Excel
- Preview de datos antes de importar
- CRUD manual de materiales
- Gestión de lotes
- Historial de cambios (Event Sourcing)

**Semana 13: Reportes y Mapas**
- Generación de reportes en Excel
- Generación de reportes en PDF
- Mapa de entregas con Leaflet
- Filtros avanzados (fecha, proyecto, estado)
- Exportación masiva

### Fase 5: Integración y Testing (2 semanas)

**Semana 14: End-to-End Testing**
- Flujo completo: móvil offline → sync → panel web
- Tests de carga con K6 (100 comandos/seg)
- Validación de invariantes con datos reales
- Testing de multi-tenancy
- Performance profiling

**Semana 15: UAT y Refinamiento**
- Pruebas con 5 usuarios piloto en campo
- Feedback UX/UI
- Corrección de bugs
- Optimización de queries lentos
- Documentación de usuario

### Fase 6: Producción (1 semana)

**Semana 16: Deploy y Monitoreo**
- Deploy a staging
- Configuración de Datadog/New Relic
- Deploy a producción (canary)
- Capacitación de administradores
- Soporte post-lanzamiento

**Total: 16 semanas (4 meses)**

---

## Stack Técnico Final

| Capa | Tecnología | Justificación |
|------|------------|---------------|
| **Backend Runtime** | Node.js 20 + TypeScript 5 | Performance, ecosistema maduro, type safety |
| **Framework API** | Fastify | Más rápido que Express, soporte nativo TypeScript |
| **Event Store** | Emmett + PostgreSQL 16 | JSONB optimizado, ACID, inline projections |
| **ORM/Query Builder** | Kysely | Type-safe SQL, mejor que TypeORM para ES |
| **Validación** | Zod | Runtime validation, integración con TypeScript |
| **Autenticación** | JWT + bcrypt | Stateless, seguro, estándar de la industria |
| **File Storage** | AWS S3 / Google Cloud Storage | Escalable, durable, cost-effective |
| **Mobile Framework** | React Native (Expo) | Cross-platform, shared types con backend |
| **Mobile Storage** | expo-sqlite | Persistencia offline confiable |
| **Mobile Navigation** | React Navigation 6 | Estándar de facto para RN |
| **Image Processing** | Sharp (backend), react-native-image-resizer (mobile) | Performance óptimo |
| **Maps** | Leaflet (web), React Native Maps (mobile) | Open source, flexible |
| **Reporting** | ExcelJS, PDFKit | Generación programática de reportes |
| **Frontend Web** | React 18 + Vite | Rápido, modern dev experience |
| **State Management** | TanStack Query (React Query) | Server state management óptimo para CQRS |
| **UI Components** | shadcn/ui + Tailwind CSS | Componentes accesibles, customizables |
| **Monorepo** | Turborepo | Fast builds, shared code |
| **Testing** | Jest + React Testing Library | Standard, excelente ecosystem |
| **CI/CD** | GitHub Actions | Integración nativa, free tier generoso |
| **Infrastructure** | Docker + AWS ECS / Google Cloud Run | Containerized, auto-scaling |
| **Monitoring** | Datadog / New Relic + Sentry | APM completo, error tracking |

---

## Infraestructura y Despliegue

### Arquitectura Cloud
```
┌─────────────────────────────────────────────────────────┐
│                    Mobile Clients                       │
│  (iOS/Android apps en campo con offline mode)           │
└─────────────────────────────────────────────────────────┘
                          ↓ HTTPS/TLS 1.3
┌─────────────────────────────────────────────────────────┐
│                  CloudFront CDN                         │
│  (Cache de assets estáticos, fotos)                     │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              Application Load Balancer                  │
│  (SSL termination, routing)                             │
└─────────────────────────────────────────────────────────┘
                          ↓
        ┌─────────────────┴─────────────────┐
        ↓                                   ↓
┌──────────────────┐              ┌──────────────────┐
│  Backend API     │              │  Backend API     │
│  (ECS Task 1)    │              │  (ECS Task 2)    │
│  - Tenant routing│              │  - Event Store   │
│  - Command API   │              │  - Projections   │
│  - Auth          │              │  - Reports       │
└──────────────────┘              └──────────────────┘
        ↓                                   ↓
        └─────────────────┬─────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│         PostgreSQL RDS Multi-AZ (Primary)               │
│  - Schema público (tenants, subscriptions)              │
│  - Schema por tenant (events, projections, users)       │
│  - Automated backups, PITR enabled                      │
└─────────────────────────────────────────────────────────┘
        │                          │
        │                          ↓
        │              ┌──────────────────────────┐
        │              │  Read Replica (Opcional) │
        │              │  (Para reportes pesados) │
        │              └──────────────────────────┘
        ↓
┌─────────────────────────────────────────────────────────┐
│                    S3 Buckets                           │
│  - photos/ (fotos originales y con watermark)           │
│  - signatures/ (opcional, si se almacenan como PNG)     │
│  - imports/ (archivos Excel subidos)                    │
│  - exports/ (reportes generados)                        │
│  - backups/ (dumps de PostgreSQL)                       │
│  Lifecycle: Glacier después de 90 días                  │
└─────────────────────────────────────────────────────────┘
```

### Docker Configuration
```dockerfile
# backend/Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY packages/shared/package.json ./packages/shared/

COPY packages/backend/package.json ./packages/backend/

#Install dependencies
RUN npm ci
Copy source
COPY packages/shared ./packages/shared
COPY packages/backend ./packages/backend
COPY turbo.json ./
Build
RUN npm run build
Production image
FROM node:20-alpine
WORKDIR /app
Copy built artifacts
COPY --from=builder /app/packages/backend/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
Non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001
USER nodejs
EXPOSE 3000
CMD ["node", "dist/index.js"]

### Configuración de Ambientes
```yaml
# .env.development
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/field_delivery_dev

# JWT
JWT_SECRET=dev_secret_change_me
JWT_EXPIRY_DEV=30d
JWT_EXPIRY_PROD=7d

# AWS
AWS_REGION=us-east-1
AWS_S3_BUCKET=field-delivery-dev
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=xxx

# Logging
LOG_LEVEL=debug

---

# .env.production
NODE_ENV=production
PORT=3000

# Database (RDS)
DATABASE_URL=postgresql://user:pass@rds-instance.amazonaws.com:5432/field_delivery_prod

# JWT
JWT_SECRET=${SECURE_RANDOM_SECRET} # From Secrets Manager
JWT_EXPIRY_PROD=7d

# AWS
AWS_REGION=us-east-1
AWS_S3_BUCKET=field-delivery-prod
# Credentials from IAM Role, no need for keys

# Monitoring
DATADOG_API_KEY=${DATADOG_API_KEY}
SENTRY_DSN=${SENTRY_DSN}

# Logging
LOG_LEVEL=info
```

### Monitoreo y Alertas
```typescript
// backend/src/observability/metrics.ts
import { Counter, Histogram, Registry } from 'prom-client';

const register = new Registry();

// Métricas de comandos
export const commandsReceived = new Counter({
  name: 'commands_received_total',
  help: 'Total commands received',
  labelNames: ['tenant_id', 'command_type'],
  registers: [register],
});

export const commandsAccepted = new Counter({
  name: 'commands_accepted_total',
  help: 'Total commands accepted',
  labelNames: ['tenant_id', 'command_type'],
  registers: [register],
});

export const commandsRejected = new Counter({
  name: 'commands_rejected_total',
  help: 'Total commands rejected',
  labelNames: ['tenant_id', 'command_type', 'reason'],
  registers: [register],
});

export const commandProcessingDuration = new Histogram({
  name: 'command_processing_duration_seconds',
  help: 'Command processing duration',
  labelNames: ['tenant_id', 'command_type'],
  buckets: [0.1, 0.5, 1, 2, 5],
  registers: [register],
});

// Endpoint para Prometheus
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

---

## Conclusión

Este documento define una arquitectura robusta y escalable para un sistema multi-tenant de trazabilidad y control de entregas en campo. El diseño:

✅ **Es multi-tenant** con aislamiento por schema PostgreSQL  
✅ **Es agnóstico del dominio** y puede adaptarse a construcción, salud, agricultura, educación, etc.  
✅ **Implementa Event Sourcing** para auditoría inmutable completa  
✅ **Usa CQRS** para reportes en tiempo real con inline projections  
✅ **Soporta offline-first** con sincronización automática robusta  
✅ **Maneja evidencia digital** optimizada (fotos con watermark, firmas SVG)  
✅ **Implementa RBAC** flexible con roles y permisos configurables  
✅ **Proporciona reportes** exportables a Excel/PDF con mapas  
✅ **Es type-safe** end-to-end con TypeScript compartido  
✅ **Está preparado para producción** con monitoreo, logging y escalabilidad  

### Próximos Pasos Inmediatos

1. **Aprobar arquitectura** con stakeholders
2. **Configurar repositorio** monorepo con Turborepo
3. **Provisionar infraestructura** en AWS/GCP
4. **Iniciar Fase 1** (Fundamentos Multi-Tenant)

**Tiempo Total Estimado**: 16 semanas (4 meses)

---

**Documento Preparado Por**: Sistema de IA Claude  
**Fecha**: 29 de Noviembre, 2025  
**Versión**: 2.0 (Robustecida)
