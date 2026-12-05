---
keywords: Segmentación;informes AP;informes de personalización automatizada;informe de nivel de actividad;informe de nivel de oferta;informe de detalle de oferta;faq
description: Obtenga información sobre cómo interpretar el informe Resumen de Automated Personalization en Adobe Target. Puede cambiar a los informes Segmentos automatizados y Atributos importantes desde este informe.
title: ¿Cómo utilizo los informes de resumen de Automated Personalization?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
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
source-wordcount: '758'
ht-degree: 7%
---
# Informes resumen de Automated Personalization {#ap-summary-reports}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a mostrar e interpretar los informes resumidos de **[!UICONTROL Nivel de actividad]** y **[!UICONTROL Nivel de oferta]** de una actividad de **[!UICONTROL Automated Personalization]**.

>[!ENDSHADEBOX]

Hay informes de resumen especializados disponibles para los usuarios de **[!UICONTROL Automated Personalization]** actividades en [!DNL Adobe Target]. Compara el rendimiento del algoritmo de personalización con el contenido servido aleatoriamente, en el nivel de la actividad y en el nivel de cada oferta.

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]** está disponible como parte de la solución [!DNL Target Premium]. No se incluye con [!DNL Target Standard] sin una [licencia de Target Premium](/help/main/c-intro/intro.md#premium).

## Visualización de los informes

Los informes están disponibles en la ficha **[!UICONTROL Informes]** de la actividad.

1. Acceda al menú **[!UICONTROL Actividades]** y seleccione la actividad **[!UICONTROL Automated Personalization]** que desee en la lista.

1. Acceda al menú **[!UICONTROL Informes]**.

1. (Opcional) Haga clic en el icono **[!UICONTROL Descargar]** (![Icono de descarga](/help/main/assets/icons/Download.svg) ) para descargar la vista de resumen (por ejemplo, la comparación de tráfico de Control y Segmentación), desglosada por todas las métricas de éxito disponibles.

**[!UICONTROL Personalización automatizada]** ofrece los siguientes informes:

| Informe | Detalles |
|--- |--- |
| **[!UICONTROL Nivel de actividad]** | Ver [informe de nivel de actividad](#section_6F72FC5C790B4492B3DCECBFFA971337). |
| **[!UICONTROL Nivel de oferta]** | Ver [informe de nivel de oferta](#section_CAA6409879E349C6906E2BE8156D87A1). |
| **[!UICONTROL Segmentos automatizados]** | Ver [informes de Personalization Insights](#personalization-insights-reports). |
| **[!UICONTROL Atributos importantes]** | Ver [informes de Personalization Insights](#personalization-insights-reports). |

Los iconos que abren los informes se resaltan en la siguiente ilustración:

![Barra de herramientas de informes de una actividad de Automated Personalization con los iconos de vista resaltados](/help/main/c-reports/assets/summary-report-ap.png)

## Informe de nivel de actividad {#section_6F72FC5C790B4492B3DCECBFFA971337}

El informe **[!UICONTROL Nivel de actividad]** compara el rendimiento agregado de un algoritmo **[!UICONTROL Automated Personalization]** con el del contenido servido aleatoriamente (control).

Las reglas estándar de interpretación de resultados para prueba A/B aún se aplican, incluidos alza, confianza, tendencias, duración, etc. Para obtener más información acerca de la interpretación de los resultados, vea [Cálculos estadísticos en pruebas A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## Informe de nivel de oferta {#section_CAA6409879E349C6906E2BE8156D87A1}

El informe **[!UICONTROL Nivel de oferta]** para la experiencia de bosque aleatorio compara el rendimiento de cada oferta aplicada por algoritmo con la misma oferta servida aleatoriamente (Control). Por este motivo, no compare ofertas entre sí en esta vista.

Haga clic en el algoritmo de experiencia (bosque aleatorio o control) para ver el informe **[!UICONTROL Nivel de oferta]**. Los siguientes iconos indican el estado del modelo de algoritmo:

| Icono | Significado |
|--- |--- |
| Reloj | El modelo del algoritmo aún se está generando. |
| Marca de verificación | Se ha establecido el algoritmo base. |

Las ofertas se pueden mostrar en [grupos de informes](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md), y estos grupos de informes se pueden contraer y expandir. Haga clic en **[!UICONTROL Control]** o **[!UICONTROL Objetivo]** en la tabla para ver la información resumida por grupo de informes, en lugar de por oferta.

## Informes de Perspectivas de personalización {#personalization-insights-reports}

Los iconos **[!UICONTROL Segmentos automatizados]** y **[!UICONTROL Atributos importantes]** abren los dos informes de **[!UICONTROL Personalization Insights]**. El informe **[!UICONTROL Segmentos automatizados]** muestra cómo los segmentos automatizados definidos por los modelos de personalización [!DNL Target] respondieron a las ofertas y experiencias de la actividad. El informe **[!UICONTROL Atributos importantes]** muestra los atributos principales que influyeron en el modelo y su importancia relativa. Para obtener más información, consulte el [informe Segmentos automatizados](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) y el [informe Atributos importantes](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).

## Diferencias entre los datos de nivel de actividad y de nivel de oferta

Los datos de los dos informes difieren, ya que cada informe cuenta un elemento diferente.

### Informe de nivel de actividad

Las visitas registradas en el informe **[!UICONTROL Nivel de actividad]** son el número de visitas a la experiencia (o experiencias) de control frente al tráfico &quot;segmentado&quot;. El tráfico segmentado incluye una combinación de tráfico de exploración y tráfico personalizado.

### Informe de nivel de oferta

Las impresiones registradas en el informe **[!UICONTROL Nivel de oferta]** son el número de impresiones de cada oferta. En una actividad con más de una ubicación, el número total de visitas registradas en el informe **[!UICONTROL Nivel de oferta]** en todos los grupos de informes es, por lo tanto, igual al número de visitas registradas para tráfico de control o segmentado en el informe **[!UICONTROL Nivel de actividad]**, multiplicado por el número total de ubicaciones en la actividad.

Las impresiones de contenido predeterminado que se producen en ubicaciones donde el contenido predeterminado era una opción disponible se registran en el grupo de ofertas &quot;Contenido predeterminado&quot;. Las impresiones de ofertas que no se asignaron a un grupo de informes se registran en el grupo de ofertas &quot;Desagrupadas&quot;.

>[!NOTE]
>
>El número de impresiones registradas en el informe **[!UICONTROL Nivel de oferta]** podría no ser un múltiplo entero exacto del número de visitas registradas en el informe **[!UICONTROL Nivel de actividad]**. Esto se debe a discrepancias menores que se producen en la captura del tráfico de datos de informes a través de Internet (la tasa de discrepancia típica es inferior al 5 %). El número de impresiones tampoco es un múltiplo exacto cuando el número de ubicaciones disponibles en la actividad cambió después de activarse la actividad.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
