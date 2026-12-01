---
solution: Target
product: target
title: Referencia de herramientas del servidor Adobe Target MCP
description: Referencia de parámetro completa para todas las herramientas expuestas por el servidor MCP de Adobe Target, incluidas las operaciones de lectura y escritura.
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: Developer, User
level: Intermediate, Experienced
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '3829'
ht-degree: 14%
---
# Referencia de herramientas del servidor MCP [!DNL Adobe Target] {#target-mcp-tools-reference}

>[!BEGINSHADEBOX]

**En esta página:** Descubra qué herramientas expone el servidor MCP de [!DNL Adobe Target], con los parámetros, el valor devuelto y un símbolo del sistema de ejemplo para cada herramienta.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>El servidor MCP [!DNL Adobe Target] está disponible para todos los clientes en **Public Beta**. Actualmente es compatible con **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** y **ChatGPT**.

Esta referencia describe todas las herramientas expuestas por el servidor MCP [!DNL Adobe Target]. Cada herramienta tiene una descripción, sus parámetros, su valor devuelto y un indicador de ejemplo en lenguaje natural. Para obtener instrucciones de configuración y casos de uso, consulte [Introducción](target-mcp-get-started.md) y [Casos de uso y tutoriales](target-mcp-use-cases.md).

>[!IMPORTANT]
>
>El Modelo de Protocolo de Contexto (MCP) es un estándar de código abierto emergente y puede presentar riesgos de seguridad o fiabilidad. Las integraciones del servidor de Adobe MCP y la documentación relacionada se proporcionan &quot;tal cual&quot;, sin garantías de ningún tipo.
>
>La conexión de clientes o servidores MCP a los productos de Adobe es una configuración elegida por el cliente, y los clientes son responsables de evaluar la seguridad y la idoneidad de cualquier integración MCP. Adobe no se responsabiliza de los problemas que se deriven de una configuración incorrecta, un uso incorrecto del MCP, vulnerabilidades en implementaciones de terceros o acciones no deseadas realizadas a través de flujos de trabajo habilitados para MCP.
>
>Para reducir el riesgo, Adobe recomienda probar las integraciones en un entorno de zona protegida antes de usarlas de forma productiva y revisar y validar cuidadosamente todas las acciones y respuestas iniciadas por MCP antes de confirmarlas o depender de ellas.

## Requisitos previos {#tools-prerequisites}

La función [!DNL Adobe Target] del usuario determina qué herramientas están disponibles:

* Función **Observer** o superior: acceso a todas las herramientas de solo lectura
* Función **Editor** o superior: acceso a las herramientas de lectura y escritura (crear, actualizar)
* Función **Aprobador**: acceso a todas las herramientas, incluidas las de activación y desactivación

Para obtener instrucciones de configuración completas, consulte [Introducción](target-mcp-get-started.md).

## Herramientas de actividad {#tools-activities}

>[!NOTE]
>
>Las operaciones de lectura y escritura tienen un ámbito diferente. `get_activity` recupera actividades de todos los tipos (Prueba A/B, Segmentación de experiencias, Automated Personalization, Asignación automática, Prueba multivariable, Recommendations). `update_activity` admite pruebas A/B, segmentación de experiencias y Automated Personalization; las actividades de asignación automática, prueba multivariable y Recommendations son de solo lectura a través del servidor MCP.

| Función | Prueba A/B | Segmentación de experiencias | Automated Personalization | Asignación automática | Prueba multivariable | Recommendations |
|---|---|---|---|---|---|---|
| `get_activity` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `list_target_activities` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `get_activity_performance_report` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `get_activity_orders_report` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `update_activity` | ✓ | ✓ | ✓ | — | — | — |
| Ediciones del ciclo vital (estado, prioridad, nombre, programación) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Ediciones de variables y tráfico | ✓ | ✓ | ✓ | — | — | — |
| Crear | ✓ | ✓ | — | — | — | — |

+++Enumerar actividades

**Herramienta:** `list_target_activities`

Enumerar [!DNL Adobe Target] actividades con filtrado y ordenación del lado del servidor.

Recupera una lista paginada de actividades. La API de administración de [!DNL Target] aplica todos los filtros del lado del servidor. El servidor devuelve un máximo de 200 actividades por página.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `limit` | entero | No | Número máximo de actividades que se van a devolver (servidor máximo: 200) |
| `offset` | entero | No | Número de actividades que se omitirán para la paginación |
| `sort_by` | string | No | Campo por el que ordenar. Prefijo con `-` para orden descendente (por ejemplo, `-modifiedAt`). Opciones: `id`, `name`, `state`, `priority`, `startsAt`, `endsAt`, `lifetimeStart`, `lifetimeEnd`, `createdAt`, `createdBy`, `modifiedAt`, `modifiedBy`, `type`, `thirdPartyId` |
| `state` | string | No | Filtrar por estado de actividad: `approved` (activo/activo), `deactivated` (inactivo), `paused`, `saved` (borrador) |
| `activity_type` | string | No | Filtrar por tipo: `ab` (prueba A/B), `xt` (segmentación de experiencias), `abt` (Automated Personalization), `auto_allocate` (asignación automática), `mvt` (prueba multivariable), `recs` (Recommendations) |
| `name_contains` | string | No | Filtrar actividades cuyo nombre contenga esta cadena (sin distinción de mayúsculas y minúsculas) |
| `starts_after` | string | No | Fecha ISO 8601 — actividades que comienzan después de esta fecha |
| `starts_before` | string | No | Fecha ISO 8601 — Actividades que comienzan antes de esta fecha |
| `modified_after` | string | No | Fecha ISO 8601 — Actividades modificadas después de esta fecha |
| `ends_after` | string | No | Fecha ISO 8601 — Actividades que finalizan después de esta fecha |
| `ends_before` | string | No | Fecha ISO 8601 — Actividades que finalizan antes de esta fecha |
| `workspace` | string | No | Filtrar por ID de Workspace |
| `segment_id` | string | No | Filtrar por ID de segmento de audiencia |
| `profile_attribute_id` | string | No | Filtrar por ID de atributo de perfil |
| `priority` | entero | No | Filtrar por valor de prioridad exacto (0-999) |
| `mbox` | string | No | Filtrar por nombre de mbox/ubicación |
| `offer_id` | string | No | Filtrar por ID de oferta |
| `view_id` | string | No | Filtrar por ID de vista de SPA |

