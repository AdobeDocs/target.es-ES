---
keywords: Recommendations;criterios de Recommendations;algoritmos de Recommendations;actividad de Recommendations;criterios;direccionamiento en Recommendations;recommendations
description: Obtenga información acerca de las actividades de Recommendations en Adobe [!DNL Target] que muestran automáticamente contenido que podría interesar a sus clientes en función de la actividad previa del usuario u otros algoritmos.
title: ¿Qué es [!DNL Target] Recommendations?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Recommendations
role: User
level: Beginner
exl-id: 0d986e17-bc99-4c08-a963-7f9a6619609a
TQID: 'https://experienceleague.adobe.com/gR3x6ABhdZNZ4lKvBHpJ-edRj7ZdCKBklMITXaLUhTA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 66%
---
# Introducción a Recommendations {#recommendations}

>[!BEGINSHADEBOX]

**En esta página:** Conozca qué hace [!DNL Adobe Target Recommendations], cómo funciona una recomendación y los términos utilizados en esta sección.

>[!ENDSHADEBOX]

Las actividades de [!DNL Adobe Target Recommendations] muestran automáticamente productos, servicios o contenido que podría interesar a sus visitantes en función de la actividad anterior del usuario, sus preferencias u otros criterios. [!DNL Recommendations] dirige a los visitantes a elementos relevantes que es posible que no conozcan de otra manera y proporciona contenido relevante en el momento y en el lugar adecuados.

