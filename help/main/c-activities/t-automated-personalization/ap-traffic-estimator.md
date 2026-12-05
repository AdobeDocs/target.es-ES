---
keywords: estimador de tráfico;personalización automatizada;ap;estimar tráfico
description: Use el [!UICONTROL Estimador de tráfico] para saber si tiene tráfico suficiente para que una actividad de [!UICONTROL Automated Personalization] se realice correctamente.
title: ¿Cuánto tráfico es necesario para una actividad [!UICONTROL Automated Personalization] correcta?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 11f9e239-700b-45cd-bf77-39f7f8967a2e
TQID: 'https://experienceleague.adobe.com/rLjNgDlAWK-r9Zv7083vo-PdWTPy3aHGS4fXEGeTdnY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '802'
ht-degree: 8%
---
# Calcular el tráfico necesario para realizar una prueba con éxito {#traffic-estimator}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a usar el **[!UICONTROL Estimador de tráfico]** para comprobar si su actividad de **[!UICONTROL Automated Personalization]** tiene tráfico suficiente para tener éxito.

>[!ENDSHADEBOX]

El [!DNL Adobe Target] **[!UICONTROL estimador de tráfico]** proporciona comentarios que le permiten saber si tiene tráfico suficiente para que la actividad de **[!UICONTROL Automated Personalization]** (AP) se realice correctamente. Las actividades de AP utilizan varias combinaciones de ofertas, por lo que es importante saber cuánto tráfico se necesita para proporcionar resultados significativos. El **[!UICONTROL Estimador de tráfico]** usa estadísticas sobre tu página y el número de experiencias que se están probando para estimar la cantidad de tráfico y la duración de la prueba necesaria para que la actividad tenga éxito.

El **[!UICONTROL Estimador de tráfico]** determina si hay tráfico suficiente para generar modelos personalizados al comparar las impresiones de página estimadas y la tasa de conversión típica de las páginas. Para lograr una actividad con éxito, lo ideal es que el tamaño de muestra correcto garantice que el contenido personalizado esté listo dentro del 50 % de la duración de la actividad o en 14 días, lo que sea menos. Este proceso permite tiempo suficiente para obtener contenido personalizado y aprender qué contenido entregar.

[!DNL Target] proporciona experiencias de forma aleatoria hasta que se crean los algoritmos de personalización. El icono de marca de verificación al lado de cada oferta muestra cuándo el modelo de esa oferta está listo y [!DNL Target] puede empezar a entregar contenido personalizado. El alza solo se espera después de que los modelos estén listos, por lo que la indicación visual le permite establecer la expectativa correcta. Use el **[!UICONTROL Estimador de tráfico]** en el **[!UICONTROL Compositor de experiencias visuales]** (VEC) para obtener una guía de cuándo los modelos están listos.

>[!NOTE]
>
>No siempre se implementa un modelo personalizado, incluso cuando el tráfico es suficiente. [!DNL Target] crea y prueba el modelo, pero este solo se implementa si tiene un mejor rendimiento que una selección aleatoria de experiencias. Si el modelo no es mejor que el aleatorio, es probable que las ofertas no sean lo suficientemente diferentes entre sí. En ese caso, haga que las ofertas sean visualmente más diferentes si la mensajería es similar, o cambie la mensajería en sí.

## Uso del estimador de tráfico {#use-traffic-estimator}

Mientras crea una actividad **[!UICONTROL Automated Personalization]**, el **[!UICONTROL Estimador de tráfico]** le permite comprobar si el tráfico a su página es suficiente para que los modelos personalizados estén listos a tiempo. Si ejecuta esta comprobación antes del inicio de la actividad, evitará pruebas que no lleguen a suficientes visitantes para ofrecer contenido personalizado. También se muestra cómo ajustar el número de combinaciones de ofertas o la duración de la actividad si el tráfico no es suficiente.

1. Desde tu actividad **[!UICONTROL Automated Personalization]**, accede a la página **[!UICONTROL Experiencias]** del **[!UICONTROL Compositor de experiencias visuales]**.

1. Haga clic en el icono **[!UICONTROL Tráfico]** (![icono Estimador de tráfico](/help/main/assets/icons/Gauge2.svg)).

   Se abre **[!UICONTROL Estimador de tráfico]**. Para salir de la ventana, haga clic de nuevo en el icono.

   ![Interfaz de usuario del estimador de tráfico](assets/ap-est.png)

1. Especifique la tasa de conversión típica (o la tasa de conversión que espera de esta actividad), las impresiones de actividad estimadas por día y la duración de la prueba.

   El **[!UICONTROL estimador de tráfico]** usa estas métricas para determinar qué ajustes son necesarios para ejecutar una prueba con éxito.

   | Métrica | Descripción |
   | --- | --- |
   | **[!UICONTROL Número de ofertas]** | Esta métrica se calcula automáticamente según el número de experiencias que se crean como parte de la actividad, después de cualquier exclusión. |
   | **[!UICONTROL Tasa de conversión típica]** | Esta métrica se expresa como porcentaje según las estimaciones o los datos anteriores procedentes del sistema de análisis. |
   | **[!UICONTROL Visitas estimadas por día]** | Esta métrica es el número de visitas por día de visitantes que pueden ver la actividad según los criterios de segmentación. Esta métrica se puede basar en los datos de análisis. Este número debe ser visitas, no visitantes únicos. |
   | **[!UICONTROL Duración de la prueba]** | Número de días durante los cuales quiere ejecutar la actividad. |



1. Revise los resultados. Al cambiar estos números, también cambian las estimaciones.

   Por ejemplo, si está probando muchas combinaciones y la tasa de conversión y las impresiones son demasiado bajas, **[!UICONTROL Estimador de tráfico]** muestra cuánto tiempo debe durar la prueba para que sea satisfactoria. O, si el tráfico es bajo, el **[!UICONTROL Estimador de tráfico]** podría sugerir un número menor de combinaciones de ofertas para que pueda ejecutar la prueba el número deseado de días.

   ![Estimación de tráfico con valores y resultados mostrados](assets/ap-est-no.png)

1. Si no tiene tráfico suficiente, considere las siguientes opciones:

   * Use una actividad [**[!UICONTROL Segmentación automática]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) en lugar de **[!UICONTROL Automated Personalization]** para crear experiencias con varios cambios de oferta en una variación de experiencia.
   * Reduzca la cantidad de combinaciones de ofertas dentro de su actividad **[!UICONTROL Automated Personalization]**.
   * Incremente la duración de la actividad.

1. Ajuste los números hasta que **[!UICONTROL Estimador de tráfico]** indique que tiene tráfico suficiente y luego diseñe la prueba en consecuencia.

   Si el tráfico es suficiente, el icono **[!UICONTROL Tráfico]** muestra una marca de verificación verde. Si no hay suficiente, el icono muestra una etiqueta de advertencia en rojo.

   ![Estimador de tráfico que muestra un mensaje de tráfico suficiente](assets/ap-est-yes.png)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-ap-traffic-estimator.md}}
