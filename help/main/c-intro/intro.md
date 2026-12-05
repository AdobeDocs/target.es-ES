---
keywords: Target Standard;Recommendations;Target Premium;Automated Personalization;segmentación automática;permisos;qué es Adobe Target;
description: Conozca los conceptos básicos de Adobe [!DNL Target] Standard y Adobe [!DNL Target] Premium. [!DNL Target] Premium incluye funciones avanzadas que no están disponibles en el producto estándar.
landing-page-description: Personalice la experiencia de sus clientes para maximizar los ingresos en sus sitios web y móviles, aplicaciones, medios sociales y otros canales digitales.
short-description: Personalice la experiencia de sus clientes para maximizar los ingresos en sus sitios web y móviles, aplicaciones, medios sociales y otros canales digitales.
title: ¿Qué es Target?
feature: Overview
role: User, Leader
level: Beginner
exl-id: 0e729c71-618b-4ab8-93a3-d37e73ec2740
TQID: 'https://experienceleague.adobe.com/Mr8fwY1FNfJShSezC50YX1QeBagmuovUySsQUO8jPqo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1635'
ht-degree: 47%
---
# Introducción a [!DNL Target] {#intro-target}

>[!BEGINSHADEBOX]

**En esta página:** Descubra qué es [!DNL Adobe Target], en qué se diferencian [!DNL Target Standard] y [!DNL Target Premium], y dónde encontrar el kit de bienvenida y los recursos de formación.

>[!ENDSHADEBOX]


>[!CONTEXTUALHELP]
>id="target_sample_size_ab_daily_traffic"
>title="Tráfico diario"
>abstract="Cuántos usuarios entran en el experimento cada día. Si no conoce su tráfico diario, elija “Volumen de tráfico” más arriba y la calculadora lo resolverá usando sus otras entradas."

>[!CONTEXTUALHELP]
>id="target_sample_size_setup"
>title="Configurar la prueba"
>abstract="Estos campos definen la prueba A/B, lo que espera ver y el nivel de confianza que necesita en el resultado. El campo vinculado a lo seleccionado anteriormente se resolverá automáticamente. Rellene el resto con los valores esperados."

>[!CONTEXTUALHELP]
>id="target_sample_size_number_experiences"
>title="Número de experiencias"
>abstract="Número de variantes del experimento, incluido el control. Una prueba A/B consta de dos ramas. Cinco variantes más un control equivale a 6. Más ramas requieren proporcionalmente más tráfico para mantener el poder estadístico."

>[!CONTEXTUALHELP]
>id="target_sample_size_duration"
>title="Duración de la prueba A/B"
>abstract="Cuántos días durará el experimento. Las duraciones más largas le dan al experimento más tiempo para recopilar datos, lo que le permite detectar de forma fiable efectos más pequeños. Las duraciones más cortas necesitan efectos más grandes o más tráfico diario para alcanzar un resultado fiable."

>[!CONTEXTUALHELP]
>id="target_sample_size_minimum_detectable_effect"
>title="Efecto mínimo detectable"
>abstract="La mejora más pequeña que vale la pena detectar, el cambio mínimo en la métrica con el que actuaría. Es el tamaño del alza en puntos porcentuales, no el cambio porcentual en relación con la línea de base. Por ejemplo, si la línea de base es del 5 % y un alza de 1 punto porcentual es importante, escriba 1."

>[!CONTEXTUALHELP]
>id="target_sample_size_expected_improvement"
>title="Mejora prevista"
>abstract="La mejora que espera que produzca el experimento."

>[!CONTEXTUALHELP]
>id="target_sample_size_variance"
>title="Varianza"
>abstract="La dispersión de los valores de la métrica, no su promedio. Una métrica como una tasa de clics (principalmente 0 y 1) tiene una varianza baja. Una métrica como los ingresos por usuario (con unos pocos usuarios que gastan mucho y muchos que gastan poco) puede tener una varianza mucho mayor. Si no lo tiene claro, deje el valor predeterminado de 1."

