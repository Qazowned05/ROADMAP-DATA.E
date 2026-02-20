# ROADMAP DE DATA ENGINEERING
## De Fundamentos a Producción

---

## Visión General del Programa

Este roadmap está diseñado para transformar a principiantes en Data Engineers preparados para entornos profesionales. El programa sigue una progresión natural desde el modelado de datos hasta sistemas distribuidos en producción.

### Estructura del Programa
- **8 Unidades Principales** organizadas en 3 fases de aprendizaje
- **Proyecto Integrador Continuo** que evoluciona a través de las unidades
- **Enfoque Práctico** con actividades y proyectos reales en cada módulo

### Fases del Programa

**FASE 1: FUNDAMENTOS (Unidades 1-3)**
- Modelado de datos y SQL
- Programación para Data Engineering
- Orquestación de pipelines

**FASE 2: INFRAESTRUCTURA Y ESCALA (Unidades 4-6)**
- Cloud y arquitecturas modernas
- Data Lakes y almacenamiento
- Big Data con Apache Spark

**FASE 3: TIEMPO REAL Y PRODUCCIÓN (Unidades 7-8)**
- Streaming con Apache Kafka
- Quality, testing y governance

---

# UNIDAD 1 — FUNDAMENTOS DE DATA ENGINEERING Y MODELADO DE DATOS

## Objetivo
Construir una base sólida de pensamiento ingenieril sobre datos. Aprender a diseñar correctamente estructuras de datos antes de implementar pipelines, entendiendo la diferencia entre sistemas transaccionales y analíticos.

## Proyecto de la Unidad
Diseño e implementación completa de un **Data Warehouse para e-commerce** con modelos **OLTP (transaccional) y OLAP (analítico)**, incluyendo normalización, modelado dimensional y queries analíticas.

---

## Módulo 1 — Introducción al Data Engineering

### Fundamentos
- Qué es Data Engineering y qué problemas resuelve en la industria
- Diferencias entre Data Engineer, Data Analyst, Data Scientist y ML Engineer
- El ciclo de vida del dato: generación, ingesta, transformación, almacenamiento y consumo
- Visión de arquitecturas de datos modernas (Lambda, Kappa, Medallion)
- Stack tecnológico típico de un Data Engineer

### Actividades
- Analizar una arquitectura de datos real de una empresa (caso de estudio)
- Mapear el flujo de datos desde fuentes hasta consumidores finales
- Identificar roles y responsabilidades en un equipo de datos
- Reflexión: ¿Qué tipo de problemas de datos existen en mi contexto actual?

---

## Módulo 2 — Modelado Relacional (OLTP)

### Fundamentos
- Bases de datos relacionales: propósito y características
- Entidades, atributos y relaciones (modelo Entidad-Relación)
- Claves primarias, claves foráneas y claves candidatas
- Normalización: 1NF, 2NF, 3NF y Forma Normal de Boyce-Codd
- Integridad referencial y constraints
- Cuándo normalizar y cuándo desnormalizar

### Actividades
- Diseñar el modelo OLTP completo para un e-commerce (usuarios, productos, pedidos, inventario)
- Aplicar normalización hasta 3NF
- Implementar el esquema en PostgreSQL con constraints apropiados
- Poblar las tablas con datos simulados realistas
- Validar integridad referencial con queries

---

## Módulo 3 — Introducción al Modelado Analítico (OLAP)

### Fundamentos
- Diferencias fundamentales entre OLTP y OLAP
- Trade-offs: normalización vs performance de lectura
- Preguntas de negocio como punto de partida del diseño
- Concepto de granularidad (grain): el nivel más atómico de análisis
- Diferencia entre métricas (hechos) y dimensiones (contexto)
- Introducción a KPIs y reportería

### Actividades
- Identificar 10 preguntas de negocio clave del e-commerce
- Traducir preguntas de negocio a requerimientos de datos
- Definir la granularidad apropiada para cada análisis
- Clasificar datos en métricas vs dimensiones
- Documentar decisiones de diseño y justificaciones

---

## Módulo 4 — Modelado Dimensional (Star Schema)

### Fundamentos
- Principios del modelado dimensional de Kimball
- Tablas de hechos: qué almacenar y cómo estructurarlas
- Tablas de dimensiones: atributos descriptivos y jerarquías
- Star Schema: diseño y ventajas
- Snowflake Schema: cuándo usarlo y trade-offs
- Dimensiones conformadas y bus matrix
- Claves surrogate vs claves naturales

### Actividades
- Diseñar el modelo dimensional (Star Schema) a partir del OLTP
- Definir tablas de hechos: fact_orders, fact_order_items
- Diseñar dimensiones: dim_customer, dim_product, dim_date, dim_location
- Implementar el esquema dimensional en PostgreSQL
- Documentar el grain de cada tabla de hechos

---

## Módulo 5 — SQL Analítico Avanzado

### Fundamentos
- Common Table Expressions (CTEs): organización y legibilidad
- Window Functions: ROW_NUMBER, RANK, DENSE_RANK, LEAD, LAG
- Agregaciones con PARTITION BY y ORDER BY
- Joins complejos: INNER, LEFT, RIGHT, FULL OUTER, CROSS
- UNION vs UNION ALL
- Subqueries correlacionadas vs no correlacionadas
- Optimización de queries: índices y planes de ejecución

### Actividades
- Escribir queries analíticas complejas sobre el Data Warehouse
- Calcular métricas de negocio: LTV, CAC, churn rate, retention
- Implementar cohort analysis con window functions
- Crear reportes de ventas por categoría, región y tiempo
- Validar que el modelo responde todas las preguntas de negocio
- Comparar performance entre modelo normalizado vs dimensional

---

## Módulo 6 — Slowly Changing Dimensions (SCD)

### Fundamentos
- El problema de los datos que cambian en el tiempo
- SCD Type 0: datos inmutables
- SCD Type 1: sobrescritura (sin historial)
- SCD Type 2: historial completo con validez temporal
- SCD Type 3: historial limitado con columnas adicionales
- SCD Type 4: tabla separada para historial
- Impacto de SCD en análisis histórico y reporting

### Actividades
- Identificar qué dimensiones requieren manejo de cambios
- Implementar SCD Type 2 en dim_customer (cambios de dirección, segmento)
- Agregar columnas: effective_date, end_date, is_current
- Crear queries que respetan la vigencia temporal
- Analizar impacto en el tamaño de las tablas
- Simular cambios históricos y validar correctitud de reportes

---

## Resultado de la Unidad 1

✅ Comprensión sólida del rol del Data Engineer
✅ Modelo OLTP normalizado e implementado
✅ Data Warehouse dimensional funcional
✅ Dominio de SQL analítico avanzado
✅ Capacidad para manejar datos históricos con SCD
✅ Base sólida para construir pipelines ETL

