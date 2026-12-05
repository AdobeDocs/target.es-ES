---
keywords: biblioteca de contenido;recursos;anotar;copiar;eliminar recurso;descargar recurso;editar contenido;compartir tarjeta;ver propiedades de contenido
description: Descubra qué tareas están disponibles en ofertas de código, ofertas de imágenes y carpetas en la biblioteca [!UICONTROL Ofertas] de [!DNL Adobe Target].
title: Trabajar con contenido en la biblioteca
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: 2668ba68-29c8-4c3f-bebc-ba62760a8a61
TQID: 'https://experienceleague.adobe.com/xETbt9jN1zca-gyeKLFVxPvcYEQVBJn-N1zoimiDJko'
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 465cefb71c06567cdb9d1ec005f14704a5ecac20
workflow-type: tm+mt
source-wordcount: '1028'
ht-degree: 2%
---

# Trabajar con contenido en la biblioteca {#work-with-offers}

>[!BEGINSHADEBOX]

**En esta página:** Conozca qué tareas están disponibles en ofertas de código, ofertas de imágenes y carpetas en la biblioteca **[!UICONTROL Ofertas]** de [!DNL Adobe Target].

>[!ENDSHADEBOX]

Las ofertas de código, las ofertas de imágenes y sus carpetas se administran en la biblioteca **[!UICONTROL Ofertas]** de [!DNL Adobe Target]. Las tareas disponibles incluyen anotar, copiar, eliminar, descargar, editar, compartir y ver propiedades.

## Acceso a la biblioteca de ofertas

La biblioteca permite acceder a todas las ofertas de código y a todas las ofertas de imágenes para que se puedan organizar y mantener.

1. Haga clic en **[!UICONTROL Ofertas]** > **[!UICONTROL Ofertas de código]** u **[!UICONTROL Ofertas de imágenes]**.

   Para obtener información sobre cómo buscar en la biblioteca **[!UICONTROL Ofertas]**, consulte [Buscar y filtrar contenido](/help/main/c-experiences/c-manage-content/filter-and-search-content.md).

1. (Condicional) Para ofertas de imágenes, para alternar entre la **[!UICONTROL Vista de tarjeta]** y la **[!UICONTROL Vista de lista]**, haga clic en el icono **[!UICONTROL Vista de tarjeta]** ( ![Icono de vista de tarjeta](/help/main/assets/icons/ViewCard.svg) ) o en el icono **[!UICONTROL Vista de lista]** ( ![Icono de vista de lista](/help/main/assets/icons/ViewList.svg) ) en la esquina superior derecha de la biblioteca.

