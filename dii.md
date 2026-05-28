### 1. Tecnologías y Frameworks de Interfaces

- **Concepto Raíz:** Selección del stack tecnológico basado en la plataforma objetivo y el lenguaje de programación core (Java, C#, Dart, JavaScript) para garantizar la interoperabilidad y el rendimiento nativo.
- **Aplicación Práctica:** En los simulacros, este concepto se evalúa mediante la asociación directa entre tecnología y lenguaje: **JavaFX** para escritorio Java, **.NET MAUI** vinculado a **C#**, y **Flutter** basado en **Dart**. Se enfatiza que las interfaces gráficas (GUI) actúan como el componente que transforma las acciones del usuario en eventos procesables por el sistema.
- **Puntos críticos:**
    - **GUI vs. Lógica:** Un "método de búsqueda" pertenece a la lógica de negocio, no es un elemento de la interfaz (como sí lo son etiquetas, ventanas o botones).
    - **Ámbito de JavaFX:** Se identifica estrictamente como el framework principal para aplicaciones de escritorio en el ecosistema Java.

### 2. Diseño Declarativo y Editores Visuales

- **Concepto Raíz:** Separación de responsabilidades mediante el uso de lenguajes de marcas (XML/FXML) para la estructura visual y lenguajes imperativos para la lógica de control, facilitando el mantenimiento y la productividad.
- **Aplicación Práctica:** El uso de editores visuales (filosofía **WYSIWYG**) permite el diseño mediante "arrastrar y soltar". En los simulacros, se destaca que estos editores no generan código desordenado por defecto, sino que separan el diseño de la lógica, aumentando la productividad.
- **Puntos críticos:**
    - **FXML vs. XML:** JavaFX utiliza específicamente archivos **FXML** para definir interfaces, mientras que Android emplea **XML**.
    - **Identificadores:** El atributo **`fx:id`** en JavaFX representa exclusivamente un **identificador de componente** para vincular la vista con el controlador, no un estilo o animación.
    - **Localización en Android:** Los layouts en Android se almacenan obligatoriamente en la carpeta **`res/layout`**.

### 3. Creación y Reutilización de Componentes

- **Concepto Raíz:** Modularización de la interfaz a través de unidades autocontenidas que encapsulan apariencia y comportamiento para su uso en múltiples escenas o proyectos.
- **Aplicación Práctica:** La creación de componentes propios se basa en la extensión de clases existentes. La lógica de evaluación subraya que la ventaja principal de la reutilización es la capacidad de **emplear el componente en varios proyectos**, optimizando el tiempo de desarrollo.
- **Puntos críticos:**
    - **Jerarquía en JavaFX:** La clase **`Node`** sirve de base para todos los controles y elementos visuales en JavaFX.
    - **Estado del componente:** Propiedades como un botón de "Me gusta" requieren gestionar estados internos (ej: propiedad `Liked`) para reflejar cambios visuales inmediatos.

### 4. Usabilidad y Experiencia de Usuario (UX)

- **Concepto Raíz:** Optimización de la interacción humano-computadora para alcanzar objetivos con **efectividad, eficiencia y satisfacción** (Norma ISO 9241).
- **Aplicación Práctica:** El diseño debe centrarse en la **reducción de la carga cognitiva**. Esto se refleja en los simulacros mediante la importancia de la **jerarquía visual** y la organización de la información para evitar la confusión del usuario.
- **Puntos críticos:**
    - **Usabilidad vs. Rendimiento:** El "rendimiento técnico" (velocidad de proceso, uso de RAM) **NO** pertenece directamente al ámbito de la usabilidad, la cual se centra en la experiencia del usuario y no en la métrica del hardware.
    - **Minimalismo:** Se define técnicamente por el uso de **menos elementos innecesarios** para mejorar la claridad.

### 5. Confección de Informes y Documentación

- **Concepto Raíz:** Procesamiento de datos de la capa de servicios para su transformación en documentos estructurados (Reporting) y provisión de guías para la comunicación y comprensión del sistema.
- **Aplicación Práctica:** **JasperReports** se identifica como la herramienta líder en Java para generar informes. La plantilla técnica de estos informes utiliza el formato **JRXML**.
- **Puntos críticos:**
    - **Tipos de Documentación:** La **documentación de usuario** se dirige estrictamente a los usuarios finales para eliminar fricciones de uso, diferenciándose de la documentación técnica o de API destinada a desarrolladores.
    - **Finalidad del Reporting:** Su función técnica principal es la **transformación de datos en documentos**.