**Devuelve:** objeto JSON con `activities` (lista de objetos que incluye `id`, `name`, `state`, `type`, `priority`, `modifiedAt`, `startsAt`, `endsAt`) y `total` (el recuento total puede superar el tamaño de página devuelto).

**Mensaje de ejemplo:** &quot;Enumerar todas las pruebas A/B activas ordenadas por las últimas modificadas&quot;.

+++

+++Obtener una actividad

**Herramienta:** `get_activity`

Obtenga información detallada sobre una actividad de cualquier tipo.

Recupera la configuración completa de una actividad específica y detecta automáticamente el tipo de actividad. Admite actividades de Prueba A/B, Segmentación de experiencias, Automated Personalization, Asignación automática, Prueba multivariable y Recommendations.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad |

**Devuelve:** detalles completos de la actividad, incluidos metadatos (nombre, estado, prioridad, fechas), experiencias, ubicaciones y ofertas, objetivos y métricas, y reglas de segmentación.

**Mensaje de ejemplo:** &quot;Obtener detalles de 12345 de actividad&quot;.

+++

+++Creación de una actividad A/B

**Herramienta:** `create_ab_activity`

Cree una nueva actividad de prueba A/B.

Crea una nueva prueba A/B con la configuración especificada que incluye experiencias, ofertas y segmentación.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `name` | string | Sí | Nombre de la actividad |
| `state` | string | No | Estado inicial: `approved`, `deactivated` o `saved` (predeterminado: `saved`) |
| `priority` | entero | No | Prioridad de actividades (0-999, predeterminado: 0) |
| `starts_at` | string | No | Fecha de inicio de la actividad (ISO 8601) |
| `ends_at` | string | No | Fecha de finalización de la actividad (ISO 8601) |
| `experiences` | matriz | Sí | Lista de configuraciones de experiencia |
| `locations` | matriz | Sí | Lista de configuraciones de ubicación/mbox |
| `goals` | objeto | No | Métricas de objetivo principal y secundario |
| `audiences` | matriz | No | Configuraciones de audiencia de Target |
| `workspace_id` | string | No | Workspace ID de la actividad |

**Devuelve:** El objeto de actividad creado con su ID asignado.

**Mensaje de ejemplo:** &quot;Cree una prueba A/B llamada &#39;Homepage Hero Test&#39; con dos experiencias probando distintas imágenes a pantalla completa en el mbox homepage-hero&quot;.

+++

+++Crear una actividad de segmentación de experiencias

**Herramienta:** `create_xt_activity`

Cree una nueva actividad de segmentación de experiencias (XT).

Crea una actividad XT que ofrece diferentes experiencias a diferentes audiencias en función de las reglas de segmentación.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `name` | string | Sí | Nombre de la actividad |
| `state` | string | No | Estado inicial: `approved`, `deactivated` o `saved` (predeterminado: `saved`) |
| `priority` | entero | No | Prioridad de actividades (0-999, predeterminado: 0) |
| `starts_at` | string | No | Fecha de inicio de la actividad (ISO 8601) |
| `ends_at` | string | No | Fecha de finalización de la actividad (ISO 8601) |
| `experiences` | matriz | Sí | Lista de configuraciones de experiencia con asignaciones de audiencia |
| `locations` | matriz | Sí | Lista de configuraciones de ubicación/mbox |
| `goals` | objeto | No | Métricas de objetivo principal y secundario |
| `workspace_id` | string | No | Workspace ID de la actividad |

**Devuelve:** El objeto de actividad creado con su ID asignado.

**Mensaje de ejemplo:** &quot;Cree una actividad de segmentación de experiencias denominada &#39;Geo Personalization&#39; que muestre contenido diferente a visitantes de diferentes regiones.&quot;

+++

+++Actualización de una actividad

**Herramienta:** `update_activity`

Actualice una prueba A/B existente, una segmentación de experiencias o una actividad de Automated Personalization.

