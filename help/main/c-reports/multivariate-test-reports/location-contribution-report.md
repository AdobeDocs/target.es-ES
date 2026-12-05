---
keywords: mvt;prueba multivariable;informe de contribución de ubicación
description: Aprenda a utilizar el informe Contribución de ubicación para las actividades de [!UICONTROL Segmentación de experiencias] de Adobe [!DNL Target] que muestran el rendimiento de cada elemento y cada oferta.
title: ¿Cómo utilizo el informe de [!UICONTROL contribución de ubicación] para las actividades de [!UICONTROL prueba multivariable]?
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# Informe [!UICONTROL Contribución de ubicación] (MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a leer el informe **[!UICONTROL Contribución de ubicación]** de una prueba multivariable, incluida su tabla de elementos y su tabla de ofertas.

>[!ENDSHADEBOX]

El informe **[!UICONTROL Contribución de ubicación]** muestra el rendimiento de cada elemento y cada oferta de una actividad de prueba multivariable (MVT). En la parte superior del informe se muestra la métrica, las fechas de inicio y finalización y la audiencia que se ha usado en el informe. Puede cambiar cualquiera de estos factores.

Para mostrar el informe, haga clic en el icono **[!UICONTROL Contribución de ubicación]** ( ![icono de Contribución de ubicación](/help/main/assets/icons/LocationContribution.svg) ) en la pestaña **[!UICONTROL Informes]** de la actividad. Para las demás vistas e informes, vea [Mostrar un informe](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

## Consideraciones

Tenga en cuenta la siguiente información cuando trabaje con el informe **[!UICONTROL Contribución de ubicación]**:

* Los selectores de audiencia y de métricas solo están disponibles si [!DNL Analytics] se usa como fuente de informes (A4T).
* Los datos del informe se recuperarán del servidor [!DNL Target], aunque la actividad esté configurada para usar **[!UICONTROL Analytics como fuente de informes]** (A4T).
* Los datos del informe se recuperan para el entorno &quot;Producción&quot;, incluso si se define un entorno predeterminado diferente en el nivel de cuenta [!DNL Target].

## Tablas del informe

El informe **[!UICONTROL Contribución de ubicación]** incluye dos tablas.

### Tabla de elementos

La primera tabla muestra la influencia relativa de cada elemento. Muestra cuál de los elementos en los que ha agregado ofertas resulta en la mayor cantidad de conversiones.

![Informe de contribución de ubicación con el gráfico de influencia y la tabla de elementos](/help/main/c-reports/assets/locationcontributiontop.png)

### Tabla de ofertas

La segunda tabla proporciona un informe de nivel de oferta. Muestra la tasa de conversión, el alza y la confianza de cada oferta en cada elemento. Esta tabla le ayuda a determinar qué ofertas son las más exitosas. La segunda columna muestra los valores de la métrica seleccionada (tasa de conversión, RPV, AOV, pedidos o métricas de participación) para la oferta y una estandarización.

![Informe de contribución de ubicación con la tabla de ofertas](/help/main/c-reports/assets/locationcontributionbottom.png)

## Vídeo de formación: Crear una prueba MVT

En este vídeo se muestra cómo crear una prueba multivariable mediante el flujo de trabajo guiado de tres pasos de [!DNL Target]. El informe **[!UICONTROL Contribución de ubicación]** se describe a partir del minuto 8:45.

>[!VIDEO](https://video.tv.adobe.com/v/29713?captions=spa)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