---

# UNIDAD 2 — PROGRAMACIÓN PARA DATA ENGINEERING Y ETL FUNDAMENTALS

## Objetivo
Desarrollar habilidades sólidas de programación aplicadas a Data Engineering. Aprender a construir procesos ETL confiables, modulares y mantenibles. Al finalizar la unidad, el estudiante será capaz de mover datos desde sistemas transaccionales hacia un Data Warehouse de forma reproducible, eficiente y con control de calidad.

## Proyecto de la Unidad
Construcción de un **ETL batch en Python** que extrae datos desde el modelo OLTP, aplica transformaciones de calidad, y carga datos en el Data Warehouse diseñado en la Unidad 1, con validaciones, manejo de errores y logging profesional.

---

## Módulo 1 — Programación en Python para Data Engineering

### Fundamentos
- Python en el ecosistema de Data Engineering
- Diferencia entre scripting rápido y código de producción
- Principios de código limpio: legibilidad, mantenibilidad, simplicidad
- Organización de proyectos: estructura de carpetas, módulos y paquetes
- Gestión de dependencias: requirements.txt, poetry, pip
- Entornos virtuales: virtualenv, venv, conda
- Manejo profesional de errores: try/except/finally
- Logging: niveles, configuración, mejores prácticas
- Debugging y profiling básico

### Actividades
- Definir la estructura del proyecto ETL (src, tests, config, logs)
- Configurar un entorno virtual y gestión de dependencias
- Crear módulos reutilizables para extracción, transformación y carga
- Implementar logging estructurado en todo el proyecto
- Refactorizar scripts monolíticos en funciones bien definidas
- Aplicar principios de código limpio (PEP 8)

---

## Módulo 2 — Estructuras de Datos y Algoritmos para Datos

### Fundamentos
- Estructuras de datos en Python: listas, tuplas, diccionarios, sets
- Cuándo usar cada estructura: casos de uso reales
- Complejidad temporal y espacial (notación Big O)
- Operaciones comunes: búsqueda, inserción, eliminación, ordenamiento
- List comprehensions vs loops tradicionales
- Generators para manejo eficiente de memoria
- Impacto del diseño algorítmico en pipelines batch
- Memory profiling y optimización

### Actividades
- Seleccionar estructuras de datos apropiadas para transformaciones
- Optimizar operaciones de lookup usando sets y diccionarios
- Implementar transformaciones eficientes con comprehensions
- Analizar complejidad temporal de operaciones críticas
- Usar generators para procesar grandes volúmenes sin cargar todo en memoria
- Documentar decisiones algorítmicas y justificaciones

---

## Módulo 3 — Manipulación de Datos con Pandas y NumPy

### Fundamentos
- DataFrames como abstracción tabular
- Series vs DataFrames
- Tipos de datos en pandas: dtypes
- Indexing y slicing: loc, iloc, boolean indexing
- Operaciones de reshape: pivot, melt, stack, unstack
- Joins y merges: inner, left, right, outer
- GroupBy y agregaciones: sum, mean, count, custom functions
- Manejo de valores nulos: dropna, fillna, interpolate
- Operaciones vectorizadas con NumPy
- Limitaciones de pandas en producción (memoria, escalabilidad)

### Actividades
- Extraer datos del OLTP hacia DataFrames
- Aplicar transformaciones alineadas al modelo dimensional
- Implementar lookups eficientes para dimensiones
- Limpiar y estandarizar datos (formato de fechas, strings, categorías)
- Manejar valores nulos con estrategias apropiadas
- Validar consistencia entre datos fuente y destino
- Comparar performance: pandas vs SQL para ciertas transformaciones

---

## Módulo 4 — Fundamentos de ETL y ELT

### Fundamentos
- Definición y diferencias entre ETL (Extract-Transform-Load) y ELT
- Cuándo usar ETL vs ELT: trade-offs
- Cargas completas (full load) vs cargas incrementales (delta load)
- Idempotencia: por qué es crítica en pipelines
- Reproducibilidad y versionamiento de código
- Control de estado y checkpointing
- Transformaciones ligeras vs transformaciones pesadas
- Patrones comunes: staging → clean → transform → load

### Actividades
- Diseñar el flujo ETL completo del proyecto (diagramas)
- Definir claramente las etapas: extract, transform, load
- Implementar staging area temporal
- Crear funciones idempotentes para cada etapa
- Documentar el flujo de datos con diagramas
- Implementar el pipeline end-to-end
- Testear reproducibilidad ejecutando el pipeline múltiples veces

---

## Módulo 5 — Carga de Datos al Data Warehouse

### Fundamentos
- Inserciones masivas vs fila a fila: performance
- Batch inserts con executemany y COPY
- Transacciones y ACID: atomicidad, consistencia, aislamiento, durabilidad
- Manejo de transacciones en Python (commit/rollback)
- Claves surrogate: generación y manejo
- Orden correcto de carga: dimensiones primero, luego hechos
- Estrategias de prevención de duplicados
- Manejo de claves foráneas durante la carga
- Truncate vs Delete vs Upsert (INSERT ON CONFLICT)

### Actividades
- Implementar carga de tablas de dimensiones con claves surrogate
- Implementar lookups para obtener surrogate keys
- Cargar tablas de hechos con integridad referencial
- Usar transacciones para garantizar atomicidad
- Implementar estrategia de upsert para dimensiones
- Verificar integridad referencial post-carga
- Validar métricas: conteos, sumas, valores nulos
- Comparar performance de diferentes métodos de carga

---

## Módulo 6 — Data Quality y Validaciones

### Fundamentos
- Qué es data quality y por qué falla en producción
- Dimensiones de calidad: completitud, exactitud, consistencia, validez, unicidad, frescura
- Reglas de calidad: unicidad, nulidad, rangos, formatos, relaciones
- Errores silenciosos vs errores críticos
- Estrategias de validación: pre-carga, post-carga, reconciliación
- Unit data tests vs integration data tests
- Data quality como contrato entre productores y consumidores
- Herramientas: Great Expectations (introducción)

### Actividades
- Definir reglas de calidad específicas por tabla del DW
- Clasificar reglas en críticas (bloquean pipeline) vs no críticas (solo alertan)
- Implementar validaciones antes de la carga (source data quality)
- Implementar validaciones después de la carga (target data quality)
- Crear reportes de calidad con métricas
- Implementar reconciliación: comparar conteos y sumas entre source y target
- Decidir criterios de fallo: cuándo detener el pipeline vs cuándo continuar
- Documentar supuestos y limitaciones del dato

---

