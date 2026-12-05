---
keywords: a4t;analytics;analytics for target;fuente de informes de analytics;adobe analytics como fuente de informes para target;atjs;at.js;sdk web de adobe experience platform;sdk web de platform;sdk de plataforma
description: Use [!DNL Analytics] para [!DNL Target] (A4T) para crear actividades basadas en [!DNL Analytics] métricas de conversión y segmentos de audiencia y use [!DNL Analytics] informes para examinar los resultados.
title: Introducción a A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# Introducción a A4T {#get-started-a4t}

>[!BEGINSHADEBOX]

**En esta página:** Descubra qué es [!DNL Analytics for Target] (A4T), qué aporta a los informes de actividad, qué tipos de actividad los admiten y cómo se muestran los informes de A4T en [!DNL Target].

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target] (A4T) es una integración de soluciones cruzadas que permite que las actividades de [!DNL Target] dependan de [!DNL Analytics] métricas de conversión y segmentos de audiencia, y permite que los resultados se examinen en [!DNL Analytics] informes. Cuando [!DNL Analytics] es la fuente de informes de una actividad, los informes y la segmentación de dicha actividad dependen totalmente de la recopilación de datos de [!DNL Analytics].

## Información general {#section_92B66069210C40DBA937790E8CC596CF}

La integración de [!DNL Analytics for Target] entre [!DNL Analytics] y [!DNL Target] proporciona herramientas de análisis y ahorro de tiempo para un programa de optimización.

El uso de datos de [!DNL Analytics] en [!DNL Target] ofrece tres ventajas principales:

* Los especialistas en marketing pueden aplicar [!DNL Analytics] métricas de éxito o segmentos de informes a [!DNL Target] informes de actividad en cualquier momento, por lo que no es necesario especificar todo antes de que se ejecute la actividad.
* Una única fuente de datos elimina la variación que se produce cuando los datos se recopilan en dos sistemas independientes.
* La implementación de [!DNL Analytics] existente recopila todos los datos necesarios, por lo que no es necesario implementar mboxes en páginas únicamente para recopilar datos para informes.

Todas las métricas de [!DNL Analytics], incluidas las personalizadas y las calculadas, están disponibles en [!DNL Target] y en el informe **[!UICONTROL Actividades de Target]** de [!DNL Analytics]. La única excepción son las métricas calculadas para **[!UICONTROL Alza y confianza]**, que no son compatibles. Cualquier segmento disponible en [!DNL Analytics] también se puede aplicar en ambas soluciones. Se puede aplicar una métrica o una audiencia al informe en [!DNL Target] después de que se haya iniciado la actividad o incluso después de que se haya completado.

Una vez transcurrido el periodo de clasificación, los datos aparecen en estos informes aproximadamente una hora después de recabarse del sitio web. Todas las métricas, segmentos y valores de los informes provienen del grupo de informes seleccionado al configurar la actividad.

La implementación de A4T con at.js y [!DNL Adobe Experience Platform Web SDK] se describe en [Analytics for [!DNL Target] implementation](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md).

## Consideraciones {#a4t-considerations}

Revise los siguientes puntos antes de utilizar A4T como fuente de informes de una actividad:

* El uso de [!DNL Analytics] como el origen de informes de [!DNL Target] requiere que tanto el usuario como la compañía tengan acceso a [!DNL Analytics] y a [!DNL Target]. Para obtener cualquiera de las soluciones, [póngase en contacto con el representante de la cuenta](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).
* La fuente de informes se establece por actividad. [!DNL Target] sigue recopilando datos para la creación de informes, por lo que los datos de [!DNL Target] permanecen disponibles cuando una actividad se basa en datos recopilados por [!DNL Target].
* Cada actividad utiliza una única fuente de informes. No se pueden recopilar datos de ambas fuentes para la misma actividad.
* Con A4T, todas las métricas de éxito disponibles para una actividad son [!DNL Analytics] métricas. Sin embargo, con at.js, la métrica de objetivo se puede basar en una llamada de mbox. Por ejemplo, las funcionalidades de seguimiento de clics integradas de [!DNL Target] se pueden usar con A4T, por lo que no es necesario implementar ningún código de seguimiento de clics de [!DNL Analytics].
* En la interfaz de usuario [!DNL Target], los informes de una actividad de A4T muestran datos de [!DNL Analytics]. Por ejemplo, la métrica **[!UICONTROL Visitante]** es la métrica [!DNL Analytics] **[!UICONTROL Visitante]**, no la métrica [!DNL Target] **[!UICONTROL Visitantes]**, que ahora se llama **[!UICONTROL Participantes]**. Esta diferencia es más significativa para las métricas de tráfico básicas (**[!UICONTROL Visitantes]**, **[!UICONTROL Visitas]**, **[!UICONTROL Vistas de página]**) y para las métricas de conversión.
* Las actividades [!DNL Target] existentes siguen utilizando la recopilación de datos [!DNL Target], y habilitar A4T no les afecta.
* Una actividad solo puede utilizar una métrica basada en mbox con A4T.
* Una llamada de servidor a servidor de [!DNL Target] a [!DNL Analytics] envía la información de actividad y experiencia a [!DNL Analytics]. La integración no agrega llamadas al servidor para [!DNL Target] o [!DNL Analytics].

  En algunas situaciones, la clasificación de [!DNL Target] a [!DNL Analytics] falla, por lo que las actividades no muestran datos en [!DNL Analytics]. Para solucionar problemas, consulte [Solucionar problemas de integración de Analytics y Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md). Para obtener más ayuda, [póngase en contacto con Atención al cliente](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).

