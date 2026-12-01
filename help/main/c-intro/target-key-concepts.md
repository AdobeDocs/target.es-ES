---
keywords: Información general y referencia;tipos de actividades;introducción
description: Conozca los fundamentos de Adobe Target. Este artículo le presenta Target, sus tipos de actividades y otras funciones.
title: ¿Cómo usar Target?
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
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1540'
ht-degree: 84%
---
# Conceptos clave de Target

Información acerca de conceptos clave que le ayudarán a comprender las características y capacidades de [!DNL Adobe Target].

## Actividades y pruebas {#section_BEA0A0C51A8847579B566060206DE7E8}

Una actividad determina las experiencias que puede recibir un visitante del sitio.

Por ejemplo, podría diseñar una actividad que pruebe dos páginas de aterrizaje diferentes: una que destaque información sobre calzado de verano para señora y otra que destaque ropa de verano más general. La actividad determina las condiciones que controlan cuándo aparece cada una de estas páginas de aterrizaje y las métricas que determinan qué página tiene mayor éxito. La actividad está configurada para comenzar y finalizar cuando se cumplen unas condiciones específicas. Estas condiciones pueden incluir el inicio y el final de la actividad entre fechas específicas o el inicio cuando se apruebe la actividad y el final cuando se desactive.

Planifique con cuidado al diseñar una actividad. Determine cuándo se inicia la actividad y cuánto dura. A continuación, enumere las ofertas y asigne un público destinatario a cada una de ellas.

Target incluye varios tipos de actividades. En la tabla siguiente se proporciona una descripción general de cada tipo de actividad con vínculos para ayudarle a obtener más información. Para ayudarle a elegir el mejor tipo de actividad según sus necesidades, hemos creado también la [Guía de actividades de Adobe Target](/help/main/c-activities/target-activities-guide.md).

