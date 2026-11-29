# ADR-001: Selección de Estilo Arquitectónico para la Plataforma Web PatitasSanas

- **Estado:** Aceptado
- **Fecha:** 2026-11-29
- **Decisores:** Julissa Murcia

## Contexto

Se requiere definir la arquitectura base para **PatitasSanas**, una aplicación web enfocada en el bienestar animal que ofrece guías de cuidado, directorios de clínicas veterinarias, preguntas frecuentes y recursos multimedia. 

El sistema debe soportar un desarrollo ágil en equipo reducido, contar con despliegue continuo automatizado, mantener costos operativos bajos en su etapa inicial y permitir escalar módulos específicos (como búsqueda de clínicas o gestión de contenido) sin comprometer la estabilidad general ni generar deuda técnica temprana.

## Opciones Consideradas

### 1. Monolito Modular
Consiste en una única unidad de despliegue (aplicación full-stack con Next.js) organizada internamente en módulos independientes por dominio (Directorio, Guías de Cuidado, Autenticación y Administración), comunicándose mediante interfaces bien definidas y conectadas a una base de datos relacional gestionada (PostgreSQL en Supabase).

- **Pros:**
  - Bajo costo operativo y despliegue unificado (un solo repositorio y pipeline CI/CD).
  - Baja latencia entre módulos (llamadas en memoria/servidor sin sobrecarga de red).
  - Facilita el desarrollo rápido, depuración sencilla y transacciones ACID directas en la base de datos.
  - Permite extraer módulos a servicios independientes en el futuro si el tráfico lo exige.
- **Contras:**
  - Todo el sistema escala como una sola unidad en el servidor de aplicaciones.
  - Un fallo crítico no controlado a nivel de proceso puede afectar a toda la aplicación.

### 2. Microservicios
Divide la plataforma en múltiples servicios autónomos desplegados por separado (ej. servicio de directorio, servicio de usuarios, servicio de contenido), cada uno con su propia base de datos y comunicación vía API REST o mensajería asíncrona.

- **Pros:**
  - Escalabilidad independiente por servicio según la demanda.
  - Aislamiento de fallos y libertad tecnológica por cada microservicio.
- **Contras:**
  - Alta complejidad operativa (orquestación, monitoreo distribuido, manejo de consistencia eventual).
  - Sobrecarga de latencia de red entre servicios.
  - Costos de infraestructura elevados y curva de mantenimiento innecesaria para el tamaño actual del equipo y del proyecto.

### 3. Serverless (FaaS puro)
Arquitectura basada íntegramente en funciones efímeras ejecutadas bajo demanda (AWS Lambda / Cloud Functions independientes por cada endpoint) sin servidor persistente, conectadas a servicios administrados.

- **Pros:**
  - Pago estricto por ejecución y escalado automático granular por función.
  - Cero administración de servidores subyacentes.
- **Contras:**
  - Problemas de arranque en frío (*cold starts*) que afectan tiempos de respuesta en consultas poco frecuentes.
  - Gestión compleja de conexiones simultáneas a bases de datos relacionales.
  - Mayor dificultad para pruebas locales integradas y riesgo de alto acoplamiento con un proveedor específico (*vendor lock-in*).

## Decisión

Se selecciona **Monolito Modular** como estilo arquitectónico principal.

Esta arquitectura ofrece el mejor equilibrio entre velocidad de entrega, simplicidad operativa y orden estructural. Al separar estrictamente los dominios de negocio dentro de un mismo despliegue (Next.js App Router + Supabase), evitamos la complejidad prematura de los sistemas distribuidos sin caer en un monolito desordenado ("big ball of mud").

## Consecuencias

### Positivas
- **Despliegue simplificado:** Un único flujo de CI/CD hacia Vercel permite publicar cambios rápidos con vistas previas por cada Pull Request.
- **Mantenibilidad:** La separación por carpetas y módulos de dominio facilita que varios desarrolladores trabajen sin conflictos constantes.
- **Preparado para el futuro:** Si el módulo de directorio veterinario requiere escalado independiente más adelante, su frontera ya está aislada para extraerse sin reescribir la lógica de negocio.

### Negativas y Riesgos
- **Disciplina arquitectónica:** El equipo debe respetar las fronteras entre módulos mediante revisiones de código (PRs) para evitar importaciones cruzadas que acoplen los dominios.
- **Límites de ejecución:** Se deben optimizar consultas pesadas o procesamiento multimedia para que no degraden el rendimiento general de la instancia.

## Diagrama de Arquitectura

```mermaid
flowchart TD
    Cliente["Navegador / Usuario (Web & PWA)"] --> CDN["Edge Network / Vercel"]
    
    subgraph MonolitoModular["Monolito Modular (Next.js Application)"]
        UI["Capa de Presentación (UI / Componentes)"]
        ModDir["Módulo Directorio Veterinario"]
        ModGuias["Módulo Guías y Cuidado"]
        ModAuth["Módulo Seguridad y Acceso"]
        
        UI --> ModDir
        UI --> ModGuias
        UI --> ModAuth
    end

    CDN --> UI
    
    subgraph Datos["Capa de Datos (Supabase)"]
        DB[("PostgreSQL (Tablas por Dominio)")]
        AuthSvc["Supabase Auth"]
        Storage["Supabase Storage (Multimedia)"]
    end

    ModDir --> DB
    ModGuias --> DB
    ModGuias --> Storage
    ModAuth --> AuthSvc
