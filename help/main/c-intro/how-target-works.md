---
keywords: SDK web de Adobe Experience Platform;sdk web de aep;sdk de aep;optimización de los motores de búsqueda;optimización del motor de búsqueda;seo;clústeres edge, clústeres centrales;at.js;mbox.js;
description: Descubra cómo funciona [!DNL Adobe Target], incluida información acerca de bibliotecas de JavaScript (AEP Web SDK y at.js), tipos de actividades, centros de datos de Adobe, pruebas de optimización de los motores de búsqueda y bots.
title: Cómo funciona [!DNL Target]
feature: Overview
role: User, Developer
level: Intermediate
exl-id: 8a93e061-0be7-4ecc-b511-2210094547f2
TQID: 'https://experienceleague.adobe.com/KZR3HivCPj0FVhB7fmt-WEjsniUsupTK1-52UqwtbKE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a09a5a04-e30b-4d55-b031-38e6f5ec86db
    internal-label: Experience design
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2140'
ht-degree: 13%
---
# Cómo funciona [!DNL Adobe Target] {#how-target-works}

>[!BEGINSHADEBOX]

**En esta página:** aprenda cómo se implementa [!DNL Target] con las bibliotecas de JavaScript, cómo entrega contenido cada tipo de actividad y cómo afectan a la experiencia el Edge Network [!DNL Target], las directrices de optimización de los motores de búsqueda y la detección de bots.

>[!ENDSHADEBOX]

Comprender cómo funciona [!DNL Adobe Target] ayuda a implementarlo, elegir el tipo de actividad correcto y proteger la experiencia de los visitantes. Este artículo cubre las bibliotecas de JavaScript ([!DNL Adobe Experience Platform Web SDK] y at.js), los tipos de actividades, el Edge Network [!DNL Target], la protección de la experiencia del usuario, las directrices de optimización de los motores de búsqueda y la detección de bots.

## Bibliotecas de JavaScript de [!DNL Adobe Target] {#libraries}

[!DNL Target] se integra con los sitios web a través de [!DNL Experience Platform Web SDK] o at.js:

