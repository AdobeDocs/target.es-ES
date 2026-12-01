---
keywords: A4T;Adobe Analytics;actividad basada en Analytics;grupo de informes de Analytics;grupo de informes;integración de Analytics Target;configurar grupo de informes;at.js;atjs;sdk web de adobe experience platform;sdk web de aep;sdk web de platform
description: Conozca los pasos necesarios para implementar Analytics for [!DNL Target] (A4T) en Adobe [!DNL Target] y Adobe Analytics.
title: Implementación de Analytics for [!DNL Target]
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 4%
---
# Implementación de Analytics for [!DNL Target] {#a4t-implementation}

>[!BEGINSHADEBOX]

**En esta página:** Conozca los pasos para implementar [!DNL Analytics for Target] (A4T) con [!DNL Adobe Experience Platform Web SDK] o con at.js.

>[!ENDSHADEBOX]

La implementación de [!DNL Adobe Analytics] como origen de informes para [!DNL Adobe Target] (A4T) requiere varios pasos. Los pasos dependen de si A4T se ha implementado con [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=es) o con at.js.

## ![Distintivo de Adobe Experience Platform Web SDK](/help/main/assets/platform.png) Pasos de implementación de Adobe Experience Platform Web SDK {#platform}

Los siguientes pasos implementan la integración en un sitio que utiliza Platform Web SDK.

