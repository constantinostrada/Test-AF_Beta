# Sistema de Gestión de Empleados

## Descripción del Proyecto
Sistema CRUD completo para la gestión de empleados de una empresa, permitiendo administrar información personal, laboral y métricas de trabajo.

## Stack Tecnológico Sugerido
- **Backend**: Node.js con Express y TypeScript
- **Base de Datos**: PostgreSQL
- **ORM**: TypeORM o Prisma
- **Arquitectura**: Clean Architecture (Domain, Application, Infrastructure)
- **Validación**: class-validator
- **Documentación**: Swagger/OpenAPI

## Modelo de Datos - Empleado

### Campos Principales
- `id` (UUID) - Identificador único
- `nombre` (string) - Nombre completo del empleado
- `edad` (number) - Edad del empleado (18-100)
- `email` (string) - Correo electrónico único
- `telefono` (string) - Número de teléfono
- `departamento` (string) - Departamento al que pertenece
- `cargo` (string) - Posición o cargo actual
- `fecha_ingreso` (Date) - Fecha de ingreso a la empresa
- `dias_trabajados` (number) - Días trabajados totales (calculado)
- `salario` (decimal) - Salario mensual
- `estado` (enum) - Estado: 'activo', 'inactivo', 'vacaciones', 'licencia'
- `created_at` (timestamp) - Fecha de creación del registro
- `updated_at` (timestamp) - Fecha de última actualización

### Relaciones
- `departamento_id` (FK) - Relación con tabla Departamentos
- `jefe_directo_id` (FK) - Auto-relación con otro Empleado

## Modelo de Datos - Departamento

### Campos
- `id` (UUID) - Identificador único
- `nombre` (string) - Nombre del departamento
- `descripcion` (string) - Descripción del departamento
- `presupuesto` (decimal) - Presupuesto asignado
- `created_at` (timestamp)
- `updated_at` (timestamp)

## Funcionalidades Requeridas

### 1. CRUD de Empleados

#### Crear Empleado (POST /api/empleados)
- Validar campos obligatorios
- Validar formato de email único
- Validar edad mínima 18 años
- Calcular días trabajados desde fecha_ingreso
- Asignar estado inicial como 'activo'

#### Listar Empleados (GET /api/empleados)
- Paginación (limit, offset)
- Filtros por:
  - Departamento
  - Estado
  - Rango de salario
  - Búsqueda por nombre
- Ordenamiento por: nombre, fecha_ingreso, salario, dias_trabajados

#### Obtener Empleado (GET /api/empleados/:id)
- Retornar datos completos del empleado
- Incluir información del departamento
- Incluir información del jefe directo

#### Actualizar Empleado (PUT /api/empleados/:id)
- Permitir actualización parcial
- Recalcular dias_trabajados si cambia fecha_ingreso
- Validar transiciones de estado

#### Eliminar Empleado (DELETE /api/empleados/:id)
- Soft delete (cambiar estado a 'inactivo')
- Validar que no tenga empleados a cargo

### 2. CRUD de Departamentos

#### Crear Departamento (POST /api/departamentos)
- Validar nombre único
- Validar presupuesto positivo

#### Listar Departamentos (GET /api/departamentos)
- Incluir cantidad de empleados por departamento
- Incluir suma total de salarios

#### Obtener Departamento (GET /api/departamentos/:id)
- Retornar datos del departamento
- Incluir lista de empleados

#### Actualizar Departamento (PUT /api/departamentos/:id)
- Permitir actualización parcial

#### Eliminar Departamento (DELETE /api/departamentos/:id)
- Validar que no tenga empleados asignados

### 3. Reportes y Estadísticas

#### Reporte por Departamento (GET /api/reportes/departamento/:id)
- Cantidad total de empleados
- Promedio de edad
- Promedio de días trabajados
- Total de salarios
- Distribución por cargo

#### Reporte General (GET /api/reportes/general)
- Total de empleados activos
- Promedio de antigüedad
- Departamento con más empleados
- Distribución salarial

### 4. Gestión de Asistencia

#### Registrar Asistencia (POST /api/asistencia)
- Registrar entrada/salida
- Calcular horas trabajadas
- Actualizar contador de dias_trabajados

## Validaciones de Negocio