Utiliza un patrón de lectura-modificación-escritura: recupera el estado actual, combina los cambios solicitados, valida y envía la actualización. Admite actividades de Prueba A/B, Segmentación de experiencias y Automated Personalization; las actividades de Asignación automática, Prueba multivariable y Recommendations son de solo lectura. Los parámetros estructurados `goal`, `audience_ids` y `additional_metrics` solo son compatibles con la prueba A/B y la segmentación de experiencias; las actividades de Automated Personalization aceptan actualizaciones simples de combinación de campos.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad que se va a actualizar |
| `activity` | objeto | Sí | Campos para actualizar (nombre, prioridad, experiencias, ubicaciones, objetivos, etc.) |

**Devuelve:** El objeto de actividad actualizado.

**Mensaje de ejemplo:** &quot;Actualice la actividad 12345 para cambiar la asignación de tráfico a 70/30.&quot;

+++

+++Actualizar programación de actividades

**Herramienta:** `update_activity_schedule`

Actualizar las fechas de inicio y finalización de la actividad.

Actualiza la programación de una actividad sin modificar otros ajustes.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad |
| `starts_at` | string | No | Nueva fecha de inicio (ISO 8601) |
| `ends_at` | string | No | Nueva fecha de finalización (ISO 8601) |

**Devuelve:** confirmación de la actualización de programación.

**Mensaje de ejemplo:** &quot;Actualice la programación de la actividad A/B 12345 para que se ejecute del 1 al 31 de mayo&quot;.

+++

+++Cambiar estado de actividad

**Herramienta:** `update_activity_state`

Cambiar estado de actividad (activar, desactivar o pausar).

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad |
| `state` | string | Sí | Nuevo estado: `approved` (activo/activo), `deactivated` (inactivo), `paused` o `saved` (borrador) |

**Devuelve:** El estado de actividad actualizado.

**Mensaje de ejemplo:** &quot;Activar 12345 de actividad&quot; o &quot;Pausar la prueba principal&quot;.

+++

+++Cambiar nombre de actividad

**Herramienta:** `update_activity_name`

Cambie el nombre de una actividad.

Actualiza solo el nombre sin modificar la configuración completa.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad |
| `name` | string | Sí | Nuevo nombre de actividad |

**Devuelve:** El objeto de actividad actualizado.

**Mensaje de ejemplo:** &quot;Cambie el nombre de la actividad 12345 a &#39;Prueba Hero de campaña de verano&#39;&quot;.

+++

+++Cambiar prioridad de actividad

**Herramienta:** `update_activity_priority`

Cambiar la prioridad de actividad.

Las actividades de prioridad más alta tienen prioridad cuando varias actividades se dirigen a la misma ubicación.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad |
| `priority` | entero | Sí | Nuevo valor de prioridad (0-999; mayor = mayor prioridad) |

**Devuelve:** El objeto de actividad actualizado.

**Mensaje de ejemplo:** &quot;Establezca la prioridad de la actividad 12345 en 100&quot;.

+++

+++Añadir una variante a una actividad

**Herramienta:** `add_activity_variant`

Añadir una nueva experiencia o variante a una actividad.

Gestiona toda la coordinación estructural, incluida la creación de opciones, la asignación a ubicaciones y el reequilibrio del tráfico.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El ID de la actividad que se va a modificar |
| `activity_type` | string | Sí | Tipo de actividad: `ab`, `xt` o `abt` |
| `variant_name` | string | Sí | Nombre de la nueva experiencia/variante |
| `offer_id` | entero | No | (Basado en formularios) ID de oferta existente que se debe utilizar |
| `offer_content` | string | No | (Basado en formularios) Contenido de HTML para una nueva oferta en línea |
| `traffic_percentage` | entero | No | % de tráfico para la nueva variante (1-99). Si se omite, el tráfico se reequilibra de manera uniforme |
| `audience_id` | entero | No | ID de audiencia para la variante (actividades XT) |
| `modifications` | matriz | No | (VEC) Lista de modificaciones basadas en selectores CSS |

**Devuelve:** El objeto de actividad actualizado.

**Mensaje de ejemplo:** &quot;Agregue una nueva variante denominada &#39;Tema de vacaciones&#39; a la actividad A/B 12345 mediante 67890 de oferta.&quot;

+++

+++Actualizar división de tráfico

**Herramienta:** `update_traffic_split`

Actualizar la asignación del tráfico entre las variantes.

Los porcentajes deben sumar exactamente 100.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El ID de la actividad que se va a modificar |
| `activity_type` | string | Sí | Tipo de actividad: `ab` o `abt` (XT no compatible: segmentado por audiencia) |
| `splits` | objeto | Sí | Nombre de la experiencia de asignación de diccionario al porcentaje. Debe incluir todas las experiencias y sumar 100 |

**Devuelve:** El objeto de actividad actualizado.

**Mensaje de ejemplo:** &quot;Cambie la división de tráfico para la actividad 12345 a 70% Control y 30% Variante A&quot;.

+++

+++Cambiar la oferta de una variante

**Herramienta:** `update_variant_offer`

Cambie la oferta por una variante específica.

Funciona tanto para actividades basadas en formularios (usando `offer_id`) como para actividades VEC (usando `modifications`).

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El ID de la actividad que se va a modificar |
| `activity_type` | string | Sí | Tipo de actividad: `ab`, `xt` o `abt` |
| `variant_name` | string | Sí | Nombre de la experiencia/variante que se va a actualizar |
| `offer_id` | entero | No | (Basado en formularios) Nuevo ID de oferta |
| `offer_content` | string | No | (Basado en formularios) Contenido de HTML para una nueva oferta en línea |
| `modifications` | matriz | No | (VEC) Nueva lista de modificaciones basadas en selectores CSS |

