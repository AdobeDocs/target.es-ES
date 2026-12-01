---
keywords: actividades;actividad;panel de información
description: El [!UICONTROL panel de Adobe Target] proporciona una vista de alto nivel de cómo su organización utiliza [!DNL Target] a lo largo del tiempo, mostrando la adopción, el volumen de actividad y el uso de la experimentación de un vistazo.
title: Panel de perspectivas de Adobe Target
feature: Activities
role: User, Leader
level: Beginner
exl-id: 042befcd-025b-4592-a6b2-5dc0b952b031
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '858'
ht-degree: 1%
---
# Panel de perspectivas de Adobe Target {#insights-dashboard}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a leer el **[!UICONTROL Tablero de Adobe Target]**: cómo seleccionar un intervalo de tiempo y qué muestran los KPI, el desglose de tipo de actividad, las métricas de prueba A/B y las actividades a lo largo del tiempo.

>[!ENDSHADEBOX]

El **[!UICONTROL panel de Adobe Target]** proporciona una vista de alto nivel de cómo su organización utiliza [!DNL Adobe Target] a lo largo del tiempo. De un vistazo, ayuda a los equipos a comprender el uso de la adopción, el volumen de actividad y la experimentación.

El tablero está diseñado tanto para profesionales como para partes interesadas que deseen una visibilidad rápida del uso de [!DNL Target] sin tener que profundizar en los informes de actividad individuales.

Cuando revise este tablero, tenga en cuenta lo siguiente:

* Las métricas pueden incluir actividades que se iniciaron antes o finalizaron después del intervalo de tiempo seleccionado.
* Una actividad se puede contar en varias métricas en función de su ciclo vital (por ejemplo, tanto publicado como completado).
* El tablero se centra en el uso y la adopción, no en los resultados del rendimiento.

Para obtener resultados detallados, alza o rendimiento estadístico, consulte [informes de actividad individual](../c-reports/reports.md) en [!DNL Adobe Target].

![](assets/insights-1.png)

## [!UICONTROL Experimentation Accelerator]

El banner del tablero proporciona acceso directo a **[!UICONTROL Experimentation Accelerator]**, un punto de entrada ligero a las herramientas que optimizan los flujos de trabajo de experimentación y simplifican la configuración, el análisis y la toma de decisiones de los experimentos.

## Selección de intervalo de tiempo

Para definir el ámbito de los datos que se muestran en el panel, seleccione un intervalo de tiempo, por ejemplo, la última semana, el año pasado o todo el tiempo. El intervalo de tiempo seleccionado se aplica de forma coherente en todas las métricas y gráficos del panel.

![](assets/insights-2.png)

Tenga en cuenta lo siguiente al interpretar las métricas en el intervalo de tiempo seleccionado:

* Algunas métricas reflejan actividades que estuvieron activas en cualquier momento durante el intervalo de tiempo.

* Otros reflejan actividades creadas, publicadas o completadas dentro del intervalo de tiempo.

* Como resultado, es posible que los totales de todas las métricas no se sumen exactamente. Por ejemplo, se pueden iniciar y finalizar muchas actividades en el mismo lapso de tiempo.

También puede exportar una instantánea del tablero seleccionando **[!UICONTROL Descargar como PNG]** en el menú avanzado.

![](assets/insights-3.png)

## Métricas