* **[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/es/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}:** Esta biblioteca de JavaScript del lado del cliente permite que [!DNL Adobe Experience Cloud] clientes interactúen con varios servicios a través de [!DNL Experience Platform Edge Network]. [!DNL Adobe] recomienda que los nuevos clientes de [!DNL Target] implementen [!DNL Experience Platform Web SDK].
* **[at.js](https://experienceleague.adobe.com/es/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/how-to-deployatjs){target=_blank}:** Esta biblioteca de implementación para [!DNL Target] mejora los tiempos de carga de página en implementaciones web y ofrece mejores opciones en aplicaciones de una sola página. La biblioteca se actualiza con frecuencia con nuevas funciones, por lo que [!DNL Adobe] recomienda que todos los usuarios de at.js [actualicen a la versión más reciente](https://experienceleague-review.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}.

>[!NOTE]
>
>La biblioteca mbox.js es una implementación heredada para [!DNL Target] y ya no es compatible a partir del 31 de marzo de 2021. Actualice a **[!UICONTROL Experience Platform Web SDK]** (preferido) o a la última versión de at.js.

Haga referencia a **[!UICONTROL Experience Platform Web SDK]** o at.js en todas las páginas del sitio, por ejemplo, en el encabezado global. También puede usar [tags en Adobe Experience Platform](https://experienceleague.adobe.com/es/docs/experience-platform/tags/home){target=_blank} para implementar [!DNL Target].

Los siguientes recursos contienen información detallada sobre la implementación de [!DNL Experience Platform Web SDK] o at.js:

* [Extensión [!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/sdk/overview.html?lang=es){target=_blank}
* [Implementar [!DNL Target] usando [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/es/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch){target=_blank}

Cada vez que un visitante solicita una página optimizada para [!DNL Target], se envía una solicitud en tiempo real al sistema de segmentación para determinar el contenido que se va a servir. Esta solicitud se realiza y se completa cada vez que se carga una página, regida por actividades y experiencias controladas por expertos en marketing. El contenido está dirigido a visitantes de un sitio individual, lo que maximiza las tasas de respuesta, las tasas de adquisición y los ingresos. El contenido personalizado ayuda a garantizar que los visitantes respondan, interactúen o realicen compras.

## Tipos de actividades. {#activity-types}

En [!DNL Target], cada elemento de la página es parte de una sola experiencia, que puede incluir varios elementos. El contenido mostrado depende del tipo de actividad.

| Actividad | Cómo se elige el contenido | Para obtener más información |
|---|---|---|
| **[!UICONTROL Prueba A/B]** | El contenido se elige aleatoriamente entre las experiencias asignadas, según el porcentaje de asignación de tráfico establecido para cada experiencia. | [Crear una prueba A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
| **[!UICONTROL Asignación automática]** | Identifica la experiencia ganadora entre dos o más opciones y luego reasigna automáticamente más tráfico a la ganadora, lo que aumenta las conversiones a medida que la prueba sigue ejecutándose y aprendiendo. | [[!UICONTROL Asignación automática]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
| **[!UICONTROL Segmentación automática]** (AT) | Utiliza aprendizaje automático avanzado para elegir entre varias experiencias de alto rendimiento definidas por expertos en marketing, y ofrece a cada visitante la experiencia más adaptada en función de los perfiles de clientes individuales y del comportamiento de visitantes anteriores con perfiles similares. | [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
| **[!UICONTROL Automated Personalization]** (AP) | Combina ofertas o mensajes y utiliza aprendizaje automático avanzado para asignar diferentes variaciones a cada visitante. AP personaliza el contenido en función de perfiles de clientes individuales para dirigir el alza. | [Personalización automatizada](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) |
| **[!UICONTROL Segmentación de experiencias]** (XT) | Ofrece contenido a audiencias específicas en función de reglas y criterios definidos por expertos en marketing. XT evalúa a los visitantes para determinar si cumplen con los criterios. Los visitantes aptos entran en la actividad y ven la experiencia diseñada para ellos. Una sola actividad puede incluir experiencias para varias audiencias, con varias reglas. | [Segmentación de experiencias](/help/main/c-activities/t-experience-target/experience-target.md#get-started-xt) |
| **[!UICONTROL Prueba multivariada]** (MVT) | Compara combinaciones de ofertas en elementos de página para determinar qué combinación ofrece el mejor rendimiento para una audiencia específica, además de identificar qué elemento afecta más al éxito de la actividad. | [Prueba multivariable](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md#get-started-mvt) |
| **[!UICONTROL Recommendations]** | Muestra automáticamente productos o contenido que podrían interesar a los clientes en función de su actividad anterior u otros algoritmos, lo que dirige a los clientes a artículos relevantes que es posible que no descubran de otra manera. | [Recommendations](/help/main/c-recommendations/recommendations.md) |

En una prueba A/B básica, el tráfico se puede distribuir de forma desigual al principio debido a la división aleatoria, pero se iguala a medida que aumenta el tráfico. Con dos experiencias, por ejemplo, la experiencia de inicio se elige de forma aleatoria y el bajo tráfico puede inclinar los porcentajes de visitantes hacia una experiencia. Se genera un número aleatorio para seleccionar la experiencia que se va a mostrar, en función del objetivo de porcentaje especificado para cada experiencia. Es posible que los porcentajes resultantes no coincidan exactamente con los objetivos, pero un mayor volumen de tráfico conduce a una división más cercana.

Una prueba A/B ofrece contenido de la siguiente manera:

1. Un cliente solicita una página al servidor, que se muestra en el explorador.
1. Se establece una cookie de origen en el explorador del cliente para almacenar su comportamiento.
1. La página realiza una llamada al sistema de segmentación.
1. El contenido se muestra en función de las reglas de actividad.

<!--
## How [!DNL Target] counts server-call usage {#usage}

[!DNL Target] counts only server calls that provide value to customers. The following table shows how [!DNL Target] counts endpoints, single mbox, batch mbox calls, execute, prefetch, and notification calls.

The following information helps you understand the counting strategy used for [!DNL Target] server calls, as shown in the table below:

* **Count Once**: Counts once per API call.
* **Count the Number of mboxes**: Counts the number of mboxes under the array in the payload of a single API call.
* **Ignore**: Is not counted at all.
* **Count the Number of Views (Once)**: Counts the number of views under the array in the payload. In a typical implementation, a view notification has only one view under the notifications array, making this equivalent to counting once in most implementations.

|Endpoint|Fetch type|Options|Counting strategy|
|--- |--- |--- |-- |
|`rest//v1/mbox`|Single|[!UICONTROL execute]|Count once|
|`rest/v2/batchmbox`|Batch|[!UICONTROL execute]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch]|Ignore|
||Batch|[!UICONTROL notifications]|Count the number of mboxes|
|`/ubox/[raw\|image\|page]`|Single|[!UICONTROL execute]|Count once|
|`rest/v1/delivery`<p>`/rest/v1/target-upstream`|Single|[!UICONTROL execute] > [!UICONTROL pageLoad]|Count once|
||Single|[!UICONTROL prefetch] > [!UICONTROL pageLoad]|Ignore|
||Single|[!UICONTROL prefetch] > [!UICONTROL views]|Ignore|
||Batch|[!UICONTROL execute] > [!UICONTROL mboxes]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch] > [!UICONTROL mboxes]|Ignore|
||Batch|[!UICONTROL notifications] > [!UICONTROL views]|Count the number of views (once)|
||Batch|[!UICONTROL notifications] > [!UICONTROL pageLoad]|Count once|
||Batch|[!UICONTROL notifications] > type ([!UICONTROL conversions])|Count once|
||Batch|[!UICONTROL notifications] > [!UICONTROL mboxes]|Count the number of mboxes|

-->

## La red de Edge {#edge-network}

Un *edge* es una arquitectura de servidores distribuidos geográficamente que garantiza tiempos de respuesta óptimos para visitantes que solicitan contenido desde cualquier lugar.

Para mejorar los tiempos de respuesta, Edge [!DNL Target] almacena solo la lógica de la actividad, los perfiles en caché y la información de las ofertas. Las bases de datos de actividades y contenido, los datos de [!DNL Analytics], las API y las interfaces de usuario de los especialistas en marketing se hospedan en [!DNL Adobe] clústeres centrales. Las actualizaciones se envían a [!DNL Target] Edges, que se sincronizan automáticamente con los clústeres centrales para actualizar de forma continua los datos de actividades en caché. Todo el modelado 1:1 también se almacena en cada Edge, lo que permite que las solicitudes complejas se procesen localmente.

Cada clúster de Edge contiene toda la información necesaria para responder a las solicitudes de contenido de los visitantes y realizar un seguimiento de los datos de análisis. En lugar de procesar todas las solicitudes de direccionamiento desde una sola ubicación, las solicitudes se gestionan mediante el clúster de Edge más cercano al visitante, que mitiga el impacto del tiempo de transferencia a través de la red y de Internet.

Para obtener más información, consulte el documento técnico [Información general sobre la seguridad de Adobe Target](https://www.adobe.com/content/dam/cc/en/security/pdfs/AdobeTargetSecurityOverview.pdf).

[!DNL Target] está alojado en centros de datos de todo el mundo que Adobe tiene alquilados o en propiedad de Adobe. Las ubicaciones del clúster central albergan centros de recopilación y procesamiento de datos, mientras que las ubicaciones del clúster de Edge solo contienen centros de recopilación de datos. Cada grupo de informes está asignado a un centro de procesamiento de datos específico.

Los datos de actividad del sitio del cliente los recopila el más cercano de siete clústeres de Edge. Estos datos se dirigen a un destino de clúster central predeterminado (Oregón, Dublín o Singapur) para su procesamiento. Los datos del perfil del visitante se almacenan en el clúster de Edge más cercano al visitante del sitio.

![Mapa que muestra los diferentes tipos de servidores de Target](/help/main/c-intro/assets/target-servers.png)

En la tabla siguiente se enumeran las ubicaciones de los clústeres [!DNL Target], que se hospedan en Amazon Web Service (AWS).

| Ubicación | Clúster central | Clúster Edge |
|---|---|---|
| Oregón, EE. UU. | Sí | Sí |
| Dublín, Irlanda | Sí | Sí |
| República de Singapur | Sí | Sí |
| Bombay, India | No | Sí |
| Tokio, Japón | No | Sí |
| Virginia, EE. UU. | No | Sí |
| Sídney, Australia | No | Sí |

El servicio de [!DNL Target Recommendations] está alojado en un centro de datos de [!DNL Adobe] en Oregón.

>[!IMPORTANT]
>
>[!DNL Target] carece actualmente de un clúster de Edge en China, lo cual limita el rendimiento de los visitantes para [!DNL Target] clientes en la región. El cortafuegos y la ausencia de clústeres de Edge pueden afectar a las experiencias del sitio, lo que provoca tiempos de procesamiento y carga de página lentos. Los especialistas en marketing también pueden experimentar latencia al utilizar la interfaz de usuario de creación de [!DNL Target].

Si lo desea, [!DNL Target] clústeres de Edge pueden estar incluidos en la lista de permitidos. Para obtener más información, consulte cómo [incluir en la lista de permitidos los nodos de Edge de Target](https://experienceleague.adobe.com/es/docs/target-dev/developer/implementation/privacy/allowlist-edges){target=_blank}.

## Experiencia del usuario protegida {#protected-user-experience}

[!DNL Adobe] trabaja para mantener su infraestructura de segmentación lo más disponible y con el mayor rendimiento posible. Sin embargo, los desgloses de comunicación entre el explorador de un visitante y los servidores de [!DNL Adobe] pueden interrumpir la entrega de contenido.

Para evitar interrupciones del servicio y problemas de conectividad, todas las ubicaciones están configuradas para incluir contenido predeterminado, definido por el cliente. Este contenido predeterminado se muestra si el explorador del visitante no se puede conectar a [!DNL Target]. No se realiza ningún cambio en la página si el explorador no se puede conectar en un plazo de tiempo de espera definido (predeterminado: 15 segundos) y se muestra el contenido de ubicación predeterminado en su lugar.

[!DNL Adobe] protege la experiencia del usuario al optimizar y salvaguardar el rendimiento:

* [!DNL Adobe] garantiza puntos de referencia de rendimiento basados en estándares del sector, garantizados por el contrato de nivel de servicio de Adobe.
* La red de Edge garantiza que la entrega de datos se realice a tiempo.
* [!DNL Adobe] emplea un enfoque de varios niveles para proteger sus aplicaciones, proporcionando el nivel más alto de disponibilidad y confiabilidad para sus clientes.
* Los servicios de asesoramiento de [!DNL Target] ofrecen asistencia para la implementación y soporte continuado para los productos.

## Pruebas compatibles con SEO {#seo}

[!DNL Adobe Target] se adhiere a las directrices de motores de búsqueda en las pruebas. [!DNL Google] promueve las pruebas de usuario y afirma que A/B y **[!UICONTROL Multivariate Testing]** no perjudican las clasificaciones de los motores de búsqueda orgánica si se siguen ciertas directrices. Para obtener más información, consulte la [documentación de Google](https://developers.google.com/search/docs/crawling-indexing/website-testing).

* **Sin encubrimiento:** El encubrimiento implica mostrar un conjunto de contenido a los usuarios y otro conjunto diferente a los bots de los motores de búsqueda, para lo cual se identifican específicamente los bots y se les proporciona contenido diferente.

  [!DNL Target] está configurado para tratar los bots de los motores de búsqueda como a cualquier usuario. Por lo tanto, los bots se pueden incluir en las actividades si se seleccionan aleatoriamente y &quot;ven&quot; las variaciones de la prueba.

* **Usar rel=&quot;canonical&quot;:** En ocasiones, una prueba A/B requiere distintas direcciones URL para las variaciones. En estos casos, todas las variaciones deben incluir una etiqueta rel=&quot;canonical&quot; que haga referencia a la URL (de control) original. Por ejemplo, si [!DNL Adobe] prueba su página principal con distintas direcciones URL para cada variación, la siguiente etiqueta canónica para la página principal debe colocarse en la etiqueta `<head>` de cada variación:

  `<link rel="canonical" href="https://www.adobe.com/es" />`

* **Usar redirecciones 302 (temporales):** Cuando se usan direcciones URL distintas para las páginas de variación en una prueba, [!DNL Google] recomienda usar una redirección 302 para redirigir el tráfico a las variaciones de prueba. La redirección 302 informa a los motores de búsqueda de que el redireccionamiento es temporal y está activo solo mientras se ejecuta la prueba.

  Una redirección 302 se realiza en el lado del servidor, mientras que [!DNL Target] y la mayoría de los proveedores de optimización utilizan capacidades del lado del cliente. Por lo tanto, [!DNL Target] no es totalmente compatible con las recomendaciones de redireccionamiento de [!DNL Google]. Sin embargo, esto solo afecta a una pequeña parte de las pruebas. El método estándar para ejecutar pruebas a través de [!DNL Target] consiste en cambiar el contenido dentro de una sola dirección URL, lo que elimina la necesidad de redirecciones. Cuando se requieren varias direcciones URL para las variaciones de prueba, [!DNL Target] usa el comando JavaScript `window.location`, que no especifica si la redirección es de tipo 301 o 302.

  [!DNL Adobe] está buscando activamente soluciones para cumplir completamente con las directrices de los motores de búsqueda. Para los clientes que necesitan direcciones URL independientes para realizar pruebas, [!DNL Adobe] cree que la implementación correcta de las etiquetas canónicas mitiga los riesgos asociados.

* **Ejecutar experimentos solo cuando sea necesario:** [!DNL Adobe] define &quot;cuando sea necesario&quot; como el tiempo necesario para alcanzar la relevancia estadística. [!DNL Target] ofrece prácticas recomendadas y [!DNL Adobe Target] [Calculadora de tamaño de muestra](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) para determinar cuándo una prueba ha alcanzado este punto. [!DNL Adobe] recomienda incorporar la implementación incrustada en el código de las pruebas ganadoras en el flujo de trabajo de pruebas y asignar los recursos apropiados.

  No se recomienda usar [!DNL Target] para &quot;publicar&quot; pruebas ganadoras como solución permanente. Si la prueba ganadora se publica para el 100 % de los usuarios todo el tiempo, este método se puede utilizar temporalmente mientras se codifica de forma rígida la prueba ganadora.

  Considere lo que la prueba ha cambiado. Las actualizaciones menores, como los colores de los botones, no afectan a las clasificaciones orgánicas, pero los cambios de texto deben codificarse.

  Tenga en cuenta también la accesibilidad de la página probada. Si la página no es accesible para los motores de búsqueda y nunca tuvo la intención de clasificarse en la búsqueda orgánica, estas consideraciones no se aplican. Un ejemplo es una página de destino dedicada para una campaña de correo electrónico.

Google indica que las variaciones de una prueba a menudo tienen poco o ningún impacto en el fragmento de resultados de búsqueda o la clasificación de una página. [!DNL Adobe] considera que sería difícil cambiar de forma involuntaria el significado del contenido original dentro de las variaciones de prueba. Sin embargo, [!DNL Adobe] recomienda tener en cuenta las temáticas de palabras clave de una página y mantenerlas. Los cambios en el contenido de la página, especialmente la adición o eliminación de palabras clave relevantes, pueden cambiar la clasificación de la URL en la búsqueda orgánica. [!DNL Adobe] también recomienda interactuar con un socio de optimización de los motores de búsqueda como parte del protocolo de prueba.

## Bots {#bots}

[!DNL Target] usa la métrica [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester/) &quot;isRobot&quot; para detectar bots conocidos basados en la cadena del agente de usuario pasada en el encabezado de la solicitud.

>[!NOTE]
>
>Para las solicitudes [!DNL Server-Side], el valor pasado en el nodo [“Contexto” de la solicitud](https://developers.adobetarget.com/api/delivery-api/#tag/Delivery-API) tiene prioridad sobre la cadena del agente de usuario para la detección de bots.

El tráfico identificado como generado por el bot sigue siendo contenido servido. Los bots se tratan como usuarios normales para garantizar que [!DNL Target] se ajuste a las directrices de optimización de los motores de búsqueda. Sin embargo, el tráfico de bots puede distorsionar las pruebas A/B o los algoritmos de personalización si se trata como tráfico de usuario normal, por lo que el tráfico de bots conocido en una actividad de [!DNL Target] se gestiona de forma diferente. La eliminación del tráfico de bots proporciona una medida más precisa de la actividad del usuario.

Para el tráfico de bots conocido, [!DNL Target] no:

* Crea ni recupera un perfil del visitante
* Registrar atributos de perfil o ejecutar scripts de perfil
* Busca segmentos de [!DNL Adobe Audience Manager] (AAM) (si corresponde)
* Utiliza el tráfico de bots para modelar o ofrecer contenido personalizado para las actividades **[!UICONTROL Recommendations]**, **[!UICONTROL Segmentación automática]**, **[!UICONTROL Automated Personalization]** o **[!UICONTROL Asignación automática]**
* Registra una visita de actividad para la creación informes
* Registra datos que se enviarán a la plataforma de [!DNL Adobe Experience Cloud]

Para el tráfico de bots conocido, al usar **[!UICONTROL Analytics for Target]** (A4T), [!DNL Target] no:

* Envía eventos a [!DNL Analytics]

Para el tráfico de bots conocido al usar el registro de `client_side`, [!DNL Target] no devuelve:

* `tnta payload`

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-how-target-works.md}}