**Devuelve:** El objeto de actividad actualizado.

**Mensaje de ejemplo:** &quot;Actualice la experiencia &#39;Variante A&#39; en la actividad 12345 para usar 99999 de oferta.&quot;

+++

+++Eliminación de una variante de una actividad

**Herramienta:** `remove_activity_variant`

Eliminar una experiencia o variante de una actividad.

Elimina la experiencia, limpia las opciones huérfanas y reequilibra el tráfico de forma uniforme entre las variantes restantes.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El ID de la actividad que se va a modificar |
| `activity_type` | string | Sí | Tipo de actividad: `ab`, `xt` o `abt` |
| `variant_name` | string | Sí | Nombre de la experiencia/variante que se va a quitar |

**Devuelve:** El objeto de actividad actualizado.

**Mensaje de ejemplo:** &quot;Quitar la experiencia &#39;Variante de prueba&#39; del 12345 de actividad A/B.&quot;

+++

## Herramientas de oferta {#tools-offers}

+++Enumerar ofertas

**Herramienta:** `list_target_offers`

Enumerar todas las ofertas en el inquilino [!DNL Target].

Recupera una lista paginada de ofertas de contenido con filtrado opcional.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `limit` | entero | No | Número máximo de ofertas que devolver |
| `offset` | entero | No | Número de ofertas que se omitirán para la paginación |
| `type` | string | No | Filtrar por tipo de oferta: `content` (HTML), `json` o `redirect` |
| `name` | string | No | Filtrar por nombre de oferta (coincidencia parcial) |

**Devuelve:** objeto JSON con `offers` (lista de objetos que incluye `id`, `name`, `type`, `content`, `modifiedAt`) y `total`.

**Mensaje de ejemplo:** &quot;Enumerar todas las ofertas JSON&quot;.

+++

+++Obtener una oferta

**Herramienta:** `get_target_offer`

Obtenga información detallada sobre una oferta específica.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `offer_id` | entero | Sí | El identificador único de la oferta |

**Devuelve:** Detalles completos de la oferta, incluidos `id`, `name`, `type`, `content`, `workspace` y `modifiedAt`.

**Mensaje de ejemplo:** &quot;Obtener detalles para la 67890 de ofertas&quot;.

+++

+++Creación de una oferta de HTML

**Herramienta:** `create_target_offer`

Cree una nueva oferta de contenido de HTML.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `name` | string | Sí | Nombre de la oferta |
| `content` | string | Sí | HTML o contenido de texto para la oferta |
| `workspace_id` | string | No | ID de Workspace para la oferta |

**Devuelve:** La oferta creada con su ID asignado.

**Mensaje de ejemplo:** &quot;Cree una oferta de HTML llamada &#39;Banner de venta de verano&#39; con un banner promocional&quot;.

+++

+++Crear una oferta JSON

**Herramienta:** `create_target_json_offer`

Cree una nueva oferta JSON para ofrecer datos estructurados.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `name` | string | Sí | Nombre de la oferta |
| `content` | objeto | Sí | Contenido JSON para la oferta |
| `workspace_id` | string | No | ID de Workspace para la oferta |

**Devuelve:** La oferta creada con su ID asignado.

**Mensaje de ejemplo:** &quot;Cree una oferta JSON llamada &#39;Configuración de indicadores de características&#39; con la configuración de alternancia de características.&quot;

+++

+++Actualización de una oferta

**Herramienta:** `update_target_offer`

Actualizar una oferta existente.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `offer_id` | entero | Sí | El identificador único de la oferta que se va a actualizar |
| `name` | string | No | Nombre de oferta actualizado |
| `content` | cadena u objeto | No | Contenido de oferta actualizado |

**Devuelve:** El objeto de oferta actualizado.

**Mensaje de ejemplo:** &quot;Actualizar 67890 de oferta con contenido promocional nuevo&quot;.

+++

## Herramientas de audiencia {#tools-audiences}

+++Enumerar audiencias

**Herramienta:** `list_target_audiences`

Enumerar todas las audiencias en el inquilino [!DNL Target].

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `limit` | entero | No | Número máximo de audiencias que se devolverán |
| `offset` | entero | No | Número de audiencias que se omitirán para la paginación |

**Devuelve:** objeto JSON con `audiences` (lista de objetos que incluye `id`, `name`, `description`, `origin`, `modifiedAt`) y `total`.

**Mensaje de ejemplo:** &quot;Enumerar todas las audiencias&quot;.

+++

+++Obtener una audiencia

**Herramienta:** `get_target_audience`

Obtenga detalles de audiencia, incluidas las reglas de segmentación.

Recupera la configuración completa de una audiencia específica, incluidas las reglas y condiciones de segmentación.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `audience_id` | entero | Sí | El identificador único de la audiencia |

**Devuelve:** detalles completos de la audiencia, incluidos `id`, `name`, `description`, `origin`, reglas de segmentación y recuento de actividades asociadas.

**Mensaje de ejemplo:** &quot;Obtenga detalles de 12345 de audiencia y muéstreme sus reglas de segmentación&quot;.