El panel organiza sus métricas en cuatro vistas complementarias, cada una de las cuales responde a una pregunta diferente sobre el uso de [!DNL Target]: [KPI](#kpis) ofrecen un resumen general de los recuentos de actividades, el [desglose de tipos de actividades](#activity-type-breakdown) muestra en qué capacidades se basa más, [métricas de pruebas A/B](#ab-testing-metrics) aumentan el uso de la experimentación y [Actividades a lo largo del tiempo](#activities-over-time) revela las tendencias en el intervalo de tiempo seleccionado.

### KPI

Las tarjetas de KPI en la parte superior de la página resumen los recuentos de actividad clave para el intervalo de tiempo seleccionado de un vistazo. Cada tarjeta se centra en una fase diferente del ciclo vital de la actividad, ya sea en directo, modificada, finalizada o publicada, para que pueda evaluar rápidamente el uso general y el impulso.

![](assets/insights-4.png)

La métrica **[!UICONTROL Total de actividades activas]** detalla la cantidad de actividades que estuvieron activas en cualquier momento durante el intervalo de tiempo seleccionado. Una actividad se considera activa si estaba sirviendo tráfico de forma activa, incluso si se inició antes o terminó después del período seleccionado. Utilice esta métrica para lo siguiente:

* Comprenda de qué manera se utilizó [!DNL Target] activamente durante el período de tiempo.
* Mida la escala general de sus esfuerzos de personalización y prueba.

La métrica **[!UICONTROL Actividades activas o modificadas]** representa la cantidad total de actividades en su organización que se activaron, crearon o modificaron dentro del lapso de tiempo seleccionado. Utilice esta métrica para lo siguiente:

* Comprenda el tamaño general de la biblioteca de actividades [!DNL Target] y cuántas actividades se están utilizando.

* Realice un seguimiento del crecimiento a largo plazo de sus programas de experimentación y personalización.

La métrica **[!UICONTROL Actividades finalizadas]** representa el número de actividades que alcanzaron una fecha de finalización o detención durante el intervalo de tiempo seleccionado. Utilice esta métrica para lo siguiente:

* Comprenda cuántas actividades finalizaron durante el período de tiempo.
* Rastrear el volumen de finalización con el tiempo.

La métrica **[!UICONTROL Actividades publicadas]** detalla la cantidad de actividades que se publicaron durante el intervalo de tiempo seleccionado. Una actividad se considera publicada cuando se activa por primera vez. Si una actividad se activa, se detiene y luego se vuelve a activar, solo se cuenta la primera incidencia en esta métrica. Utilice esta métrica para lo siguiente:

* Mida cuántas actividades nuevas se lanzaron.
* Comprenda la creación de actividades y la velocidad de publicación.

### Desglose por tipo de actividad

![](assets/insights-5.png)

El gráfico **[!UICONTROL Tipo de actividad]** muestra la distribución de actividades activas por tipo durante el intervalo de tiempo seleccionado, que incluye:

* **[!UICONTROL Prueba A/B]**
* **[!UICONTROL Segmentación de experiencias]**
* **[!UICONTROL Recommendations]**
* **[!UICONTROL Personalización automatizada]**
* **[!UICONTROL Prueba multivariable]**

Utilice este gráfico para identificar en qué capacidades de [!DNL Target] se basa más su organización, así como para identificar oportunidades que le permitirán ampliar la combinación de tipos de actividades que ejecuta.

### Métricas de prueba A/B

![](assets/insights-6.png){align="center"}

Esta sección resalta el uso relacionado específicamente con las actividades de **[!UICONTROL Prueba A/B]**.

La métrica **[!UICONTROL Total de actividades activas de prueba A/B]** muestra el número de actividades de **[!UICONTROL prueba A/B]** que estaban activas en cualquier momento durante el intervalo de tiempo seleccionado.

El **[!UICONTROL total de pruebas A/B publicadas]** muestra el número de actividades de **[!UICONTROL prueba A/B]** que se publicaron durante el intervalo de tiempo seleccionado.

Utilice estas métricas para comprender con qué frecuencia se utilizan las pruebas A/B y para rastrear el volumen de experimentación y la adopción a lo largo del tiempo.

### Actividades con el tiempo {#activities-over-time}

![](assets/insights-7.png){align="center"}

El gráfico **[!UICONTROL Actividades a lo largo del tiempo]** registra la cantidad de actividades creadas, modificadas y publicadas en el intervalo de tiempo seleccionado, de modo que pueda identificar tendencias, picos o períodos de inactividad en su programa de experimentación.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-insights-dashboard.md}}