>[!CONTEXTUALHELP]
>id="target_sample_size_confidence_level"
>title="Nivel de confianza"
>abstract="El nivel de seguridad que necesita para confirmar que un resultado no es solo una casualidad aleatoria antes de considerarlo real, es decir, el umbral para la relevancia estadística. Un nivel de confianza del 95 % significa que hay como máximo un 5 % de probabilidades de obtener un falso positivo. Los valores más altos reducen los falsos positivos, pero requieren más datos."

>[!CONTEXTUALHELP]
>id="target_sample_size_statistical_power"
>title="Potencia estadística"
>abstract="La probabilidad de detectar un efecto si realmente existe; la sensibilidad del experimento. Un 80 % de potencia significa que hay un 80 % de probabilidad de detectar un efecto real. Una mayor potencia reduce los falsos negativos, pero requiere más tráfico o un tiempo de ejecución más largo."

>[!CONTEXTUALHELP]
>id="target_sample_size_traffic_mode"
>title="Modo de tráfico"
>abstract="Cómo entran los usuarios en el experimento. Continuo: los usuarios entran diariamente durante el experimento. El tráfico cambia automáticamente hacia variantes con mejor rendimiento a medida que llegan los resultados."

>[!CONTEXTUALHELP]
>id="target_sample_size_metric_type"
>title="Tipo de métrica"
>abstract="Qué tipo de métrica está midiendo. Porcentaje: utilice esta opción para resultados binarios como clics o conversiones, donde cada usuario hace o no algo. Número: utilice esta opción para métricas como ingresos o visitas de página, donde el valor puede variar considerablemente de un usuario a otro."

>[!CONTEXTUALHELP]
>id="target_sample_size_auto_daily_traffic"
>title="Tráfico diario"
>abstract="Cuántos usuarios entran en el experimento cada día. Se utiliza para experimentos continuos que se ejecutan durante varios días, con el tráfico desplazándose automáticamente hacia variantes de mejor rendimiento a medida que llegan los resultados."

>[!CONTEXTUALHELP]
>id="target_sample_size_baseline_metric_rate"
>title="Tasa de métrica de la línea base"
>abstract="Su rendimiento actual antes de que comience el experimento; el promedio de la rama de control. Siempre es obligatorio. En el caso de las métricas de porcentaje, se introduce como porcentaje: si el 5 % de los visitantes hace clic en Comprar hoy, introduzca un 5. Para las métricas de recuento, introduzca el valor decimal sin procesar."


[!DNL Adobe Target], parte de [!DNL Adobe Experience Cloud], proporciona herramientas para personalizar las experiencias de los clientes en sitios web, sitios móviles, aplicaciones, medios sociales y otros canales digitales. [!DNL Target] ayuda a maximizar los ingresos y se puede otorgar licencia a [!DNL Target Standard] o [!DNL Target Premium].

El diagrama siguiente resume las características de las dos licencias:

![Información general sobre Adobe Target: las características de Target Standard y Target Premium](/help/main/c-intro/assets/target-overview.png)

## [!UICONTROL Target Standard] {#section_ACD5EFF17AAB4E979CBEFA0145CCD905}

[!DNL Target Standard] es el cliente de [!DNL Adobe Target]. Permite la creación y administración visual de pruebas A/B y actividades de segmentación basadas en reglas. [!DNL Target] admite la inserción de código personalizado dentro y fuera del flujo de trabajo de [**[!UICONTROL Compositor de experiencias visuales]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC). [!DNL Target Standard] ofrece una estrategia de implementación simplificada para sus propiedades digitales, con una sola línea de código en cada página que administra toda la comunicación entre su sitio y [!DNL Target].

Las prácticas recomendadas del sector están integradas en [!DNL Target Standard], por lo que son adecuadas tanto para usuarios nuevos como experimentados. Puede compartir datos y resultados y colaborar con los integrantes del equipo mediante [!DNL Adobe Experience Cloud].

## [!DNL Target Premium] {#premium}

[!BADGE Premium]{type=Positive}

[!DNL Target Premium] es una oferta avanzada que requiere una licencia para agregar características avanzadas a [!DNL Target Standard]. Todos los [!DNL Target Premium] artículos de las guías de [!DNL Target] incluyen el distintivo **[!UICONTROL Premium]** en la parte superior de cada página o en línea cerca del texto afectado. El distintivo **[!UICONTROL Premium]** se puede seleccionar y contiene vínculos a esta sección.

