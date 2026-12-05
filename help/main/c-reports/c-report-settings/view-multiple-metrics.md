---
keywords: Target;informes;configuración de informes;varias métricas;métricas mostradas;métricas ocultas
description: Obtenga información sobre cómo seleccionar varias métricas para verlas en un informe mediante Adobe Target.
title: ¿Cómo puedo ver varias métricas en un informe?
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# Ver varias métricas en un informe {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo seleccionar varias métricas para mostrarlas en un informe y cómo verlas en las vistas de tabla y gráfico.

>[!ENDSHADEBOX]

Puede seleccionar varias métricas para verlas en un informe de [!DNL Adobe Target]. Las métricas seleccionadas se muestran tanto en la **[!UICONTROL vista de tabla]** como en la **[!UICONTROL vista de gráfico]** del informe.

## Consideraciones

Tenga en cuenta la siguiente información cuando trabaje con varias métricas en los informes:

* La capacidad para ver varias métricas solo está disponible para las actividades de [Prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md), [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) y [Segmentación de experiencias](/help/main/c-activities/t-experience-target/experience-target.md) (XT).
* No se permite agregar más de 20 métricas a un informe para una actividad que use [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Para las actividades que *no* usan A4T, puedes agregar a los informes tantas métricas como tengas en tu actividad.
* No puede usar la [opción de descarga](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) para descargar informes a CSV si ha seleccionado varias métricas. Debe seleccionar una sola métrica para habilitar la opción **[!UICONTROL Descargar]**.
* No puede ver varias métricas para las actividades creadas antes de la versión de julio de 2015 [!DNL Target] (30 de julio de 2015).

## Select las métricas {#select-multiple-metrics}

Las métricas que se van a mostrar se seleccionan de la lista desplegable **[!UICONTROL Métrica del informe]** del informe.

1. Para mostrar un informe, haga clic en **[!UICONTROL Actividades]**, en la actividad que quiera de la lista y luego en la ficha **[!UICONTROL Informes]**.
1. Haga clic en la lista desplegable **[!UICONTROL Métrica de informes]** para ver las listas **[!UICONTROL Métricas mostradas]** y **[!UICONTROL Métricas ocultas]**.

   Puede usar el cuadro **[!UICONTROL Buscar]** para encontrar rápidamente las métricas disponibles y agregarlas a la lista **[!UICONTROL Métricas mostradas]**. Puede seleccionar varias métricas tanto en la **[!UICONTROL vista de tabla]** como en la **[!UICONTROL vista de gráfico]** del informe.

   ![Lista desplegable Métrica de informes con las listas Métricas mostradas y Métricas ocultas](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. Mueva las métricas deseadas de la lista **[!UICONTROL Métricas ocultas]** a **[!UICONTROL Métricas mostradas]**.

1. (Opcional) Arrastre y suelte las métricas de la lista **[!UICONTROL Métricas mostradas]** en el orden deseado. El orden seleccionado se refleja en la **[!UICONTROL vista de tabla]** y en la **[!UICONTROL vista de gráfico]**. Para eliminar una métrica de la lista **[!UICONTROL Métricas mostradas]**, pase el puntero del ratón sobre ella y, a continuación, haga clic en el icono **X**.

1. Haga clic en **[!UICONTROL Guardar]** cuando termine.

## Ver las métricas {#view-the-metrics}

Después de guardar la selección, el informe muestra las métricas seleccionadas. La forma de trabajar con ellos depende de la vista.

### Visualización de tabla.

Mientras visualiza el informe en la **[!UICONTROL Vista de tabla]**, pase el puntero del ratón sobre el encabezado de columna de cualquier métrica para mostrar una flecha azul. Haga clic en la flecha para expandir la tabla y mostrar el **[!UICONTROL Alza]** y la **[!UICONTROL Confianza]** de esa métrica. Solo se puede expandir una métrica (columna) a la vez.

### Visualización de gráfico

Mientras visualiza el informe en la **[!UICONTROL vista de gráfico]**, puede seleccionar las métricas individuales que desea mostrar en la lista desplegable.

![Vista de gráfico con la lista desplegable de métricas](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