>[!NOTE]
>
>Las actividades de [!DNL Recommendations] están disponibles como parte de la [solución Target Premium](/help/main/c-intro/intro.md#premium). No están disponibles en [!DNL Target Standard] sin una licencia de [!DNL Target Premium].
>
>Si tiene [!DNL Recommendations Classic], para obtener más información acerca de las dos soluciones, consulte [Recommendations Classic comparado con Recommendations Activities en Target Premium](/help/main/c-recommendations/c-recommendations-faq/recommendations-classic-versus-recommendations-activities-target-premium.md).

[!DNL Recommendations] optimiza y personaliza las sugerencias en tiempo real en varios canales, aplicaciones, páginas, mensajes de correo electrónico y otras opciones de envío para aumentar la participación y la conversión, al tiempo que reduce el esfuerzo de administración. Con [!DNL Recommendations], puede:

* Cree criterios sofisticados (reglas) para automatizar las recomendaciones.
* Muestre las recomendaciones automáticamente utilizando algunos fragmentos de código de JavaScript.
* Pruebe y optimice los criterios y los diseños que muestran las recomendaciones.
* Crear informes con los resultados de las actividades de Recommendations.

La siguiente ilustración muestra recomendaciones en una página web:

![imagen velocity_example](assets/velocity_example.png)

Una recomendación determina cómo se sugiere un producto a un visitante, según las actividades de dicho visitante en el sitio. Por ejemplo:

| Acción deseada | Recomendación |
|--- |--- |
| Anime a las personas que compran una mochila a que consideren la opción de comprar botas y bastones de senderismo. | Cree una recomendación que muestre artículos que a menudo se compran juntos, empleando el criterio “Otras personas que compraron esto también compraron aquello”. |
| Incremente el tiempo que pasan los visitantes en su sitio de contenido multimedia recomendando contenido multimedia parecido al que están viendo. | Cree una recomendación que sugiera otros vídeos, empleando el criterio “Otras personas que vieron esto también vieron aquello”. |
| Sugiera que los clientes que vieron información sobre planes de ahorro en su banco también lean información sobre cuentas de planes de pensiones. | Muestre otros productos que compraron otras personas después de ver un determinado producto, sin mostrar el primer producto en las recomendaciones, empleando el criterio “Otras personas que vieron esto también compraron”. |

Para obtener más información sobre estos y otros criterios de [!DNL Recommendations] consulte [Criterios](/help/main/c-recommendations/c-algorithms/algorithms.md).

## Términos

Antes de usar [!DNL Recommendations], familiarícese con los términos utilizados en esta sección. Estos términos se vuelven más claros a medida que configura sus actividades [!DNL Recommendations].

| Término | Definición |
| --- | --- |
| Actividad | Las actividades de [!DNL Target] le permiten personalizar el contenido para públicos específicos y probar los diseños de página. [!DNL Recommendations] es uno de los tipos de actividades disponibles en [!DNL Target]. Para obtener más información, consulte [Tipos de actividades de Target](/help/main/c-activities/target-activities-guide.md). |
| Entidades | Las entidades se refieren a los elementos que desea recomendar. Las entidades pueden ser productos, contenido (p. ej., artículos, presentaciones de diapositivas, imágenes, películas y programas de TV), ofertas de empleo, restaurantes, etcétera. Para obtener más información, consulte [Entidades](/help/main/c-recommendations/c-products/products.md). |
| Fuentes | Las fuentes se utilizan para obtener entidades importadas en [!DNL Recommendations]. Las entidades se pueden enviar con archivos CSV, el formato de fuente de Google Product Search y las clasificaciones de productos de Adobe Analytics. Para obtener más información, consulte [Fuentes](/help/main/c-recommendations/c-products/feeds.md). |
| Catálogo | Los catálogos hacen referencia a todo el conjunto de productos (entidades). El catálogo puede contener muchas colecciones, una forma de organizar los productos en bloques lógicos. |
| Colección | Las colecciones se refieren a un conjunto de artículos similares o relacionados, como una sola categoría de producto. Sin embargo, puede agrupar cualquier artículo en una categoría que tenga sentido para su negocio, como los productos de un determinado color o rango de precios, o los artículos que pueden resultar interesantes en una determinada área geográfica. Para obtener más información, consulte [Colecciones](/help/main/c-recommendations/c-products/collections.md). |
| Criterios | Los criterios son reglas que determinan qué productos se recomiendan en función de un conjunto predeterminado de comportamientos del visitante.<br>Algunos ejemplos de criterios son: <ul><li>Los usuarios que compraron esto, compraron aquello.</li><li>Los usuarios que vieron esto, vieron aquello.</li><li>Elementos con atributos similares.</li><li>Último artículo comprado</li><li>Categoría favorita</li></ul>  Para obtener más información, consulte [Criterios](/help/main/c-recommendations/c-algorithms/algorithms.md). |
| Diseños | Los diseños definen el aspecto de las recomendaciones en una actividad de [!DNL Recommendations], como una fila, columna, tabla o cuadrícula. La ilustración de la parte superior de este artículo muestra un diseño de 4 x 1. Para obtener más información, consulte [Crear un diseño](/help/main/c-recommendations/c-design-overview/create-design.md). |
| Ubicaciones | Las ubicaciones hacen referencia a un área de contenido específica de una página web, una aplicación móvil o un correo electrónico en la que ejecuta una actividad con fines de personalización y optimización. |
| Públicos | Las audiencias son grupos de participantes con características similares en una actividad a los se les muestra una actividad segmentada. Una audiencia es un grupo de personas con las mismas características, como un visitante nuevo, un visitante habitual o un visitante habitual de la zona oeste. La función Audiencia le permite segmentar contenido y experiencias diferentes hacia audiencias específicas para optimizar el marketing digital mostrando los mensajes adecuados para la persona adecuada y en el momento adecuado. Para obtener más información, consulte [Públicos](/help/main/c-target/target.md). |
| Recomendaciones como oferta | Una funcionalidad que le permite incluir recomendaciones dentro de la prueba A/B (incluidas Asignación automática y Segmentación automática) y las actividades de direccionamiento de experiencias (XT). Para obtener más información, consulte [Recomendaciones como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md). |

## Vídeo de aprendizaje: Tipos de actividades ![distintivo de Información general](/help/main/assets/overview.png)

En este vídeo se describen los tipos de actividades disponibles en [!DNL Target Standard/Premium]. [!DNL Recommendations] se discute a partir del minuto 7:20.

* Describe los tipos de actividades incluidas en [!DNL Adobe Target]
* Seleccionar el tipo de actividad adecuado para lograr los objetivos
* Describir el flujo de trabajo guiado de tres pasos que sirve para todos los tipos de actividad

>[!VIDEO](https://video.tv.adobe.com/v/30103?captions=spa)

<!--
## Adobe Target Basics Webinar: Introduction to Recommendations ![Tutorial badge](/help/main/assets/tutorial.png) {#intro-to-recs}

The *Introduction to Recommendations* webinar includes an in-depth exploration of how to leverage the value of [!DNL Adobe Target Recommendations]. Find out how this [!DNL Target] activity automatically displays products or content that might interest your customers by optimizing real-time suggestions based on previous visits. Further, dive into the [!DNL Target] UI for a step-by-step overview of how to build a [!DNL Recommendations] activity.

[Introduction to Recommendations](https://adobecustomersuccess.adobeconnect.com/p8gt31drhs3e/?OWASP_CSRFTOKEN=4bd6cac5d0806167ee0a5449ba93d6300548d09c922bcb751c38973897a5703a)
-->

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-recommendations.md}}