1. Solicitar aprovisionamiento para [!DNL Analytics] y [!DNL Target]. La cuenta debe aprovisionarse antes de implementar A4T. [Use este formulario para solicitar el aprovisionamiento](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Configure los permisos de usuario. Deben cumplirse los requisitos de cuenta de usuario para poder crear una actividad basada en [!DNL Analytics] en [!DNL Target]. Consulte [Requisitos de permisos de usuario](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Cree una configuración de Edge en [!DNL Adobe Experience Platform] mediante la herramienta de configuración de Edge. Para obtener la configuración, consulte [Crear y configurar flujos de datos](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=es).

1. [Instalar](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=es) y [configurar](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=es) Platform Web SDK en las páginas del sitio. SDK entrega [!DNL Target] experiencias y aplica [!DNL Analytics] con fines de seguimiento y análisis.

1. Habilite las opciones de informes. En la interfaz de usuario de [!DNL Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Informes]** y, a continuación, elija **[!UICONTROL Seleccionar por actividad]** o **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Seleccionar por actividad]** permite elegir entre [!DNL Target] y [!DNL Analytics] cuando se crea cada actividad.
   * **[!UICONTROL Adobe Analytics]** establece [!DNL Analytics] como el origen de informes para todas las actividades que se crean.

## ![distintivo de at.js](/help/main/assets/atjs.png) Pasos de implementación para at.js {#section_73961BAD5BB4430A95E073DE5C026277}

Los siguientes pasos implementan la integración en un sitio que usa at.js. Las versiones de biblioteca requeridas se enumeran en [Requisitos de implementación](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A).

1. Solicitar aprovisionamiento para [!DNL Analytics] y [!DNL Target]. Una vez que [!DNL Analytics] se haya implementado como el origen de informes de [!DNL Target], la cuenta deberá aprovisionarse. [Use este formulario para solicitar el aprovisionamiento](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Configure los permisos de usuario. Deben cumplirse los requisitos de cuenta de usuario para poder crear una actividad basada en [!DNL Analytics] en [!DNL Target]. Consulte [Requisitos de permisos de usuario](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Implemente el servicio de ID de visitante de Experience Cloud, que identifica a los usuarios en [!DNL Adobe Experience Cloud] soluciones. Implementar o migrar a la versión requerida del ID de visitante de Experience Cloud.

   Para obtener instrucciones de configuración, consulte [Implementación del servicio Experience Cloud ID para Target](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=es) en la documentación de *Servicio de ID de visitante de Experience Cloud*.

1. Actualice AppMeasurement para JavaScript o s_code. Implemente o migre a la versión requerida de appMeasurement.js.

   Para obtener una nueva implementación, consulte [Descripción general de la implementación de JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=es) en la *Guía de implementación de Analytics*. Para una migración, consulte [Migración a AppMeasurement para JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=es) en la misma guía.

1. Descargue y actualice at.js. Implemente o migre a la versión requerida de at.js con la cuenta de producción. No se requieren modificaciones en el código.

1. Host at.js. Si at.js se implementó anteriormente, reemplace el archivo existente con la versión actualizada. De lo contrario, aloje el archivo junto con el servicio de ID de visitante y los archivos de AppMeasurement para JavaScript. Estos archivos deben alojarse en un servidor web al que se pueda acceder desde todas las páginas del sitio. La ruta a estos archivos es necesaria en el siguiente paso.

1. Haga referencia a at.js en todas las páginas del sitio. Incluya at.js debajo de VisitorAPI.js agregando la siguiente línea de código en la etiqueta de cada página:

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   VisitorAPI.js debe cargarse antes que at.js. Cuando se actualice un archivo at.js existente, compruebe el orden de carga.

   De manera predeterminada, el SDID que se pasa desde la página vincula automáticamente las solicitudes [!DNL Target] y [!DNL Analytics] en el backend. También se puede controlar cómo y cuándo se envían los datos de análisis relacionados con [!DNL Target] a [!DNL Analytics] para la creación de informes. Para desactivar la vinculación predeterminada, utilice uno de los siguientes métodos. Las versiones de at.js anteriores a 2.1 no son compatibles.

   +++ Enviar la carga útil para cada solicitud (configuración global)

   Establezca **analyticsLogging = client_side** mediante **window.targetGlobalSettings**.

   Por ejemplo:

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   Esta configuración tiene un efecto global: cada llamada realizada por at.js envía **analyticsLogging: &quot;client_side&quot;** dentro de las [!DNL Target] solicitudes, y se devuelve una carga útil de Analytics para cada solicitud. La carga útil devuelta tiene el siguiente formato:

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   La carga útil se puede reenviar a [!DNL Analytics] mediante la [API de inserción de datos](https://helpx.adobe.com/es/analytics/kb/data-insertion-api-post-method-adobe-analytics.html). Para las actividades de Asignación automática y Segmentación automática, sessionId también debe reenviarse. Para obtener más información, consulte [Informes de Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=es){target=_blank} en la guía de *SDK de Adobe Target*.

   +++

   +++ Enviar la carga útil para una sola llamada (bajo demanda)

   Si no desea una configuración global y prefiere un método bajo demanda, use la función at.js [getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html?lang=es){target=_blank} y pase **analyticsLogging: &quot;client_side&quot;**. La carga útil de Analytics solo se devuelve para esta llamada y el backend [!DNL Target] no reenvía la carga útil a [!DNL Analytics]. Con este método, la carga útil solo se devuelve cuando se especifica, en lugar de hacerlo de forma predeterminada para cada solicitud at.js [!DNL Target].

   Por ejemplo:

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   Esta llamada invoca una respuesta de la que se puede extraer la carga útil de Analytics. La respuesta es la siguiente:

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   La carga útil se puede reenviar a [!DNL Analytics] mediante la [API de inserción de datos](https://helpx.adobe.com/es/analytics/kb/data-insertion-api-post-method-adobe-analytics.html).

   +++

1. Validar la implementación. Una vez que se hayan actualizado las bibliotecas de JavaScript, cargue las páginas para confirmar que los valores del parámetro `mboxMCSDID` en las llamadas [!DNL Target] coinciden con el valor del parámetro `sdid` en la llamada de vista de página [!DNL Analytics]. Confirmar la coincidencia es especialmente importante en las aplicaciones de una sola página (SPA), en las que el orden de las llamadas no siempre es predecible.

   >[!NOTE]
   >
   >Se requiere la coincidencia de estos valores para que A4T funcione correctamente.

1. (Opcional) Elimine el código de integración anterior. Adobe recomienda eliminar la integración anterior para simplificar la implementación y para eliminar la necesidad de resolver discrepancias entre los sistemas. Se puede eliminar cualquier código implementado para una integración anterior de SC a T&amp;T, incluido `mboxLoadSCPlugin`.

1. Habilite las opciones de informes. En la interfaz de usuario de [!DNL Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Informes]** y, a continuación, elija **[!UICONTROL Seleccionar por actividad]** o **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Seleccionar por actividad]** permite elegir entre [!DNL Target] y [!DNL Analytics] cuando se crea cada actividad.
   * **[!UICONTROL Adobe Analytics]** establece [!DNL Analytics] como el origen de informes para todas las actividades que se crean.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
