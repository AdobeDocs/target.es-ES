---
keywords: Información general y referencia;tipos de actividades;introducción
description: Conozca los fundamentos de Adobe Target. Este artículo le presenta Target, sus tipos de actividades y otras funciones.
title: Conceptos clave de Target
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 20%
---

# Conceptos clave de Target {#target-key-concepts}

>[!BEGINSHADEBOX]

**En esta página:** Conozca los conceptos clave de [!DNL Adobe Target]: actividades, ubicaciones, experiencias, ofertas y audiencias.

>[!ENDSHADEBOX]

Estos conceptos son los componentes básicos de todas las pruebas y personalizaciones de [!DNL Adobe Target]. Comprender lo que describe cada uno facilita la planificación de las actividades y ver cómo funcionan juntas.

## Actividades y pruebas {#activities-and-tests}

Una actividad determina las experiencias que puede recibir un visitante del sitio.

Por ejemplo, una actividad puede probar dos páginas de aterrizaje: una que resalta los zapatos de verano de las mujeres y otra que resalta la ropa de verano más general. La actividad determina las condiciones que controlan cuándo aparece cada página y las métricas que determinan qué página tiene más éxito. La actividad se inicia y finaliza cuando se cumplen condiciones específicas, como fechas específicas o la aprobación de la actividad y su desactivación posterior.

Planifique con cuidado al diseñar una actividad. Determine cuándo se inicia la actividad y cuánto dura. A continuación, enumere las ofertas y asigne una audiencia objetivo a cada una de ellas.

### Tipos de actividades. {#activity-types}

[!DNL Target] incluye varios tipos de actividades. La siguiente tabla ofrece una descripción general de cada tipo, con vínculos para obtener más información. Para elegir el mejor tipo de actividad, el equipo [!DNL Target] también creó la [Guía de actividades de Adobe Target](/help/main/c-activities/target-activities-guide.md).

