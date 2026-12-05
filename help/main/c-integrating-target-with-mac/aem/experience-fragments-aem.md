---
keywords: experiencia;json;aem;adobe experience manager;exportar a adobe target;fragmentos de experiencias;fragmentos;XF
description: Aprenda a usar [!DNL Adobe Experience Manager] [!UICONTROL Fragmentos de experiencias] en [!DNL Adobe Target] actividades.
title: '[!UICONTROL Fragmentos de experiencias] de AEM'
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# [!UICONTROL Fragmentos de experiencias] de AEM {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo configurar [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Fragmentos de experiencias]** y cómo usarlos en [!DNL Target] actividades.

>[!ENDSHADEBOX]

Los **[!UICONTROL fragmentos de experiencias]** (XF) creados en [!DNL Adobe Experience Manager] (AEM) se pueden usar en actividades de [!DNL Target] para ayudar en la optimización y personalización.

Para los tipos de actividades y los compositores que admiten **[!UICONTROL Fragmentos de experiencias]** y **[!UICONTROL Fragmentos de contenido]**, y para obtener más información acerca de los dos tipos de fragmentos, consulte [Información general sobre los fragmentos de experiencias y los fragmentos de contenido de AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Requisitos {#requirements}

Esta característica requiere una cuenta de cliente de [!DNL Adobe Experience Manager] (AEM). La funcionalidad **[!UICONTROL Fragmentos de experiencias]** debe estar aprovisionada en [!DNL Target], y se debe usar [!DNL AEM] as a Cloud Service o [!DNL AEM] 6.5 (o posterior). El representante de cuentas puede ayudar a garantizar que se cumplan los siguientes requisitos para utilizar esta función:

| Producto | Requisito |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service o [!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | Cuenta de [!DNL Adobe Target Standard] o [!DNL Adobe Target Premium] |

Póngase en contacto con el servicio de atención al cliente de [Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para habilitar la integración y obtener los detalles de autenticación.

## Configurar [!UICONTROL fragmentos de experiencias] en [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Para usar [!DNL AEM] **[!UICONTROL Fragmentos de experiencia]** en [!DNL Target], se deben realizar los siguientes pasos.

### Paso 1: Integrar [!DNL AEM] con [!DNL Target]

La integración se describe en la siguiente documentación:

| Versión | Documentación |
|---|---|
| [!DNL AEM] as a Cloud Service | [Integración con Adobe Target](https://experienceleague.adobe.com/es/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [Integración con Adobe Target mediante Adobe I/O](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=es){target=_blank} |
| [!DNL AEM] 6.5 | [Inclusión en Adobe Analytics y Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=es){target=_blank} |

### Paso 2: Crear el fragmento de experiencia

**[!UICONTROL Los fragmentos de experiencias]** se han creado en [!DNL AEM]. Para obtener más información, consulte la siguiente documentación:

| Versión | Documentación |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL Fragmentos de experiencias]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=es){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL Fragmentos de experiencias]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=es){target=_blank} |

### Paso 3: Configurar [!DNL AEM] para que comparta [!UICONTROL Fragmento de experiencia] con [!DNL Target]

En los pasos siguientes se supone que alguien en la organización ha creado la configuración [!DNL Adobe Target].

1. En [!DNL AEM], seleccione el **[!UICONTROL Fragmento de experiencia]** deseado o su carpeta contenedora y luego haga clic en **[!UICONTROL Propiedades]**.

1. Haga clic en la ficha **[!UICONTROL Cloud Services]** y, a continuación, en la lista desplegable **[!UICONTROL Configuración de Cloud Service]**, seleccione **[!UICONTROL Adobe Target]**.

1. Haga clic en **[!UICONTROL Guardar y cerrar]**.

### Paso 4: Publicar [!UICONTROL Fragmento de experiencia] y exportarlo en [!DNL Target]

Las instrucciones paso a paso dependen de la versión [!DNL AEM]:

| Versión | Documentación |
|---|---|
| [!DNL AEM] as a Cloud Service | [Exportando [!UICONTROL fragmentos de experiencias] a Adobe Target](https://experienceleague.adobe.com/es/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [Exportación de un fragmento de experiencia a Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=es){target=_blank} |

## Usar [!UICONTROL fragmentos de experiencias] en [!DNL Target] actividades {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Una vez realizadas las tareas anteriores, **[!UICONTROL Fragmento de experiencia]** se muestra en la página **[!UICONTROL Ofertas]** de [!DNL Target].

### Comportamiento de importación {#import-behavior}

Los siguientes puntos describen cómo se importan **[!UICONTROL fragmentos de experiencias]** en [!DNL Target]:

* [!DNL Target] busca **[!UICONTROL Fragmentos de experiencia]** para importar cada diez minutos. El **[!UICONTROL fragmento de experiencia]** importado debería estar disponible en [!DNL Target] en un plazo de diez minutos, pero este lapso de tiempo debería ser menor en adelante.
* El **[!UICONTROL fragmento de experiencia]** se ha importado a [!DNL Target] como una oferta HTML o JSON. La versión &quot;principal&quot; de **[!UICONTROL Fragmento de experiencia]** permanece en [!DNL AEM]. El **[!UICONTROL fragmento de experiencia]** no se puede editar en [!DNL Target].
* **[!UICONTROL Los fragmentos de experiencias]** no se pueden crear con [!DNL Adobe Developer]. Cree **[!UICONTROL fragmentos de experiencias]** con AEM, tal como se explicó anteriormente.
* Si **[!UICONTROL Fragmento de experiencia]** se actualiza en AEM, debe publicarse y exportarse de nuevo a [!DNL Target] para que [!DNL Target] pueda usar los cambios más recientes.

### Ver los fragmentos de experiencias en Target {#view-fragments}

**[!UICONTROL HTML XFs]** y **[!UICONTROL JSON XFs]** pueden filtrar y buscar en la lista de ofertas para distinguir entre los tipos de **[!UICONTROL Fragmento de experiencia]** que se exportan a [!DNL Target].

![Filtrar por tipos de Fragmento de experiencia: HTML o JSON en la IU de Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Para ver información adicional sobre un **[!UICONTROL Fragmento de experiencia]**, pasa el ratón sobre él en la lista y, a continuación, haz clic en el icono **[!UICONTROL Ver]** ![Icono de información](/help/main/assets/icons/InfoOutline.svg). La información incluye **[!UICONTROL Nombre]**, **[!UICONTROL Tipo]**, **[!UICONTROL ID de oferta]**, **[!UICONTROL Ruta de oferta]** y las últimas modificaciones. Haga clic en **[!UICONTROL Ver detalles completos]** para ver las actividades que hacen referencia a esta oferta.

![Elemento emergente de información de Fragmento de experiencia](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### Consumir fragmentos de experiencias en actividades {#consume-fragments}

**[!UICONTROL Los fragmentos de experiencias]** se pueden consumir en [!DNL Target] actividades usando [Compositor de experiencias visuales](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) y [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md).

>[!TIP]
>
>Use inteligencia artificial, aprendizaje automático y recomendaciones con **[!UICONTROL Fragmentos de experiencias]**:
>
>* Para usar por completo la funcionalidad AI y ML de [!DNL Target], seleccione [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) o [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) al crear una actividad.
>
>* **[!UICONTROL Los fragmentos de experiencias]** no son compatibles con las actividades [!DNL Recommendations]. Sin embargo, para usar **[!UICONTROL Fragmentos de experiencias]** para recomendaciones, crea una actividad de **[!UICONTROL Prueba A/B]** (que incluye **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]**) o una actividad de **[!UICONTROL Segmentación de experiencias]** (XT) e [incluye recomendaciones como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md).

#### Consumir fragmentos de experiencias mediante el VEC {#consume-vec}

1. En [!DNL Target], mientras crea o edita una experiencia en el [Compositor de experiencias visuales](/help/main/c-experiences/experiences.md#experiences-overview), haga clic en la ubicación de la página donde se insertará el contenido de [!DNL AEM] y, a continuación, haga clic en **[!UICONTROL Reemplazar contenido]** > **[!UICONTROL Fragmento de experiencias]** para mostrar el cuadro de diálogo **[!UICONTROL Fragmento de experiencias]**.

   El cuadro de diálogo **[!UICONTROL Fragmento de experiencia]** muestra el contenido creado en [!DNL AEM] que ahora está disponible de forma nativa dentro de [!DNL Target].

   >[!NOTE]
   >
   >La opción **[!UICONTROL Reemplazar contenido]** no está disponible para imágenes. Para utilizar esta opción con una imagen, haga clic en el elemento contenedor que contenga la imagen deseada.

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Select agregó el **[!UICONTROL Fragmento de experiencia]** deseado y después hizo clic en **[!UICONTROL Agregar]**.

1. Termine de configurar la actividad. La configuración depende del tipo de actividad:

   | Tipo de actividad | Documentación |
   |---|---|
   | **[!UICONTROL Prueba A/B]** | [Crear una prueba A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL Asignación automática]** | [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL Segmentación automática]** | [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [Creando una actividad de Automated Personalization](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL Segmentación de experiencias]** (XT) | [Crear una actividad de segmentación de experiencias](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **Recommendations** en una actividad **[!UICONTROL Prueba A/B]** o **[!UICONTROL XT]** | [Recomendaciones como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>Los **[!UICONTROL fragmentos de experiencias]** exportados como JSON en [!DNL Target] no se pueden usar en actividades creadas con el VEC. Solo los **[!UICONTROL fragmentos de experiencias]** de HTML son compatibles con las actividades basadas en VEC. Para usar **[!UICONTROL Fragmentos de experiencias]** de JSON, utilícelos en actividades creadas con [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md).

#### Consumir fragmentos de experiencias usando el Compositor de experiencias basadas en formularios {#consume-fbec}

1. En [!DNL Target], mientras crea o edita una experiencia en el [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), seleccione la ubicación de la página donde se insertará el contenido de [!DNL AEM], haga clic en el icono de **[!UICONTROL Más detalles]** ( ![icono Más detalles](/help/main/assets/icons/MoreSmall.svg) ) y, a continuación, seleccione **[!UICONTROL Cambiar fragmento de experiencia]** para mostrar el cuadro de diálogo **[!UICONTROL Cambiar fragmento de experiencia]**.

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   El cuadro de diálogo **[!UICONTROL Fragmento de experiencia]** muestra el contenido creado en [!DNL AEM] que ahora está disponible de forma nativa dentro de [!DNL Target].

1. Select agregó el **[!UICONTROL Fragmento de experiencia]** deseado y después hizo clic en **[!UICONTROL Agregar]**.

1. Termine de configurar la actividad.

## Eliminar clientlibs y HTML superfluos de [!UICONTROL Fragmentos de experiencia] exportados a [!DNL Target] {#remove-clientlibs}

Cuando se usan ofertas de **[!UICONTROL Fragmento de experiencia]** con [!DNL Target] en una página entregada por AEM, la página de destino ya contiene las bibliotecas de cliente necesarias. Tampoco son necesarios los elementos HTML externos de la oferta.

A veces, páginas completas de HTML envuelven **[!UICONTROL Fragmento de experiencia]** y causan problemas. Asegúrese de que **[!UICONTROL Fragmento de experiencia]** sea un fragmento pequeño de HTML y no una página de HTML completa con HTML, HEAD, BODY, etc.

Para obtener más información, consulte [AEM 6.5: eliminación de clientlibs de [!UICONTROL fragmentos de experiencias] exportados a Target](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}.

## Vídeo de formación: Uso de [!UICONTROL Fragmentos de experiencias] de AEM con [!DNL Adobe Target] {#training-video}

El siguiente vídeo muestra cómo configurar y utilizar **[!UICONTROL Fragmentos de experiencias]**:

>[!VIDEO](https://video.tv.adobe.com/v/38084?captions=spa)

>[!NOTE]
>
>Se ha eliminado la característica de vínculo profundo [!DNL AEM] discutida a las 4:54.

Para obtener información más detallada, consulte [Uso de [!UICONTROL fragmentos de experiencias] con Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=es).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