## Resultado de la Unidad 2

✅ Código Python profesional y mantenible
✅ Pipeline ETL completo y funcional
✅ Dominio de pandas para transformaciones
✅ Carga eficiente al Data Warehouse
✅ Validaciones de calidad integradas
✅ Pipeline idempotente y reproducible
✅ Base sólida para orquestación

---

# UNIDAD 3 — ORQUESTACIÓN DE PIPELINES CON APACHE AIRFLOW

## Objetivo
Aprender a orquestar pipelines de datos de forma profesional, controlando dependencias, scheduling, retries y observabilidad. Al finalizar la unidad, el estudiante será capaz de llevar un ETL batch a un entorno orquestado, monitoreado y operable, listo para producción.

## Proyecto de la Unidad
Orquestación completa del **ETL desarrollado en la Unidad 2** utilizando **Apache Airflow**, con DAGs bien diseñados, manejo de dependencias, retries, alertas y monitoreo básico de ejecuciones.

---

## Módulo 1 — Fundamentos de Orquestación de Datos

### Fundamentos
- Qué es orquestación y por qué es crítica en Data Engineering
- Diferencia entre orquestación y ejecución
- DAGs (Directed Acyclic Graphs) como modelo mental
- Conceptos clave: dependencias, scheduling, backfills, retries
- Problemas comunes sin orquestación: ejecuciones manuales, falta de visibilidad, reintentos ad-hoc
- Comparación de herramientas: Airflow, Prefect, Dagster, Mage

### Actividades
- Analizar el ETL actual sin orquestación y detectar riesgos operacionales
- Identificar todas las dependencias entre tareas del ETL
- Definir qué partes del ETL deben ser tareas independientes
- Diseñar el DAG conceptualmente (sin código, solo flujo lógico)
- Documentar decisiones de diseño del DAG

---

## Módulo 2 — Arquitectura y Componentes de Apache Airflow

### Fundamentos
- Componentes principales: Scheduler, Webserver, Executor, Workers
- Metadata Database: qué almacena y por qué es importante
- DAGs, Tasks, Operators y Sensors
- Airflow como framework de orquestación, no como motor de ejecución
- Tipos de Executors: SequentialExecutor, LocalExecutor, CeleryExecutor, KubernetesExecutor
- Conceptos de idempotencia en Airflow
- Airflow UI: navegación y funcionalidades clave

### Actividades
- Instalar Apache Airflow en entorno local (Docker Compose recomendado)
- Explorar la UI: DAGs, Logs, Graph View, Gantt View
- Entender la metadata database: explorar tablas de ejecuciones
- Analizar la estructura interna de un DAG de ejemplo
- Mapear componentes de Airflow con necesidades del proyecto ETL

---

## Módulo 3 — Diseño de DAGs Profesionales

### Fundamentos
- Principios de diseño de DAGs: simplicidad, legibilidad, mantenibilidad
- Single Responsibility Principle por task
- Atomicidad de tareas: cada task debe ser indivisible
- Naming conventions y documentación
- Backfills: cómo funcionan y cuándo usarlos
- Catchup: cuándo habilitarlo y cuando deshabilitarlo
- Parámetros de configuración: start_date, schedule_interval, tags
- Dynamic DAG generation (cuando es apropiado)

### Actividades
- Diseñar el DAG del ETL aplicando principios de diseño
- Dividir el ETL en tareas atómicas y bien nombradas
- Definir dependencias explícitas entre tareas (task1 >> task2)
- Configurar parámetros del DAG (schedule, retries, retry_delay)
- Documentar el DAG con descripciones claras
- Validar que el diseño es legible y escalable

---

## Módulo 4 — Implementación del DAG del ETL

### Fundamentos
- Operators disponibles: PythonOperator, BashOperator, EmailOperator
- Uso correcto de context y templates ({{ ds }}, {{ execution_date }})
- XComs: compartir datos entre tareas (cuándo usarlos y cuándo evitarlos)
- TaskGroups: organización visual de tareas relacionadas
- Branching: BranchPythonOperator para flujos condicionales
- Separación entre lógica de orquestación y lógica de negocio
- Evitar lógica compleja dentro de la definición del DAG

### Actividades
- Implementar el DAG completo del ETL en Airflow
- Crear tasks para: extract_customers, extract_products, extract_orders
- Crear tasks para: transform_dimensions, transform_facts
- Crear tasks para: load_dimensions, load_facts, validate_quality
- Conectar tasks con scripts del proyecto ETL (import desde módulos)
- Configurar retries y timeouts por task
- Ejecutar el pipeline manualmente desde la UI
- Verificar logs y detectar errores

---

## Módulo 5 — Manejo de Errores, Retries y Alertas

### Fundamentos
- Estrategias de retry: cuántos reintentos y con qué delay
- Exponential backoff
- Callbacks: on_failure_callback, on_success_callback, on_retry_callback
- SLAs (Service Level Agreements) en Airflow
- Configuración de alertas por email y Slack
- Manejo de fallos parciales vs fallos totales
- Estrategias de recuperación y rollback

### Actividades
- Configurar retries apropiados por tipo de task
- Implementar callbacks para notificaciones
- Configurar alertas por email para fallos críticos
- Simular fallos en diferentes tasks y analizar comportamiento
- Implementar lógica de recuperación ante fallos
- Documentar estrategia de alertas y escalamiento

---

## Módulo 6 — Monitoreo, Logging y Debugging

### Fundamentos
- Niveles de logging en Airflow
- Cómo leer y entender logs de ejecución
- Task Instance States: success, failed, running, skipped, up_for_retry
- DAG Run States: success, failed, running
- Métricas clave de Airflow: task duration, DAG duration, success rate
- Debugging de DAGs: errores comunes y cómo solucionarlos
- Conexiones y variables en Airflow

### Actividades
- Configurar logging estructurado en tasks
- Analizar logs de ejecuciones exitosas y fallidas
- Identificar cuellos de botella en el pipeline
- Crear conexiones para bases de datos
- Usar Variables de Airflow para configuración
- Implementar monitoreo básico de métricas
- Preparar el DAG para producción

---

## Resultado de la Unidad 3

✅ Pipeline ETL completamente orquestado con Airflow
✅ DAGs bien diseñados y mantenibles
✅ Manejo robusto de errores y retries
✅ Sistema de alertas configurado
✅ Monitoreo y observabilidad básica
✅ Preparación para ambientes cloud

---

# UNIDAD 4 — INFRAESTRUCTURA CLOUD Y ARQUITECTURAS MODERNAS

## Objetivo
Aprender a diseñar e implementar infraestructura de datos en la nube, entendiendo servicios cloud clave, IAC (Infrastructure as Code), y arquitecturas modernas escalables. Al finalizar la unidad, el estudiante será capaz de migrar pipelines locales a entornos cloud profesionales.

