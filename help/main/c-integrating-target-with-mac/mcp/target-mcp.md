---
solution: Target
product: target
title: Información general del servidor MCP de Adobe Target
description: Descubra qué es el servidor MCP de Adobe Target, qué puede hacer y cómo conecta Target a un asistente de IA.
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
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '1057'
ht-degree: 0%
---
# Servidor MCP [!DNL Adobe Target] {#target-mcp}

>[!BEGINSHADEBOX]

**En esta página:** Descubra qué es el servidor MCP de [!DNL Adobe Target], qué puede hacer y cómo conecta a [!DNL Target] con un asistente de IA.

>[!ENDSHADEBOX]

La integración de MCP [!DNL Adobe Target] proporciona a un asistente de IA acceso directo a las pruebas A/B y a las actividades de personalización para inspeccionarlas, analizarlas y administrarlas. Los datos de experimentación y personalización de [!DNL Target] están disponibles a través de flujos de trabajo en un lenguaje sencillo: auditar el portafolio de experimentos, revisar informes de rendimiento, explorar audiencias y ofertas, crear actividades y realizar actualizaciones, sin navegar por la interfaz de usuario ni escribir llamadas a la API.

>[!AVAILABILITY]
>
>El servidor MCP [!DNL Adobe Target] es compatible actualmente con **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** y **ChatGPT**. En futuras versiones se agregará compatibilidad con aplicaciones compatibles con MCP adicionales.

## ¿Qué es el protocolo de contexto del modelo? {#mcp-overview}

Los equipos de marketing y optimización dependen cada vez más de las aplicaciones basadas en chat y las herramientas para desarrolladores, como Anthropic Claude, OpenAI ChatGPT, Cursor y Microsoft Copilot Studio, para su trabajo diario. Estas aplicaciones admiten el **Protocolo de contexto de modelo (MCP)**, un estándar abierto que permite a las aplicaciones exponer las herramientas back-end a modelos de lenguaje de gran tamaño (LLM) de manera uniforme.

[!DNL Adobe Target] proporciona un servidor MCP que hace que las operaciones de experimentación y personalización estén disponibles dentro de cualquier aplicación compatible con MCP. [!DNL Adobe Target] actúa como capa de toma de decisiones y ejecución, y el asistente de IA gestiona el razonamiento y la explicación. A continuación, los equipos obtienen perspectivas de optimización sin navegar por varias pantallas de producto ni escribir consultas con la API de REST [!DNL Adobe Target].

>[!IMPORTANT]
>
>El Modelo de Protocolo de Contexto (MCP) es un estándar de código abierto emergente y puede presentar riesgos de seguridad o fiabilidad. Las integraciones del servidor de Adobe MCP y la documentación relacionada se proporcionan &quot;tal cual&quot;, sin garantías de ningún tipo.
>
>La conexión de clientes o servidores MCP a los productos de Adobe es una configuración elegida por el cliente, y los clientes son responsables de evaluar la seguridad y la idoneidad de cualquier integración MCP. Adobe no se responsabiliza de los problemas que se deriven de una configuración incorrecta, un uso incorrecto del MCP, vulnerabilidades en implementaciones de terceros o acciones no deseadas realizadas a través de flujos de trabajo habilitados para MCP.
>
>Para reducir el riesgo, Adobe recomienda probar las integraciones en un entorno de zona protegida antes de usarlas de forma productiva y revisar y validar cuidadosamente todas las acciones y respuestas iniciadas por MCP antes de confirmarlas o depender de ellas.

## Funcionalidades clave {#mcp-capabilities}

El servidor MCP [!DNL Adobe Target] proporciona acceso de lectura y escritura a actividades, audiencias, ofertas y la configuración de implementación. La integración admite las siguientes tareas:

* **Inspeccionar y auditar experimentos**: obtenga el estado, el rendimiento, el historial de cambios y los vínculos de vista previa de control de calidad de cualquier actividad sin navegar por la interfaz de usuario.
* **Analizar resultados**: recupere el rendimiento, los ingresos y los informes de A4T para las actividades A/B, XT, AP y de segmentación automática.
* **Explorar actividades**: enumera, inspecciona y analiza actividades A/B y XT.
* **Crear y actualizar actividades**: cree actividades A/B y de segmentación de experiencias, actualice configuraciones, administre divisiones de tráfico, agregue o elimine variantes y controle el estado de la actividad (activar, pausar, desactivar).
* **Explore y administre audiencias y ofertas**: enumere, inspeccione, cree y actualice audiencias, ofertas de HTML y ofertas JSON.
* **Administrar recomendaciones**: enumera, inspecciona, crea y actualiza criterios, colecciones, diseños, promociones y exclusiones, y busca en el catálogo de productos. Esto requiere un derecho de [!DNL Target Premium].
* **Auditar la implementación**: revise la configuración de at.js, los tokens de respuesta y el historial de revisiones de cada entidad.

