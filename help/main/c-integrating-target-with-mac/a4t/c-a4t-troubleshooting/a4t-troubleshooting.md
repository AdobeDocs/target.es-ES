---
keywords: servidor de seguimiento de analytics;A4T;segmentos de analytics;grupos de informes;datos incorrectos;huérfanos;sdid;VisitorAPI.js;mboxMCSDID;fantasma;sin especificar
description: Explorar problemas comunes que los clientes han encontrado al usar Analytics para [!DNL Target] (A4T).
title: Solución de problemas de la integración de Analytics y [!DNL Target] (A4T)
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 24%
---
# Solución de problemas de la integración de Analytics y [!DNL Target] (A4T) {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo resolver problemas comunes que ocurren cuando [!DNL Adobe Analytics] se usa como el origen de informes para [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

Esta página describe problemas comunes encontrados con A4T, con la causa o las comprobaciones que se deben realizar para cada uno. Cada uno de los problemas siguientes comienza con una breve respuesta. Expanda un problema para ver los detalles.


+++ Las actividades se muestran como &quot;sin especificar&quot; en Analytics

**La clasificación no se ha completado, el grupo de informes aún no tiene visitas o se ha producido un error en la llamada de clasificación.**

Hay varias razones por las que los datos pueden mostrarse como &quot;sin especificar&quot;:

* La clasificación de [!DNL Target] no se ha procesado completamente. La clasificación suele tardar entre 24 y 72 horas después del primer guardado.
* El grupo de informes no contiene datos, pero [!DNL Target] ha intentado clasificar las visitas. [!DNL Target] no puede clasificar los datos hasta que no se produce el primer hit. Compruebe que el grupo de informes ha recibido al menos un hit.
* La llamada de clasificación realizada de [!DNL Target] a [!DNL Analytics] ha fallado. [Póngase en contacto con el servicio de atención al cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para solicitar ayuda.

Si la fila &quot;sin especificar&quot; se desglosa por la dimensión **[!UICONTROL Analytics for Target]** y no enumera ID de actividad, todo se clasifica correctamente. Si se enumeran los ID de actividad, se indica un problema de clasificación.

>[!NOTE]
>
>En ocasiones, los datos se muestran correctamente en los informes, pero luego vuelven a aparecer como &quot;sin especificar&quot; porque se ha añadido una actividad nueva que no ha completado la clasificación. La clasificación suele tardar entre 24 y 72 horas después del primer guardado.
>
>No se pierde ningún dato cuando aparece como &quot;sin especificar&quot;. Los datos se asignan correctamente a la actividad o experiencia apropiadas cuando se efectúa la clasificación.

+++

+++ Fila &quot;No especificada&quot; con muchos eventos en los informes de actividad de A4T

**Esto se espera con métricas que no son específicas de [!DNL Target].**

Se puede mostrar una fila de eventos &quot;[!UICONTROL Sin especificar]&quot; en un informe, según la métrica utilizada para mostrar los datos.

Normalmente, esta fila se muestra cuando se elige en el informe una métrica común que no es específica de [!DNL Target] (por ejemplo, **[!UICONTROL Vistas de página]**, **[!UICONTROL Visitas]** o **[!UICONTROL Visitantes únicos]**). En este caso, la fila &quot;[!UICONTROL Sin especificar]&quot; incluye todas las vistas de página, visitas y visitantes únicos que no están asociados con las actividades de [!DNL Target].

Esa fila no tiene información asociada con [!DNL Target] (por ejemplo, no tiene visitantes, visitas ni impresiones). Para obtener más información, consulte [“Sin especificar”, “Ninguno”, “Otro” y “Desconocido” en la creación de informes](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=es) en las *Notas técnicas de Analytics*.

Cuando se elige una métrica específica de [!DNL Target] en el informe, no se muestra la fila [!UICONTROL Sin especificar]&quot;. La única manera de evitar por completo la fila en el informe es establecer una llamada de [!DNL Target] en cada solicitud enviada desde esa página, lo cual no es común ni necesario.

+++

+++ El alza estimada en la métrica de ingresos no muestra datos correctos

**El alza y la confianza solo están disponibles en [!DNL Target] informes.**

Los detalles de alza y confianza no están disponibles en [!DNL Analytics]. Sin embargo, están disponibles en los informes [!DNL Target].

+++

+++ Las actividades no aparecen en los informes de Analytics

**Se debe especificar un servidor de seguimiento [!DNL Analytics].**

Las actividades de A4T requieren que se especifique un servidor de seguimiento [!DNL Analytics]. Consulte [Usar un servidor de seguimiento de Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server) para asegurarse de que el servidor de seguimiento esté configurado correctamente.

>[!NOTE]
>
>No es necesario especificar un servidor de seguimiento durante la creación de la actividad con at.js versión 0.9.1 (o posterior). La biblioteca at.js envía automáticamente los valores del servidor de seguimiento a [!DNL Target], por lo que el campo **[!UICONTROL Servidor de seguimiento]** de la página **[!UICONTROL Objetivos y configuración]** se puede dejar vacío durante la creación de la actividad.

+++

+++ Los segmentos de Analytics no aparecen en Target

**Compruebe los permisos y el acceso a [!DNL Analytics] y [!DNL Target].**

Asegúrese de que los siguientes permisos estén implementados antes de crear actividades de A4T:

* Pertenencia al grupo de acceso a servicios web en [!DNL Adobe Analytics], para poder usar [!DNL Analytics] como el origen de informes para [!DNL Target].
* Pertenencia a uno o más grupos de [!DNL Experience Cloud] que tienen acceso a [!DNL Analytics] y [!DNL Target].
* [!DNL Analytics] y [!DNL Target] aparecen en la sección Aplicaciones de marketing del menú de navegación izquierdo.

Para obtener más información, consulte [Permisos para A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

+++

+++ Las métricas de tasas de salto, saltos y salidas aparecen como positivos en los informes

**Se trata de un problema conocido. El alza se muestra como si las métricas fueran positivas.**

Estas métricas que aparecen como positivas en los informes son un problema conocido.

Aunque estas métricas son negativas, el alza se muestra como si fueran positivas en los informes de [!DNL Target]. Por ejemplo, aunque el objetivo sea una tasa de salida hacia otro sitio menor, se muestra una tasa de salida hacia otro sitio más alta como la ganadora con la elevación más alta. Tenga en cuenta estas métricas y otras similares, y si es preferible un aumento o una disminución, al tomar decisiones basadas en los informes.

+++

+++ No se muestra el grupo de informes requerido

**Solo se muestran los grupos de informes configurados para A4T.**

La lista de grupos de informes que aparece en [!DNL Target Standard/Premium] es la lista de grupos de informes que se han configurado para [!DNL Analytics] como fuente de informes para [!DNL Target] (A4T). No todos los grupos de informes disponibles se enumeran necesariamente.

Cuando se usan varios orígenes de informes, los grupos de informes también deben estar presentes en el origen de informes predeterminado establecido en [!DNL Target]. Si los grupos de informes no están en la fuente de informes predeterminada, no se muestran.

Si el grupo de informes sigue sin aparecer en la lista, comuníquese con [Atención al cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para habilitarlo.

+++

+++ Menos datos de los esperados en los informes

**Los identificadores de datos suplementarios deben coincidir en las llamadas [!DNL Target] y [!DNL Analytics].**

Revise la implementación, especialmente en las páginas donde los visitantes cumplen los requisitos de las experiencias, y asegúrese de que los ID de datos suplementarios coincidan en las llamadas de [!DNL Target] y [!DNL Analytics].

* **at.js 1.x**: en la llamada de [!DNL Target], el ID suplementario se encuentra en el parámetro `mboxMCSDID`. En la llamada de [!DNL Analytics], el ID suplementario se encuentra en el parámetro `sdid`.
* **at.js 2.x**: en la llamada de [!DNL Target], el ID suplementario se devuelve en el encabezado HTTP como el valor de `experienceCloud.analytics.supplementalDataId`. En la llamada de [!DNL Analytics], el ID suplementario se encuentra en el parámetro `sdid`.

El identificador suplementario se examina más fácilmente con [!DNL Adobe Experience Platform Debugger]. Si el depurador no está instalado, consulte [Introducción a Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=es).

![Depurador](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

Si no hay ningún ID de datos suplementario en la llamada de [!DNL Target], confirme que el archivo [!DNL VisitorAPI.js] se carga antes que [!DNL at.js]. Si no hay ningún ID de datos suplementario en la llamada de [!DNL Analytics], confirme que la llamada de [!DNL Target] se activa antes que la llamada de [!DNL Analytics].

Para obtener más información, consulte [Implementación de Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation) o póngase en contacto con el [Servicio de atención al cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
