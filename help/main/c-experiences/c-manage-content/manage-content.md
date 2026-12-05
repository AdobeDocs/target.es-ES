---
keywords: contenido;activos;administrar contenido;ofertas;administrar recursos;activar modo de selección;modo de selección
description: Obtenga información sobre cómo administrar ofertas de código e imagen en la biblioteca [!UICONTROL Ofertas] de [!DNL Adobe Target].
title: Introducción a las ofertas
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 5%
---
# Introducción a las ofertas {#manage-offers}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a administrar ofertas de código e imagen en la biblioteca **[!UICONTROL Ofertas]** de [!DNL Adobe Target]: examine, filtre y busque ofertas, y realice acciones rápidas en ellas.

>[!ENDSHADEBOX]

Para mostrar la biblioteca **[!UICONTROL Ofertas]**, haga clic en la ficha **[!UICONTROL Ofertas]** en la parte superior de la interfaz de usuario de [!DNL Target].

![Página de ofertas](assets/offers-page-new.png)

La biblioteca **[!UICONTROL Ofertas]** contiene las ofertas configuradas a través de [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) y API. Las ofertas creadas en [!DNL Target Classic] o en otras soluciones pueden editarse en [!DNL Target Standard/Premium]. Las ofertas creadas mediante la API [!DNL Adobe Target] o el servidor MCP [!DNL Adobe Target] también se pueden editar en la interfaz de usuario de [!DNL Target].

La biblioteca ofrece una descripción general de todas las ofertas de código e imagen, con los siguientes elementos, que se numeran en la captura de pantalla:

1. **Carril de navegación izquierdo**: cambia entre la visualización de **[!UICONTROL Ofertas de código]** y **[!UICONTROL Ofertas de imágenes]**.
1. **[!UICONTROL Mostrar carpetas] / [!UICONTROL Ocultar carpetas]** icono ( ![Mostrar filtros/Ocultar filtros](/help/main/assets/icons/RailLeft.svg) ): Cambia la visualización de la estructura de carpetas de ofertas. Para obtener más información, consulte [Crear carpetas de ofertas](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. Icono **[!UICONTROL Mostrar filtros]** (![Mostrar filtros](/help/main/assets/icons/Filter.svg) ): Filtra ofertas por **[!UICONTROL Tipo]**, **[!UICONTROL Source]** y **[!UICONTROL Tipo de AEM]**. Para obtener más información, consulte [Filtrar la biblioteca de ofertas](#filters).
1. **Campos de búsqueda**: Los campos **[!UICONTROL Buscar en]** encuentran una oferta rápidamente o reducen el número de ofertas mostradas en la biblioteca. La búsqueda abarca **[!UICONTROL Nombre de oferta]**, **[!UICONTROL Rutas de AEM]** y **[!UICONTROL Etiquetas de AEM]**. Las opciones de búsqueda son persistentes entre sesiones.
1. **[!UICONTROL Crear carpeta]**: Crea carpetas para albergar ofertas de código, ofertas de imágenes y otras carpetas, lo que crea una estructura de subcarpetas. Para obtener más información, consulte [Crear carpetas de ofertas](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Crear oferta]**: Crea una oferta. Para obtener más información sobre cada tipo de oferta, consulte:

   * Oferta HTML
   * [Oferta JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [Oferta de redireccionamiento](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [Oferta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **Casillas de verificación de operaciones masivas** ( ![icono de Operaciones masivas](/help/main/assets/icons/Rectangle.svg) ): Select ofrece todas las ofertas u ofertas específicas para realizar operaciones masivas en ellas. Las acciones disponibles dependen de los permisos y del estado de la oferta. Para obtener más información, vea [Realizar acciones rápidas](#quick-actions).
1. **[!UICONTROL Nombre]**: El nombre de cada oferta. Haga clic en el encabezado de la tabla para ordenar la lista alfabéticamente en orden ascendente o descendente por nombre. Junto a cada nombre se sitúan dos iconos:

   * El icono **[!UICONTROL Información rápida]** ( ![Icono de información rápida](/help/main/assets/icons/InfoOutline.svg) ) muestra más información acerca de la oferta en una tarjeta emergente.
   * El icono **[!UICONTROL Más acciones]** (![Icono de más acciones](/help/main/assets/icons/MoreSmallList.svg) ) abre un menú de acciones rápidas: **[!UICONTROL Editar]**, **[!UICONTROL Copiar]**, **[!UICONTROL Eliminar]** y **[!UICONTROL Mover]**, según los permisos y el estado de la oferta.

   Para obtener más información, vea [Realizar acciones rápidas](#quick-actions).

1. **[!UICONTROL Tipo]**: El tipo de oferta: **[!UICONTROL Ofertas HTML]**, [[!UICONTROL Ofertas de redireccionamiento]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Ofertas remotas]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) y [[!UICONTROL Ofertas JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
1. **[!UICONTROL Source]**: El lugar donde se creó la oferta: [!DNL Adobe Target], [!DNL Adobe Target Classic] o [!DNL Adobe Experience Manager].
1. **[!UICONTROL Última actualización]**: La fecha y hora de la última modificación de la oferta, y la persona que la hizo. Haga clic en el encabezado de la tabla para ordenar la lista en orden ascendente o descendente por fecha.

## Filtrado de la biblioteca de ofertas {#filters}

El icono **[!UICONTROL Mostrar filtros]** ( ![Mostrar filtros en la página Ofertas](/help/main/assets/icons/Filter.svg) ) filtra ofertas de las siguientes categorías:

* **[!UICONTROL Tipo]**: **[!UICONTROL Oferta HTML]**, [[!UICONTROL Oferta de redireccionamiento]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Oferta remota]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) y [[!UICONTROL Oferta JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
* **[!UICONTROL Source]**: [!DNL Adobe Target], [!DNL Adobe Target Classic] y [!DNL Adobe Experience Manager].
* **Tipo de AEM**: [Fragmentos de contenido](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md) y [Fragmentos de experiencias](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md). Para obtener más información sobre los tipos de fragmento, consulte [Información general sobre fragmentos de contenido y fragmentos de experiencias de AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).

Los filtros son persistentes en la sesión.

## Realizar acciones rápidas {#quick-actions}

Las acciones rápidas están disponibles a través de los iconos junto a cada oferta.

### Información rápida {#section_6B059DD121434E6292CAB393507D010E}

El icono **[!UICONTROL Información rápida]** ( ![Icono de información rápida](/help/main/assets/icons/InfoOutline.svg) ) junto al nombre de una oferta muestra la definición de la oferta en una tarjeta emergente, sin abrir la oferta. La tarjeta muestra la siguiente información y las opciones disponibles dependen del tipo de oferta (**[!UICONTROL Oferta HTML]**, [[!UICONTROL Oferta JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md), [[!UICONTROL Oferta de redireccionamiento]](/help/main/c-experiences/c-manage-content/offer-redirect.md) u [[!UICONTROL Oferta remota]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)):

* **[!UICONTROL Nombre]**
* **[!UICONTROL ID de oferta]**
* **[!UICONTROL Tipo]**
* **[!UICONTROL Última modificación]**

El vínculo **[!UICONTROL Ver detalles completos]** de la tarjeta muestra los atributos de una oferta de código y las actividades que hacen referencia a ella, incluidas las **[!UICONTROL Actividades activas]** y las **[!UICONTROL Actividades inactivas]**. Esta información ayuda a evitar un impacto en otras actividades cuando se edita una oferta. No se aplica a las ofertas de imágenes.

### Más acciones

Las acciones disponibles para **[!UICONTROL Ofertas de código]** y para **[!UICONTROL Ofertas de imagen]** difieren ligeramente.

#### [!UICONTROL Oferta de código] opciones

El icono **[!UICONTROL Más acciones]** ( ![Más acciones](/help/main/assets/icons/MoreSmallList.svg) ) junto al nombre de una oferta abre un menú de acciones rápidas. Las siguientes acciones están disponibles, según los permisos y el estado de la oferta:

* **[!UICONTROL Editar]**
* **[!UICONTROL Copiar]**
* **[!UICONTROL Eliminar]**
* **[!UICONTROL Mover]**: para mover uno o más elementos a una carpeta, haz clic en **[!UICONTROL Mover]** junto al elemento, haz clic en la carpeta y, a continuación, haz clic en **[!UICONTROL Mover]**.

Los permisos determinan qué opciones se muestran. Por ejemplo, un usuario con permisos de **[!UICONTROL Observer]** no tiene derechos para usar la opción **[!UICONTROL Copiar]**.

Para obtener información detallada sobre las tareas disponibles para ofertas y carpetas, consulte [Trabajar con contenido en la biblioteca](/help/main/c-experiences/c-manage-content/assets-working.md).

#### Opciones de [!UICONTROL oferta de imagen]

En la ficha **[!UICONTROL Ofertas de imágenes]**, pase el ratón sobre la oferta de imágenes o la carpeta y, a continuación, haga clic en el icono de la tarea. Las opciones disponibles son las siguientes:

* **[!UICONTROL Select]**
* **[!UICONTROL Descargar]**
* **[!UICONTROL Ver propiedades]**
* **[!UICONTROL Más acciones]**
* **[!UICONTROL Editar]**
* **[!UICONTROL Anotar]**
* **[!UICONTROL Copiar]**

Para obtener información detallada sobre las tareas disponibles para ofertas y carpetas, consulte [Trabajar con contenido en la biblioteca](/help/main/c-experiences/c-manage-content/assets-working.md).

>[!NOTE]
>
>Las ofertas de imágenes no forman parte del modelo [Permisos de usuario de Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}
