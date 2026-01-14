# Suite de Operaciones de Ventas y Automatización B2B 🚀

Este repositorio presenta un ecosistema completo de automatización para el ciclo de ventas B2B. Diseñé y programé estas herramientas para resolver la falta de infraestructura en una empresa de telecomunicaciones, transformando la entrada manual de datos en un flujo de trabajo automatizado y basado en datos.

**Rol:** Analista de Operaciones de Venta / Desarrollador
**Enfoque:** Automatización de Procesos, Modelado de Datos Avanzado, Análisis Geoespacial.

---

## 🚀 1. El "Centro de Comando": CRM y Workflow Automatizado
**Contexto:** Gestionar una base de datos de **+1,000 clientes corporativos** (Teléfono, Email, Tecnología) requería una solución dinámica, no una hoja de cálculo estática.

### Funcionalidad A: Generador de Propuestas Inteligente
En lugar de redactar mensajes manualmente, construí un botón de interfaz (UI) personalizado integrado en la hoja.
* **Lógica:** El script lee la fila activa, analiza la tecnología del cliente y genera una propuesta B2B a medida.
* **Visuales:** Un menú personalizado activa un prompt lógico para seleccionar la estrategia de venta.

![Vista del Botón](./boton_script.png)
![Vista del Menú](./menu_propuesta.png)

### Funcionalidad B: Sincronización de Calendario en Vivo
Implementé una lógica **CRUD (Crear, Leer, Actualizar, Borrar)** para el agendamiento:
* **Sincronización Real:** Al escribir una fecha en la columna "Reunión", se reserva automáticamente el espacio en Google Calendar con los detalles del cliente.
* **Gestión Inteligente:** Si se cambia la fecha, el evento se actualiza. Si se borra la fecha, el evento se elimina del calendario automáticamente.

![Evento de Calendario](./calendar_automation.png)

📄 **Código Fuente:** [`agendar_llamada.js`](./agendar_llamada.js), [`whatsapp_b2b_generator.js`](./whatsapp_b2b_generator.js)

---

## 🌍 2. Inteligencia Geoespacial (QGIS)
**Contexto:** Llamar a clientes a ciegas es ineficiente. Necesitaba saber exactamente qué empresas estaban dentro de la zona de cobertura de Fibra Óptica antes de contactar.

**La Solución:**
Desarrollé un proyecto personalizado en **QGIS** para visualizar el territorio de mercado.
* **Capas (Layering):** Superposición del mapa de nodos de la red de la empresa con la base de datos de direcciones de clientes corporativos potenciales.
* **Cualificación de Leads:** Filtrado visual de leads inviables, enfocando los esfuerzos solo en prospectos de alto valor "conectables".
* **Privacidad y Seguridad:** *Los datos mostrados en la visualización a continuación han sido sanitizados/ocultos para proteger la confidencialidad del cliente.*

![Mapa de Cobertura QGIS](./qgis_coverage_map.png)

---

## 📊 3. Reportes y Analítica Automatizada
**El Contexto:** Los datos crudos son inútiles sin interpretación. El CRM acumula miles de puntos de datos dispersos diariamente.

**El Pipeline de Datos:**
Diseñé un proceso de visualización de 3 etapas dentro de Google Sheets para convertir el "ruido" en "insights".

**Paso 1: Recolección de Datos Crudos**
Agregación de entradas no estructuradas de llamadas de ventas, registros técnicos e interacciones con clientes.
![Datos Crudos](./dashboard_raw.png)

**Paso 2: Procesamiento Estructurado**
Uso de fórmulas complejas (`QUERY`, `FILTER`, `ARRAYFORMULA`) para limpiar los datos y agruparlos en tablas de resumen con porcentajes y números concretos.
![Tablas de Datos](./dashboard_tables.png)

**Paso 3: Dashboard Ejecutivo (KPIs)**
El resultado final: un centro de comando visual que rastrea el rendimiento en tiempo real, permitiendo decisiones estratégicas basadas en datos.
![Dashboard KPIs](./dashboard_kpi.png)

---

## 💻 Stack Tecnológico
* **Lenguajes:** JavaScript (Google Apps Script)
* **Ingeniería de Datos:** Google Sheets (Consultas Avanzadas/Lógica), procesamiento JSON.
* **Herramientas GIS:** QGIS (Análisis vectorial, Capas).
* **Integración:** Zoho Invoice, PandaDoc.

---

*Proyecto desarrollado por [Lucas Cabello]([https://www.linkedin.com/in/lucas-cabello](https://www.linkedin.com/in/lucas-cabello-477b71289/))*