+++

+++Creación de audiencias

**Herramienta:** `create_target_audience`

Cree una nueva audiencia con reglas de segmentación.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `name` | string | Sí | Nombre de la audiencia |
| `description` | string | No | Descripción de la audiencia |
| `targetRule` | objeto | No | Reglas de segmentación (ubicación geográfica, explorador, atributos personalizados, etc.) |
| `workspace_id` | string | No | Workspace ID para la audiencia |

**Devuelve:** La audiencia creada con su ID asignado.

**Mensaje de ejemplo:** &quot;Cree una audiencia denominada &#39;Visitantes móviles de California&#39; dirigida a usuarios móviles en CA.&quot;

+++

## Herramientas de Mbox {#tools-mboxes}

+++Enumerar mboxes

**Herramienta:** `list_target_mboxes`

Enumerar todos los mboxes del inquilino [!DNL Target].

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `limit` | entero | No | Número máximo de mboxes que devolver |
| `offset` | entero | No | Número de mboxes que se omitirán para la paginación |
| `name` | string | No | Filtrar por nombre de mbox (coincidencia parcial) |
| `status` | string | No | Filtrar por estado |

**Devuelve:** objeto JSON con `mboxes` (lista de objetos que incluye `name`, `status`, `lastRequestTime`) y `total`.

**Mensaje de ejemplo:** &quot;Enumerar todos los mboxes que contienen &#39;homepage&#39;.&quot;

+++

+++Obtener un mbox

**Herramienta:** `get_target_mbox`

Obtenga información detallada sobre un mbox específico.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `mbox_name` | string | Sí | El nombre del mbox |

**Devuelve:** detalles de mbox, incluidos `name`, `status` y la lista de actividades que usan el mbox.

**Mensaje de ejemplo:** &quot;Obtener detalles para mbox &#39;homepage-hero&#39;&quot;.

+++

+++Atributos de perfil de mbox de lista

**Herramienta:** `list_target_mbox_profile_attributes`

Enumera todos los atributos de perfil de mbox disponibles para el direccionamiento.

No se requieren parámetros.

**Devuelve:** matriz JSON de objetos de atributo de perfil.

**Mensaje de ejemplo:** &quot;¿Qué atributos de perfil están disponibles para el direccionamiento?&quot;

+++

## Herramientas de propiedad {#tools-properties}

+++Propiedades de lista

**Herramienta:** `list_target_properties`

Mostrar todas las propiedades del inquilino [!DNL Target].

Las propiedades organizan las actividades y controlan el acceso.

No se requieren parámetros.

**Devuelve:** Lista de objetos de propiedad, incluidos `id`, `name`, `description` y `channel`.

**Mensaje de ejemplo:** &quot;Enumerar todas las propiedades de Target&quot;.

+++

## Herramientas de informes {#tools-reporting}

+++Obtener un informe de rendimiento de las actividades

**Herramienta:** `get_activity_performance_report`

Obtenga un informe de rendimiento para una actividad de cualquier tipo.

Recupera las tasas de conversión, el alza y los niveles de confianza. Admite actividades de Prueba A/B, Segmentación de experiencias, Automated Personalization, Asignación automática, Prueba multivariable y Recommendations.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad |
| `report_interval` | string | No | Período de tiempo del informe (por ejemplo, `last7days`, `last30days` o un intervalo de fecha personalizado) |

**Devuelve:** métricas de nivel de experiencia (visitantes, conversiones, tasa de conversión), cálculos de alza, niveles de confianza estadística y métricas de ingresos (si están configuradas).

**Mensaje de ejemplo:** &quot;Mostrarme el informe de rendimiento de la actividad 12345 durante los últimos 30 días&quot;.

+++

+++Obtener un informe de pedidos de actividades

**Herramienta:** `get_activity_orders_report`

Obtenga un informe de pedidos/ingresos de una actividad de cualquier tipo.

Admite actividades de Prueba A/B, Segmentación de experiencias, Automated Personalization, Asignación automática, Prueba multivariable y Recommendations.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad |
| `report_interval` | string | No | Período de tiempo del informe |

**Devuelve:** recuentos de pedidos, ingresos y valor de pedido promedio por experiencia.

**Mensaje de ejemplo:** &quot;Obtener el informe de pedidos de la actividad 12345&quot;.

+++

+++Obtener un informe de rendimiento por nombre de actividad

**Herramienta:** `get_activity_report_by_name`

Busque una actividad por su nombre y obtenga su informe de rendimiento.

