## Bloque 1: Concurrencia, Procesos y Hilos (Unidades 2 y 3)

Este bloque es el corazón técnico de la asignatura.

- **Concurrencia vs. Paralelismo:** Entender que la concurrencia es gestión de tareas (solapamiento), mientras que el paralelismo es ejecución simultánea (hardware multinúcleo).
    
- **Ciclo de vida del hilo:** Debes conocer los estados (NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED). Especial atención a cuándo un hilo pasa a `BLOCKED` (esperando un monitor/bloqueo).
    
- **Sincronización:**
    
    - `synchronized`: Exclusión mutua basada en monitores.
        
    - _Mito común:_ "Sincronizar todo es más seguro". _Realidad:_ Reduce rendimiento y causa _deadlocks_.
        
    - `volatile`: Visibilidad (garantiza que todos vean el cambio), pero **no atomicidad** (no sirve para `contador++`).
        
    - **Atomicidad:** Uso de `AtomicInteger`, `AtomicBoolean`, etc., como alternativas eficientes a `synchronized`.
        
- **Gestión avanzada:** Uso de `ExecutorService` (Thread Pools) para evitar la creación indiscriminada de hilos, que es un error de diseño común.
    

### Bloque 2: Comunicaciones en Red (Unidad 4)

- **Modelo TCP/IP:** Diferenciación clara entre:
    
    - **Capa de Transporte:** TCP (fiable, orientado a conexión, retransmisiones) vs. UDP (datagramas, baja latencia, sin garantías).
        
    - **Capa de Aplicación:** Dónde residen los protocolos de negocio (HTTP, FTP, etc.).
        
- **Programación de Sockets en Java:**
    
    - `ServerSocket` (servidor) vs `Socket` (cliente).
        
    - El método `accept()` como punto de bloqueo que devuelve un socket para la conexión individual.
        
    - _Arquitectura:_ Servidor iterativo (uno a uno, bloqueante) vs. Servidor multicliente (gestión concurrente de hilos).
        
- **Seguridad en Red:** Implementación básica de `SSLSocket` y `SSLServerSocket`. Entender que la complejidad del protocolo está abstraída por Java, siendo el reto principal la gestión de certificados.
    

### Bloque 3: Protocolos Estándar y Servicios (Unidad 5)

- **Protocolos de Aplicación:**
    
    - **FTP:** Transferencia de archivos.
        
    - **HTTP:** Comunicación web (verbo, método, estado).
        
    - **DNS:** Traducción de nombres.
        
    - **SMTP / IMAP / POP3:** Gestión de correo (diferencia clave: POP3 descarga/elimina vs. IMAP sincroniza/mantiene).
        
- **Arquitecturas Distribuidas:**
    
    - **RPC/RMI:** Ejecución remota de funciones.
        
    - **SOAP vs REST:** SOAP (estricto, XML, basado en contratos WSDL) frente a REST (estilo arquitectónico, ligero, basado en recursos y verbos HTTP).
        
- **Alta Disponibilidad:** Diseño de sistemas resilientes (balanceadores de carga, redundancia, monitorización).
    

### Bloque 4: Programación Segura (Unidad 1)

Este bloque es transversal y suele aparecer en preguntas sobre buenas prácticas.

- **Security by Design:** La seguridad no es un parche, es parte del diseño desde el inicio.
    
- **Validación:** "Nunca confíes en el input del usuario". Validación estricta (tipo, longitud, formato).
    
- **Información sensible:** Uso de hashes con _salting_ para contraseñas (bcrypt/Argon2).
    
- **Control de Acceso:** Autenticación (quién eres) + Autorización (qué puedes hacer) + Auditoría (trazabilidad). Conocer los modelos DAC, MAC, RBAC y ABAC.
    