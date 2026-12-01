---
solution: Target
product: target
title: Información general del servidor MCP de Adobe Target
description: Descubra qué es el servidor MCP de Adobe Target, sus funciones clave y cómo se conecta a su asistente de IA.
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1029'
ht-degree: 0%
---
# Servidor MCP [!DNL Adobe Target] {#target-mcp}

La integración de MCP [!DNL Adobe Target] le permite inspeccionar, analizar y administrar pruebas A/B y actividades de personalización directamente desde su asistente de IA. Convierta los datos de experimentación y personalización de [!DNL Target] en flujos de trabajo en un lenguaje sencillo: audite su portafolio de experimentos, revise informes de rendimiento, explore audiencias y ofertas, cree actividades y realice actualizaciones sin navegar por la interfaz de usuario ni escribir llamadas a la API.

>[!AVAILABILITY]
>
>El servidor MCP [!DNL Adobe Target] es compatible actualmente con **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** y **ChatGPT**. En futuras versiones se agregará compatibilidad con aplicaciones compatibles con MCP adicionales.


## ¿Qué es el protocolo de contexto del modelo? {#mcp-overview}

Los equipos de marketing y optimización dependen cada vez más de las aplicaciones basadas en chat y las herramientas para desarrolladores, como Anthropic Claude, OpenAI ChatGPT, Cursor y Microsoft Copilot Studio, para optimizar su trabajo diario. Estas aplicaciones admiten el **Protocolo de contexto de modelo (MCP)**, un estándar abierto que permite a las aplicaciones exponer las herramientas back-end a modelos de lenguaje de gran tamaño (LLM) de manera uniforme.

[!DNL Adobe Target] ahora proporciona un servidor MCP que muestra operaciones de experimentación y personalización directamente dentro de cualquier aplicación compatible con MCP. [!DNL Adobe Target] actúa como la capa de toma de decisiones y ejecución, mientras que el asistente de IA gestiona el razonamiento y la explicación, lo que proporciona a los equipos un acceso más rápido a las perspectivas de optimización sin navegar por varias pantallas de producto ni escribir consultas contra la API de REST [!DNL Adobe Target].


>[!IMPORTANT]
>
>El Modelo de Protocolo de Contexto (MCP) es un estándar de código abierto emergente y puede presentar riesgos de seguridad o fiabilidad. Las integraciones del servidor de Adobe MCP y la documentación relacionada se proporcionan &quot;tal cual&quot;, sin garantías de ningún tipo.
>
>La conexión de clientes o servidores MCP a los productos de Adobe es una configuración elegida por el cliente, y los clientes son responsables de evaluar la seguridad y la idoneidad de cualquier integración MCP. Adobe no se responsabiliza de los problemas que se deriven de una configuración incorrecta, un uso incorrecto del MCP, vulnerabilidades en implementaciones de terceros o acciones no deseadas realizadas a través de flujos de trabajo habilitados para MCP.
>
>Para reducir el riesgo, Adobe recomienda probar las integraciones en un entorno de zona protegida antes de usarlas de forma productiva y revisar y validar cuidadosamente todas las acciones y respuestas iniciadas por MCP antes de confirmarlas o depender de ellas.

## Funcionalidades clave {#mcp-capabilities}

El servidor MCP [!DNL Adobe Target] proporciona acceso de lectura y escritura a actividades, audiencias, ofertas y configuración de implementación. Con la integración, puede:

* **Inspeccionar y auditar experimentos**: obtenga vínculos de estado, rendimiento, historial de cambios y vista previa de control de calidad para cualquier actividad sin navegar por la interfaz de usuario.
* **Analizar resultados**: recupere el rendimiento, los ingresos y los informes de A4T para las actividades A/B, XT, AP y de segmentación automática.
* **Explorar actividades**: enumera, inspecciona y analiza actividades A/B y XT.
* **Crear y actualizar actividades**: cree nuevas actividades A/B y de segmentación de experiencias, actualice configuraciones, administre divisiones de tráfico, agregue o elimine variantes y controle el estado de la actividad (activar, pausar, desactivar).
* **Explorar y administrar audiencias y ofertas**: enumere, inspeccione, cree y actualice audiencias, ofertas de HTML y ofertas JSON.
* **Administrar recomendaciones**: enumera, inspecciona, crea y actualiza criterios, colecciones, diseños, promociones y exclusiones, y busca en el catálogo de productos. Requiere un derecho de Target Premium.
* **Implementación de auditoría**: revise la configuración de at.js, los tokens de respuesta y el historial de revisiones por entidad.

