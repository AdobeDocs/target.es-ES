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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '1027'
ht-degree: 27%
---
# Introducción a [!UICONTROL Personalization Insights] informes

Hay disponibles dos informes especializados para los usuarios de las actividades [!UICONTROL Automated Personalization] (AP) y [!UICONTROL Segmentación automática] (AT): los informes [!UICONTROL Segmentos automatizados] y [!UICONTROL Atributos importantes].

## Consideraciones

Tenga en cuenta lo siguiente al usar [!UICONTROL Personalization Insights] informes:

* Las actividades de AP y AT están disponibles como parte de la [[!DNL Target Premium] solución](/help/main/c-intro/intro.md#premium). No se incluyen en [!DNL Target Standard] sin una licencia [!DNL Target Premium].

* Los informes de [!UICONTROL Personalization Insights] solo están disponibles para las actividades AP y AT que están configuradas de la siguiente manera:

  * Informes de [!DNL Target] > [!UICONTROL Conversión]

    Por ejemplo:

    ![Informes de Target > Conversión](/help/main/c-reports/assets/conversion.png)

  * Informes de [!DNL Analytics] > [!DNL Conversion]

    Por ejemplo:

    ![Informes analíticos > Conversión](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * Informes de [!DNL Analytics] > [!UICONTROL Usar una métrica de Analytics] > [!UICONTROL Maximizar tasa de conversión de visitas]

    Por ejemplo:

    ![Usar una métrica de Analytics > Maximizar tasa de conversión de visitas](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* Tampoco se admiten las actividades en las que el objetivo de optimización se cambió a la conversión de ingresos después de que la actividad ya estaba activa.

* Los informes de [!UICONTROL Personalization Insights] solo están disponibles si el [!UICONTROL Objetivo principal] está seleccionado en la lista desplegable [!UICONTROL Métrica del informe].

* Los informes de [!UICONTROL Personalization Insights] solo son compatibles con el [entorno predeterminado](/help/main/administrating-target/hosts.md).

* Los informes de [!UICONTROL Personalization Insights] se generan solamente para las actividades que están en estado [!UICONTROL Activo] y que han sido activadas y reciben tráfico durante al menos 15 días.

## Información general de informes de Personalization Insights {#section_B47CD4A50FEB43D587F9FACD9FFD6D9D}

El objetivo de los informes de [!UICONTROL Personalization Insights] es proporcionar más información sobre cómo los modelos de personalización de [!UICONTROL Target] detrás de tus actividades AP y AT personalizan el tráfico de visitantes. El [algoritmo de bosque aleatorio](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) es la base de los modelos de personalización [!DNL Target].

Dado que el objetivo de los informes de [!UICONTROL Personalization Insights] es comprender cómo decidieron los modelos de personalización de [!DNL Target] enviar el contenido a cada visitante, los informes de [!UICONTROL Personalization Insights] solo reflejan un subsegmento de todo el tráfico servido por su actividad de AP o AT. Específicamente, los dos informes reflejan todo el tráfico que utilizó el modelo de personalización. En otras palabras, los informes de [!UICONTROL Perspectivas de personalización] no tienen en cuenta ni el tráfico de control ni el tráfico servido por el modelo ganador general.

Hay disponibles dos informes de [!UICONTROL Personalization Insights]:

| Informe | Detalles |
|--- |--- |
| [!UICONTROL Segmentos automatizados] | Los distintos visitantes responden de forma diferente a las ofertas y experiencias de su actividad AP/AT. Este informe muestra cómo los distintos segmentos automatizados definidos por los modelos de personalización de [!DNL Target] respondieron a las ofertas y experiencias de la actividad. |
| [!UICONTROL Atributos importantes] | En las distintas actividades, distintos atributos son más o menos importantes para el modo en que el modelo decide realizar la personalización. Este informe muestra los atributos que más influyeron en el modelo y su importancia relativa. |

## Interpretación de atributos en Personalization Insights {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

En los informes de [!UICONTROL Perspectivas de personalización] se representan dos tipos de atributos que se utilizan en los modelos de AP y Segmentación automática:

* **Atributos recopilados automáticamente por Target:** [!DNL Target] utiliza un conjunto de datos base para crear sus algoritmos de personalización en actividades AP y AT que se reflejan en Personalization Insights. Consulte [Recopilación de datos para algoritmos Personalization de Target](/help/main/c-activities/t-automated-personalization/ap-data.md) para ver los tipos de datos, atributos de ejemplo y su convención de nomenclatura de [!UICONTROL Personalization Insights]. Tenga en cuenta que, aunque estos atributos se tienen en cuenta, los modelos de una actividad concreta podrían no utilizarlos todos en el modelo final.
* **Atributos pasados a Target:** Consulte [Carga de datos para los algoritmos de Personalization de Target](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).

[!DNL Target] proporciona muchas maneras de pasar datos adicionales a [!DNL Target] para enriquecer el conjunto de datos base utilizado para crear sus algoritmos de personalización en las actividades AP y AT:

| Tipo de datos | Descripción | Nomenclatura de los tipos de datos |
|--- |--- |--- |
| Atributos de perfil, incluidos los scripts de perfil, API de actualización de perfil y atributos de perfil en página | La información que haya decidido incluir en el perfil de usuario de Target.<br>Esta información podría provenir de los scripts de perfil, de la información cargada mediante la API de actualización de perfil o de los parámetros de perfil de mbox con el prefijo “perfil”. | `Custom - Profile - [parameter name]` |
| Parámetros de página (también denominados &quot;parámetros de mbox&quot;) | Pares de nombre/valor que se pasan directamente mediante código de página y que no se almacenan en el perfil del visitante para su uso futuro. | `Custom - Mbox Parameter - [parameter name]` |
| Atributos del cliente | Los atributos del cliente le permiten cargar datos de perfil del visitante a través del FTP a Experience Cloud. Una vez cargados, podrá sacar el máximo partido de los datos en Adobe Analytics y Adobe Target. | `Custom - Customer Attributes - [parameter name]` |
| Audiencias compartidas (Adobe Audience Manager o Adobe Analytics) | Audiencias creadas a través de Adobe Audience Manager o Adobe Analytics y compartidas con Target. | `Custom - Experience Cloud Segment - [segment name]` |
| Audiencias compartidas (Adobe Experience Platform/CDP en tiempo real) | Audiencias creadas mediante Adobe Experience Platform/Real-time CDP y compartidas con Target mediante Destinos. | `Custom - Adobe Experience Platform Segment - [segment name]` |
| Atributos compartidos (Adobe Experience Platform/CDP en tiempo real) | Atributos creados mediante Adobe Experience Platform/Real-time CDP y compartidos con Target mediante Destinos. Esta función se encuentra actualmente en Beta. | `Custom - Adobe Experience Platform Attribute - [attribute name]]` |
| Audiencias/segmentos de informes de actividad | Audiencias definidas en su actividad de AP o Segmentación automática durante la configuración en &quot;Objetivos y métricas&quot;. | `Custom - Reporting Segment - [segment name]` |

## Preguntas frecuentes

Lista de las preguntas más frecuentes sobre los informes de [!UICONTROL Automated Personalization] (AP) y [!UICONTROL Segmentación automática] [!UICONTROL Perspectivas].

### ¿Durante cuánto tiempo persisten los datos de los modelos [!UICONTROL Automated Personalization] (AP) y [!UICONTROL Segmentación automática]?

Los modelos [!UICONTROL Automated Personalization] (AP) y [!UICONTROL Segmentación automática] han recibido formación sobre el comportamiento de la actividad de los últimos 45 días (perfiles de usuario, eventos de impresión y eventos de conversión).

Los modelos [!UICONTROL Automated Personalization] (AP) y [!UICONTROL Segmentación automática] conservan el comportamiento del usuario, los registros de entrenamiento y los datos de decisión del modelo durante 90 días para producir informes de [!UICONTROL Insights]. Después de 90 días, los registros de formación y las decisiones de modelo se descartan. Los modelos [!UICONTROL Automated Personalization] (AP) y [!UICONTROL Segmentación automática] también conservan los datos agregados de impresiones y conversiones de nivel de oferta/experiencia con fines de creación de informes durante dos años. Estos datos son solo datos de nivel agregado y no contienen datos de perfil de nivel individual.

## Vídeo de formación: Uso de los informes de Personalization Insights ![Distintivo de tutorial](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/328108?captions=spa)

Para obtener más información, consulte [Uso de los informes de Personalization Insights en Adobe Target](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html).

## Blogs de Adobe

* Parte 1: [Sacar el misterio de la magia del Personalization impulsado por IA](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* Parte 2: [Un vistazo detrás de la cortina de IA para Personalization en Adobe Target](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* Parte 3: [MAGIX — la solución al problema de la caja negra del Personalization impulsado por IA](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