## Proyecto de la Unidad
Migración completa del **pipeline ETL orquestado** hacia **AWS**, utilizando servicios gestionados (RDS, S3, EC2/ECS), implementando infraestructura como código con Terraform, y aplicando buenas prácticas de seguridad y costos.

---

## Módulo 1 — Introducción a Cloud Computing para Data Engineering

### Fundamentos
- Qué es cloud computing y por qué es esencial para datos
- Modelos de servicio: IaaS, PaaS, SaaS
- Principales proveedores: AWS, GCP, Azure (comparación)
- Ventajas del cloud: elasticidad, escalabilidad, pay-as-you-go
- Desventajas y consideraciones: costos, vendor lock-in, latencia
- Shared Responsibility Model
- Regiones, zonas de disponibilidad y edge locations
- Principios de diseño cloud-native

### Actividades
- Crear cuenta en AWS (free tier)
- Explorar la consola de AWS
- Entender el modelo de facturación y costos
- Comparar servicios equivalentes entre AWS, GCP y Azure
- Diseñar arquitectura cloud del proyecto (diagrama conceptual)

---

## Módulo 2 — Servicios Clave de AWS para Data Engineering

### Fundamentos
- **S3 (Simple Storage Service)**: buckets, objetos, versionamiento, lifecycle policies
- **RDS (Relational Database Service)**: PostgreSQL gestionado, backups, réplicas
- **EC2 (Elastic Compute Cloud)**: instancias, tipos, security groups
- **IAM (Identity and Access Management)**: usuarios, roles, políticas, least privilege
- **VPC (Virtual Private Cloud)**: subnets, routing, security
- **CloudWatch**: logs, métricas, alarmas
- Comparación: servicios gestionados vs self-managed

### Actividades
- Crear un bucket de S3 para staging de datos
- Provisionar una instancia RDS PostgreSQL
- Configurar security groups apropiados
- Crear roles IAM con permisos mínimos necesarios
- Migrar el Data Warehouse local a RDS
- Subir archivos CSV al S3

---

## Módulo 3 — Infrastructure as Code (IaC) con Terraform

### Fundamentos
- Qué es Infrastructure as Code y por qué es esencial
- Problemas de gestión manual de infraestructura
- Terraform: providers, resources, variables, outputs
- Estado de Terraform (state file)
- Sintaxis HCL (HashiCorp Configuration Language)
- Workflow: init, plan, apply, destroy
- Módulos reutilizables
- Best practices: versionamiento, remote state, workspaces

### Actividades
- Instalar Terraform localmente
- Crear configuración Terraform para el proyecto
- Definir recursos: S3, RDS, security groups, IAM roles
- Parametrizar configuración con variables
- Aplicar la infraestructura con terraform apply
- Versionar código de infraestructura en Git
- Documentar decisiones de infraestructura

---

## Módulo 4 — Despliegue de Airflow en la Nube

### Fundamentos
- Opciones para correr Airflow en cloud: MWAA, Astronomer, self-hosted
- Amazon MWAA (Managed Workflows for Apache Airflow)
- Arquitectura de Airflow en cloud
- Gestión de dependencias y plugins
- Configuración de conexiones y secretos
- Escalabilidad de workers
- Costos de Airflow gestionado vs self-hosted

### Actividades
- Decidir entre MWAA, Astronomer o self-hosted (justificar)
- Desplegar Airflow en la nube (opción elegida)
- Migrar DAGs del entorno local al cloud
- Configurar conexiones a RDS y S3
- Ajustar código para trabajar con recursos cloud
- Validar ejecución completa del pipeline en cloud
- Optimizar configuración de workers

---

## Módulo 5 — Arquitectura Lambda y Data Lakes

### Fundamentos
- Arquitectura Lambda: batch layer + speed layer + serving layer
- Limitaciones de la arquitectura Lambda
- Kappa Architecture como alternativa
- Concepto de Data Lake: almacenamiento crudo vs curado
- Arquitectura Medallion: Bronze, Silver, Gold
- Organización de datos en S3: particiones, prefijos
- Formatos de archivo: CSV, JSON, Parquet, Avro (comparación)
- Data Catalog: AWS Glue, metadatos

### Actividades
- Diseñar la arquitectura completa del proyecto (Lambda o Medallion)
- Implementar capas en S3: bronze (raw), silver (cleaned), gold (aggregated)
- Reorganizar datos con particiones eficientes (por fecha, región)
- Convertir datos a formato Parquet
- Documentar la arquitectura end-to-end con diagramas
- Comparar performance de queries sobre CSV vs Parquet

---

## Módulo 6 — Seguridad, Costos y Buenas Prácticas Cloud

### Fundamentos
- Principio de mínimo privilegio aplicado
- Cifrado en tránsito y en reposo
- Gestión de secretos: AWS Secrets Manager, Parameter Store
- Auditoría con CloudTrail
- Monitoreo de costos y presupuestos
- Tagging estratégico de recursos
- Auto-scaling y optimización de costos
- Backup y disaster recovery

### Actividades
- Implementar cifrado en S3 y RDS
- Configurar AWS Secrets Manager para credenciales
- Crear políticas IAM siguiendo least privilege
- Configurar alarmas de costos en CloudWatch
- Implementar tagging consistente en todos los recursos
- Crear plan de backup y recuperación
- Auditar la infraestructura completa

---

## Resultado de la Unidad 4

✅ Pipeline completamente migrado a la nube (AWS)
✅ Infraestructura como código con Terraform
✅ Arquitectura Medallion implementada en S3
✅ Airflow desplegado y operacional en cloud
✅ Seguridad y gestión de costos implementadas
✅ Preparación para procesamiento Big Data

---

# UNIDAD 5 — DATA LAKES Y ALMACENAMIENTO MODERNO

## Objetivo
Comprender los principios de diseño de Data Lakes modernos, formatos de archivo optimizados, y estrategias de organización de datos a gran escala. Al finalizar la unidad, el estudiante será capaz de diseñar e implementar un Data Lake profesional con buenas prácticas de particionamiento, catalogación y governance.

## Proyecto de la Unidad
Implementación de un **Data Lake en S3** con arquitectura Medallion (Bronze-Silver-Gold), usando formatos columnar (Parquet), particionamiento estratégico, catalogación con AWS Glue, y queries eficientes con Amazon Athena.

---

## Módulo 1 — Fundamentos de Data Lakes

