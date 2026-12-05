---
keywords: informes;informes de descargas;csv;métricas de éxito;detalles de pedidos
description: Aprenda a descargar datos de actividades de Adobe [!DNL Target] en formato CVS para importarlos rápidamente a Excel, Access o cualquier otro programa de análisis de datos.
title: ¿Cómo se descargan datos de informes en un archivo CSV?
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# Descarga de datos en un archivo CSV {#download-csv}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo descargar datos de informes en formato CSV, qué contiene cada informe exportado y qué limitaciones se aplican.

>[!ENDSHADEBOX]

La descarga de datos de informe en formato .csv permite importarlos rápidamente a [!DNL Excel], [!DNL Access] u otros programas de análisis de datos.

## Prácticas recomendadas

* Pase el parámetro `orderTotal` para registrar un pedido.
* Los valores pasados a través del parámetro de mbox `ProductPurchasedId` se enumeran en el informe **[!UICONTROL Detalles del pedido]**.
* Incluir un `orderID` y un `orderTotal`, de modo que los pedidos duplicados se omitan automáticamente.

## Advertencias {#section_49B9590904A645B18E694B4EFFFC1DEF}

Las siguientes advertencias se aplican a la opción **[!UICONTROL Descargar]**:

| Advertencia | Detalles |
|--- |--- |
| Informes disponibles para descargar | Puede descargar ambos informes para las actividades **[!UICONTROL Prueba A/B]**, **[!UICONTROL Automated Personalization]**, **[!UICONTROL Segmentación de experiencias]** y **[!UICONTROL Multivariate]**. No puede descargar el informe de **[!UICONTROL métricas de éxito]** para las actividades de **[!UICONTROL Recommendations]**. |
| Experiencias sin datos | Las experiencias que no tienen datos asociados no se registran en el informe descargado. |
| Audiencias | Las audiencias aplicadas en la interfaz de usuario de informes [!DNL Target] no se transfieren al informe descargado. |
| Varias métricas | Los informes generados para su descarga como archivos .csv son incoherentes si la actividad utiliza más de una métrica. El informe descargable se genera solo en función de la configuración del informe y considera el mismo valor para cualquier otra métrica utilizada. La fuente de verdad es siempre el informe mostrado en la interfaz de usuario de [!DNL Target]. |

## Descargar un informe

Hay dos informes disponibles para descargar. Select es el que coincide con el análisis que desea realizar.

1. Haga clic en **[!UICONTROL Actividades]** y luego en una actividad de la lista. Para filtrar una larga lista de actividades, vea [Mostrar un informe](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Haga clic en la pestaña **[!UICONTROL Informes]**.
1. Haga clic en el icono **[!UICONTROL Descargar]** ( ![Icono de descarga](/help/main/assets/icons/Download.svg) ) y, a continuación, seleccione el tipo de informe que desea descargar para su análisis en [!DNL Excel] y otras herramientas:

   * [**[!UICONTROL Exportar informes a CSV]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL Exportar detalles del pedido a un archivo .csv]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![Menú de descarga](assets/download.png)

## [!UICONTROL Exportar informes a CSV] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

El informe **[!UICONTROL Métricas de éxito]** proporciona información sobre sus métricas de éxito, así como las siguientes métricas que no están disponibles en la interfaz de usuario de [!DNL Target]:

* Tiempo medio de conversión en horas, que muestra cuánto tiempo tarda el visitante promedio en alcanzar el punto de conversión.
* Suma de ingresos al cuadrado para cálculos de confianza estadística sin conexión.

Los datos se guardan hasta el final de la actividad.

>[!NOTE]
>
>El informe CSV solo incluye datos sin procesar. No incluye métricas calculadas como los ingresos por visitante, el alza o la confianza utilizada para las pruebas A/B. Para calcular estas métricas, descargue el archivo de Excel [!DNL Target] [Calculadora de confianza completa](/help/main/assets/complete_confidence_calculator.xlsx) e introduzca los valores de la actividad, o bien revise [cálculos estadísticos en pruebas A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## [!UICONTROL Exportar detalles del pedido a un archivo .csv] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

El informe **[!UICONTROL Detalles del pedido]** proporciona información sobre sus pedidos. Funciona solo si tienes órdenes. En la tabla siguiente se describe la información que contiene:

| Información | Detalles |
|--- |--- |
| Hora y fecha del pedido | La fecha y hora a la que se realizó el pedido. |
| Importe del pedido | Disponible si ha insertado un mbox Realizar pedido. |
| Indicador de pedido | Indica pedidos duplicados o extremos. Para ver las reglas que determinan cuándo se marca un pedido como extremo, vea [Excluir valores extremos](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values). |
| ID del producto | La longitud total de los ID de producto, concatenados con comas, no debe superar los 255 caracteres. De lo contrario, los ID no se mostrarán correctamente en el informe. Por ejemplo, si su pedido tiene productos con los ID &quot;aa, bb&quot;, la longitud total es &quot;aa,bb&quot; = 5. |
| Experiencia | En el informe **[!UICONTROL Detalles del pedido]** para las actividades de **[!UICONTROL Prueba A/B]**, **[!UICONTROL Segmentación de experiencias]** (XT) y **[!UICONTROL Prueba multivariable]** (MVT), la columna **[!UICONTROL Experiencia]** contiene la experiencia `localId`. Este es el valor que resulta de `$campaign.recipe.id` en los token de la oferta.Las actividades <br>**[!UICONTROL Automated Personalization &#x200B;]**(AP) no tienen una columna&#x200B;**[!UICONTROL &#x200B; Experience &#x200B;]**. La columna&#x200B;**[!UICONTROL &#x200B; Nombre de algoritmo &#x200B;]**&#x200B;se reemplazó con la terminología &quot;Control&quot; frente a &quot;Segmentación&quot;, como se muestra en otras partes de [!DNL Target].<br>**[!UICONTROL Las actividades de Recommendations]** no se vieron afectadas. |

>[!NOTE]
>
>* Los datos de informe de pedido incluyen cuatro semanas de datos para el entorno (grupo de hosts) predeterminado y dos semanas para todos los demás.
>* Las métricas de ingresos establecidas en **[!UICONTROL Aumentar recuento y mantener al usuario en la actividad]** registran los detalles de pedido solo para el primer pedido realizado por el mismo visitante. Todos los pedidos subsiguientes aumentan el recuento de conversión, pero no agregan ingresos a RPV, AOV o Sales y no se incluyen en el informe **[!UICONTROL Detalles del pedido]**.


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
