---
keywords: Segmentación;público;informe;métrica de éxito
description: Obtenga información sobre cómo elegir una métrica de éxito en [!DNL Adobe Target] que califique al usuario para la audiencia de informes.
title: ¿Puedo aplicar una audiencia de informes a una métrica de éxito?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 6%
---
# Aplicación de un público de informes a una métrica de éxito {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a aplicar una audiencia de informes a una métrica de éxito para que los informes muestren datos de esa audiencia desde el punto elegido de la actividad en adelante.

>[!ENDSHADEBOX]

Para todas las actividades, la lista desplegable **[!UICONTROL Aplicado a las]** aplica una audiencia a una métrica de éxito, de modo que los números de informe se puedan ver una vez alcanzada la métrica y para las acciones posteriores. Por ejemplo, una actividad de se dirige a todos los visitantes que acceden a desde la página de inicio y llegan a la página de conversión. Para explorar en profundidad los visitantes que agregaron más de 50 $ al carro de compras antes de la conversión, aplique la audiencia a la métrica de éxito alcanzada en ese punto.

![imagen de métrica de éxito](assets/success_metric.png)

## Elija dónde se aplica la audiencia {#applied-at}

La lista desplegable **[!UICONTROL Aplicado en]** proporciona potencialmente tres categorías. Cada categoría corresponde a un mbox que el visitante debe haber alcanzado.

| Categoría | El visitante debe haber llegado a |
| --- | --- |
| Visitantes de la actividad | Un mbox en la página de entrada de la actividad |
| Solo los visitantes que alcanzan un determinado paso en la actividad | Un mbox que define un punto en medio de la actividad |
| Solo los visitantes que alcancen la conversión | El mbox de conversión al final de la actividad |

>[!NOTE]
>
>[Las métricas de éxito](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) solo están disponibles si están configuradas para la actividad. Si no se definen métricas de éxito, la lista desplegable muestra solo dos opciones: **[!UICONTROL Entrada de campaña]** y **[!UICONTROL Conversión]**.

## Cómo filtra la audiencia los datos {#how-it-filters}

Las métricas se consideran en su orden en la definición de la actividad, siendo el **[!UICONTROL Objetivo principal]** el último. Solo las métricas de éxito que comienzan por la a la que se aplica la audiencia muestran datos de informes segmentados por la audiencia. La audiencia no segmenta las métricas de éxito que la preceden y muestra todos los datos del visitante.

Por ejemplo, considere una actividad que tenga Métrica de éxito1, Métrica de éxito2, Métrica de éxito3 y el Objetivo principal. La Audiencia de informes 1 se establece en &quot;Entrada&quot; y la Audiencia de informes 2 se establece en Métrica de éxito 2. Las audiencias filtran los datos de los informes de la siguiente manera:

|  | Visitantes | Métrica de éxito1 | Métrica de éxito2 | Métrica de éxito3 | Objetivo principal |
|---|---|---|---|---|---|
| Audience1 | Aplicado | Aplicado | Aplicado | Aplicado | Aplicado |
| Audiencia2 | No aplicado | No aplicado | Aplicado | Aplicado | Aplicado |

## Ver segmentación en informes {#view-segmentation}

Para ver la segmentación en los informes, seleccione la audiencia que desee en la lista desplegable **[!UICONTROL Audiencia]** del informe de actividad.

![imagen desplegable de reporting_audience_dropdown](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