El servidor MCP [!DNL Adobe Target] expone 62 herramientas en 11 categorías, desde la creación de actividades y la generación de informes hasta la administración de audiencias, las vistas previas de control de calidad y la configuración de Recommendations. Para obtener la referencia de parámetro completa, vea [Referencia de herramientas del servidor MCP](target-mcp-tools-reference.md).

Para obtener ejemplos de tareas con el servidor MCP [!DNL Adobe Target], incluidos tutoriales de mensajes paso a paso, vea [Casos de uso y tutoriales](target-mcp-use-cases.md).

Para la conexión del servidor MCP [!DNL Adobe Target] a un asistente de IA, incluidos los requisitos previos, la configuración específica del cliente y la solución de problemas, consulte [Introducción](target-mcp-get-started.md).

## Preguntas más frecuentes {#mcp-faq}

+++¿Qué clientes MCP son compatibles?

El servidor MCP [!DNL Adobe Target] está disponible actualmente para **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** y **ChatGPT**. En futuras versiones se puede agregar compatibilidad con aplicaciones compatibles con MCP adicionales.
+++

+++¿Qué [!DNL Adobe Target] objetos están disponibles a través de MCP?

El servidor MCP proporciona acceso a actividades (A/B, XT, AP), audiencias, ofertas, propiedades, mboxes, tokens de respuesta, la configuración de at.js, informes de A4T, el historial de revisiones de entidades y la configuración de Recommendations (criterios, colecciones, diseños, promociones, exclusiones y búsqueda en el catálogo). Sus 62 herramientas cubren las operaciones de lectura y escritura. Las herramientas de Recommendations requieren un derecho de [!DNL Target Premium] y no están disponibles en otras cuentas.
+++

+++¿Puede el servidor MCP crear o modificar actividades?

Sí. El servidor MCP admite operaciones de escritura, incluida la creación de actividades A/B y de segmentación de experiencias, la actualización de configuraciones de actividades, la administración de divisiones de tráfico, la adición o eliminación de variantes y la activación, pausa y desactivación de actividades. Las operaciones de escritura requieren la función Editor o superior, y la activación y desactivación requieren la función Aprobador.
+++

+++¿Se requiere acceso de desarrollador para utilizar el servidor MCP?

No. El servidor MCP está diseñado para personalidades técnicas y de marketing. Los especialistas en marketing interactúan con él mediante peticiones de datos en lenguaje natural en cualquier cliente de MCP admitido, y los desarrolladores pueden utilizarlo en herramientas como Claude Code o Cursor.
+++

+++¿Se envían los datos de [!DNL Adobe Target] al proveedor de cliente MCP?

Cuando se envía una solicitud, el cliente MCP puede enviar contexto relevante, incluidos [!DNL Adobe Target] datos devueltos por el servidor MCP, a su modelo para su procesamiento. Revise las políticas de privacidad y administración de datos del proveedor de cliente MCP antes de conectarse a los datos de producción. La administración de datos de Adobe se rige por la [Política de privacidad de Adobe](https://www.adobe.com/es/privacy.html) y los [Términos de protección de datos](https://www.adobe.com/go/dpt-ww).
+++

+++¿Pueden las operaciones de escritura provocar cambios no deseados en las actividades activas?

Las herramientas de escritura incluyen anotaciones de seguridad y puertas de confirmación, por lo que no se ejecuta ninguna acción de cambio de estado sin una confirmación explícita del usuario. Adobe recomienda probar las integraciones en un entorno de espacio aislado antes de utilizar las herramientas de escritura en producción y revisar cuidadosamente todas las acciones iniciadas por MCP antes de confirmarlas.
+++

+++¿Qué permisos se requieren en [!DNL Adobe Target]?

La función **Observer** o superior concede acceso a todas las herramientas de solo lectura. Se requiere el rol **Editor** o superior para las herramientas de escritura (crear, actualizar). Se requiere el rol **Aprobador** para las herramientas de cambio de estado (activar, desactivar). En caso de duda acerca del nivel de acceso actual, póngase en contacto con el administrador de [!DNL Adobe Target].
+++

+++¿Puede el servidor MCP funcionar en varias organizaciones o propiedades de Target?

El servidor MCP limita las operaciones a la organización asociada con las credenciales autenticadas de Adobe IMS. Con acceso a varias propiedades dentro de esa organización, la herramienta `list_target_properties` las enumera, y las siguientes solicitudes se pueden filtrar por propiedad.
+++

## Recursos relacionados {#mcp-related}

* [Introducción](target-mcp-get-started.md)
* [Casos de uso y tutoriales](target-mcp-use-cases.md)
* [Referencia de herramientas del servidor MCP](target-mcp-tools-reference.md)
* [Documentación del protocolo de contexto de modelo](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Referencia de la API de administración [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Documentación del cursor](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