### Fundamentos
- Data Lake vs Data Warehouse: diferencias y casos de uso
- Problemas que resuelven los Data Lakes
- Data Swamp: cómo evitar que un Data Lake se convierta en pantano
- Arquitectura Medallion en detalle: Bronze, Silver, Gold
- Schema-on-read vs schema-on-write
- Separación de almacenamiento y cómputo
- Data Lake vs Data Lakehouse (Delta Lake, Iceberg, Hudi)

### Actividades
- Analizar casos de uso donde Data Lake es superior a Data Warehouse
- Diseñar la estrategia de zonas del Data Lake (Bronze, Silver, Gold)
- Definir qué datos irán en cada capa
- Establecer contratos de calidad por capa
- Documentar la estrategia de gobierno del Data Lake

---

## Módulo 2 — Formatos de Archivo y Compresión

### Fundamentos
- Formatos row-based: CSV, JSON, Avro
- Formatos columnar: Parquet, ORC
- Trade-offs: performance de lectura vs escritura
- Compresión: Snappy, Gzip, LZO, Zstandard
- Parquet en profundidad: schema, encoding, metadata
- Predicate pushdown y projection pushdown
- Evolución de esquemas
- Cuándo usar cada formato

### Actividades
- Convertir datos CSV a Parquet con PyArrow
- Comparar tamaño de archivo: CSV vs JSON vs Parquet
- Medir performance de lectura por formato
- Aplicar diferentes compresiones y medir impacto
- Implementar schema evolution en Parquet
- Escribir datos particionados en Parquet
- Validar metadata de archivos Parquet

---

## Módulo 3 — Particionamiento y Organización de Datos

### Fundamentos
- Estrategias de particionamiento: por fecha, por región, por categoría
- Hive-style partitioning: year=2024/month=01/day=15
- Over-partitioning y sus problemas
- Bucketing y clustering
- Impacto del particionamiento en performance de queries
- Reorganización de particiones (compaction)
- Pruning de particiones

### Actividades
- Diseñar estrategia de particionamiento para el proyecto
- Implementar particionamiento por fecha en capa Bronze
- Implementar particionamiento multi-nivel en capa Silver
- Comparar performance: datos sin particionar vs particionados
- Identificar y resolver problemas de over-partitioning
- Documentar estrategia de particionamiento

---

## Módulo 4 — AWS Glue Data Catalog y Crawlers

### Fundamentos
- Qué es un Data Catalog y por qué es esencial
- AWS Glue: componentes y arquitectura
- Crawlers: detección automática de esquemas
- Tablas, databases y particiones en Glue
- Integración con S3, Athena, Redshift Spectrum
- Schema registry y versionamiento
- Data Catalog como fuente de verdad

### Actividades
- Configurar AWS Glue Data Catalog
- Crear crawlers para detectar esquemas en S3
- Ejecutar crawlers y revisar tablas generadas
- Corregir schemas incorrectamente detectados
- Gestionar particiones automáticamente
- Consultar el catálogo programáticamente (boto3)
- Integrar el catálogo con el pipeline ETL

---

## Módulo 5 — Queries sobre Data Lake con Amazon Athena

### Fundamentos
- Amazon Athena: SQL sobre S3
- Arquitectura serverless
- Presto/Trino como motor de queries
- Costos basados en datos escaneados
- Optimización de queries: partitioning, columnar format, compression
- CREATE TABLE AS SELECT (CTAS)
- Views y tablas optimizadas
- Limitaciones de Athena

### Actividades
- Crear tablas en Athena apuntando al Data Lake
- Escribir queries analíticos sobre datos en S3
- Medir costos de queries con diferentes estrategias
- Optimizar queries con partitioning y formato Parquet
- Crear views y CTAS para tablas agregadas
- Comparar performance: Athena vs PostgreSQL
- Implementar queries para reportes de negocio

---

## Módulo 6 — Governance y Buenas Prácticas en Data Lakes

### Fundamentos
- Data Governance aplicado a Data Lakes
- Metadata management
- Data lineage tracking
- Data discovery y catalogación
- Control de acceso granular con AWS Lake Formation
- Versionamiento de datos
- Auditoría y compliance
- Estrategias de retención y archivado

### Actividades
- Implementar naming conventions consistentes
- Documentar lineage de datos en el Data Lake
- Configurar permisos granulares con Lake Formation
- Implementar versionamiento en datasets críticos
- Crear políticas de retención y lifecycle
- Auditar accesos a datos sensibles
- Preparar el Data Lake para producción

---

## Resultado de la Unidad 5

✅ Data Lake profesional con arquitectura Medallion
✅ Datos en formato Parquet optimizado
✅ Particionamiento estratégico implementado
✅ Catalogación completa con AWS Glue
✅ Queries eficientes con Athena
✅ Governance y buenas prácticas aplicadas
✅ Base sólida para Big Data con Spark

---

# UNIDAD 6 — BIG DATA CON APACHE SPARK

## Objetivo
Aprender a procesar grandes volúmenes de datos de forma distribuida utilizando Apache Spark. Comprender la arquitectura de Spark, optimización de jobs, y cuándo usar procesamiento distribuido vs tradicional. Al finalizar la unidad, el estudiante será capaz de construir pipelines batch escalables con Spark.

## Proyecto de la Unidad
Reimplementación del **pipeline ETL utilizando PySpark**, procesando datos del Data Lake, aplicando transformaciones distribuidas, optimizando performance, y escribiendo resultados optimizados de vuelta al Data Lake y Data Warehouse.

---

## Módulo 1 — Introducción a Big Data y Apache Spark

### Fundamentos
- Qué es Big Data y cuándo es realmente necesario
- Limitaciones del procesamiento single-node
- Historia de Big Data: Hadoop MapReduce, HDFS
- Apache Spark: motor de procesamiento distribuido unificado
- Spark vs Hadoop MapReduce
- Componentes del ecosistema Spark: Core, SQL, Streaming, MLlib, GraphX
- Casos de uso reales de Spark en la industria
- Cuándo NO usar Spark

### Actividades
- Analizar el volumen de datos del proyecto y justificar uso de Spark
- Instalar PySpark localmente
- Ejecutar ejemplos básicos de transformaciones
- Comparar performance: pandas vs Spark en datasets pequeños
- Identificar casos de uso de Spark en el proyecto

---

## Módulo 2 — Arquitectura y Conceptos Fundamentales de Spark

### Fundamentos
- Arquitectura master-worker: Driver, Executors, Cluster Manager
- RDDs (Resilient Distributed Datasets): inmutabilidad, lazy evaluation
- Transformaciones vs Acciones
- Lineage y fault tolerance
- DataFrames y Datasets: abstracción de alto nivel
- Catalyst Optimizer: optimización de queries
- Tungsten: optimización de ejecución
- Particiones y paralelismo
- Shuffles: qué son y por qué son costosos

