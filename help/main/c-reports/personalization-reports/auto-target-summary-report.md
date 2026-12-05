---
keywords: informes;segmentación automática;segmentación automática;AT;informe
description: Obtenga información sobre cómo interpretar el informe Resumen de segmentación automática en Adobe Target. Puede cambiar a los informes Segmentos automatizados y Atributos importantes desde este informe.
title: ¿Cómo utilizo el informe Resumen de segmentación automática?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 5%
---
# [!UICONTROL Informe Resumen de segmentación automática] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a mostrar e interpretar el informe **[!UICONTROL Resumen de segmentación automática]**, que compara el rendimiento de las experiencias personalizadas y servidas aleatoriamente.

>[!ENDSHADEBOX]

El informe **[!UICONTROL Resumen de segmentación automática]** muestra el rendimiento del algoritmo de personalización de una actividad de **[!UICONTROL segmentación automática]** en comparación con las experiencias servidas aleatoriamente. Ayuda a evaluar los resultados de la actividad en [!DNL Adobe Target].

>[!NOTE]
>
>**[!UICONTROL Segmentación automática]** está disponible como parte de la solución [!DNL Target Premium]. No se incluye con [!DNL Target Standard] sin una [licencia de Target Premium](/help/main/c-intro/intro.md#premium).

## Mostrar el informe

El informe está disponible en la ficha **[!UICONTROL Informes]** de la actividad.

1. En la página **[!UICONTROL Actividades]**, haga clic en la actividad **[!UICONTROL Segmentación automática]** que desee. Para filtrar una larga lista de actividades, vea [Mostrar un informe](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Haga clic en la ficha **[!UICONTROL Informes]** y, a continuación, haga clic en el icono de la vista que desee mostrar:

   | Icono | Informe |
   |--- |--- |
   | **[!UICONTROL Vista de tabla]** ( ![icono de Vista de tabla](/help/main/assets/icons/Table.svg) ) | El informe como una tabla. Ver [Vista de tabla](#table-view). |
   | **[!UICONTROL Visualización de gráfico]** ( ![Icono de Visualización de gráfico](/help/main/assets/icons/GraphTrend.svg) ) | El informe en forma de gráfico. Ver [Visualización de gráfico](#graph-view). |
   | **[!UICONTROL Segmentos automatizados]** ( ![Informe de segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) | El informe [**[!UICONTROL Segmentos automatizados &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). |
   | **[!UICONTROL Atributos importantes]** ( ![icono de Atributos importantes](/help/main/assets/icons/ViewList.svg) ) | El informe [**[!UICONTROL Atributos importantes &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). |

## Visualización de tabla. {#table-view}

En las secciones siguientes se proporcionan sugerencias y consideraciones para interpretar la **[!UICONTROL Vista de tabla]** de un informe de **[!UICONTROL Segmentación automática]**.

### Filas y columnas de la tabla

Las filas de la tabla le ayudan a comprender el rendimiento de la actividad:

* Las dos filas superiores muestran los resultados de una prueba A/B entre los visitantes asignados al control (es decir, experiencias servidas aleatoriamente) y los visitantes asignados al algoritmo de personalización. Esta información mide el rendimiento del algoritmo de personalización en comparación con el control servido de forma aleatoria.
* Las filas restantes muestran resultados de nivel de experiencia. Para cada experiencia, comparan la respuesta promedio de los visitantes a los que se mostró esa experiencia como control servido aleatoriamente con la respuesta promedio de los visitantes a los que se les mostró la experiencia mediante el algoritmo de personalización.

Las columnas de la tabla muestran el número de visitas, la tasa de conversión, el alza promedio y el nivel de confianza, así como la confianza. Para obtener más información, consulte [Cálculos estadísticos en Pruebas A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

### Iconos de modelo

Un icono de verificación verde junto a una experiencia indica que se ha generado un modelo personalizado de aprendizaje automático para esa experiencia. Un icono de reloj indica que no se ha servido tráfico suficiente para crear el modelo.

El modelo se crea por experiencia, por lo que algunas experiencias pueden mostrar una marca de verificación verde y otras un icono de reloj. En este caso, se envía tráfico adicional a las experiencias con modelos sin compilar para acelerar la creación de modelos para todas las experiencias. Al menos dos experiencias deben tener modelos creados (marca de verificación verde) para que comience la personalización.

### Interpretación del alza

* Comparar la tasa de conversión de la experiencia A con la de la experiencia B no es la comparación correcta en **[!UICONTROL Segmentación automática]**. La pregunta es si la experiencia A funciona mejor cuando se sirve de forma inteligente que cuando se sirve de forma aleatoria (en otras palabras, en comparación con el control). Tenga cuidado al interpretar el alza de las experiencias individuales, ya que el algoritmo de personalización intenta optimizar la métrica de éxito en toda la actividad, no en cada experiencia individual.
* Las experiencias con el alza más elevada se pueden considerar como las de mayor diferenciación dentro de la población. Es decir, el algoritmo ha encontrado un segmento que prefiere más esa experiencia en particular.

## Visualización de gráfico {#graph-view}

Utilice las dos listas desplegables del gráfico para elegir las métricas deseadas, la metodología de contabilización y más. Para obtener más información, consulte [Introducción a la configuración de informes](/help/main/c-reports/c-report-settings/report-settings.md).

## Informes de Perspectivas de personalización

Los iconos **[!UICONTROL Segmentos automatizados]** y **[!UICONTROL Atributos importantes]** abren los dos informes de **[!UICONTROL Personalization Insights]**. El informe **[!UICONTROL Segmentos automatizados]** muestra cómo los segmentos automatizados definidos por los modelos de personalización [!DNL Target] respondieron a las ofertas y experiencias de la actividad. El informe **[!UICONTROL Atributos importantes]** muestra los atributos principales que influyeron en el modelo y su importancia relativa. Para obtener más información, consulte [Informes de Personalization Insights](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md).

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