| Tipo de actividad | Descripción |
|--- |--- |
| [Prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Las pruebas A/B comparan dos o más versiones del contenido del sitio web para ver cuál mejora más las conversiones durante un período de prueba previamente establecido.<br>**Nota:** Ahora puede incluir [recomendaciones dentro de las actividades de pruebas A/B](/help/main/c-recommendations/recommendations-as-an-offer.md). Para esta funcionalidad, es necesaria una [licencia de Target Premium](/help/main/c-intro/intro.md#premium). |
| [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Asignación automática identifica un ganador entre dos o más experiencias y le reasigna automáticamente más tráfico para aumentar las conversiones mientras la prueba sigue ejecutándose y aprendiendo.<br>**Nota:** Ahora puede incluir [recomendaciones dentro de actividades de asignación automática](/help/main/c-recommendations/recommendations-as-an-offer.md). Para esta funcionalidad, es necesaria una [licencia de Target Premium](/help/main/c-intro/intro.md#premium). |
| [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | Auto Target utiliza aprendizaje automático avanzado para identificar varias experiencias de alto nivel de rendimiento definidas por expertos en marketing. Las actividades de segmentación automática ofrecen a cada visitante la experiencia más adaptada en función de su perfil de cliente y del comportamiento de visitantes anteriores con perfiles similares, todo ello con el fin de personalizar el contenido y dirigir las conversiones.<br>**Nota:** Ahora puede incluir [recomendaciones dentro de las actividades de segmentación automática](/help/main/c-recommendations/recommendations-as-an-offer.md). Para esta funcionalidad, es necesaria una [licencia de Target Premium](/help/main/c-intro/intro.md#premium). |
| [Uso de datos de Analytics](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | Puede configurar una actividad para que use [!DNL Adobe Analytics] como fuente de informes. Para este tipo de actividad es necesario que vincule su cuenta de [!DNL Adobe Experience Cloud] con [!DNL Analytics] y [!DNL Target]. |
| [Prueba multivariable](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing (MVT o prueba multivariada) compara combinaciones de ofertas en elementos de una página para determinar qué combinación ofrece el mejor rendimiento para un público específico e identifica qué elemento tiene mayor impacto en el éxito de la actividad. |
| [Segmentación de experiencias](/help/main/c-activities/t-experience-target/experience-target.md) | Segmentación de experiencias (XT) ofrece contenido a una audiencia específica en función de un conjunto de reglas y criterios definidos por expertos en marketing.<br>**Nota:** Ahora puede incluir [recomendaciones dentro de actividades de segmentación de experiencias](/help/main/c-recommendations/recommendations-as-an-offer.md). Para esta funcionalidad, es necesaria una [licencia de Target Premium](/help/main/c-intro/intro.md#premium). |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | La Automated Personalization (AP) combina ofertas o mensajes, y utiliza aprendizaje automático avanzado para asignar diferentes variaciones a cada visitante en función de su perfil de cliente, con el fin de personalizar el contenido y dirigir las conversiones. |
| [Recommendations](/help/main/c-recommendations/recommendations.md)<br>![&#x200B; Target Premium](/help/main/assets/premium.png) | Una recomendación determina el modo en que se sugiere un producto a un usuario del sitio web según las actividades que este realice en el sitio.<br>Por ejemplo, puede que quiera animar a los usuarios que compran una mochila a que consideren la opción de comprar botas y bastones de senderismo. Podría crear una recomendación que muestre artículos que a menudo se compran juntos, empleando el algoritmo “Otras personas que compraron esto también compraron aquello”. O puede que quiera animar a los visitantes a pasar más tiempo en su sitio multimedia mediante la recomendación de un vídeo similar al que están viendo, empleando el algoritmo &quot;Otras personas que vieron esto vieron aquello&quot;.<br>**Nota:** Ahora puede incluir recomendaciones dentro de la prueba A/B (incluidas las actividades de Asignación automática y Segmentación automática) y las actividades de Segmentación de experiencias (XT). Consulte [Recomendaciones como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md). |

## Ubicaciones {#section_F18FBF1ED23340ED9F39C51971A4E874}

Una ubicación es básicamente una página de su sitio web. También puede hacer referencia a un lugar en una aplicación móvil, un correo electrónico o cualquier otro lugar donde ejecute una optimización.

Las ubicaciones son esenciales para las actividades y las experiencias. Puede decidir si las ubicaciones realizan una, ambas o ninguna de estas acciones:

* Mostrar e intercambiar contenido para los visitantes.
* Registrar el comportamiento de los visitantes.

En [!DNL Target Standard], una ubicación puede ser cualquier elemento de una página siempre que la página contenga una sola línea de código que habilite [!DNL Target] en la sección `<head>` de cada página que desee rastrear. Esta línea de código llama a las bibliotecas de JavaScript necesarias para recopilar información y ofrecer experiencias segmentadas para los visitantes de su sitio.

Las ubicaciones se combinan con audiencias para proporcionar un número casi inagotable de opciones de segmentación de información a sus clientes. Por ejemplo, si un visitante nunca ha estado antes en el sitio, puede mostrar un cupón de descuento para nuevos clientes. Del mismo modo, puede cambiarse la página para que muestre ofertas que estén más optimizadas para clientes que vuelven a visitar el sitio.

También puede usar ubicaciones para rastrear el recorrido de un visitante por el sitio web. También puede usar ubicaciones para rastrear si el visitante completa una métrica de éxito específica, como añadir un artículo al carro de compras o completar una compra.

## Experiencias y diseños de página {#section_B806FB752EC1470784755C1EB3D4AC70}

Una experiencia, a veces denominada fórmula, define el contenido que se muestra en su página, así como otros elementos de página, como los vínculos.

Una experiencia determina qué oferta se muestra en un lugar determinado cuando se cumplen las condiciones específicas de segmentación. Por ejemplo, la experiencia determina que, cuando un visitante vuelve a visitar el sitio web, aparecerá una oferta de envío en dos días en la parte superior de la página. La experiencia determina también que, cuando un visitante visita el sitio web por primera vez, aparece un 10 % de descuento en la misma ubicación.

Una experiencia está compuesta por ofertas, recursos de imagen y cualquier otro elemento HTML (como vínculos) que aparezca en la página para ayudar a dirigir al visitante al resultado que desea. [!DNL Target] combina ubicaciones, ofertas y experiencias para determinar qué contenido aparece en el sitio durante una prueba determinada.

Una experiencia también puede ser un diseño de página distinto. Por ejemplo, es posible que una experiencia tenga un conjunto de vínculos en la parte superior de la página, mientras que otra experiencia tenga vínculos diferentes o los mismos vínculos ordenados de manera distinta. Puede interesarle probar si una imagen proporciona más alza que otra, o si hay más probabilidades de que los visitantes hagan clic en un anuncio cerca de la parte superior de la página o en otra ubicación distinta.

[!DNL Target] optimiza las experiencias de cada uno de los visitantes en los puntos de contacto digital y prueba las distintas experiencias para determinar cuál tendrá más éxito. Si planifica meticulosamente la segmentación de las experiencias, tendrá la garantía de que los visitantes del sitio verán las ofertas más relevantes en las ubicaciones adecuadas de la página, lo que mejorará las probabilidades de que la visita tenga el resultado que desea.

## Ofertas {#section_973D4CC4CEB44711BBB9A21BF74B89E9}

Una oferta es el contenido que se muestra en las páginas web durante las campañas o las actividades.

Cuando realiza una prueba de sus páginas web, se mide el éxito de cada experiencia con diferentes ofertas en sus ubicaciones.

Una oferta puede contener distintos tipos de contenido, incluido:

* Imagen
* Texto
* HTML
* Vínculo
* Botón

Por ejemplo, una página web con dos ofertas podría mostrar cualquiera de las dos, en función de si el visitante ya ha estado en el sitio antes.

Una *experiencia* determina el contenido que se muestra cuando se cumplen unas condiciones determinadas.

## Públicos {#section_3F32DA46BDF947878DD79DBB97040D01}

Optimice el contenido segmentado de su sitio para los participantes de la actividad que cumplan determinados criterios.

Las audiencias definen el segmento de su actividad y se emplean siempre que la segmentación esté disponible.

Los públicos de [!DNL Target] conforman un conjunto definido de criterios de visitantes. Se pueden segmentar las ofertas para determinadas audiencias (o segmentos). Solo los visitantes que pertenezcan a esa audiencia verán la experiencia que esté segmentada para ellos.

Por ejemplo, puede segmentar una actividad para una audiencia formada por visitantes que usan un determinado navegador o sistema operativo.

O puede segmentar la actividad para los visitantes que procedan de una zona geográfica concreta o para los usuarios que accedan a la página desde un determinado motor de búsqueda.

Los públicos se pueden guardar para reutilizarlos en varias actividades o pueden crearse para una actividad específica.

| Tipo de audiencia | Descripción |
|--- |--- |
| Públicos reutilizables | Pueden seleccionarse públicos reutilizables para cualquier actividad. Si cambia una de estas audiencias, se cambia para todas las actividades que la usen. |
| Segmentos personalizados | Los segmentos personalizados (también conocidos como segmentos específicos de campaña) son lo que se utilizan en una campaña de Target Classic. Se crean como parte de la campaña y no se pueden reutilizar en otras campañas. |
| Audiencias compartidas | Los públicos se pueden compartir entre las distintas soluciones de [!DNL Adobe Experience Cloud]. Consulte [Públicos](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=es) para ver algunos ejemplos. |

Si desea obtener información sobre el modo en que el perfil del visitante realiza el seguimiento de la información sobre los visitantes de su página, consulte.[Perfiles de visitantes](/help/main/c-target/c-visitor-profile/visitor-profile.md#concept_5E53D1A6DF224D7BAE76F4AE390B9DA1).

## Vídeos de formación:

Los siguientes vídeos contienen más información sobre los conceptos mencionados en este artículo.

### Tipos de actividades (9:03) ![Distintivo de información general](/help/main/assets/overview.png)

En este vídeo se describen los tipos de actividades disponibles en [!DNL Target Standard/Premium].

* Describe los tipos de actividades incluidas en [!DNL Adobe Target]
* Seleccionar el tipo de actividad adecuado para lograr los objetivos
* Describir el flujo de trabajo guiado de tres pasos que sirve para todos los tipos de actividad

>[!VIDEO](https://video.tv.adobe.com/v/30103?captions=spa)

### Uso de audiencias en Adobe Target (6:21) ![Distintivo de información general](/help/main/assets/overview.png)

En este vídeo se describe cómo usar los públicos en [!DNL Target Standard/Premium].

* Explicar el término “público”
* Explicar las dos formas de usar audiencias para la optimización
* Buscar audiencias en la lista de audiencias
* Dirigir una actividad a una audiencia
* Usar audiencias para la creación pasiva de informes en una actividad

>[!VIDEO](https://video.tv.adobe.com/v/30132?captions=spa)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