Resulta útil cuando el nombre de la actividad es conocido pero no su ID.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_name` | string | Sí | Nombre de la actividad que se busca |
| `report_interval` | string | No | Período de tiempo del informe |

**Devuelve:** detalles de actividad y métricas de rendimiento.

**Mensaje de ejemplo:** &quot;Obtener el informe de rendimiento para mi actividad &#39;Prueba Hero de página principal&#39;&quot;.&quot;

+++

+++Obtener un informe de Analytics for Target (A4T)

**Herramienta:** `get_a4t_report`

Busque un informe de Analytics for Target (A4T) para una actividad [!DNL Target].

Valida la configuración de A4T para la actividad y, a continuación, ejecuta consultas de GraphQL con [!DNL Adobe Analytics] para recuperar métricas de Analytics. Solo está disponible para actividades que tienen configurados informes de A4T.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | El identificador único de la actividad [!DNL Target] |
| `report_interval` | string | No | Período de tiempo del informe (por ejemplo, `last7days`, `last30days` o un intervalo de fecha personalizado) |

**Devuelve:** métricas del lado de Analytics para la actividad que incluyen recuentos de visitantes, conversiones, ingresos y alza por experiencia, obtenidas directamente de [!DNL Adobe Analytics].

**Mensaje de ejemplo:** &quot;Extraiga el informe A4T para mi prueba de optimización de cierre de compra y resuma los datos de conversión del lado de Analytics&quot;.

+++

## Herramientas de previsualización {#tools-preview}

+++Previsualización de una actividad

**Herramienta:** `preview_activity`

Generar URL de vista previa de control de calidad del explorador para una actividad [!DNL Target].

Crea vínculos de vista previa en los que se puede hacer clic y que fuerzan a que se muestren experiencias específicas, omitiendo las reglas de segmentación de audiencia. Funciona para actividades A/B, XT y Automated Personalization.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `activity_id` | entero | Sí | Identificador de actividad [!DNL Target] que se va a previsualizar |
| `experience_index` | entero | No | Índice de experiencia basado en 0. Si se omite, devuelve las direcciones URL de todas las experiencias |
| `url` | string | No | URL de página para vista previa. Necesario para actividades basadas en formularios. Para las actividades de VEC, anula la ubicación creada si se proporciona |

**Devuelve:** información de la actividad (nombre, tipo, estado), URL de vista previa para cada experiencia y nombres e índices de experiencias.

**Mensaje de ejemplo:** &quot;Genere direcciones URL de vista previa para 12345 de actividad para poder probar cada experiencia en mi explorador&quot;.

+++

## Herramientas de token de respuesta {#tools-response-tokens}

+++Enumerar tokens de respuesta

**Herramienta:** `list_target_response_tokens`

Enumerar todos los tokens de respuesta en el inquilino [!DNL Target].

Recupera todos los tokens de respuesta configurados, tanto integrados como personalizados.

No se requieren parámetros.

**Devuelve:** matriz JSON de objetos de token de respuesta con estado `name`, `type` y `enabled`.

**Mensaje de ejemplo:** &quot;Enumerar todos los tokens de respuesta&quot;.

+++

+++Crear un token de respuesta

**Herramienta:** `create_target_response_token`

Cree un nuevo token de respuesta personalizado para recopilar datos adicionales en [!DNL Target] respuestas.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `token_name` | string | Sí | Nombre del token de respuesta |
| `token_type` | string | Sí | Tipo de token: `SCRIPT`, `ACTIVITY`, `MBOX`, `GEO` o `CRS` |

**Devuelve:** El objeto de token de respuesta creado.

**Mensaje de ejemplo:** &quot;Cree un token de respuesta personalizado denominado &#39;campaign_id&#39; de tipo ACTIVITY.&quot;

+++

## Herramientas de revisión {#tools-revisions}

+++Obtener el registro de auditoría

**Herramienta:** `get_target_revisions`

Obtenga el registro de auditoría para un tipo de recurso.

Recupera los cambios realizados en [!DNL Target] recursos con filtrado opcional por autor.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `revision_resource_type` | string | Sí | Tipo de recurso: `activity`, `offer` o `audience` |
| `modified_by` | string | No | Filtrar por el usuario que hizo los cambios |
| `limit` | entero | No | Número máximo de revisiones que se devolverán |
| `offset` | entero | No | Número de revisiones que se omitirán para la paginación |

**Devuelve:** historial de revisiones con marcas de tiempo, usuarios y descripciones de cambios.

**Mensaje de ejemplo:** &quot;Mostrarme el registro de auditoría para los cambios de la actividad&quot;.

+++

+++Obtener revisiones para una entidad específica

**Herramienta:** `get_target_entity_revisions`

Obtener todas las revisiones de una entidad específica por ID.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `revision_resource_type` | string | Sí | Tipo de recurso: `activity`, `offer` o `audience` |
| `entity_id` | entero | Sí | El identificador único de la entidad |

**Devuelve:** matriz JSON de todas las revisiones para la entidad especificada.

**Mensaje de ejemplo:** &quot;Mostrarme todos los cambios realizados en el 12345 de la actividad.&quot;

+++

## Herramientas de plantilla {#tools-templates}

+++Enumerar plantillas disponibles

**Herramienta:** `list_target_templates`

Enumere los recursos y plantillas de MCP disponibles para crear actividades y ofertas.

No se requieren parámetros.

**Devuelve:** objeto JSON que enumera las plantillas y los recursos disponibles.

**Mensaje de ejemplo:** &quot;¿Qué plantillas están disponibles para crear actividades?&quot;

+++

## Herramientas de Recommendations {#tools-recommendations}

>[!NOTE]
>
>* Las herramientas de Recommendations requieren un inquilino habilitado para Recommendations con **Target Premium**. En cuentas que no son Premium, estas herramientas no se muestran en la lista de herramientas del cliente y la API subyacente devuelve un error 403.
>* Estas herramientas admiten las operaciones de lista, obtención, creación y actualización de criterios, colecciones, diseños, promociones y exclusiones. Las operaciones de eliminación no se exponen a través del servidor MCP.

+++Criterios

**Herramientas:** `list_target_criteria`, `get_target_criteria`, `list_target_criteria_by_type`, `get_target_criteria_by_type`, `create_target_criteria`, `update_target_criteria`

Los criterios son reglas que determinan qué elementos se recomiendan en función de un conjunto predeterminado de comportamientos del visitante. Los criterios se agrupan en 9 familias con tipo: `category`, `custom`, `item`, `cart`, `popularity`, `profileattribute`, `recent`, `sequence`, `userhistory`.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `criteria_id` | entero | Para obtener/actualizar | El identificador único de los criterios |
| `criteria_type` | string | Para operaciones con tipo | Una de las 9 familias de criterios |
| `limit` / `offset` | entero | No | Paginación |
| `name` | string | Sí (crear) | Nombre único de los criterios |
| `criteriaTitle` | string | No | Mostrar título utilizado en el diseño mediante `$criteria.title` |
| `description` | string | No | Descripción de los criterios |
| `key` | string | Sí (crear/actualizar, la mayoría de tipos) | Clave de recomendación (por ejemplo, `CURRENT`, `LAST_VIEWED`, `LAST_PURCHASED`, `MOST_VIEWED`, `PROFILE_ATTRIBUTE`) |
| `type` | string | Sí (crear/actualizar, la mayoría de tipos) | Lógica de recomendación (por ejemplo, `VIEWED_BOUGHT`, `BOUGHT_CF`, `VIEWED_CF`, `SITE_AFFINITY`, `SIMILARITY`) |
| `configuration` | objeto | Sí (crear/actualizar) | Reglas de inclusión, ponderación de atributos, filtro de precios y otras configuraciones específicas de la familia |
| `daysCount` | string | Varía | Se tiene en cuenta el intervalo de tiempo histórico (por ejemplo, de `ONE_DAY` a `TWO_MONTHS`) |

`list_target_criteria` y `get_target_criteria` devuelven metadatos de criterios mínimos entre familias (`id`, `name`, `criteriaTitle`, `criteriaGroup`). Use `list_target_criteria_by_type` / `get_target_criteria_by_type` (o `create_target_criteria` / `update_target_criteria`) con un `criteria_type` para trabajar con la configuración completa y específica del tipo. Los requisitos de los campos difieren según la familia: consulte la [!DNL Adobe] [Referencia de la API de Recommendations](https://developer.adobe.com/target/administer/recommendations-api/){target="_blank"} para ver el esquema completo por tipo.

**Devuelve:** El objeto criteria, o una lista paginada con `offset`, `limit`, `total` y `list`.

**Mensaje de ejemplo:** &quot;Enumere todos los criterios de Recommendations configurados en esta cuenta y resuma los tipos de algoritmo en uso.&quot;

+++

+++Colecciones

**Herramientas:** `list_target_collections`, `get_target_collection`, `create_target_collection`, `update_target_collection`

Las colecciones agrupan entidades de catálogo por reglas coincidentes para su uso en criterios y promociones.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `collection_id` | entero | Para obtener/actualizar | El identificador único de la colección |
| `limit` / `offset` | entero | No | Paginación |
| `name` | string | Sí | Nombre único de la colección (máximo de 250 caracteres) |
| `description` | string | No | Descripción de la colección (máximo de 1000 caracteres) |
| `rules` | matriz | Sí | 1-1000 reglas (`attribute` + operador/operando) que determinan la pertenencia al catálogo |

**Devuelve:** El objeto de colección, incluidos `id`, `name`, `description`, `rules` y los metadatos modificados por última vez.

**Mensaje de ejemplo:** &quot;¿Qué colecciones tengo y por qué atributos de catálogo filtran?&quot;

+++

+++Diseños

**Herramientas:** `list_target_designs`, `get_target_design`, `create_target_design`, `update_target_design`

Los diseños son plantillas de Velocity o HTML que controlan cómo se procesan las entidades recomendadas.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `design_id` | entero | Para obtener/actualizar | El identificador único del diseño |
| `limit` / `offset` | entero | No | Paginación |
| `includeScript` | Booleano | No | Si se incluye el contenido de plantilla del diseño |
| `name` | string | Sí | Nombre único del diseño (máximo de 250 caracteres) |
| `script` | string | Sí | Plantilla de Velocity que haga referencia al menos a un objeto de entidad (máximo de 65 000 caracteres) |
| `type` | string | No | Tipo de contenido del script: `HTML`, `JSON` o `OTHER` (predeterminado) |

**Devuelve:** El objeto de diseño, que incluye `id`, `name`, `script` y `type`.

**Mensaje de ejemplo:** &quot;¿Qué diseños y colecciones tengo configurados para Recommendations?&quot;

+++

+++Promociones

**Herramientas:** `list_target_promotions`, `get_target_promotion`, `create_target_promotion`, `update_target_promotion`

Las promociones fuerzan a entidades específicas a convertirse en resultados de recomendaciones, teniendo prioridad sobre los criterios y las recomendaciones de copia de seguridad.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `promotion_id` | entero | Para obtener/actualizar | El identificador único de la promoción |
| `limit` / `offset` | entero | No | Paginación |
| `name` | string | Sí | Nombre único de la promoción (máximo de 250 caracteres) |
| `type` | string | Sí | Actualmente solo se admite `EXTERNAL` |
| `key` | string | No | Clave de promoción: `CURRENT`, `LAST_VIEWED`, `LAST_PURCHASED`, `MOST_VIEWED` o `PROFILE_ATTRIBUTE` |
| `attribute` | string | No | Nombre de atributo de perfil, aplicable cuando `key` es `PROFILE_ATTRIBUTE` |
| `schedule` | objeto | No | Ventana de tiempo de inicio/finalización durante la cual se aplica la promoción |
| `order` | objeto | No | Solicitud de configuración para entidades promocionadas |
| `configuration` | objeto | No | Referencia de colección para los elementos promocionados (utilizados cuando `rules` está vacío) |
| `rules` | matriz | No | Reglas de inclusión que identifican qué entidades promocionar |

**Devuelve:** El objeto de promoción.

**Mensaje de ejemplo:** &quot;Cree una promoción externa que incluya la colección &#39;Carpas para mochileros&#39; hasta finales de agosto.&quot;

+++

+++Exclusiones

**Herramientas:** `list_target_exclusions`, `get_target_exclusion`, `create_target_exclusion`, `update_target_exclusion`

Las exclusiones eliminan las entidades coincidentes de los resultados de recomendación. Las exclusiones se aplican en toda la cuenta, en todos los criterios y actividades.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `exclusion_id` | entero | Para obtener/actualizar | El identificador único de la exclusión |
| `name` | string | Sí | Nombre único de la exclusión (máximo de 250 caracteres) |
| `description` | string | No | Descripción de la exclusión (máximo de 1000 caracteres) |
| `rule` | objeto | No | Una sola regla (`attribute` + operador/operando) que identifica las entidades que se excluirán |

**Devuelve:** El objeto de exclusión.

**Mensaje de ejemplo:** &quot;¿Hay alguna exclusión de toda la cuenta configurada actualmente y por qué filtran?&quot;

+++

+++Catálogo

**Herramientas:** `get_target_entity`, `search_target_catalog`

Herramientas de solo lectura para inspeccionar el catálogo de contenido/producto de Recommendations. No hay ninguna herramienta de creación, actualización o eliminación para entidades de catálogo a través del servidor MCP.

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `catalog_entity_id` | string | Sí (obtener) | El ID de entidad del catálogo (por ejemplo, SKU) |
| `environment_id` | string | No | Entorno en el que buscar la entidad |
| `query` | objeto | Sí (búsqueda) | Un bloque `meta` (requiere `environmentId`, `displayFields` opcional) más un bloque `query` (`simple` o `compound`); las consultas simples utilizan `queryFields`, un `operator` (`eq`, `lt`, `gt`, `le`, `ge`, `contains`) y un `matchValue` |

**Devuelve:** `get_target_entity` devuelve los atributos de catálogo de la entidad. `search_target_catalog` devuelve coincidencias en una matriz `entities`. Los nombres de campo de `query` deben ser atributos de catálogo real configurados para el inquilino.

**Mensaje de ejemplo:** &quot;Busque en el catálogo productos con un inventario inferior a 1000&quot;.

+++

## Resumen de herramientas {#tools-summary}

| Categoría | Recuento | Herramientas |
|---|---|---|
| Actividad | 13 | `list_target_activities`, `get_activity`, `create_ab_activity`, `create_xt_activity`, `update_activity`, `update_activity_schedule`, `update_activity_state`, `update_activity_name`, `update_activity_priority`, `add_activity_variant`, `update_traffic_split`, `update_variant_offer`, `remove_activity_variant` |
| Oferta | 5 | `list_target_offers`, `get_target_offer`, `create_target_offer`, `create_target_json_offer`, `update_target_offer` |
| Audiencia | 4 | `list_target_audiences`, `get_target_audience`, `create_target_audience`, `update_target_audience` |
| Mbox | 3 | `list_target_mboxes`, `get_target_mbox`, `list_target_mbox_profile_attributes` |
| Propiedad | 1 | `list_target_properties` |
| Creación de informes | 4 | `get_activity_performance_report`, `get_activity_orders_report`, `get_activity_report_by_name`, `get_a4t_report` |
| Vista previa | 1 | `preview_activity` |
| Token de respuesta | 2 | `list_target_response_tokens`, `create_target_response_token` |
| Revisión | 2 | `get_target_revisions`, `get_target_entity_revisions` |
| AT.js | 2 | `get_atjs_settings`, `get_atjs_versions` |
| Plantilla | 1 | `list_target_templates` |
| Recommendations | 24 | `list_target_criteria`, `get_target_criteria`, `list_target_criteria_by_type`, `get_target_criteria_by_type`, `create_target_criteria`, `update_target_criteria`, `list_target_collections`, `get_target_collection`, `create_target_collection`, `update_target_collection`, `list_target_designs`, `get_target_design`, `create_target_design`, `update_target_design`, `list_target_promotions`, `get_target_promotion`, `create_target_promotion`, `update_target_promotion`, `list_target_exclusions`, `get_target_exclusion`, `create_target_exclusion`, `update_target_exclusion`, `get_target_entity`, `search_target_catalog` |
| **Total** | **62** | |

## Recursos relacionados {#tools-related}

* [Información general](target-mcp.md)
* [Referencia de la API de administración [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-tools-reference.md}}
