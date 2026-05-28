Esta síntesis técnica integra los fundamentos teóricos de las unidades de estudio con la lógica de evaluación extraída de los simulacros, priorizando las distinciones técnicas necesarias para la resolución de casos y exámenes.

### Bloque 1: Arquitectura y Flujo de Datos (APIs/Frameworks)

- **Concepto Raíz:** La arquitectura moderna en Android se basa en la **Separación de Responsabilidades** en tres capas principales (UI, Dominio, Datos) y un **Flujo Unidireccional de Datos (UDF)**. La capa de **UI** representa el estado, el **Dominio** contiene las reglas de negocio en Casos de Uso independientes de la plataforma, y la capa de **Datos** centraliza el acceso a la información mediante Repositorios.
- **Aplicación Práctica:** En los simulacros, se evalúa el papel del **ViewModel** como el encargado de exponer un **estado inmutable** (UiState) a la vista mediante **StateFlow** o **LiveData**. La UI observa este estado y emite eventos hacia el ViewModel en un ciclo cerrado que evita estados inconsistentes.
- **Puntos críticos:**
    - **Estado Inmutable:** Garantiza trazabilidad y evita efectos secundarios impredecibles.
    - **Sealed Class `UiState`:** Se utiliza técnicamente para modelar de forma exhaustiva los estados de carga (**Loading**), éxito (**Content**) y error.
    - **Dominio Estable:** Esta capa debe permanecer inalterada aunque cambie la API externa o la base de datos local.

### Bloque 2: Gestión de Dependencias (Administración)

- **Concepto Raíz:** La **Inyección de Dependencias (DI)** busca el **bajo acoplamiento** separando la creación de los objetos de su uso. **Hilt** es el framework estándar que automatiza este proceso integrándose con el ciclo de vida de Android.
- **Aplicación Práctica:** Se refleja en la eliminación de la instanciación manual dentro de Activities y Fragments, facilitando el intercambio de implementaciones reales por **Mocks** en pruebas unitarias. El uso de **módulos** (`@Module`) permite proveer instancias de librerías externas como Retrofit o Room.
- **Puntos críticos:**
    - **`@Inject` vs `@Provides`:** `@Inject` se usa para solicitar una instancia o marcar un constructor propio; `@Provides` es necesario para objetos de librerías de terceros que no podemos anotar directamente.
    - **Alcances (Scopes):** Es crítico distinguir entre `@Singleton` (vida de la app), `@ActivityScoped` (vida de la Activity) y `@ViewModelScoped`.
    - **`@HiltAndroidApp`:** Es el punto de entrada técnico obligatorio en la clase Application para activar la generación de código de Hilt.

### Bloque 3: Persistencia y Almacenamiento (JDBC/SQL/Persistence)

- **Concepto Raíz:** El **Patrón Repository** actúa como la **Única Fuente de Verdad (SSOT)**, coordinando fuentes de datos remotas (APIs) y locales (BBDD/Caché). La persistencia local se gestiona con **Room** para datos estructurados y **DataStore** para preferencias.
- **Aplicación Práctica:** En los casos de estudio, el repositorio implementa estrategias como **Cache-first** (priorizar datos locales) o **Network-bound-resource** para garantizar funcionalidad _offline_.
- **Puntos críticos:**
    - **DataStore vs SharedPreferences:** DataStore es la solución moderna que sustituye a SharedPreferences para almacenamiento reactivo y seguro de pares clave-valor.
    - **Room como abstracción:** Room no es una base de datos propia, sino una capa sobre **SQLite** que verifica consultas en tiempo de compilación.
    - **Mapeo de Datos:** Los repositorios deben mapear DTOs (objetos de red) a modelos de dominio antes de entregarlos a las capas superiores para evitar acoplamientos técnicos con la API.

### Bloque 4: Desarrollo Multiplataforma (APIs/Frameworks - React Native)

- **Concepto Raíz:** **React Native** permite ejecutar una base de código común en **JavaScript/JSX** mediante una **Bridge Layer** que traduce las instrucciones a componentes nativos reales de Android e iOS.
- **Aplicación Práctica:** Se evalúa la eficiencia de componentes como **`<FlatList>`** (reciclaje de vistas para listas largas) frente a **`<ScrollView>`** (renderizado simultáneo costoso).
- **Puntos críticos:**
    - **Bridge Layer:** Componente técnico que comunica la capa de JavaScript con los módulos nativos.
    - **Navegadores:** Distinción funcional entre **Stack** (flujo lineal de pantallas), **Tab** (secciones principales inferiores) y **Drawer** (menú lateral).
    - **Hot Reloading:** Capacidad de inyectar cambios de código instantáneamente sin perder el estado ni recompilar nativamente.

### Bloque 5: Motores Interactivos y Física (Unity)

- **Concepto Raíz:** Unity es un motor basado en **GameObjects** y **Componentes** (sistema modular) donde el comportamiento se define mediante scripts en **C#** que heredan de **MonoBehaviour**.
- **Aplicación Práctica:** La interactividad se apoya en el motor físico mediante **Rigidbody** (fuerzas y gravedad) y **Colliders** (volúmenes de contacto). El **Animator** gestiona las transiciones visuales basadas en estados (Idle, Run, Jump).
- **Puntos críticos:**
    - **`Update()` vs `FixedUpdate()`:** `Update` se ejecuta en cada frame (input de usuario); `FixedUpdate` es asíncrono al frame pero constante en el tiempo, siendo el lugar técnico para cálculos de física.
    - **`OnCollision` vs `OnTrigger`:** `OnCollision` dispara eventos con bloqueo físico; `OnTrigger` requiere activar "Is Trigger" en el collider para detectar entrada sin bloqueo físico (ej. recolectar items).
    - **`Transform.Translate` vs `AddForce`:** `Translate` mueve el objeto ignorando las leyes de la física; `AddForce` aplica una fuerza real que interactúa con la masa y la gravedad.

### Bloque 6: Modularización y Administración (Administración)

- **Concepto Raíz:** La **Modularización** divide el proyecto en unidades autónomas para mejorar la **cohesión** (cada módulo hace una cosa bien) y reducir el **acoplamiento**. Se divide generalmente en módulos de **Feature** y módulos **Core**.
- **Aplicación Práctica:** Permite el trabajo en paralelo de equipos y reduce tiempos de compilación al usar la gestión de visibilidad de **Gradle**.
- **Puntos críticos:**
    - **`implementation` vs `api`:** `implementation` oculta dependencias transitivas reduciendo recompilaciones innecesarias; `api` las expone, aumentando la carga de compilación si hay cambios.
    - **Dynamic Feature Modules:** Módulos que se descargan bajo demanda desde la Play Store para reducir el tamaño inicial del APK.
    - **SafeArgs:** Plugin que garantiza que los parámetros pasados entre pantallas mediante Navigation Component sean del tipo de dato correcto.