[!DNL Target Premium] incluye las siguientes características:

| Función | Detalles |
|--- |--- |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) (AP) | Utiliza algoritmos avanzados de aprendizaje automático para ofrecer experiencias personalizadas y mejorar las tasas de conversión para interacciones digitales. La API registra la actividad de los visitantes y crea perfiles para dirigir el contenido a visitantes similares. Rastrea las respuestas al contenido de individuos y poblaciones, y utiliza el modelado para segmentar automáticamente a cada visitante en función de todo lo que se sepa sobre ellos. La API está completamente automatizada y aprende continuamente con un análisis humano mínimo. Crea modelos que determinan qué productos es probable que interesen a un visitante, y recopila y almacena información en perfiles de visitantes. Varios algoritmos garantizan el mejor modelo para su sistema. |
| [**[!UICONTROL Segmentación automática]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Utiliza aprendizaje automático avanzado para identificar experiencias de alto rendimiento definidas por expertos en marketing. A continuación, ofrece la experiencia más adaptada a cada visitante, en función de los perfiles de clientes individuales y del comportamiento de visitantes anteriores con perfiles similares. **[!UICONTROL Segmentación automática]** ayuda a personalizar el contenido y fomenta las conversiones. |
| [**[!UICONTROL Recommendations]**](/help/main/c-recommendations/recommendations.md) | Actividades que muestran automáticamente productos o contenido que podría interesar a sus clientes, en función de la actividad previa del usuario. **[!UICONTROL Recommendations]** le ayuda a dirigir a los clientes hacia artículos relevantes que es posible que no conozcan de otra manera. Ver [ejemplos de recomendaciones](#recommendations-examples). |
| [**[!UICONTROL Recomendaciones como oferta]**](/help/main/c-recommendations/recommendations-as-an-offer.md) | Le permite incluir recomendaciones dentro de las actividades de **[!UICONTROL Prueba A/B]**, **[!UICONTROL Asignación automática]**, **[!UICONTROL Segmentación automática]** y **[!UICONTROL Segmentación de experiencias]** (XT). Consulte [Recomendaciones como oferta](#recommendations-as-an-offer). |
| [**[!UICONTROL Permisos de usuario de Enterprise]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) | Permite crear diferentes proyectos y asignar diferentes permisos a un único usuario para cada proyecto. Consulte [Permisos de usuario de Enterprise](#enterprise-user-permissions). |

### Ejemplos de Recommendations {#recommendations-examples}

Una recomendación determina cómo se sugiere un producto a un cliente, según las actividades de ese cliente en el sitio. En la tabla siguiente se muestran ejemplos:

| Objetivo | Recomendación |
|--- |--- |
| Anime a las personas que compran una mochila a que consideren la opción de comprar botas y bastones de senderismo. | Cree una recomendación que muestre artículos que a menudo se compran juntos, empleando el criterio “Otras personas que compraron esto también compraron aquello”. |
| Aumente el tiempo que los visitantes emplean en su sitio multimedia mediante la recomendación de contenido de vídeo similar al que están viendo en ese momento. | Cree una recomendación que sugiera otros vídeos, empleando el criterio “Otras personas que vieron esto también vieron aquello”. |
| Sugiera que los clientes que vieron información sobre planes de ahorro en su banco también lean información sobre cuentas de planes de pensiones. | Cree una recomendación que muestre otros productos que compraron otras personas después de ver un producto, sin mostrar el primer producto en las recomendaciones, empleando el criterio &quot;Otras personas que vieron esto también compraron&quot;. |

### Recomendaciones como oferta {#recommendations-as-an-offer}

[**[!UICONTROL Recommendations como oferta]**](/help/main/c-recommendations/recommendations-as-an-offer.md) le permite incluir recomendaciones dentro de las actividades de **[!UICONTROL Prueba A/B]**, **[!UICONTROL Asignación automática]**, **[!UICONTROL Segmentación automática]** y **[!UICONTROL Segmentación de experiencias]** (XT). Proporciona las siguientes capacidades:

* Recomendaciones de prueba y segmentación y contenido que no sea de recomendación dentro de la misma actividad.
* Experimente con la colocación de recomendaciones en la página, incluido el orden de varias recomendaciones.
* Insertar automáticamente tráfico a la experiencia de recomendaciones de mejor rendimiento usando **[!UICONTROL Asignación automática]**.
* Asigne de forma dinámica a los visitantes experiencias de recomendaciones adaptadas según su perfil usando **[!UICONTROL Segmentación automática]**.

### Permisos de usuario de Enterprise {#enterprise-user-permissions}

[**[!UICONTROL Permisos de usuario de Enterprise]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) le permite crear diferentes proyectos (llamados &quot;perfiles de producto&quot; en [!DNL Adobe Admin Console for Enterprise]). Puede asignar diferentes permisos a un único usuario para definir los derechos de acceso de ese usuario para cada proyecto.

Estos proyectos se pueden comparar con el modo en que funcionan los grupos de informes en [!DNL Adobe Analytics]. Cada proyecto tiene usuarios específicos con funciones específicas que se aplican a un conjunto de propiedades. Como resultado, puede restringir el acceso de visualización, edición, aprobación y publicación de los usuarios. Puede restringir los permisos a los usuarios según la región, el entorno (dev/stage/prod), el canal u otros criterios personalizados.

## Funciones de Beta {#beta}

[!BADGE Beta]{type=Informative}

El equipo [!DNL Adobe Target] a menudo habilita nuevas características para clientes seleccionados con fines de prueba y comentarios. Una vez completado el período de prueba, estas características se habilitarán para todos los clientes en futuras versiones de [!DNL Target Standard/Premium] y se anunciarán en las notas de la versión.

Los artículos de [!DNL Target] guías que describen las características de Beta incluyen el distintivo de Beta en la parte superior de cada página o en línea cerca del texto afectado. El distintivo de Beta se puede seleccionar e incluye un vínculo a esta sección.

## Recommendations Classic {#section_9554068100054D2DBDB298CBE5A0E413}

>[!IMPORTANT]
>
>[!DNL Recommendations Classic] es un producto heredado y del que ya no se ofrece licencia a los nuevos clientes. Para obtener la mejor experiencia de [!DNL Recommendations], actualice a las actividades de [!DNL Recommendations] disponibles en [!DNL Adobe Target Premium], tal como se describe en la sección [Target Premium](#premium).

[!DNL Recommendations Classic] muestra automáticamente productos o contenido que podría interesar a sus clientes, en función de la actividad previa del usuario en el sitio web. Recommendations le ayuda a dirigir a los clientes hacia artículos que es posible que no conozcan de otra manera, lo que mejora las ventas generadas en el sitio web.

Para obtener más información, consulte la [documentación de Recommendations Classic](/help/main/assets/adobe-recommendations-classic.pdf).

## Experience League: Kit de bienvenida de Adobe [!DNL Target] {#kit}

Cree su programa de optimización y personalización en [!DNL Adobe Target] con el kit de bienvenida. El kit de bienvenida incluye información, herramientas y recursos clave para ayudarle a prepararse para su primera actividad de [!DNL Target] y a iniciarla, así como ideas para obtener ganancias rápidas a corto plazo y estrategias de optimización a largo plazo.

[Kit de bienvenida de Adobe Target](/help/main/c-intro/target-welcome-kit.md)

## Vídeo de formación: Tipos de actividades (9:03) ![Distintivo de información general](/help/main/assets/overview.png)

En el siguiente vídeo, se describen los tipos de actividades disponibles en [!DNL Target Standard/Premium] y cómo el flujo de trabajo guiado de tres pasos de [!DNL Target] puede ayudarle a lograr los objetivos de su sitio. Después de ver el vídeo, puede:

* Describir los tipos de actividades incluidas en [!DNL Adobe Target].
* Select utiliza el tipo de actividad adecuado para lograr sus objetivos.
* Describa el flujo de trabajo guiado de tres pasos que se aplica a todos los tipos de actividades.

>[!VIDEO](https://video.tv.adobe.com/v/30103?captions=spa)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-intro.md}}
