# API de Gestión de Personas - Quarkus Demo

Aplicación REST API desarrollada con Quarkus para la gestión de personas (CRUD completo).

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Tecnologías Aplicadas](#tecnologías-aplicadas)
- [Arquitectura](#arquitectura)
- [Requisitos Previos](#requisitos-previos)
- [Modo Desarrollo](#modo-desarrollo)
- [Documentación API](#documentación-api)
- [Endpoints Disponibles](#endpoints-disponibles)
- [Compilación y Empaquetado](#compilación-y-empaquetado)
- [Ejecución de Tests](#ejecución-de-tests)

## 📖 Descripción

Este proyecto es una aplicación de demostración que utiliza **Quarkus** (el framework Java Supersónico y Subatómico) para implementar una API REST completa con operaciones CRUD sobre entidades de tipo Persona.

Si deseas aprender más sobre Quarkus, visita: <https://quarkus.io/>

## 🛠 Tecnologías Aplicadas

### Framework y Core
- **Java 21** - Lenguaje de programación
- **Quarkus 3.27.0** - Framework principal (Supersonic Subatomic Java Framework)
- **Maven** - Gestión de dependencias y construcción del proyecto

### Persistencia
- **Hibernate ORM con Panache** - Capa de persistencia simplificada
- **H2 Database** - Base de datos en memoria para desarrollo
- **JDBC Driver H2** - Driver para conexión con H2

### REST y Serialización
- **Quarkus REST (JAX-RS)** - Implementación de endpoints REST
- **JSON-B** - Serialización/deserialización JSON
- **Hibernate Validator** - Validación de datos de entrada

### Utilidades
- **Lombok 1.18.30** - Reducción de código boilerplate
- **MapStruct 1.5.5** - Mapeo entre entidades y DTOs

### Documentación
- **SmallRye OpenAPI** - Generación de documentación OpenAPI/Swagger
- **Swagger UI** - Interfaz interactiva para probar la API

### Testing
- **JUnit 5** - Framework de testing
- **REST Assured** - Testing de APIs REST

## 🏗 Arquitectura

El proyecto sigue una **arquitectura por capas** basada en principios de **Domain-Driven Design (DDD)** con nomenclatura en español:

```
src/main/java/org.jpurquilla/
│
├── rest/                          # Capa de Presentación
│   └── PersonaResource.java       # Controlador REST - endpoints HTTP
│
├── aplicacion/                    # Capa de Aplicación
│   └── PersonaService.java        # Lógica de negocio y orquestación
│
├── modelo/                        # Capa de Dominio
│   ├── entidades/
│   │   └── Persona.java          # Entidad JPA
│   └── dto/
│       ├── PersonaRequestDTO.java   # DTO para peticiones
│       ├── PersonaResponseDTO.java  # DTO para respuestas
│       └── ErrorResponseDTO.java    # DTO para errores
│
└── infraestructura/               # Capa de Infraestructura
    ├── repository/
    │   └── PersonaRepository.java    # Acceso a datos (Panache)
    ├── mapper/
    │   └── PersonaMapper.java        # Mapeo entidad-DTO (MapStruct)
    └── exceptions/
        ├── GlobalExceptionHandler.java  # Manejo global de excepciones
        ├── NotFoundException.java
        ├── MultipleChoicesException.java
        └── InternalServerException.java
```

### Flujo de Petición

1. **REST Layer** (`PersonaResource`) - Recibe petición HTTP, valida entrada con `@Valid`
2. **Service Layer** (`PersonaService`) - Ejecuta lógica de negocio, gestiona transacciones
3. **Repository Layer** (`PersonaRepository`) - Accede a la base de datos mediante Panache
4. **Mapper Layer** (`PersonaMapper`) - Convierte entre Entidades y DTOs usando MapStruct

### Patrones Aplicados

- **Repository Pattern** - Abstracción del acceso a datos con Panache
- **DTO Pattern** - Separación entre modelo de dominio y capa de presentación
- **Dependency Injection** - Inyección por constructor con CDI
- **Exception Handling** - Manejo centralizado con `@Provider`
- **Transaction Management** - Transacciones declarativas con `@Transactional`

## 📦 Requisitos Previos

- **Java 21** o superior
- **Maven 3.8+** (incluido wrapper `mvnw`)
- (Opcional) **GraalVM** para compilación nativa

## 🚀 Modo Desarrollo

### Iniciar la aplicación en modo desarrollo

El modo desarrollo habilita **live coding** (recarga automática al guardar cambios):

```bash
./mvnw quarkus:dev
```

Una vez iniciada, la aplicación estará disponible en:
- **API**: http://localhost:8080
- **Dev UI**: http://localhost:8080/q/dev/
- **Swagger UI**: http://localhost:8080/swagger-ui

### Características del Modo Desarrollo

- ✅ **Hot Reload**: Los cambios en el código se aplican automáticamente sin reiniciar
- ✅ **Dev UI**: Interfaz de desarrollo con herramientas de diagnóstico y configuración
- ✅ **Debugging**: Puerto 5005 disponible para depuración remota
- ✅ **Continuous Testing**: Ejecuta tests continuamente en background (presiona `r` en consola)
- ✅ **H2 Console**: Base de datos H2 en memoria con datos precargados desde `import.sql`

### Datos Iniciales

La base de datos H2 se inicializa con datos de ejemplo al arrancar (ver `src/main/resources/import.sql`).

## 📚 Documentación API

La aplicación incluye documentación OpenAPI 3.0 completa e interactiva.

### Acceder a la Documentación

Con la aplicación en ejecución, accede a:

| Recurso | URL | Descripción |
|---------|-----|-------------|
| **Swagger UI** | [http://localhost:8080/swagger-ui](http://localhost:8080/swagger-ui) | Interfaz interactiva para explorar y probar endpoints |
| **OpenAPI JSON** | [http://localhost:8080/q/openapi](http://localhost:8080/q/openapi) | Especificación OpenAPI en formato JSON |
| **OpenAPI YAML** | [http://localhost:8080/q/openapi?format=yaml](http://localhost:8080/q/openapi?format=yaml) | Especificación OpenAPI en formato YAML |

### Archivo OpenAPI

La especificación completa se encuentra en:
```
src/main/resources/META-INF/openapi.yaml
```

Este archivo incluye:
- Descripción completa de todos los endpoints
- Esquemas de request/response
- Ejemplos de uso
- Códigos de error y sus significados
- Validaciones y restricciones

## 🌐 Endpoints Disponibles

### Listar todas las personas
```http
GET /persona
```
Retorna un array con todas las personas registradas.

### Buscar persona por ID
```http
GET /persona/idpersona/{idpersona}
```
Retorna los datos de una persona específica.

**Parámetros:**
- `idpersona` (path) - ID de la persona

**Respuestas:**
- `200` - Persona encontrada
- `404` - Persona no encontrada

### Crear nueva persona
```http
POST /persona
Content-Type: application/json

{
  "nombre": "Juan",
  "apellido": "Pérez",
  "edad": 30,
  "sexo": "M"
}
```

**Validaciones:**
- `nombre`: obligatorio, 2-50 caracteres
- `apellido`: obligatorio, 2-50 caracteres
- `edad`: obligatorio, 0-120
- `sexo`: obligatorio, valores permitidos: "M" o "F"

**Respuestas:**
- `200` - Persona creada exitosamente
- `400` - Datos inválidos (con detalles de validación)

### Buscar personas por sexo
```http
GET /persona/sexo/{sexo}
```
Retorna todas las personas filtradas por sexo.

**Parámetros:**
- `sexo` (path) - "M" (Masculino) o "F" (Femenino)

**Respuestas:**
- `200` - Lista de personas
- `404` - No se encontraron personas con ese sexo

### Actualizar persona
```http
PUT /persona/idpersona/{idpersona}
Content-Type: application/json

{
  "nombre": "Juan Carlos",
  "apellido": "Pérez García",
  "edad": 31,
  "sexo": "M"
}
```

**Respuestas:**
- `200` - Persona actualizada exitosamente
- `400` - Datos inválidos
- `404` - Persona no encontrada

### Eliminar persona
```http
DELETE /persona/idpersona/{idpersona}
```

**Respuestas:**
- `200` - Persona eliminada exitosamente
- `404` - Persona no encontrada

## 📦 Compilación y Empaquetado

### Compilación estándar

```bash
./mvnw package
```

Genera el archivo `quarkus-run.jar` en `target/quarkus-app/`.

**Ejecutar:**
```bash
java -jar target/quarkus-app/quarkus-run.jar
```

### Compilación uber-jar

```bash
./mvnw package -Dquarkus.package.jar.type=uber-jar
```

Genera un JAR único con todas las dependencias incluidas.

**Ejecutar:**
```bash
java -jar target/*-runner.jar
```

### Compilación nativa

#### Con GraalVM instalado:
```bash
./mvnw package -Dnative
```

#### Sin GraalVM (usando contenedor):
```bash
./mvnw package -Dnative -Dquarkus.native.container-build=true
```

**Ejecutar nativo:**
```bash
./target/quarkus-demo-1.0.0-SNAPSHOT-runner
```

> **Nota:** La compilación nativa ofrece tiempos de arranque extremadamente rápidos y menor consumo de memoria.
> Más información: <https://quarkus.io/guides/maven-tooling>

## 🧪 Ejecución de Tests

### Ejecutar todos los tests
```bash
./mvnw test
```

### Ejecutar un test específico
```bash
# Por clase
./mvnw test -Dtest=GreetingResourceTest

# Por método
./mvnw test -Dtest=GreetingResourceTest#testHelloEndpoint
```

### Tests con cobertura
```bash
./mvnw verify
```

### Tests de integración
```bash
./mvnw verify -Dnative
```

## 📖 Guías Relacionadas

- [REST con Quarkus](https://quarkus.io/guides/rest) - Implementación Jakarta REST
- [JSON-B Serialization](https://quarkus.io/guides/rest#json-serialisation) - Serialización JSON
- [Hibernate ORM con Panache](https://quarkus.io/guides/hibernate-orm-panache) - Persistencia simplificada
- [H2 Database](https://quarkus.io/guides/datasource) - Configuración de datasources
- [OpenAPI/Swagger](https://quarkus.io/guides/openapi-swaggerui) - Documentación de APIs

## 📄 Configuración

La configuración de la aplicación se encuentra en:
```
src/main/resources/application.properties
```

### Configuración de Base de Datos
```properties
# H2 en memoria
quarkus.datasource.db-kind=h2
quarkus.datasource.jdbc.url=jdbc:h2:mem:personadb

# Recrear esquema en cada inicio
quarkus.hibernate-orm.database.generation=drop-and-create

# Cargar datos iniciales
quarkus.hibernate-orm.sql-load-script=import.sql
```

### Configuración de OpenAPI
```properties
# Swagger UI siempre disponible
quarkus.swagger-ui.always-include=true
quarkus.swagger-ui.path=/swagger-ui
```

## 🤝 Contribución

Este es un proyecto de demostración. Siéntete libre de usarlo como base para tus propios proyectos Quarkus.

## 📝 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia correspondiente.
