---
keywords: servidor de seguimiento de analytics;A4T;Adobe Experience Cloud Debugger;depurador de Adobe Experience Platform;fuente de informes;herramientas para desarrolladores
description: Obtenga información sobre cómo especificar un servidor de seguimiento de Analytics para actividades que usan Analytics for [!DNL Target] (A4T) con una versión anterior de at.js.
title: Uso de un servidor de seguimiento de Analytics
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# Usar un servidor de seguimiento [!DNL Analytics] {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cuándo se debe especificar un servidor de seguimiento [!DNL Analytics] para las actividades de A4T, cómo identificarlo y dónde introducirlo.

>[!ENDSHADEBOX]

Las actividades que usan [!DNL Adobe Analytics] para [!DNL Adobe Target] (A4T) con una versión anterior de at.js requieren un servidor de seguimiento [!DNL Analytics]. Para asegurarse de que los datos de [!DNL Target] vayan a la ubicación correcta en [!DNL Analytics], A4T requiere que se envíe un servidor de seguimiento [!DNL Analytics] en todas las llamadas a Modstats desde [!DNL Target]. En implementaciones que usan varios servidores de seguimiento, use [!DNL Adobe Experience Platform Debugger] o las herramientas para desarrolladores del explorador para determinar el servidor de seguimiento correcto para la actividad.

>[!NOTE]
>
>No es necesario especificar un servidor de seguimiento durante la creación de la actividad con at.js versión 0.9.1 (o posterior). La biblioteca at.js envía automáticamente los valores del servidor de seguimiento a [!DNL Target], por lo que el campo **[!UICONTROL Servidor de seguimiento]** de la página **[!UICONTROL Objetivos y configuración]** se puede dejar vacío durante la creación de la actividad.

El equipo [!DNL Target] admite at.js 1.*x* y at.js 2.*x*. Actualice a la actualización más reciente de cualquiera de las versiones principales de at.js para asegurarse de que se está ejecutando una versión compatible. Para obtener más información, consulte [Detalles de la versión de at.js](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=es){target=_blank}.

## Seguimiento de tipos de servidor {#tracking-server-types}

El nombre de host de una solicitud identifica al servidor de seguimiento. En la tabla siguiente se describen los tipos de servidores de seguimiento.

| Tipo | Cómo reconocerlo. | Ejemplo |
|---|---|---|
| Servidor de seguimiento propio | El nombre de host de la solicitud coincide con el dominio de la página. | En `adobe.com`, `adobe.com` es el servidor de seguimiento propio. |
| Servidor de seguimiento de terceros | El nombre de host suele ser `[company].sc.omtrdc.net`, donde empresa es el nombre de la empresa, y siempre termina en `sc.omtrdc.net`. | `[company].sc.omtrdc.net` |
| Implementación de CNAME | Un servidor de seguimiento propio CNAME. | `sstats.adobe.com` para una solicitud https (segura). `stats.adobe.com` para una página http (no segura). |

## Búsqueda del servidor de seguimiento {#find-tracking-server}

Visualice el servidor de seguimiento en una página donde se entregue la actividad para asegurarse de que se ha seleccionado el servidor de seguimiento correcto. También se puede especificar un servidor de seguimiento predeterminado para cada cuenta. Póngase en contacto con el Servicio de atención al cliente para especificar o modificar el servidor predeterminado.

### Usar Debugger {#use-debugger}

1. En la página en la que se creó la actividad, abra [!DNL Adobe Experience Platform Debugger].

   Si el depurador no está instalado, consulte [Descripción general de Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=es).

1. Haga clic en **[!UICONTROL Analytics]** en el menú de navegación de la izquierda. El servidor de seguimiento [!DNL Analytics] se encuentra en la sección **[!UICONTROL Nombre de host]** de Debugger.

   ![Imagen Screen_DebuggerTrackServ](assets/Screen_DebuggerTrackServ.png)

### Uso del explorador Herramientas para desarrolladores {#use-developer-tools}

1. En la página en la que se crea la actividad, abra las herramientas para desarrolladores del explorador. En Google Chrome, haga clic en las tres elipses verticales de la esquina superior derecha > **Más herramientas** > **Herramientas para desarrolladores**.

   ![herramientas para desarrolladores de Chrome](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. Haga clic en la ficha **[!UICONTROL Red]**.

1. Filtre para `/ss,` con el fin de mostrar las [!DNL Analytics] solicitudes. El servidor de seguimiento es el nombre de host de la solicitud.

   ![Herramientas para desarrolladores de Chrome con /ss search](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## Introduzca el servidor de seguimiento {#enter-tracking-server}

Una vez identificado el servidor de seguimiento, escríbalo en la configuración de la actividad.

1. Copie todo el contenido del campo.

1. En la sección **[!UICONTROL Configuración de informes]** de la página **[!UICONTROL Objetivos y configuración]** de la actividad, pegue la información del servidor de seguimiento en el campo **[!UICONTROL Servidor de seguimiento]**.

   >[!NOTE]
   >
   >Seleccione **[!UICONTROL Analytics]** como **[!UICONTROL Source de informes]** para la actividad, de modo que el campo **[!UICONTROL Servidor de seguimiento]** esté disponible.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}
