---
keywords: experiencia;json;aem;adobe experience manager;exportar a adobe target;fragmentos de contenido;fragmentos;CF;cf;sin encabezado;personalización;experimentación
description: Aprenda a utilizar [!DNL Adobe Experience Manager] [!UICONTROL fragmentos de contenido] en [!DNL Adobe Target] actividades.
title: '[!UICONTROL Fragmentos de contenido] de AEM'
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# [!UICONTROL Fragmentos de contenido] de AEM {#aem-content-fragments}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo configurar [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL fragmentos de contenido]** y cómo usarlos en [!DNL Target] actividades.

>[!ENDSHADEBOX]

Los **[!UICONTROL fragmentos de contenido]** (CF) creados en [!DNL Adobe Experience Manager] (AEM) se pueden usar en [!DNL Target] actividades para ayudar en la personalización y experimentación sin encabezado.

Para los tipos de actividades y los compositores que admiten **[!UICONTROL Fragmentos de experiencias]** y **[!UICONTROL Fragmentos de contenido]**, y para obtener más información acerca de los dos tipos de fragmentos, consulte [Información general sobre los fragmentos de experiencias y los fragmentos de contenido de AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Requisitos {#requirements}

Esta característica requiere una cuenta de cliente [!DNL Adobe Experience Manager as a Cloud Service], por lo que se debe usar [[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=es){target=_blank}. El representante de cuentas puede ayudar a garantizar el cumplimiento de los requisitos para utilizar esta función.

Póngase en contacto con el servicio de atención al cliente de [Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para habilitar la integración y obtener los detalles de autenticación.

## Configurar [!UICONTROL fragmentos de contenido] en [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Para exportar **[!UICONTROL fragmentos de contenido]** para usarlos en [!DNL Target] actividades, se deben realizar algunos pasos preliminares en [!DNL AEM]. La siguiente documentación las describe:

| Tarea | Documentación |
|---|---|
| Exportando **[!UICONTROL fragmentos de contenido]** a [!DNL Target] | [Exportación de fragmentos de contenido a Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=es){target=_blank} |
| Diseñar, crear, depurar y publicar **[!UICONTROL fragmentos de contenido]** | [[!UICONTROL Fragmentos de contenido]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=es){target=_blank} y [Trabajando con fragmentos de contenido](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=es){target=_blank} |

## Usar [!UICONTROL fragmentos de contenido] en [!DNL Target] actividades {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Una vez realizadas las tareas anteriores, **[!UICONTROL Fragmento de contenido]** se muestra en la página **[!UICONTROL Ofertas]** de [!DNL Target].

### Comportamiento de importación {#import-behavior}

Los siguientes puntos describen cómo se importan **[!UICONTROL fragmentos de contenido]** en [!DNL Target]:

* [!DNL Target] busca **[!UICONTROL Fragmentos de contenido]** para importar cada diez minutos. El **[!UICONTROL fragmento de contenido]** importado debería estar disponible en [!DNL Target] en un plazo de diez minutos, pero este lapso de tiempo debería ser menor en adelante.
* El **[!UICONTROL fragmento de contenido]** se ha importado a [!DNL Target] como una oferta JSON. La versión &quot;principal&quot; de **[!UICONTROL Fragmento de contenido]** permanece en [!DNL AEM]. El **[!UICONTROL fragmento de contenido]** no se puede editar en [!DNL Target].
* **[!UICONTROL Los fragmentos de contenido]** no se pueden crear con [!DNL Adobe I/O]. Cree **[!UICONTROL fragmentos de contenido]** mediante AEM, tal como se explicó anteriormente.
* Si el **[!UICONTROL fragmento de contenido]** se actualiza en AEM, debe publicarse y exportarse de nuevo a [!DNL Target] para que [!DNL Target] pueda usar los cambios más recientes.

### Ver los fragmentos de contenido en Target {#view-fragments}

**[!UICONTROL HTML XFs]**, **[!UICONTROL JSON XFs]** y **[!UICONTROL Fragmentos de contenido]** pueden filtrar y buscar en la lista de ofertas para distinguir entre los diferentes tipos de ofertas que se exportan a [!DNL Target].

![Filtrar por tipos de fragmento de contenido: HTML o JSON en la IU de Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Para ver información adicional sobre un **[!UICONTROL fragmento de contenido]**, pasa el ratón sobre él en la lista y, a continuación, haz clic en el icono **[!UICONTROL Ver]** ![icono de información](/help/main/assets/icons/InfoOutline.svg). La información incluye **[!UICONTROL Nombre]**, **[!UICONTROL Tipo]**, **[!UICONTROL ID de oferta]**, **[!UICONTROL Ruta de oferta]** y las últimas modificaciones. Haga clic en **[!UICONTROL Ver detalles completos]** para ver las actividades que hacen referencia a esta oferta.

### Consumir fragmentos de contenido en actividades {#consume-fragments}

**[!UICONTROL Los fragmentos de contenido]** se pueden consumir en [!DNL Target] actividades usando solo el [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md). *no se pueden* consumir en [!DNL Target] actividades usando el **[!UICONTROL Compositor de experiencias visuales]** (VEC), porque **[!UICONTROL los fragmentos de contenido]** se exportan como JSON en [!DNL Target] y no se pueden usar en actividades creadas con el [VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md).

>[!TIP]
>
>Use inteligencia artificial, aprendizaje automático y recomendaciones con **[!UICONTROL fragmentos de contenido]**:
>
>* Para usar por completo la funcionalidad AI y ML de [!DNL Target], seleccione [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) o [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) al crear una actividad **[!UICONTROL Prueba A/B]**.
>
>* **[!UICONTROL Los fragmentos de contenido]** no son compatibles con las actividades [!DNL Recommendations]. Sin embargo, para usar **[!UICONTROL Fragmentos de contenido]** para recomendaciones, crea una actividad de **[!UICONTROL Prueba A/B]** (que incluye **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]**) o una actividad de **[!UICONTROL Segmentación de experiencias]** (XT) e [incluye recomendaciones como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md).

Los pasos siguientes insertan un **[!UICONTROL fragmento de contenido]** en una experiencia en **[!UICONTROL Compositor de experiencias basadas en formularios]**.

1. En [!DNL Target], mientras crea o edita una experiencia en el [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), seleccione la ubicación de la página donde se insertará el contenido de [!DNL AEM] y, a continuación, seleccione **[!UICONTROL Cambiar fragmento de contenido]** para mostrar la lista **[!UICONTROL Cambiar un fragmento de contenido]**.

   La lista **[!UICONTROL Fragmento de contenido]** muestra el contenido creado en [!DNL AEM] que ahora está disponible de forma nativa dentro de [!DNL Target].

1. Select agregó el **[!UICONTROL fragmento de contenido]** deseado y después hizo clic en **[!UICONTROL Guardar]**.

1. Termine de configurar la actividad.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