### Actividades
- Analizar la arquitectura de un job Spark
- Crear RDDs y aplicar transformaciones básicas
- Entender el DAG de ejecución (Spark UI)
- Explorar Spark UI: stages, tasks, executors
- Identificar shuffles en transformaciones
- Comparar RDDs vs DataFrames

---

## Módulo 3 — PySpark DataFrames y Spark SQL

### Fundamentos
- Crear DataFrames: desde archivos, desde RDDs, desde pandas
- Esquemas: inferencia vs explícito
- Operaciones comunes: select, filter, groupBy, join
- Funciones built-in: col, lit, when, concat, date functions
- UDFs (User Defined Functions): cuándo usarlas y su costo
- Window functions en Spark
- Joins distribuidos: broadcast join vs shuffle join
- Optimización automática de joins
- Spark SQL: queries SQL sobre DataFrames

### Actividades
- Leer datos del Data Lake (Parquet) en DataFrames
- Aplicar transformaciones del ETL usando PySpark
- Implementar joins entre dimensiones y hechos
- Usar window functions para análisis
- Comparar performance: UDFs vs funciones built-in
- Optimizar joins con broadcast
- Escribir queries SQL complejos en Spark

---

## Módulo 4 — Optimización de Performance en Spark

### Fundamentos
- Particionamiento: número óptimo de particiones
- Repartition vs Coalesce
- Caching y persistence: cuándo y cómo usar
- Broadcast variables
- Accumulators
- Skew handling: detectar y resolver data skew
- Adaptive Query Execution (AQE)
- Configuración de memoria: executor memory, driver memory
- Tuning de Spark: configuraciones críticas
- Monitoreo con Spark UI

### Actividades
- Analizar el Spark UI para identificar cuellos de botella
- Optimizar número de particiones para el proyecto
- Implementar caching en DataFrames reutilizados
- Usar broadcast para joins pequeños
- Detectar y resolver data skew
- Ajustar configuración de memoria y cores
- Medir y documentar mejoras de performance

---

## Módulo 5 — Integración de Spark con Data Lake y Data Warehouse

### Fundamentos
- Lectura eficiente de Parquet particionado
- Predicate pushdown y partition pruning
- Escritura de resultados en Parquet
- Particiones dinámicas en escritura
- Modos de escritura: overwrite, append, errorifexists
- Conectividad JDBC con Data Warehouse
- Carga masiva a PostgreSQL/Redshift
- Pipeline batch end-to-end: Lake → Spark → DW

### Actividades
- Leer datos particionados del Data Lake con Spark
- Aplicar transformaciones complejas
- Escribir resultados en formato Parquet particionado
- Cargar datos agregados al Data Warehouse
- Implementar el pipeline completo: S3 → Spark → S3 → RDS
- Validar integridad de datos entre Lake y DW
- Optimizar lectura y escritura

---

## Módulo 6 — Buenas Prácticas y Antipatrones en Spark

### Fundamentos
- Cuándo Spark es overkill (small data)
- Antipatrones comunes: collect() en grandes datasets, UDFs excesivos
- Costos ocultos del procesamiento distribuido
- Debugging en entornos distribuidos
- Testing de jobs Spark
- Manejo de errores y recuperación
- Diseño mantenible de jobs Spark
- Versionamiento y CI/CD para Spark
- Spark en contenedores (Docker, Kubernetes)

### Actividades
- Revisar código Spark y detectar antipatrones
- Refactorizar jobs siguiendo buenas prácticas
- Implementar manejo de errores robusto
- Crear tests unitarios para transformaciones
- Documentar decisiones técnicas del pipeline Spark
- Preparar jobs para entorno productivo
- Integrar Spark con Airflow

---

## Resultado de la Unidad 6

✅ Pipeline batch distribuido con Apache Spark
✅ Procesamiento eficiente de grandes volúmenes
✅ Jobs optimizados y escalables
✅ Integración completa Data Lake ↔ DW
✅ Dominio de performance tuning
✅ Código production-ready
✅ Preparación para streaming en tiempo real

---

# UNIDAD 7 — STREAMING DE DATOS EN TIEMPO REAL CON APACHE KAFKA

## Objetivo
Aprender a diseñar y operar pipelines de datos en tiempo real, entendiendo arquitecturas orientadas a eventos, garantías de entrega, procesamiento con estado, y patrones de streaming modernos. Al finalizar la unidad, el estudiante será capaz de construir arquitecturas de streaming confiables y escalables basadas en Apache Kafka.

## Proyecto de la Unidad
Implementación de un **pipeline de streaming con Apache Kafka**, que ingesta eventos en tiempo real de un e-commerce (clicks, compras, inventario), los procesa con Kafka Streams o Flink, y los integra con el Data Lake y Data Warehouse para análisis en tiempo real.

---

## Módulo 1 — Fundamentos de Streaming y Event-Driven Architectures

### Fundamentos
- Procesamiento batch vs streaming: diferencias fundamentales
- Arquitecturas orientadas a eventos (Event-Driven Architecture)
- Event sourcing y event logs
- Latencia vs throughput: trade-offs
- Casos de uso reales: fraude, recomendaciones, IoT, monitoreo
- Kappa Architecture: streaming-first
- Lambda vs Kappa: comparación y elección
- Cuándo streaming es necesario y cuándo es sobre-ingeniería

### Actividades
- Analizar casos donde batch no es suficiente
- Identificar eventos del dominio e-commerce: user_click, add_to_cart, purchase, inventory_change
- Definir qué datos deben fluir en tiempo real vs batch
- Establecer SLAs de latencia para el sistema
- Documentar requerimientos de consistencia eventual
- Diseñar arquitectura conceptual del sistema de streaming

---

## Módulo 2 — Arquitectura y Conceptos Fundamentales de Apache Kafka

### Fundamentos
- Apache Kafka como distributed event log
- Componentes clave: Brokers, Producers, Consumers
- Topics: organización lógica de eventos
- Partitions: paralelismo y ordenamiento
- Offsets: posición en el log
- Consumer groups: escalabilidad horizontal
- Replicación y durabilidad (ISR - In-Sync Replicas)
- ZooKeeper vs KRaft (Kafka sin ZooKeeper)
- Garantías de Kafka: ordenamiento, durabilidad, disponibilidad

### Actividades
- Instalar Kafka localmente (Docker Compose)
- Explorar arquitectura: brokers, topics, partitions
- Diseñar estrategia de topics para el proyecto
- Definir número de particiones por topic (justificar)
- Configurar replicación y factor de replicación
- Analizar impacto del particionamiento en throughput
- Documentar arquitectura Kafka del proyecto

---

