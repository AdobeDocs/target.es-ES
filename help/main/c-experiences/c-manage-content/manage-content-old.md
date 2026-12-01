---
keywords: contenido;activos;administrar contenido;ofertas;administrar recursos;activar modo de selección;modo de selección
description: Obtenga información sobre cómo administrar ofertas de código e imagen mediante la biblioteca Ofertas en Adobe Target.
title: ¿Cómo administro las ofertas de código e imagen?
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 16%
---
# Ofertas

Use la biblioteca [!UICONTROL Ofertas] en [!DNL Adobe Target] para administrar el contenido de su oferta de código y de su oferta de imagen.

1. Haga clic en **[!UICONTROL Ofertas]** para abrir la biblioteca.

   La biblioteca contiene las ofertas que se han configurado mediante [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) y API. Las ofertas creadas en [!DNL Target Classic] o en otras soluciones pueden editarse en [!DNL Target Standard/Premium].

   La página [!UICONTROL Ofertas] tiene dos fichas a la derecha: [!UICONTROL Ofertas de código] y [!UICONTROL Ofertas de imágenes] que le permiten ver las ofertas por tipo.

   ![Página de ofertas que muestra las fichas Ofertas de código y Ofertas de imagen](/help/main/c-experiences/c-manage-content/assets/offers-page.png)

1. (Opcional) Haga clic en la lista desplegable **[!UICONTROL Tipo]** para filtrar ofertas por tipo (Oferta de HTML, [Fragmentos de experiencias](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [Oferta de redireccionamiento](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Oferta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md), [Ofertas JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md) y [Carpetas](/help/main/c-experiences/c-manage-content/create-content-folder.md)).

   ![imagen offer_filter](assets/offers_filter.png)

1. (Opcional) Haga clic en la lista desplegable **[!UICONTROL Source]** para filtrar las ofertas por origen (Adobe Target, Adobe Target Classic y Adobe Experience Manager).

1. (Opcional) Realice tareas adicionales pasando el puntero sobre la oferta o carpeta deseada en la pestaña [!UICONTROL Ofertas de código] y luego haciendo clic en el icono deseado.

   ![Opciones de ofertas de código](assets/offer-picker-large.png)

   Las opciones incluyen:

   * Ver (para obtener más información, consulte [Visualización de definiciones de ofertas](#section_6B059DD121434E6292CAB393507D010E) a continuación).
   * Editar
   * Copiar
   * Mover (por ejemplo, para mover uno o más elementos a una carpeta, haga clic en el icono **[!UICONTROL Mover]** del elemento deseado, haga clic en la carpeta deseada y, a continuación, haga clic en **[!UICONTROL Soltar]**).
   * Eliminar

   En función de sus permisos, es posible que no vea iconos para todas las opciones. Por ejemplo, un usuario con permisos de [!UICONTROL Observer] no tiene derechos para usar la opción [!UICONTROL Copiar].

   Para obtener información detallada sobre las tareas que puede realizar en ofertas y carpetas, consulte [Trabajar con contenido en la biblioteca de recursos](/help/main/c-experiences/c-manage-content/assets-working.md).

1. (Opcional) Realice tareas adicionales pasando el puntero sobre la oferta de imagen o la carpeta que desee en la pestaña [!UICONTROL Ofertas de imágenes] y luego haciendo clic en el icono que desee.

   ![Opciones de ofertas de imágenes](/help/main/c-experiences/c-manage-content/assets/image-offers-icons.png)

   Las opciones incluyen:

   * Seleccionar
   * Descargar
   * Ver propiedades
   * Editar
   * Anotar
   * Copiar

   Para obtener información detallada sobre las tareas que puede realizar en ofertas y carpetas, consulte [Trabajar con contenido en la biblioteca de recursos](/help/main/c-experiences/c-manage-content/assets-working.md).

   >[!NOTE]
   >
   >Las ofertas de imágenes no forman parte del modelo [Permisos de usuario de Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).


## Visualización de definiciones de oferta {#section_6B059DD121434E6292CAB393507D010E}

Puede ver los detalles de la definición de la oferta en una tarjeta emergente de la biblioteca [!UICONTROL Ofertas] sin abrir la oferta.

Por ejemplo, para acceder a la siguiente tarjeta de definición de oferta de una oferta de HTML, haga clic en el icono de información:

![imagen offer-card-html](assets/offer-card-html-new.png)

Está disponible la siguiente información:

* Nombre
* ID de oferta
* Tipo
* Última modificación

Haga clic en el vínculo [!UICONTROL Ver detalles completos] para ver el contenido de la oferta y las actividades que hacen referencia a una oferta de código. De esta forma, puede evitar que otras actividades se vean influidas mientras edita las ofertas. La información incluye [!UICONTROL Actividades activas] y [!UICONTROL Actividades inactivas].

La información disponible en cada tarjeta varía según el tipo de oferta: Oferta de HTML, [Fragmentos de experiencias](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [Oferta de redireccionamiento](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Oferta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md) u [Ofertas JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md).

La funcionalidad de detalles de la oferta no se aplica a las ofertas de imagen.

<!--

## Training video: The Content Repository ![Overview badge](/help/main/assets/overview.png)

This video includes information about managing offers.

* Connection between the [Experience Cloud Asset Library](https://experienceleague.adobe.com/docs/core-services/interface/assets/creative-cloud.html) and the Target Content Library 
* Custom HTML Offers 
* Custom HTML Offer in the [!UICONTROL Visual Experience Composer]

>[!VIDEO](https://video.tv.adobe.com/v/3507955?captions=spa)

-->