El servidor MCP [!DNL Adobe Target] expone 62 herramientas en 11 categorías, desde la creación de actividades y la generación de informes hasta la administración de audiencias, las vistas previas de control de calidad y la configuración de Recommendations. Para obtener la referencia de parámetro completa, vea [Referencia de herramientas del servidor MCP](target-mcp-tools-reference.md).

Para explorar lo que puede hacer con el servidor MCP [!DNL Adobe Target], incluidos tutoriales paso a paso para solicitar información, vea [Casos de uso y tutoriales](target-mcp-use-cases.md).

Para conectar el servidor MCP [!DNL Adobe Target] a su asistente de IA, incluidos los requisitos previos, la configuración específica del cliente y la solución de problemas, consulte [Introducción](target-mcp-get-started.md).

## Preguntas más frecuentes {#mcp-faq}

+++¿Qué clientes MCP son compatibles?

El servidor MCP [!DNL Adobe Target] está disponible actualmente para **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** y **ChatGPT**. En futuras versiones se puede agregar compatibilidad con aplicaciones compatibles con MCP adicionales.
+++

+++¿A qué objetos de [!DNL Adobe Target] puedo acceder a través de MCP?

Puede acceder a actividades (A/B, XT, AP), audiencias, ofertas, propiedades, mboxes, tokens de respuesta, configuración de at.js, informes de A4T, historial de revisiones de entidades y configuración de Recommendations y acceder a ellas (criterios, colecciones, diseños, promociones, exclusiones y búsqueda en catálogos). El servidor MCP expone 62 herramientas que abarcan operaciones de lectura y escritura. Las herramientas de Recommendations requieren una asignación de derechos de Target Premium y no están disponibles en cuentas que no sean Premium.
+++

+++¿Puede el servidor MCP crear o modificar actividades?

Sí. El servidor MCP admite operaciones de escritura, incluida la creación de actividades A/B y de segmentación de experiencias, la actualización de configuraciones de actividades, la administración de divisiones de tráfico, la adición o eliminación de variantes, la activación, la pausa y la desactivación de actividades. Se requiere la función Editor o superior para las operaciones de escritura; la función Aprobador para la activación y desactivación.
+++

+++¿Se necesita acceso de desarrollador para utilizar el servidor MCP?

No. El servidor MCP está diseñado tanto para personalidades técnicas como de marketing. Los especialistas en marketing pueden interactuar con él utilizando indicadores de lenguaje natural en cualquier cliente de MCP admitido, mientras que los desarrolladores pueden utilizarlo en herramientas como Claude Code o Cursor.
+++

+++¿Se envían mis datos de [!DNL Adobe Target] al proveedor de cliente de MCP?

Cuando envía una solicitud, el cliente MCP puede enviar contexto relevante (incluidos [!DNL Adobe Target] datos devueltos por el servidor MCP) a su modelo para su procesamiento. Revise las políticas de privacidad y administración de datos de su proveedor de cliente MCP antes de conectarse a los datos de producción. La administración de datos de Adobe se rige por la [Política de privacidad de Adobe](https://www.adobe.com/es/privacy.html) y los [Términos de protección de datos](https://www.adobe.com/go/dpt-ww).
+++

+++¿Pueden las operaciones de escritura provocar cambios no deseados en las actividades activas?

Las herramientas de escritura incluyen anotaciones de seguridad y puertas de confirmación para que no se ejecute ninguna acción de cambio de estado sin la confirmación explícita del usuario. Adobe recomienda probar las integraciones en un entorno de espacio aislado antes de utilizar las herramientas de escritura en producción y revisar cuidadosamente todas las acciones iniciadas por MCP antes de confirmarlas.
+++

+++¿Qué permisos necesito en [!DNL Adobe Target]?

La función **Observer** o superior concede acceso a todas las herramientas de solo lectura. Se requiere el rol **Editor** o superior para las herramientas de escritura (crear, actualizar). Se requiere el rol **Aprobador** para las herramientas de cambio de estado (activar, desactivar). Póngase en contacto con el administrador de [!DNL Adobe Target] si no está seguro del nivel de acceso actual.
+++

+++¿Puedo utilizar el servidor MCP en varias organizaciones o propiedades de Target?

El servidor MCP define las operaciones a la organización asociada con sus credenciales de Adobe IMS autenticadas. Si tiene acceso a varias propiedades dentro de esa organización, puede consultar por propiedad utilizando la herramienta `list_target_properties` y filtrar las solicitudes posteriores en consecuencia.
+++

## Recursos relacionados {#mcp-related}

* [Introducción](target-mcp-get-started.md)
* [Casos de uso y tutoriales](target-mcp-use-cases.md)
* [Referencia de herramientas del servidor MCP](target-mcp-tools-reference.md)
* [Documentación del protocolo de contexto de modelo](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Referencia de la API de administración [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Documentación del cursor](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
