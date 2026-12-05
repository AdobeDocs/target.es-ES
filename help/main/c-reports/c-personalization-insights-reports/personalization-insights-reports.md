---
keywords: Segmentación;informes de AP;informes de personalización automatizada;segmentación automática;informe de segmentación automática;informes de segmentación automática;personalización;perspectivas;segmentos automatizados;faq;preguntas más frecuentes;atributos importantes
description: 'Aprenda a utilizar los informes especializados para las actividades de Automated Personalization (AP) y Segmentación automática (AT): Segmentos automatizados y Atributos importantes.'
title: ¿Cómo utilizo los informes de Personalization Insights?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 19%
---

# Introducción a [!UICONTROL Personalization Insights] informes {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**En esta página:** Descubra qué muestran los informes de **[!UICONTROL Personalization Insights]**, cuándo están disponibles, cómo acceder a ellos y cómo interpretar los atributos que muestran.

>[!ENDSHADEBOX]

Hay disponibles dos informes especializados para los usuarios de las actividades **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Segmentación automática]** (AT): el informe [**[!UICONTROL Segmentos automatizados &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) y el informe [**[!UICONTROL Atributos importantes]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Juntos, proporcionan más información sobre cómo los modelos de personalización de [!DNL Target] detrás de las actividades AP y AT personalizan el tráfico de visitantes. El [algoritmo de bosque aleatorio](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) es la base de estos modelos.

Hay disponibles dos informes de **[!UICONTROL Personalization Insights]**:

| Informe | Detalles |
|--- |--- |
| **[!UICONTROL Segmentos automatizados]** | Los distintos visitantes responden de forma diferente a las ofertas y experiencias de su actividad de AP o AT. Este informe muestra cómo los distintos segmentos automatizados definidos por los modelos de personalización de [!DNL Target] respondieron a las ofertas y experiencias de la actividad. |
| **[!UICONTROL Atributos importantes]** | En las distintas actividades, distintos atributos son más o menos importantes para el modo en que el modelo decide realizar la personalización. Este informe muestra los atributos que más influyeron en el modelo y su importancia relativa. |

Los informes explican cómo los modelos de personalización de [!DNL Target] decidieron enviar a qué visitante qué fragmento de contenido. Por este motivo, solo reflejan un subsegmento de todo el tráfico servido por su actividad de AP o AT: el tráfico que utilizó el modelo de personalización. Los informes no tienen en cuenta el tráfico de control ni el tráfico servido por el modelo ganador general.

## Consideraciones

Tenga en cuenta lo siguiente al usar **[!UICONTROL Personalization Insights]** informes:

* Las actividades de AP y AT están disponibles como parte de la [[!DNL Target Premium] solución](/help/main/c-intro/intro.md#premium). No se incluyen en [!DNL Target Standard] sin una licencia [!DNL Target Premium].

* Los informes de **[!UICONTROL Personalization Insights]** solo están disponibles para las actividades AP y AT que están configuradas de la siguiente manera:

  * Informes de [!DNL Target] > **[!UICONTROL Conversión]**

    Por ejemplo:

    ![Informes de Target > Conversión](/help/main/c-reports/assets/conversion.png)

  * Informes de [!DNL Analytics] > [!DNL Conversion]

    Por ejemplo:

    ![Informes analíticos > Conversión](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * Informes de [!DNL Analytics] > **[!UICONTROL Usar una métrica de Analytics]** > **[!UICONTROL Maximizar tasa de conversión de visitas]**

    Por ejemplo:

    ![Usar una métrica de Analytics > Maximizar tasa de conversión de visitas](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* Tampoco se admiten las actividades en las que el objetivo de optimización se cambió a la conversión de ingresos después de que la actividad ya estaba activa.

* Los informes de **[!UICONTROL Personalization Insights]** solo están disponibles si el **[!UICONTROL Objetivo principal]** está seleccionado en la lista desplegable **[!UICONTROL Métrica del informe]**.

* Los informes de **[!UICONTROL Personalization Insights]** solo son compatibles con el [entorno predeterminado](/help/main/administrating-target/hosts.md).

* Los informes de **[!UICONTROL Personalization Insights]** se generan solamente para las actividades que están en estado **[!UICONTROL Activo]** y que han sido activadas y reciben tráfico durante al menos 15 días.

## Acceso a los informes {#access-the-reports}

Ambos informes están disponibles en la ficha **[!UICONTROL Informes]** de la actividad, 15 días después de que se active la actividad.

1. Haga clic en **[!UICONTROL Actividades]** y luego haga clic en la actividad [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) o [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) que quiera de la lista.

   Para filtrar una larga lista de actividades, vea [Mostrar un informe](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

1. Haga clic en **[!UICONTROL Informes]**.

   ![Informes de Target > Conversión](/help/main/c-reports/assets/personalize_report.png)

1. Se muestra el informe [Resumen de Automated Personalization](/help/main/c-reports/personalization-reports/reports-ap.md) o [Resumen de segmentación automática](/help/main/c-reports/personalization-reports/auto-target-summary-report.md), que proporciona información sobre el rendimiento de sus actividades, representadas por el primer icono de pantalla. Los dos iconos adicionales representan los dos informes de **[!UICONTROL Personalization Insights]**: **[!UICONTROL Segmentos automatizados]** ( ![Informe de segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) y **[!UICONTROL Atributos importantes]** ( ![Icono de Atributos importantes](/help/main/assets/icons/ViewList.svg) ). **[!UICONTROL Segmentación automática]** tiene un icono de gráfico adicional para la vista gráfica del informe **[!UICONTROL Resumen]**.

   >[!IMPORTANT]
   >
   >Los informes de **[!UICONTROL Personalization Insights]** no estarán disponibles hasta al menos 15 días después de que haya activado su actividad. Durante este periodo inicial, no puede acceder a los informes ni hacer clic en sus iconos. Transcurridos 15 días, los informes estarán disponibles, suponiendo que haya suficiente tráfico personalizado en la actividad.

   ![Informes de Target > Conversión](/help/main/c-reports/assets/personalize_report_2.png)

1. Transcurridos 15 días a partir de la activación de la actividad, haga clic en el icono del informe que desee ver.

1. Seleccione el intervalo de fechas deseado.

   A diferencia del informe **[!UICONTROL Resumen]** (informes de rendimiento), **[!UICONTROL Personalization Insights]** solo está disponible para intervalos de fechas fijos, a los que puede acceder desde la lista desplegable **[!UICONTROL Intervalo de fechas preestablecido]**. Estos intervalos de fechas fijos permiten que **[!UICONTROL Perspectivas de personalización]** utilice un intervalo de datos lo bastante grande como para reducir la probabilidad de que se obtengan perspectivas a partir de un patrón de actividad breve.

   Puede elegir dos configuraciones para el intervalo de fechas: **Fecha de finalización** y **Duración**. La fecha de **Inicio** aparece atenuada porque cambia automáticamente según las selecciones para la fecha de finalización y la duración.

1. Revise los datos del informe.

1. (Opcional) Haga clic en el icono **[!UICONTROL Descargar]** (![Icono de descarga](/help/main/assets/icons/Download.svg) ) para [descargar el informe en formato CSV](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar) para su análisis en Excel y otras herramientas.

   El informe de la interfaz de usuario contiene información seleccionada, mientras que la descarga de CSV contiene detalles adicionales. Los detalles de cada informe se describen en su propia página.

## Interpretar atributos en [!UICONTROL Personalization Insights] {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

Hay dos tipos de atributos representados en los informes de **[!UICONTROL Personalization Insights]** que se usan en los modelos AP o AT:

* **Atributos recopilados automáticamente por Target:** [!DNL Target] usa un conjunto de datos base para crear sus algoritmos de personalización en actividades AP y AT que se reflejan en **[!UICONTROL Personalization Insights]**. Consulte [Recopilación de datos para algoritmos Personalization de Target](/help/main/c-activities/t-automated-personalization/ap-data.md) para ver los tipos de datos, atributos de ejemplo y su convención de nomenclatura de **[!UICONTROL Personalization Insights]**. Aunque estos atributos se tienen en cuenta, es posible que los modelos de una actividad individual no los utilicen todos en el modelo final.
* **Atributos pasados a Target:** Consulte [Carga de datos para los algoritmos de Personalization de Target](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).

[!DNL Target] proporciona muchas maneras de pasar datos adicionales para enriquecer el conjunto de datos base utilizado para crear sus algoritmos de personalización en actividades AP y AT:

| Tipo de datos | Descripción | Nomenclatura de los tipos de datos |
|--- |--- |--- |
| Atributos de perfil, incluidos los scripts de perfil, API de actualización de perfil y atributos de perfil en página | Cualquier información que haya decidido incluir en el perfil de usuario [!DNL Target].<br>Esta información podría provenir de los scripts de perfil, de la información cargada mediante la API de actualización de perfil o de los parámetros de perfil de mbox con el prefijo “perfil”. | `Custom - Profile - [parameter name]` |
| Parámetros de página (también denominados &quot;parámetros de mbox&quot;) | Pares de nombre/valor que se pasan directamente mediante código de página y que no se almacenan en el perfil del visitante para su uso futuro. | `Custom - Mbox Parameter - [parameter name]` |
| Atributos del cliente | Los atributos del cliente le permiten cargar datos de perfil del visitante a través del FTP a Experience Cloud. Una vez cargados, puede usar los datos en [!DNL Adobe Analytics] y [!DNL Adobe Target]. | `Custom - Customer Attributes - [parameter name]` |
| Audiencias compartidas ([!DNL Adobe Audience Manager] o [!DNL Adobe Analytics]) | Audiencias creadas mediante [!DNL Adobe Audience Manager] o [!DNL Adobe Analytics] y compartidas con [!DNL Target]. | `Custom - Experience Cloud Segment - [segment name]` |
| Audiencias compartidas ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Audiencias creadas mediante [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] y compartidas con [!DNL Target] a través de Destinos. | `Custom - Adobe Experience Platform Segment - [segment name]` |
| Atributos compartidos ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Atributos creados mediante [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] y compartidos con [!DNL Target] mediante Destinos. Esta función se encuentra actualmente en Beta. | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| Audiencias y segmentos de informes en la actividad | Audiencias definidas en su actividad de AP o AT durante la configuración en &quot;Objetivos y métricas&quot;. | `Custom - Reporting Segment - [segment name]` |

## Preguntas más frecuentes

Las siguientes preguntas se aplican a ambos informes de **[!UICONTROL Personalization Insights]**.

+++ ¿Por qué los informes de Personalization Insights aún no están disponibles para mi actividad?

Existen varias razones por las que los informes de **[!UICONTROL Personalization Insights]** podrían no estar aún disponibles para su actividad:

* Han transcurrido menos de 15 días desde que activó la actividad.
* La actividad no tuvo suficiente tráfico durante el periodo de tiempo especificado. Transcurridos 15 días, los informes estarán disponibles si hay [tráfico personalizado suficiente](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB) en su actividad para crear los modelos de personalización.
* Su actividad tiene un objetivo de optimización de ingresos. En este momento, **[!UICONTROL Perspectivas de personalización]** solo está disponible para actividades de optimización de la conversión. Adobe añadirá compatibilidad para las actividades de objetivos de optimización de ingresos en una versión futura.

+++

+++ ¿Qué es un atributo?

Un atributo es información sobre un visitante o sobre su visita específica que los algoritmos de personalización utilizan para aprender a personalizar el tráfico. Por ejemplo, un atributo puede ser el tipo de explorador, la ubicación o la hora del día de la visita.

Para obtener más información sobre qué atributos utiliza [!DNL Target] en sus modelos de personalización, consulte [Recopilación de datos para algoritmos de personalización de Target](/help/main/c-activities/t-automated-personalization/ap-data.md). Para obtener más información sobre cómo cargar nuevos atributos en [!DNL Target] para usarlos en sus modelos de personalización, vea [Métodos para obtener datos en Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=es){target=_blank}.

+++

+++ ¿La información que aparece en los informes es la misma que la que aparece en la descarga CSV?

No, el informe Interfaz de usuario contiene información seleccionada. La descarga de CSV contiene detalles adicionales. La descarga del informe **[!UICONTROL Segmentos automatizados]** incluye segmentos automatizados adicionales que se suman a los ya incluidos en la interfaz de usuario, así como información sobre el comportamiento de dichos segmentos ante sus ofertas o experiencias. La descarga del informe **[!UICONTROL Atributos importantes]** incluye los 100 atributos de visitantes principales y su importancia relativa, mientras que la interfaz de usuario solo incluye los 10 atributos de visitantes principales.

+++

+++ ¿Puedo ver Personalization Insights para un intervalo de fechas personalizado?

No. Los informes de **[!UICONTROL Personalization Insights]** (tanto **[!UICONTROL Segmentos automatizados]** como **[!UICONTROL Atributos importantes]**) solo están disponibles para intervalos de fechas fijos. Estos intervalos de fechas fijos permiten que **[!UICONTROL Perspectivas de personalización]** utilice un intervalo de datos lo bastante grande como para reducir la probabilidad de que se obtengan perspectivas a partir de un patrón de actividad breve. Puede seleccionar estas duraciones para cualquier fecha de finalización cuando haya suficientes datos en la actividad para satisfacer la duración.

+++

+++ ¿Cómo se crea Personalization Insights?

**[!UICONTROL Perspectivas de personalización]** se crea empleando una técnica de Adobe con patente en trámite llamada MAGIX (Model Agnostic Globally Interpretable Explanations). Puede obtener más información sobre MAGIX en el artículo publicado por el equipo de investigación de Adobe en el [sitio web de arXiv.org](https://arxiv.org/abs/1706.07160).

+++

+++ ¿Por qué las ofertas o experiencias con una tasa de conversión menor reciben más tráfico para un determinado segmento automatizado?

Existen varias causas potenciales para que una oferta o experiencia con una tasa de conversión menor pueda tener más visitas dentro de un segmento automatizado:

* Hay un número de vistas pequeño para algunas o para todas las ofertas o experiencias en un segmento automatizado concreto.
* Actividades de menor volumen en las que determinadas ofertas o experiencias no tienen modelos creados.
* Actividades de menor volumen en las que los modelos se crearon antes para algunas ofertas o experiencias. Por ejemplo, supongamos que se creó un modelo adicional el día 22 y que está viendo los datos de los días 10 al 24.
* Las reglas de segmentación de una oferta específica limitan a los visitantes que pueden ver cada oferta o experiencia.
* No existen intervalos de confianza en los informes de perspectivas. Sin embargo, si las tasas de conversión son lo suficientemente cercanas, el modelo podría servir tráfico para que sea más alto en la cantidad de punto, pero no son números estadísticamente diferentes.

Cada individuo se sirve en función de su perfil total. Sin embargo, los informes de **[!UICONTROL Personalization Insights]** generalizan este comportamiento para que sea más interpretable por un ser humano. Como resultado, los segmentos no se excluyen mutuamente, lo que puede dar lugar a segmentos individuales que muestren este tipo de comportamiento, ya que la misma persona puede aparecer en varios segmentos.

+++

+++ ¿Cómo puedo utilizar la información de Personalization Insights?

* Descubra nuevas audiencias a las que dirigirse: si ve un segmento automatizado concreto que funciona bien, puede considerar la posibilidad de crear una audiencia para poder reutilizar ese segmento en otros informes.
* Pruebe su hipótesis sobre qué tipo de visitantes responden a cuál de sus experiencias.
* Indique en insight qué contenido funcionó para qué tipo de visitantes: qué ofertas fueron responsables del alza entre qué visitantes.
* Identifique el contenido de bajo rendimiento.
* Averigüe qué atributos resultaron más importantes para el aprendizaje del modelo.
* Vea qué atributos se utilizan en los modelos de personalización y qué importancia tienen.
* Identifique oportunidades de puntos de datos adicionales que pueda pasar a [!DNL Target] para informar aún más sobre su personalización.

+++

+++ ¿Durante cuánto tiempo persisten los datos de los modelos de Automated Personalization (AP) y Segmentación automática?

Los modelos **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Segmentación automática]** han recibido formación sobre el comportamiento de la actividad de los últimos 45 días (perfiles de usuario, eventos de impresión y eventos de conversión).

Los modelos de AP y AT conservan el comportamiento del usuario, los registros de formación y los datos de decisión de modelos durante 90 días para producir informes de **[!UICONTROL Insights]**. Después de 90 días, los registros de formación y las decisiones de modelo se descartan. Los modelos de AP y AT también conservan los datos agregados de experiencia y de impresión y conversión a nivel de oferta para fines de creación de informes durante dos años. Estos datos son solo datos de nivel agregado y no contienen datos de perfil de nivel individual.

+++

## Vídeo de formación: Uso de los informes de Personalization Insights ![Distintivo de tutorial](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/328108?captions=spa)

Para obtener más información, consulte [Uso de los informes de Personalization Insights en Adobe Target](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html).

## Blogs de Adobe

* Parte 1: [Sacar el misterio de la magia del Personalization impulsado por IA](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* Parte 2: [Un vistazo detrás de la cortina de IA para Personalization en Adobe Target](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* Parte 3: [MAGIX — la solución al problema de la caja negra del Personalization impulsado por IA](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