## Tipos de actividades compatibles {#section_F487896214BF4803AF78C552EF1669AA}

En la tabla siguiente se enumeran los tipos de actividades que admiten A4T con [!DNL Adobe Experience Platform Web SDK] o at.js:

| Tipo de actividad | Compatible con A4T | Notas |
|--- |--- |--- |
| [Actividad A/B con división de tráfico manual](/help/main/c-activities/t-test-ab/test-ab.md) | Sí |  |
| [Actividad A/B con asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sí | Consulte [Compatibilidad de A4T con actividades de asignación automática y segmentación automática](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md). |
| [Actividad A/B con segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Sí | La compatibilidad con A4T para actividades de Segmentación automática está disponible tanto para [!DNL Platform Web SDK] como para at.js. |
| [Segmentación de experiencias (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Sí |  |
| [Prueba multivariable (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Sí | El informe **[!UICONTROL Contribución de elementos]** requiere una métrica de objetivos basada en mbox. El informe **[!UICONTROL Contribución de elementos]** no admite actualmente métricas de [!DNL Analytics]. |
| [Actividad de Automated Personalization (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | No |  |
| [Actividad de Recommendations](/help/main/c-recommendations/recommendations.md) | Sí |  |
| [Cualquier actividad que utilice una oferta de redireccionamiento](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | Sí |  |

Todavía no todos los tipos de actividades admiten A4T, así que mantén o implementa los mboxes de conversión importantes, como el mbox `orderConfirmPage`.

## Ejemplos de informes de A4T {#section_F0A43A1CB2F04E8282B909E4D7034361}

Los informes de A4T están disponibles en [!DNL Target] y también se pueden abrir en [!DNL Analytics].

Para ver los informes de A4T en [!DNL Target], haga clic en **[!UICONTROL Actividades]**, haga clic en una actividad que use [!DNL Analytics] como fuente de informes y, a continuación, haga clic en la ficha **[!UICONTROL Informes]**.

>[!NOTE]
>
>La lista desplegable **[!UICONTROL Source de informes]** situada en la parte superior de la página **[!UICONTROL Actividades]** solo muestra las actividades que utilizan A4T.

Para alternar entre la **[!UICONTROL vista de tabla]** y la **[!UICONTROL vista de gráfico]** del informe, haga clic en el icono correspondiente en la parte superior derecha del informe.

La siguiente ilustración muestra la **[!UICONTROL vista de gráfico]** de un informe de A4T, con la lista desplegable **[!UICONTROL Métrica de informe]** que muestra las métricas de objetivo [!DNL Analytics] disponibles:

![Visualización de gráfico de un informe de A4T con la lista desplegable Métrica de informes abierta en la lista de métricas de objetivo de Analytics](assets/a4t_report_graph2.png)

En la ilustración siguiente, se muestra la **[!UICONTROL Visualización de tabla]** de un informe de A4T:

![Vista de tabla de un informe de A4T con las columnas Visitantes únicos, Tasa de conversión, Alza y Confianza para cada experiencia](assets/a4t_report_graph1.png)

Para ver el informe en [!DNL Analytics] en lugar de [!DNL Target], haga clic en **[!UICONTROL Ver en Analytics]** en la parte superior del informe.

## Tutorial de prácticas recomendadas de análisis {#section_3438E6E77A464424B717A4FD333B84B2}

El tutorial [Analytics &amp; Target: Prácticas recomendadas de análisis](https://express.adobe.com/page/Lo3Spm4oBOvwF/) proporcionado por [!DNL Adobe Experience League] cubre el análisis de los datos de A4T.

## Vídeos de formación

Los siguientes vídeos contienen más información sobre los conceptos de esta página.

### Analytics for Adobe Target (A4T) (4:32) ![Distintivo de información general](/help/main/assets/overview.png)

En este vídeo se explica cómo usar [!DNL Analytics] como fuente de informes en [!DNL Target] para dirigir el análisis del programa de optimización. Abarca:

* Qué es A4T y por qué utilizarlo
* Cómo funciona A4T
* Los requisitos previos de A4T

>[!VIDEO](https://video.tv.adobe.com/v/3421724?captions=spa)

### Integración de Analytics/Adobe Target (A4T) (40:33) ![Distintivo de tutorial](/help/main/assets/tutorial.png)

Este vídeo es una grabación de &quot;[Horario de oficina](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)&quot;, una iniciativa liderada por el equipo de atención al cliente de Adobe. Abarca:

* Configuración de la integración y validación de su funcionamiento
* Cómo funciona la integración
* Los informes ideales para usar en Analytics
* Respuestas a preguntas más frecuentes sobre A4T

[Integración de Analytics/Target (A4T) Horario de oficina](https://helpx.adobe.com/es/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Implementación de Analytics for  [!DNL Target] &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md): Contiene información de implementación para at.js y el SDK web de Platform.
>* [Ofertas de redireccionamiento: preguntas más frecuentes sobre A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [¿Qué es el SDK web de Adobe Experience Platform?](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=es): Contiene información general sobre el SDK web de Platform.
>* [Información general de Target](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=es): Contiene información específica de [!DNL Target] y [!DNL Platform Web SDK].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