## Módulo 3 — Producción y Consumo de Eventos

### Fundamentos
- Producers: configuración y optimización
- Serialización de mensajes: JSON, Avro, Protobuf
- Message keys: particionamiento y ordenamiento
- Idempotencia en producers
- Batching y compresión
- Consumers: configuración y patrones de consumo
- Offset management: auto-commit vs manual commit
- Semánticas de entrega: at-most-once, at-least-once, exactly-once
- Backpressure y rate limiting
- Manejo de errores: dead letter queues

### Actividades
- Implementar producers de eventos para: clicks, purchases, inventory
- Configurar serialización con Avro y schema registry
- Definir claves de particionamiento apropiadas
- Implementar consumers confiables con manejo de errores
- Configurar consumer groups para escalabilidad
- Implementar exactly-once semantics
- Simular fallos y validar recuperación
- Monitorear lag de consumers

---

## Módulo 4 — Procesamiento de Streams con Estado

### Fundamentos
- Stream processing vs message passing simple
- Procesamiento stateless vs stateful
- State stores en Kafka Streams
- Ventanas de tiempo: tumbling, sliding, session windows
- Event time vs processing time vs ingestion time
- Watermarks: manejo de eventos tardíos
- Joins en streams: stream-stream, stream-table, table-table
- Agregaciones sobre ventanas
- Changelog streams y compacted topics
- Exactamente-once en procesamiento con estado

### Actividades
- Implementar transformaciones stateless: filtros, mappings
- Implementar agregaciones con ventanas de tiempo
- Calcular métricas en tiempo real: ventas por minuto, inventario actual
- Procesar eventos con estado: sesiones de usuario, carrito activo
- Implementar joins entre streams
- Manejar eventos tardíos y out-of-order
- Persistir estado de forma confiable
- Validar exactitud de resultados

---

## Módulo 5 — Integración de Kafka con Data Lake y Data Warehouse

### Fundamentos
- Kafka como buffer entre sistemas
- Kafka Connect: framework de integración
- Source connectors vs Sink connectors
- Persistencia de streams en S3 (Kafka Connect S3 Sink)
- Streaming a Data Warehouse (JDBC Sink, Snowflake Connector)
- Microbatch ingestion
- Consistencia entre batch y streaming (Lambda Architecture)
- Schema evolution y compatibilidad

### Actividades
- Configurar Kafka Connect
- Implementar S3 Sink Connector para persistir eventos en Data Lake
- Particionar eventos por fecha en S3
- Implementar connector a RDS/Redshift
- Validar consistencia entre datos batch y streaming
- Diseñar pipeline híbrido: streaming para real-time, batch para histórico
- Reconciliar datos entre capas

---

## Módulo 6 — Buenas Prácticas, Antipatrones y Producción

### Fundamentos
- Cuándo NO usar Kafka (overkill para casos simples)
- Antipatrones comunes: topic explosion, mega-consumers, schemas rígidos
- Costos operativos de Kafka en producción
- Monitoreo de Kafka: métricas críticas (lag, throughput, errors)
- Observabilidad: logs, traces, métricas
- Evolución de esquemas: backward/forward compatibility
- Testing de pipelines de streaming
- Disaster recovery y backups
- Seguridad: autenticación, autorización, cifrado

### Actividades
- Detectar antipatrones en el pipeline de streaming
- Implementar monitoreo completo con Prometheus/Grafana
- Configurar alertas por lag elevado
- Implementar estrategia de evolución de esquemas
- Crear tests de integración para el pipeline
- Documentar arquitectura y contratos de eventos
- Implementar seguridad básica (SASL/SSL)
- Preparar el sistema de streaming para producción

---

## Resultado de la Unidad 7

✅ Pipeline de streaming en tiempo real con Kafka
✅ Procesamiento con estado confiable
✅ Integración batch + streaming (Lambda/Kappa)
✅ Monitoreo y observabilidad completa
✅ Sistema production-ready
✅ Arquitectura defendible en entrevistas
✅ Perfil completo de Data Engineer mid-level

---

# UNIDAD 8 — DATA QUALITY, TESTING, GOVERNANCE Y PREPARACIÓN PARA PRODUCCIÓN

## Objetivo
Aprender a operar datos como un producto, garantizando calidad, confiabilidad, trazabilidad y gobernanza. Al finalizar la unidad, el estudiante será capaz de llevar pipelines batch y streaming a producción con controles, testing, documentación y estándares esperados en empresas reales.

## Proyecto de la Unidad
Endurecimiento completo del ecosistema de datos construido en las Unidades 1–7, incorporando **data quality frameworks, testing automatizado, contratos de datos, documentación profesional, lineage tracking y prácticas de gobierno**, dejando el proyecto production-ready y optimizado para entrevistas técnicas.

---

## Módulo 1 — Data Quality como Responsabilidad del Data Engineer

### Fundamentos
- Qué es data quality más allá de null checks
- Dimensiones de calidad: exactitud, completitud, consistencia, validez, unicidad, frescura, integridad
- Data quality en batch vs streaming
- Impacto del dato incorrecto: costos de negocio, pérdida de confianza
- Data quality como contrato entre productores y consumidores
- Frameworks de data quality: Great Expectations, Deequ, Monte Carlo
- Data observability: logs, métricas, alertas
- SLAs y SLOs de datos

### Actividades
- Definir dimensiones de calidad por cada dataset del proyecto
- Clasificar reglas de calidad en críticas vs no críticas
- Implementar validaciones con Great Expectations
- Crear expectation suites para cada tabla
- Configurar checkpoints automáticos en el pipeline
- Generar reportes de data quality
- Documentar supuestos, limitaciones y SLAs de cada dataset

---

## Módulo 2 — Testing de Pipelines de Datos

### Fundamentos
- Diferencias entre testing de software y testing de datos
- Pirámide de testing aplicada a datos
- Unit tests: testing de transformaciones aisladas
- Integration tests: testing de flujo end-to-end
- Testing de esquemas y contratos
- Testing de idempotencia
- Testing de data quality rules
- Property-based testing para datos
- Mocking de fuentes de datos
- CI/CD para pipelines de datos

### Actividades
- Implementar unit tests para funciones de transformación (pytest)
- Crear integration tests para el pipeline completo
- Testear idempotencia ejecutando pipelines múltiples veces
- Validar esquemas de entrada y salida
- Simular datos corruptos y validar manejo de errores
- Implementar tests de data quality en CI/CD
- Configurar GitHub Actions / GitLab CI para testing automático
- Medir cobertura de tests

---

## Módulo 3 — Observabilidad y Monitoreo de Datos

