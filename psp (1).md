A continuación se presenta la síntesis técnica del temario de **Programación de Servicios y Procesos**, estructurada bajo la lógica de evaluación de los simulacros y los contenidos de las unidades de estudio.

### Bloque 1: Seguridad, Criptografía y Control de Acceso

- **Concepto Raíz:** El enfoque **"security by design"** establece que la seguridad es una práctica esencial desde la concepción del software, fundamentada en la tríada **CIA** (Confidencialidad, Integridad y Disponibilidad).
- **Aplicación Práctica:** Implementación de validaciones estrictas de entrada (tipo, longitud, rango) para prevenir inyecciones SQL y ataques XSS; uso de protocolos **TLS 1.3** para proteger comunicaciones bancarias y **hashing con salting** (bcrypt, Argon2) para la persistencia de credenciales.
- **Puntos críticos:**
    - **Simétrica (AES) vs. Asimétrica (RSA/ECC):** La simétrica usa una única clave compartida (rápida); la asimétrica usa un par de claves pública/privada (segura para intercambio de claves y firmas).
    - **Hashing vs. Cifrado:** El hash es una huella irreversible para verificar integridad o contraseñas; el cifrado es bidireccional.
    - **Algoritmos Obsoletos:** MD5 y SHA-1 se consideran inseguros por vulnerabilidad a colisiones; deben sustituirse por SHA-256 o superiores.
    - **Modelos de Control:** Distinción entre **RBAC** (permisos por roles predefinidos) y **ABAC** (permisos por atributos dinámicos como IP o ubicación).

### Bloque 2: Gestión de Procesos y Concurrencia

- **Concepto Raíz:** La **concurrencia** es la gestión de tareas cuyos tiempos de ejecución se solapan, mientras que el **paralelismo** requiere hardware multinúcleo para la ejecución simultánea real.
- **Aplicación Práctica:** Arquitecturas multiproceso como **Google Chrome**, donde el aislamiento de procesos (sandboxing) garantiza que el fallo de una pestaña no afecte al sistema global.
- **Puntos críticos:**
    - **Proceso vs. Hilo:** El proceso es una instancia aislada con memoria propia; el hilo es una unidad ligera que comparte memoria y recursos dentro de un proceso.
    - **Estados del Proceso:** Diferencia clave entre **LISTO** (esperando CPU) y **BLOQUEADO** (esperando un evento externo o E/S).
    - **IPC (Comunicación Interprocesos):** Uso de **Pipes** (conecta salida de un proceso con entrada de otro) frente a **Señales** (notificaciones de eventos como SIGKILL).
    - **systemd:** Proceso raíz (PID 1) encargado de supervisar servicios y gestionar el árbol de procesos en sistemas Linux.

### Bloque 3: Programación Multihilo y Sincronización en Java

- **Concepto Raíz:** Java gestiona la ejecución concurrente mediante hilos, priorizando el desacoplamiento de la tarea (**`Runnable`**) del mecanismo de ejecución para evitar las limitaciones de la herencia múltiple.
- **Aplicación Práctica:** Uso de **`ExecutorService`** (Thread Pools) para reutilizar hilos en servidores de alto tráfico, evitando el coste de creación constante de objetos `Thread`.
- **Puntos críticos:**
    - **`start()` vs. `run()`:** `start()` inicia un nuevo hilo de ejecución; invocar `run()` directamente ejecuta el código de forma secuencial en el hilo actual.
    - **`synchronized` vs. Clases Atómicas:** `synchronized` garantiza exclusión mutua mediante bloqueos (monitores); las clases como **`AtomicInteger`** garantizan atomicidad sin bloqueos explícitos, siendo más escalables.
    - **`volatile`:** Garantiza **visibilidad** (el cambio es visto por todos los hilos), pero no garantiza **atomicidad** en operaciones compuestas (ej: incremento `i++`).
    - **Deadlock vs. Inanición:** El deadlock es un bloqueo mutuo circular por recursos; la inanición (starvation) es la falta de acceso a recursos por baja prioridad o falta de equidad.

### Bloque 4: Comunicaciones en Red y Sockets

- **Concepto Raíz:** La comunicación se rige por el modelo **TCP/IP** (Capas: Aplicación, Transporte, Internet, Enlace), donde los **sockets** actúan como puntos finales para el intercambio de flujos de datos.
- **Aplicación Práctica:** Desarrollo de servicios multicliente donde el hilo principal acepta conexiones (`accept()`) y delega la lógica a hilos trabajadores o pools para mantener la disponibilidad.
- **Puntos críticos:**
    - **TCP vs. UDP:** TCP es orientado a conexión y fiable (garantiza orden y entrega); UDP envía datagramas independientes (rápido, baja latencia, ideal para streaming o juegos).
    - **Clases Java:** Uso de **`ServerSocket`** y **`Socket`** para TCP frente a **`DatagramSocket`** y **`DatagramPacket`** para UDP.
    - **Puertos:** Los puertos 0-1023 son privilegiados (servicios estándar); para aplicaciones personalizadas se deben usar puertos **>1024**.
    - **Seguridad:** Uso de **`SSLSocket`** para añadir cifrado y autenticación transparente sobre la capa de transporte tradicional.

### Bloque 5: Servicios y Protocolos Estándar

- **Concepto Raíz:** La interoperabilidad global se basa en protocolos de la capa de aplicación que definen reglas comunes para sistemas heterogéneos.
- **Aplicación Práctica:** Uso de **HttpClient** (Java 11+) para consumir APIs REST y **JavaMail API** para la gestión de buzones de correo.
- **Puntos críticos:**
    - **Servidor Iterativo vs. Concurrente:** El iterativo atiende un cliente a la vez (simple, bloqueante); el concurrente maneja múltiples clientes simultáneamente mediante hilos o E/S no bloqueante.
    - **POP3 vs. IMAP:** POP3 descarga y suele eliminar mensajes del servidor; IMAP sincroniza el estado entre múltiples dispositivos manteniendo los datos online.
    - **SOAP vs. REST:** SOAP se basa en XML y contratos rígidos (WSDL); REST es un estilo arquitectónico flexible basado en recursos HTTP y JSON.
    - **DNS:** Traducción de dominios a IP; los registros **MX** son esenciales para localizar servidores de correo de un dominio específico.