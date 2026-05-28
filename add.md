### Bloque 1: Persistencia en Ficheros y Formatos Estructurados

- **Concepto Raíz:** La persistencia mediante flujos (_streams_) representa la capacidad de una aplicación para realizar operaciones de entrada/salida (E/S) sobre medios físicos, abstrayendo el acceso al contenido mediante conductos de datos de texto o binarios.
- **Aplicación Práctica:** Se utiliza la clase `File` para gestionar metadatos y la existencia del archivo, mientras que los _streams_ (como `FileReader` o `BufferedReader`) ejecutan la lectura y escritura real de datos, siendo el formato **CSV** el estándar para el intercambio simple de información. En entornos profesionales, el manejo de excepciones como `IOException` es obligatorio para garantizar la resiliencia ante archivos inexistentes o malformados.
- **Puntos críticos:**
    - **`File` vs. _Streams_:** La clase `File` no lee ni escribe datos; solo manipula propiedades y rutas del sistema de archivos.
    - **`BufferedReader` / `BufferedWriter`:** Su uso es crítico para el rendimiento al minimizar los accesos directos al disco mediante un búfer de memoria.
    - **Análisis XML (DOM vs. SAX):** **DOM** carga el documento completo en memoria creando una estructura de árbol, mientras que **SAX** procesa el archivo línea a línea por eventos, siendo más eficiente para documentos de gran tamaño.
    - **`try-with-resources`:** Estructura esencial para el cierre automático de flujos, evitando fugas de memoria y bloqueos de archivos.

### Bloque 2: JDBC (Java Database Connectivity) y Conectores

- **Concepto Raíz:** JDBC actúa como una API puente estándar que permite a las aplicaciones Java ejecutar sentencias SQL de forma independiente al Sistema Gestor de Bases de Datos (SGBD) mediante el uso de un **Driver** específico.
- **Aplicación Práctica:** El ciclo de vida de una operación JDBC requiere establecer una `Connection`, crear un objeto `Statement` o `PreparedStatement`, procesar los resultados en un `ResultSet` y cerrar obligatoriamente todos los recursos para liberar memoria.
- **Puntos críticos:**
    - **`Statement` vs. `PreparedStatement`:** El simulacro enfatiza que `PreparedStatement` es superior por permitir **consultas parametrizadas**, lo que mejora la seguridad contra inyección SQL y reduce la compilación repetida de consultas.
    - **Métodos de `ResultSet`:** Es imperativo llamar a **`next()`** antes de leer cualquier dato para posicionar el cursor en la primera fila. Los métodos de acceso son tipados, como `getString()`, `getInt()` o `getDouble()`.
    - **`executeQuery()` vs. `executeUpdate()`:** El método `executeQuery()` se reserva exclusivamente para sentencias `SELECT`; su uso con un `INSERT` o `UPDATE` producirá un error (excepción).
    - **Estado de Conexión:** El método **`isClosed()`** devuelve `false` cuando la conexión está activa.

### Bloque 3: Lenguaje de Consulta Estructurado (SQL)

- **Concepto Raíz:** El modelo relacional utiliza el álgebra relacional para garantizar la integridad y coherencia de los datos mediante claves primarias (**PK**) y foráneas (**FK**).
- **Aplicación Práctica:** Las consultas permiten transformar datos brutos en información de negocio mediante filtrado (`WHERE`), ordenación (`ORDER BY`) y eliminación de duplicados (`DISTINCT`).
- **Puntos críticos:**
    - **`WHERE` vs. `HAVING`:** `WHERE` filtra filas individuales **antes** del agrupamiento; `HAVING` filtra los grupos resultantes **después** de aplicar funciones de agregación.
    - **Tipos de `JOIN`:** Un `INNER JOIN` devuelve solo coincidencias en ambas tablas, mientras que un **`LEFT JOIN`** mantiene todos los registros de la tabla izquierda aunque no tengan correspondencia en la derecha (rellenando con `NULL`).
    - **Integridad Referencial:** Reglas como `ON DELETE CASCADE` eliminan registros hijos automáticamente, mientras que `ON DELETE RESTRICT` bloquea la eliminación si existen dependencias.
    - **Control Transaccional:** El método **`commit()`** confirma los cambios permanentes en la base de datos, mientras que **`rollback()`** revierte cualquier cambio pendiente si ocurre un error.

### Bloque 4: Bases de Datos NoSQL (MongoDB)

- **Concepto Raíz:** El modelo NoSQL documental sustituye la rigidez de las tablas por **colecciones** y **documentos** (JSON/BSON), permitiendo esquemas dinámicos y escalabilidad horizontal.
- **Aplicación Práctica:** Se utiliza en escenarios de Big Data o microservicios donde la flexibilidad del esquema es prioritaria frente a la normalización estricta.
- **Puntos críticos:**
    - **Escalabilidad:** SQL escala típicamente de forma vertical (potencia del servidor), mientras que NoSQL escala de forma **horizontal** (_sharding_) mediante la distribución de datos en múltiples nodos.
    - **Manejo de Relaciones:** En lugar de `JOINs`, MongoDB utiliza **documentos embebidos** (anidación) o referencias para conectar información.
    - **Unidad de Almacenamiento:** El equivalente a una fila de SQL es el **Documento**, y el equivalente a una tabla es la **Colección**.

### Bloque 5: APIs, Frameworks y Patrones de Persistencia

- **Concepto Raíz:** La abstracción de la persistencia permite separar la lógica de negocio del acceso directo a los datos, facilitando el mantenimiento y la escalabilidad del software.
- **Aplicación Práctica:** El uso de **APIs REST** mediante verbos HTTP (GET, POST, PUT, DELETE) permite que clientes externos interactúen con los datos de forma segura sin conexión directa a la base de datos.
- **Puntos críticos:**
    - **Patrón DAO (_Data Access Object_):** Patrón que mejora la separación entre la persistencia y la lógica de negocio, centralizando el acceso a datos.
    - **Active Record:** Patrón de mapeo donde cada clase representa una tabla y cada instancia (objeto) representa una fila, encapsulando tanto el acceso a datos como la lógica de negocio.
    - **Mapeo Objeto-Relacional (ORM):** Herramientas que automatizan la traducción entre el modelo de objetos de Java y el modelo relacional de la base de datos, reduciendo la necesidad de SQL manual.

### Bloque 6: Administración y Seguridad de Bases de Datos

- **Concepto Raíz:** La administración técnica garantiza la organización, seguridad y disponibilidad de los datos mediante la gestión de esquemas, roles y privilegios.
- **Aplicación Práctica:** El uso de herramientas gráficas como **pgAdmin** o **dbForge** permite realizar tareas de mantenimiento, monitorización de rendimiento y copias de seguridad (_backups_) de forma eficiente.
- **Puntos críticos:**
    - **Principio de Menor Privilegio:** Es crítico evitar el uso del superusuario (**postgres**) para tareas cotidianas; se deben crear roles específicos (`admin`, `dev`, `reader`) con permisos limitados (`SELECT`, `INSERT`, etc.).
    - **Esquemas:** El uso de esquemas permite organizar lógicamente la base de datos por módulos o departamentos, evitando la saturación del esquema por defecto `public`.