### Arquitectura y Persistencia (SOA y PostgreSQL)

- **Concepto Raíz:** El núcleo de un sistema ERP-CRM moderno como Odoo reside en una **Arquitectura Orientada a Servicios (SOA)**, donde cada función es un módulo independiente pero interconectado que utiliza **PostgreSQL** como sistema gestor de bases de datos centralizado para garantizar la integridad de la información.
- **Aplicación Práctica:** Esta arquitectura permite la **flexibilidad modular**, permitiendo a las empresas instalar únicamente las funciones necesarias (escalabilidad) sin rediseñar el sistema completo. En la práctica, el **Servidor Odoo** actúa como el núcleo lógico (ejecutando Python) mientras que PostgreSQL gestiona el almacenamiento estructurado.
- **Puntos críticos:** La diferenciación fundamental en los simulacros radica en entender que, aunque los módulos son independientes, **no están aislados**, sino que se comunican mediante APIs (XML-RPC/JSON-RPC) y comparten una base de datos única para evitar la redundancia y duplicidad de datos.

### Modelos de Datos y Consultas (ORM y SQL)

- **Concepto Raíz:** Odoo utiliza un **ORM (Object Relational Mapping)** como puente entre la lógica de negocio en Python y la base de datos PostgreSQL, traduciendo modelos de objetos en tablas relacionales de forma automática.
- **Aplicación Práctica:** Los simulacros enfatizan el uso de modelos raíz específicos: **`res.partner`** para la gestión de clientes y proveedores, **`sale.order`** para los pedidos de venta y **`account.move`** para la gestión de facturas y asientos contables.
- **Puntos críticos:** Es vital distinguir entre **campos básicos** (Char, Float, Date) y **campos relacionales** (Many2one, One2many, Many2many), ya que estos últimos son los que evitan la duplicidad de información al conectar modelos. Asimismo, se diferencia el uso de **filtros avanzados** (lógica AND/OR) para consultas dinámicas frente al uso de **pgAdmin** para consultas SQL directas sobre las tablas.

### Lógica de Negocio y Módulos Empresariales (ERP-CRM)

- **Concepto Raíz:** La integración funcional permite que una acción en un módulo comercial (Ventas/CRM) tenga un reflejo automático e inmediato en el módulo financiero (Contabilidad), garantizando la trazabilidad total del dato.
- **Aplicación Práctica:** En el ciclo de ventas, la confirmación de un presupuesto lo convierte automáticamente en un **pedido de venta**, y la validación de una factura dispara la creación de un **asiento contable automático**. La **conciliación bancaria** se evalúa como el proceso de comparar y relacionar movimientos bancarios reales con registros de facturas en el sistema.
- **Puntos críticos:** El **CRM** se enfoca exclusivamente en la relación externa (oportunidades y leads) utilizando vistas **Kanban** para el seguimiento visual del embudo de ventas, mientras que el **ERP** gestiona los recursos internos y procesos operativos.

### Implantación y Administración del Sistema

- **Concepto Raíz:** El éxito de la implantación depende de una metodología estructurada que prioriza la **parametrización funcional** sobre el desarrollo de código personalizado para asegurar la estabilidad y compatibilidad futura.
- **Aplicación Práctica:** El ciclo de implantación comienza con una **auditoría inicial** para identificar cuellos de botella, seguida de un **análisis funcional** que traduce los procesos de negocio al ERP. Antes del **Go-Live** (puesta en marcha), es obligatorio realizar **pruebas piloto** en entornos **Sandbox** y capacitar a los usuarios.
- **Puntos críticos:** Aparece con recurrencia el rol del **Key User** (usuario clave) como el perfil que actúa de enlace entre la consultora y la empresa. La máxima técnica evaluada es **"configurar antes que programar"**, utilizando herramientas como **Odoo Studio** para personalizaciones rápidas de vistas y formularios sin tocar el código fuente.

### Desarrollo y Extensibilidad (Framework y APIs)

- **Concepto Raíz:** El desarrollo en Odoo se basa en una arquitectura modular donde cada extensión se define mediante un archivo **`manifest.py`**, que declara metadatos y dependencias críticas del módulo.
- **Aplicación Práctica:** La estructura técnica de un módulo se divide en carpetas mandatorias: **`models/`** para lógica Python (ORM), **`views/`** para interfaces XML y **`data/`** para registros iniciales y automatizaciones. Para la integración externa, se utilizan APIs **XML-RPC** o **JSON-RPC** que permiten operaciones CRUD desde aplicaciones ajenas.
- **Puntos críticos:** Para ampliar módulos estándar, la lógica de evaluación penaliza la modificación del código original y exige la **herencia de modelos y vistas**. Las herramientas de testeo fundamentales identificadas son **Postman** para APIs y el **Modo Desarrollador** para inspeccionar IDs técnicos de campos y vistas.