| Tipo de actividad | Descripción |
|---|---|
| [Prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Compara dos o más versiones del contenido del sitio web para ver qué versión mejora más las conversiones durante un período de prueba previamente especificado. |
| [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Identifica un ganador entre dos o más experiencias y le reasigna automáticamente más tráfico para aumentar las conversiones, mientras la prueba sigue ejecutándose y aprendiendo. |
| [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | Utiliza aprendizaje automático avanzado para identificar varias experiencias de alto rendimiento definidas por expertos en marketing. Las actividades de segmentación automática ofrecen a cada visitante la experiencia más adaptada, en función del perfil de cada cliente y del comportamiento de visitantes anteriores con perfiles similares, todo ello con el fin de personalizar el contenido y dirigir las conversiones. |
| [Uso de datos de Analytics](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | Configura una actividad para usar [!DNL Adobe Analytics] como origen de informes. Este tipo de actividad requiere que la cuenta [!DNL Adobe Experience Cloud] esté vinculada con [!DNL Analytics] y [!DNL Target]. |
| [Prueba multivariable](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing (MVT) compara combinaciones de ofertas de elementos en una página para determinar qué combinación ofrece el mejor rendimiento para una audiencia específica, además de identificar qué elemento afecta más al éxito de la actividad. |
| [Segmentación de experiencias](/help/main/c-activities/t-experience-target/experience-target.md) | Segmentación de experiencias (XT) ofrece contenido a una audiencia específica, en función de un conjunto de reglas y criterios definidos por expertos en marketing. |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization (AP) combina ofertas o mensajes, y utiliza aprendizaje automático avanzado para asignar diferentes variaciones a cada visitante, según el perfil del cliente, con el fin de personalizar el contenido y dirigir las conversiones. |
| [Recommendations](/help/main/c-recommendations/recommendations.md)<br>![&#x200B; Target Premium](/help/main/assets/premium.png) | Determina cómo se sugiere un producto a un visitante del sitio web, según las actividades de ese visitante en el sitio.<br>Por ejemplo, para animar a las personas que compran una mochila a que consideren la posibilidad de comprar botas y bastones de senderismo, una recomendación puede mostrar artículos que a menudo se compran juntos, utilizando el algoritmo &quot;Otras personas que compraron esto también compraron aquello&quot;. Para animar a los visitantes a pasar más tiempo en un sitio multimedia, una recomendación puede sugerir vídeos similares al que se está viendo, utilizando el algoritmo &quot;Otras personas que han visto esto también vieron aquello&quot;. |

>[!NOTE]
>
>Ahora, las recomendaciones se pueden incluir dentro de la prueba A/B (incluidas las actividades de asignación automática y segmentación automática) y las actividades de segmentación de experiencias. Consulte [Recomendaciones como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md). Esta funcionalidad requiere una [licencia de Target Premium](/help/main/c-intro/intro.md#premium).

## Ubicaciones {#locations}

Principalmente, una ubicación es una página de un sitio web. Una ubicación también puede ser un lugar en una aplicación móvil, un correo electrónico o cualquier otro lugar donde se ejecute una optimización.

Las ubicaciones son esenciales para las actividades y las experiencias. Cada ubicación puede realizar una, ambas o ninguna de las siguientes acciones:

* Mostrar e intercambiar contenido para los visitantes.
* Registrar el comportamiento de los visitantes.

En [!DNL Target Standard], una ubicación puede ser cualquier elemento de una página, siempre que cada página que se vaya a rastrear contenga una sola línea de código en la sección `<head>` que habilita [!DNL Target]. Esta línea de código llama a las bibliotecas de JavaScript necesarias para recopilar información y ofrecer experiencias segmentadas para los visitantes.

Al combinar ubicaciones con audiencias, se proporciona un número casi ilimitado de opciones para la información de segmentación. Por ejemplo, un visitante que nunca antes había estado en el sitio puede ver un cupón de descuento para nuevos clientes, mientras que la página puede mostrar ofertas más optimizadas para clientes que regresan a visitantes que ya han estado en el sitio anteriormente.

Las ubicaciones también pueden realizar un seguimiento del progreso de un visitante a través de un sitio web y si el visitante completa una métrica de éxito específica, como añadir un artículo al carro de compras o completar una compra.

## Experiencias y diseños de página {#experiences}

Una experiencia, a veces denominada fórmula, define el contenido que se muestra en una página y otros elementos de página, como los vínculos.

Una experiencia determina qué oferta se muestra en un lugar determinado cuando se cumplen las condiciones específicas de segmentación. Por ejemplo, una experiencia puede mostrar una oferta de envío de dos días en la parte superior de la página a un visitante de retorno y un descuento del 10 % en la misma ubicación a un visitante que acceda por primera vez.

Una experiencia consta de las ofertas, los recursos de imagen u otros elementos de HTML (como los vínculos) que aparecen en la página para dirigir al visitante hacia el resultado deseado. [!DNL Target] combina ubicaciones, ofertas y experiencias para determinar qué contenido se muestra en un sitio durante una prueba específica.

Una experiencia también puede ser un diseño de página distinto. Por ejemplo, una experiencia puede tener un conjunto de vínculos en la parte superior de la página, mientras que otra experiencia tiene vínculos diferentes o los mismos vínculos en un orden diferente. Una prueba también puede determinar si una imagen proporciona más elevación que otra o si es más probable que se haga clic en un anuncio cerca de la parte superior de una página o en una ubicación diferente.

[!DNL Target] optimiza las experiencias de cada visitante en los puntos de contacto digitales y prueba las diferentes experiencias para determinar cuál logra un mayor éxito. La segmentación cuidadosa de las experiencias garantiza que los visitantes del sitio vean las ofertas más relevantes en las ubicaciones correctas de la página, lo que mejora las probabilidades de que la visita tenga el resultado deseado.

## Ofertas {#offers}

Una oferta es el contenido que se muestra en las páginas web durante las campañas o actividades. Cuando se prueban páginas web, el éxito de cada experiencia se mide con diferentes ofertas en las ubicaciones.

Una oferta puede contener distintos tipos de contenido, incluido:

* Imagen
* Texto
* HTML
* Vínculo
* Botón

Por ejemplo, una página web puede mostrar cualquiera de las dos ofertas, en función de si el visitante ha estado en el sitio antes.

## Audiencias {#audiences}

Las audiencias definen el destinatario de una actividad y se utilizan en cualquier lugar donde esté disponible el direccionamiento. Optimizan el contenido segmentado para los visitantes de la actividad que cumplen unos criterios específicos.

Los públicos de [!DNL Target] conforman un conjunto definido de criterios de visitantes. Las ofertas se pueden dirigir a audiencias específicas (o segmentos) y solo los visitantes que pertenezcan a ellas verán la experiencia segmentada. Por ejemplo, una actividad puede dirigirse a una audiencia compuesta por visitantes que utilizan un explorador o sistema operativo en particular, visitantes de una región geográfica o personas que acceden a la página desde un motor de búsqueda determinado.

Los públicos se pueden guardar para reutilizarlos en varias actividades o pueden crearse para una actividad específica.

| Tipo de público | Descripción |
|---|---|
| Públicos reutilizables | Se puede seleccionar para cualquier actividad. Si cambia una de estas audiencias, se cambia para todas las actividades que la usen. |
| Segmentos personalizados | También se conocen como segmentos específicos de campañas. Específico de una campaña en Target Classic. Se crea como parte de la campaña y no se puede reutilizar en otras campañas. |
| Audiencias compartidas | Se puede compartir entre [!DNL Adobe Experience Cloud] soluciones. Consulte [Públicos](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=es) para ver algunos ejemplos. |

Para obtener información sobre cómo el perfil del visitante rastrea la información sobre los visitantes de un sitio, consulte [Perfiles de visitantes](/help/main/c-target/c-visitor-profile/visitor-profile.md).

## Vídeos de formación {#training-videos}

Los siguientes vídeos contienen más información sobre los conceptos mencionados en esta página.

+++ Tipos de actividades (9:03)

En este vídeo se describen los tipos de actividades disponibles en [!DNL Target Standard/Premium].

* Describe los tipos de actividades incluidas en [!DNL Adobe Target]
* Seleccionar el tipo de actividad adecuado para lograr los objetivos
* Describir el flujo de trabajo guiado de tres pasos que sirve para todos los tipos de actividad

>[!VIDEO](https://video.tv.adobe.com/v/30103?captions=spa)

+++

+++ Uso de audiencias en Adobe Target (6:21)

En este vídeo se describe cómo usar los públicos en [!DNL Target Standard/Premium].

* Explicar el término “público”
* Explicar las dos formas de usar audiencias para la optimización
* Buscar audiencias en la lista de audiencias
* Dirigir una actividad a una audiencia
* Usar audiencias para la creación pasiva de informes en una actividad

>[!VIDEO](https://video.tv.adobe.com/v/30132?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