1. **Empleado**:
   - Email único en el sistema
   - Edad entre 18 y 100 años
   - Salario mayor a 0
   - Fecha de ingreso no puede ser futura
   - Un empleado no puede ser su propio jefe

2. **Departamento**:
   - Nombre único
   - Presupuesto debe ser positivo
   - No se puede eliminar si tiene empleados

3. **Asistencia**:
   - No puede haber registros duplicados para el mismo día
   - La salida debe ser posterior a la entrada

## Estructura de Carpetas

```
src/
├── domain/
│   ├── entities/
│   │   ├── Empleado.ts
│   │   └── Departamento.ts
│   ├── repositories/
│   │   ├── IEmpleadoRepository.ts
│   │   └── IDepartamentoRepository.ts
│   └── use-cases/
│       ├── empleados/
│       │   ├── CreateEmpleadoUseCase.ts
│       │   ├── GetEmpleadosUseCase.ts
│       │   ├── UpdateEmpleadoUseCase.ts
│       │   └── DeleteEmpleadoUseCase.ts
│       └── departamentos/
│           └── ...
├── application/
│   ├── dto/
│   │   ├── CreateEmpleadoDto.ts
│   │   └── UpdateEmpleadoDto.ts
│   └── services/
│       └── EmpleadoService.ts
└── infrastructure/
    ├── database/
    │   ├── entities/
    │   └── migrations/
    ├── repositories/
    │   └── PostgresEmpleadoRepository.ts
    └── http/
        ├── routes/
        │   ├── empleados.routes.ts
        │   └── departamentos.routes.ts
        └── controllers/
            └── EmpleadoController.ts
```

## Tareas de Desarrollo

### Fase 1: Setup Inicial
1. Configurar proyecto Node.js con TypeScript
2. Configurar PostgreSQL y TypeORM/Prisma
3. Implementar arquitectura de carpetas
4. Configurar variables de entorno
5. Configurar ESLint y Prettier

### Fase 2: Base de Datos
1. Crear modelo de datos Empleado
2. Crear modelo de datos Departamento
3. Crear migraciones iniciales
4. Crear seeds de datos de prueba

### Fase 3: Lógica de Negocio
1. Implementar repositorios
2. Implementar use cases de Empleado
3. Implementar use cases de Departamento
4. Implementar validaciones de negocio

### Fase 4: API REST
1. Crear endpoints de Empleados
2. Crear endpoints de Departamentos
3. Crear endpoints de Reportes
4. Implementar manejo de errores
5. Documentar con Swagger

### Fase 5: Testing
1. Unit tests para use cases
2. Integration tests para repositorios
3. E2E tests para endpoints
4. Tests de validaciones

### Fase 6: Mejoras
1. Implementar paginación optimizada
2. Añadir índices de base de datos
3. Implementar caching con Redis
4. Añadir autenticación JWT

## Criterios de Aceptación

- [ ] Todos los endpoints CRUD funcionan correctamente
- [ ] Las validaciones de negocio se aplican correctamente
- [ ] Los reportes generan información precisa
- [ ] La base de datos tiene las relaciones correctas
- [ ] El código sigue la arquitectura limpia
- [ ] Cobertura de tests > 80%
- [ ] Documentación Swagger completa
- [ ] Manejo de errores consistente

## Endpoints de la API

### Empleados
```
POST   /api/empleados           - Crear empleado
GET    /api/empleados           - Listar empleados (paginado, filtros)
GET    /api/empleados/:id       - Obtener empleado
PUT    /api/empleados/:id       - Actualizar empleado
DELETE /api/empleados/:id       - Eliminar empleado (soft delete)
```

### Departamentos
```
POST   /api/departamentos       - Crear departamento
GET    /api/departamentos       - Listar departamentos
GET    /api/departamentos/:id   - Obtener departamento
PUT    /api/departamentos/:id   - Actualizar departamento
DELETE /api/departamentos/:id   - Eliminar departamento
```

### Reportes
```
GET    /api/reportes/general                  - Reporte general
GET    /api/reportes/departamento/:id         - Reporte por departamento
GET    /api/reportes/empleados/antiguedad     - Reporte de antigüedad
```

## Notas Técnicas

- Usar transacciones para operaciones que afecten múltiples tablas
- Implementar soft delete para mantener histórico
- Los días trabajados se calculan automáticamente
- Índices en campos: email, departamento_id, estado
- Implementar audit log para cambios importantes