### Fundamentos
- Observabilidad vs monitoreo vs logging
- Tres pilares de observabilidad: logs, métricas, traces
- Métricas clave de pipelines: volumen, frescura, calidad, SLA compliance
- Monitoreo de pipelines batch: duración, success rate, data drift
- Monitoreo de pipelines streaming: lag, throughput, latencia
- Alertas accionables: evitar alert fatigue
- Dashboards efectivos: qué visualizar
- Incident response y post-mortems
- SLIs, SLOs y error budgets para datos

### Actividades
- Definir métricas críticas para el proyecto completo
- Implementar logging estructurado (JSON logs)
- Configurar Prometheus para recolección de métricas
- Crear dashboards en Grafana para visualización
- Configurar alertas por fallos críticos (Slack, PagerDuty)
- Implementar health checks en pipelines
- Simular incidentes y practicar respuesta
- Documentar runbooks de operación

---

## Módulo 4 — Data Lineage, Catalogación y Governance

### Fundamentos
- Qué es data governance (visión práctica, no teórica)
- Data ownership: quién es responsable de qué
- Data lineage: rastreo de origen y transformaciones
- Data discovery y catalogación: hacer datos descubribles
- Metadata management: técnico vs de negocio
- Data contracts: acuerdos entre productores y consumidores
- Evolución controlada de esquemas
- Data privacy y compliance (GDPR, CCPA básico)
- Herramientas: DataHub, Amundsen, Atlan

### Actividades
- Definir data owners para cada dataset del proyecto
- Documentar lineage completo del pipeline (fuente → transformaciones → destino)
- Implementar data catalog con DataHub o similar
- Diseñar contratos de datos entre sistemas
- Documentar evolución de esquemas (schema registry)
- Simular ruptura de contrato y estrategia de mitigación
- Implementar versionamiento semántico de datasets
- Marcar datos sensibles y aplicar controles

---

## Módulo 5 — Seguridad, Compliance y Hardening de Producción

### Fundamentos
- Principio de mínimo privilegio (least privilege)
- Gestión de secretos: Vault, Secrets Manager
- Control de acceso basado en roles (RBAC)
- Cifrado en tránsito y en reposo
- Separación de entornos: dev, staging, production
- Network security: VPCs, security groups, private subnets
- Auditoría de accesos a datos
- Compliance básico: GDPR, HIPAA, SOC 2
- Riesgos comunes en producción: credenciales expuestas, datos sin cifrar
- Disaster recovery y business continuity

### Actividades
- Revisar y aplicar least privilege en todos los recursos
- Migrar credenciales a AWS Secrets Manager
- Implementar cifrado en RDS y S3
- Configurar separación de entornos (cuentas AWS separadas)
- Auditar logs de acceso con CloudTrail
- Implementar network isolation con VPCs
- Crear plan de disaster recovery y backups
- Documentar políticas de seguridad
- Simular recuperación ante desastres

---

## Módulo 6 — Portfolio Profesional y Preparación para Entrevistas

### Fundamentos
- Cómo los reclutadores y hiring managers evalúan proyectos
- Qué decisiones técnicas esperan que expliques
- Señales de seniority en Data Engineering
- Storytelling técnico: cómo presentar tu trabajo
- Errores comunes en entrevistas técnicas
- System design interviews para Data Engineering
- Comportamental: situaciones STAR
- Preguntas técnicas comunes: SQL, Python, Spark, Kafka, Cloud

### Actividades
- Refinar todos los READMEs con contexto, arquitectura, decisiones
- Crear diagrama de arquitectura end-to-end profesional
- Documentar trade-offs y decisiones técnicas clave
- Preparar explicación de 5 minutos del proyecto completo
- Crear portfolio técnico (GitHub Pages, personal website)
- Practicar system design: "diseña un pipeline de datos para..."
- Simular entrevistas técnicas (mock interviews)
- Preparar respuestas STAR para preguntas comportamentales
- Optimizar LinkedIn y CV para Data Engineering

---

## Resultado de la Unidad 8

✅ Pipelines con data quality frameworks integrados
✅ Testing automatizado completo (unit + integration)
✅ Observabilidad y monitoreo en producción
✅ Lineage y catalogación implementados
✅ Contratos y governance de datos definidos
✅ Seguridad y compliance aplicados
✅ Portfolio profesional completo y pulido
✅ Preparación sólida para entrevistas técnicas senior
✅ Sistema production-ready de nivel enterprise

---

# ROADMAP COMPLETADO 🎉

## Habilidades Adquiridas

### Fundamentos
- ✅ Modelado de datos (OLTP, OLAP, dimensional)
- ✅ SQL avanzado y optimización de queries
- ✅ Programación profesional en Python
- ✅ Estructuras de datos y algoritmos para datos

### Herramientas Core
- ✅ PostgreSQL / RDS
- ✅ Apache Airflow
- ✅ Apache Spark (PySpark)
- ✅ Apache Kafka (Streaming)
- ✅ AWS (S3, RDS, EC2, Glue, Athena, MWAA)

### Infraestructura
- ✅ Infrastructure as Code (Terraform)
- ✅ Arquitecturas cloud-native
- ✅ Data Lakes (Medallion Architecture)
- ✅ Formatos modernos (Parquet, Avro)

### Operaciones
- ✅ Data Quality frameworks
- ✅ Testing de pipelines
- ✅ Observabilidad y monitoreo
- ✅ Data Governance
- ✅ Seguridad y compliance

### Soft Skills
- ✅ Documentación técnica
- ✅ Storytelling técnico
- ✅ System design
- ✅ Interview preparation

---

## Perfil Resultante

**Data Engineer Mid-Level** con:
- Experiencia en arquitecturas batch y streaming
- Dominio de herramientas core del ecosistema
- Conocimiento de cloud computing (AWS)
- Prácticas de ingeniería de software aplicadas a datos
- Portfolio profesional demostrable
- Preparación completa para entrevistas técnicas

---

## Próximos Pasos Sugeridos

1. **Especialización**
   - Real-time analytics (Druid, Pinot)
   - Machine Learning Engineering
   - Data Platform Engineering

2. **Profundización**
   - Kubernetes para Data Engineering
   - dbt (data build tool)
   - Modern Data Stack (Fivetran, Airbyte, dbt Cloud)

3. **Certificaciones**
   - AWS Certified Data Analytics
   - Databricks Certified Data Engineer
   - Google Cloud Professional Data Engineer

4. **Contribuciones Open Source**
   - Apache projects (Spark, Kafka, Airflow)
   - Data quality tools
   - Developer tools

---

**Duración Estimada del Programa**: 6-8 meses (dedicación full-time) o 12-15 meses (part-time)

**Resultado Final**: Data Engineer production-ready con portfolio completo y preparación para roles mid-level en la industria.