Las acciones disponibles se describen en [Opciones de ofertas de código](#code-offers-options) y [Opciones de ofertas de imagen](#image-offers-options).

## [!UICONTROL Ofertas de código] opciones {#code-offers-options}

En la página **[!UICONTROL Ofertas de código]**, las acciones de una oferta o una carpeta están disponibles a través del icono **[!UICONTROL Información rápida]** ( ![Icono de información rápida](/help/main/assets/icons/InfoOutline.svg) ) o del icono **[!UICONTROL Más acciones]** ( ![Icono de más acciones](/help/main/assets/icons/MoreSmallList.svg) ) junto al elemento.

* **Información**: el icono **[!UICONTROL Información rápida]** muestra la información de la oferta y su vínculo **[!UICONTROL Ver detalles completos]** muestra los atributos de la oferta y el uso de la actividad. Ver [información rápida](/help/main/c-experiences/c-manage-content/manage-content.md#section_6B059DD121434E6292CAB393507D010E).
* **[!UICONTROL Editar]**: Haz clic en el icono de **[!UICONTROL Más acciones]** > **[!UICONTROL Editar]** para editar la carpeta o la oferta.
* **[!UICONTROL Copiar]**: Haga clic en el icono **[!UICONTROL Más acciones]** > **[!UICONTROL Copiar]** para copiar la oferta. Una copia que se edita se convierte en una nueva oferta similar.
* **[!UICONTROL Eliminar]**: Haga clic en el icono **[!UICONTROL Más acciones]** > **[!UICONTROL Eliminar]** para eliminar la oferta o la carpeta. Ver [Consideraciones al eliminar elementos](#delete).
* **[!UICONTROL Mover]**: Haga clic en el icono de **[!UICONTROL Más acciones]** > **[!UICONTROL Mover]**, navegue hasta el destino de la oferta o carpeta y, a continuación, haga clic en **[!UICONTROL Mover]**. Por ejemplo, al mover una o más carpetas a otra carpeta, se crean subcarpetas.

## Use Colaborador de la biblioteca de ofertas de código {#coworker}

Si tiene acceso a [!DNL Coworker] con su organización, la página **[!UICONTROL Ofertas de código]** proporciona un menú **[!UICONTROL Preguntar al compañero]** junto a cada oferta. El menú no está disponible en el selector de ofertas de una actividad, en la página **[!UICONTROL Ofertas de imágenes]** o para las ofertas [!DNL Visual] y [!DNL Offer Decisions].

![Menú de compañeros para la lista de ofertas](assets/offers_coworker.png){zoomable="yes"}

Elija uno de los siguientes elementos para abrir [!DNL Coworker] con una pregunta sobre esa oferta:

* **[!UICONTROL Compruebe si hay errores en esta oferta]**: Pida a [!DNL Coworker] que explique qué muestra la oferta a los visitantes y que compruebe si hay HTML dañado o JSON no válido, vínculos que faltan y tokens de personalización que no se resuelven. Este elemento está disponible para ofertas HTML y JSON, incluidas las ofertas AEM.
* **[!UICONTROL Escribir variantes de prueba A/B]**: Pida a [!DNL Coworker] que escriba tres variantes de la oferta para una prueba A/B, cada una con una hipótesis. Este elemento está disponible para ofertas HTML y JSON, excepto para ofertas AEM.
* **[!UICONTROL Personalizar para mis audiencias]**: Pida a [!DNL Coworker] que sugiera las tres audiencias que se ajusten mejor a la oferta y que escriba una versión de la oferta para cada una. Este elemento está disponible para ofertas HTML y JSON, excepto para ofertas AEM.
* **[!UICONTROL Copiar a otro espacio de trabajo]**: Pida a [!DNL Coworker] que copie la oferta en otro espacio de trabajo donde pueda editar. Este elemento solo está disponible si puede editar la oferta y otro espacio de trabajo, y no para ofertas de AEM.
* **[!UICONTROL Comprobar dónde se utiliza esta oferta]**: Pida a [!DNL Coworker] que enumere las actividades y experiencias que utilizan la oferta y que marque las actividades activas que afectaría un cambio en la oferta.
* **[!UICONTROL Preguntar a su compañero sobre esta oferta]**: Abra [!DNL Coworker] con la oferta como contexto y haga su propia pregunta.

Para obtener más información sobre las aptitudes disponibles, consulte [Aptitudes de colaborador para Adobe Target](/help/main/c-intro/coworker-skills.md).

## [!UICONTROL Ofertas de imágenes] opciones {#image-offers-options}

En la página **[!UICONTROL Ofertas de imágenes]**, se selecciona una oferta o una carpeta haciendo clic en su miniatura en la parte izquierda de la columna **[!UICONTROL Título]**. A continuación, se selecciona la acción para ese elemento.

* **Carpetas**: las siguientes acciones se aplican a una o varias carpetas seleccionadas:

  * **[!UICONTROL Descargar]**: descarga la carpeta y su contenido.
  * **[!UICONTROL Copiar]**: copia la carpeta y su contenido.
  * **[!UICONTROL Mover]**: haga clic en el icono **[!UICONTROL Mover]**, conserve el nombre de la carpeta o renómbrela, haga clic en **[!UICONTROL Destino de Select]** para seleccionar el destino de la carpeta y, a continuación, haga clic en **[!UICONTROL Mover]**.
  * **[!UICONTROL Eliminar]**: elimina la carpeta. Ver [Consideraciones al eliminar elementos](#delete).

* **Ofertas**: las siguientes acciones se aplican a una o más ofertas de imagen seleccionadas:

  * **[!UICONTROL Compartir]**: comparte la oferta de imagen con personas o grupos de la organización.
  * **[!UICONTROL Descargar]**: Descarga la oferta de imagen o la carpeta y su contenido.
  * **[!UICONTROL Ver propiedades]**: muestra las propiedades del elemento. La ficha **[!UICONTROL Básico]** y la ficha **[!UICONTROL Avanzado]** muestran juntas toda la información disponible. Las propiedades se pueden editar y completar con metadatos, estado de publicación y datos de licencia.
  * **[!UICONTROL Editar]**: edita la carpeta o la oferta.
  * **[!UICONTROL Anotar]**: Agrega una nota al recurso. Haga clic en el recurso, seleccione el área donde desee realizar una anotación y, a continuación, escriba la nota.
  * **[!UICONTROL Copiar]**: copia la oferta. Una copia que se edita se convierte en una nueva oferta similar.
  * **[!UICONTROL Mover]**: haga clic en el icono **[!UICONTROL Mover]**, navegue hasta el destino de la oferta o carpeta y, a continuación, haga clic en **[!UICONTROL Mover]**. Por ejemplo, al mover una o más carpetas a otra carpeta, se crean subcarpetas.
  * **[!UICONTROL Eliminar]**: elimina la oferta. Ver [Consideraciones al eliminar elementos](#delete).

## Consideraciones al eliminar elementos {#delete}

Cuando se eliminan ofertas y carpetas, se aplican los siguientes puntos. Para ver los pasos, consulte [Eliminar ofertas o carpetas de imágenes](/help/main/c-experiences/c-manage-content/assets-upload.md#delete-image-offers).

* Se puede eliminar una carpeta completa, con cualquier cantidad de recursos y subcarpetas dentro. Esta característica está disponible en la interfaz de usuario [!DNL Target] y en la interfaz de usuario [!DNL Adobe Experience Cloud Assets].
* Cuando se elimina una carpeta con un gran número de imágenes, el proceso en segundo plano puede tardar varios minutos antes de que la interfaz de usuario se actualice y muestre el estado final. El tiempo depende del número de imágenes, no de su tamaño: una buena estimación es de diez minutos para 2.000 imágenes. Mientras tanto, se pueden continuar otros trabajos y se puede comprobar el estado final más tarde para verificar la eliminación.
* Las carpetas que no estén vacías en la biblioteca **[!UICONTROL Ofertas de imágenes]** se pueden eliminar. Cuando no se hace referencia a ninguna imagen de la carpeta en una actividad, se elimina toda la carpeta y su contenido. Cuando se hace referencia a algunas imágenes de la carpeta en una actividad, se eliminan todas las imágenes sin referencia y se conservan las imágenes referenciadas y las carpetas que las contienen.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-assets-working.md}}
