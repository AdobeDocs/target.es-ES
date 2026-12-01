---
keywords: compositor de experiencias basadas en formularios;compositor basado en formularios;refinamientos
description: Aprenda a utilizar el Compositor de experiencias basadas en formularios de Adobe [!DNL Target] para la creación de experiencias no visuales. Utilice este compositor cuando el VEC no esté disponible o su uso no sea práctico.
title: ¿Cómo utilizo el Compositor de experiencias basadas en formularios?
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# Compositor de experiencias basadas en formularios {#form-experience-composer}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear experiencias y ofertas para una actividad con [!DNL Adobe Target] **[!UICONTROL Compositor de experiencias basadas en formularios]**.

>[!ENDSHADEBOX]

**[!UICONTROL Compositor de experiencias basadas en formularios]** es una interfaz no visual para crear experiencias y ofertas en una actividad. Utilícelo para las actividades **[!UICONTROL Prueba A/B]**, **[!UICONTROL Segmentación de experiencias]**, **[!UICONTROL Automated Personalization]** y **[!UICONTROL Recommendations]** cuando el **[!UICONTROL Compositor de experiencias visuales]** (VEC) no esté disponible o no sea práctico; por ejemplo, para entregar experiencias y ofertas en correos electrónicos, kioscos y asistentes de voz.

Una actividad **[!UICONTROL Recommendations]** no contiene experiencias. En su lugar, seleccione los criterios y el diseño. Cuando se seleccionan varios criterios o diseños, [!DNL Target] genera las experiencias automáticamente.

## Abra el compositor

Empiece por el cuadro de diálogo de creación de actividades para abrir el **[!UICONTROL Compositor de experiencias basadas en formularios]**.

1. Haga clic en **[!UICONTROL Crear actividad]** y seleccione el tipo de actividad: **[!UICONTROL Prueba A/B]**, **[!UICONTROL Segmentación de experiencias]**, **[!UICONTROL Automated Personalization]** o **[!UICONTROL Recommendations]**.

1. En el cuadro de diálogo **[!UICONTROL Crear actividad]**, seleccione **[!UICONTROL Formulario]**.

   ![](assets/form_1.png)

1. (Condicional) Para [!DNL Target Premium] clientes, selecciona un [espacio de trabajo](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) de la lista desplegable **[!UICONTROL Elegir Workspace]**.

   La opción **[!UICONTROL Elegir Workspace]** es una característica de [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) y podría no mostrarse con una licencia de [!DNL Target Standard].

1. Seleccione una propiedad.

1. Haga clic en **[!UICONTROL Crear]**.

   Se abre el compositor. La pantalla difiere para una actividad de **[!UICONTROL Recommendations]**, porque ese tipo de actividad no tiene experiencias.

## Configurar la actividad

Cada actividad necesita un nombre, al menos una ubicación y las audiencias que cumplen los requisitos para ella.

1. Haga clic en el icono **[!UICONTROL Rename]** ( ![Rename icon](/help/main/assets/icons/MoreSmallListVert.svg) ), haga clic en **[!UICONTROL Rename]**, escriba un nombre para la actividad y haga clic en **[!UICONTROL Guardar]**.

   {{activity-name-rules}}

1. En el menú desplegable **[!UICONTROL Seleccionar ubicación]**, seleccione una ubicación de la lista de ubicaciones disponibles.

   También se puede introducir una ubicación que no aparezca en la lista, por ejemplo, cuando el mbox aún no se ha creado ni visualizado en una página. Introduzca el nombre de la ubicación con cuidado: si la ortografía o el uso de mayúsculas difieren de la llamada de mbox, la actividad no se entregará. Se guardará una ubicación introducida manualmente en la lista de ubicaciones de esa actividad, de modo que se pueda seleccionar de nuevo en la lista desplegable **[!UICONTROL Seleccionar ubicación]**.

   >[!NOTE]
   >
   >Las ubicaciones introducidas manualmente solo se guardan en el contexto de la actividad. Se crea cuando se realiza una llamada de entrega de contenido. Después, está disponible en otras actividades, en audiencias y en otras listas desplegables de ubicaciones.

   ![](assets/form_2.png)

1. Haga clic en **[!UICONTROL Agregar refinamientos de audiencia]**, seleccione una o más [audiencias](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522) y luego haga clic en **[!UICONTROL Listo]**.

   En **[!UICONTROL Compositor de experiencias basadas en formularios]**, se han reemplazado los refinamientos por la funcionalidad completa de la audiencia. Los refinamientos de las actividades existentes se migraron a [audiencias solo de actividad](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483).

## Añadir contenido a una ubicación {#add-content}

En el menú avanzado ( ![icono de menú avanzado](/help/main/assets/icons/MoreSmallList.svg) ) de la sección **[!UICONTROL Contenido]**, seleccione el tipo de contenido que desea enviar en la ubicación y, a continuación, especifique ese contenido. Las opciones disponibles dependen del tipo de actividad.

![](assets/form_3.png)

### Seleccionar contenido existente

Utilice estas opciones para entregar contenido que ya existe en [!DNL Target].

* **[!UICONTROL Cambiar oferta de HTML]**: seleccione una oferta de HTML existente.
* **[!UICONTROL Cambiar oferta JSON]**: seleccione una oferta JSON existente.
* **[!UICONTROL Cambiar oferta de imagen]**: seleccione una imagen que esté guardada en la biblioteca de contenido [!DNL Target]. Para añadir un vínculo a la imagen (pulsación, destino, página de aterrizaje, etc.):

  1. Haga clic en **[!UICONTROL Cambiar oferta de imagen]**.
  1. Seleccione la imagen y haga clic en **[!UICONTROL Editar vínculos]**.
  1. Escriba la dirección URL o seleccione la página del sitio y haga clic en **[!UICONTROL Actualizar]**.

* **[!UICONTROL Cambiar fragmento de experiencia]**: seleccione un fragmento de experiencia. Ver [Fragmentos de experiencias](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).
* **[!UICONTROL Cambiar fragmento de contenido]**: seleccione un fragmento de contenido. Ver [Fragmentos de contenido](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md).
* **[!UICONTROL Cambiar oferta de redireccionamiento]**: seleccione una oferta de redireccionamiento existente. Ver [Crear ofertas de redireccionamiento](/help/main/c-experiences/c-manage-content/offer-redirect.md).
* **[!UICONTROL Cambiar oferta remota]**: seleccione una oferta remota existente. Ver [Crear ofertas remotas](/help/main/c-experiences/c-manage-content/about-remote-offers.md).

### Crear contenido nuevo

Utilice estas opciones para crear una nueva oferta de código para la ubicación.

**Crear una oferta de HTML:**

1. En el menú avanzado (![icono de menú avanzado](/help/main/assets/icons/MoreSmallList.svg) ) de la sección **[!UICONTROL Contenido]**, haga clic en **[!UICONTROL Crear oferta de HTML]**.
1. Introduzca un nombre de oferta.
1. Escriba o pegue el código HTML en el cuadro **[!UICONTROL Código]**.
1. Haga clic en **[!UICONTROL Guardar]**.

**Crear una oferta JSON:**

1. En el menú avanzado (![icono de menú avanzado](/help/main/assets/icons/MoreSmallList.svg) ) de la sección **[!UICONTROL Contenido]**, haga clic en **[!UICONTROL Crear oferta JSON]**.

1. Introduzca un nombre de oferta.

1. Escriba o pegue el código JSON en el cuadro **[!UICONTROL Código]**.

1. Haga clic en **[!UICONTROL Guardar]**.

### Añadir una recomendación o una decisión de oferta

* **[!UICONTROL Agregar recomendación]**: disponible para las actividades de **[!UICONTROL Recommendations]**. Seleccione el tipo de página y, a continuación, siga los pasos de la interfaz. La tarjeta de criterios seleccionada también incluye un vínculo directo para editar dichos criterios. Consulte [Crear una actividad de Recommendations](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity).
* **[!UICONTROL Agregar decisión de oferta]**: disponible en la página **[!UICONTROL Segmentación]** del flujo de trabajo guiado de tres pasos, solo para actividades manuales de **[!UICONTROL Prueba A/B]** y **[!UICONTROL Segmentación de experiencias]** (XT). Agrega una oferta creada en [!DNL Adobe Journey Optimizer] a la actividad para ofrecer la mejor oferta dinámica y experiencia con Offer Decisioning. Ver [Usar decisiones de oferta](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md).

## Completar la actividad

Una vez definido el contenido, añada más ubicaciones si es necesario y continúe con el flujo de trabajo de la actividad.

1. (Opcional, para las actividades de **[!UICONTROL Prueba A/B]**, **[!UICONTROL Automated Personalization]** y **[!UICONTROL Segmentación de experiencias]**) Para entregar contenido en ubicaciones adicionales, haga clic en **[!UICONTROL Agregar ubicación]**, y después configure la ubicación y el contenido.

1. Haga clic en **[!UICONTROL Siguiente]** y complete los pasos restantes para el tipo de actividad:

   * [Crear una prueba A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [Crear una actividad de segmentación de experiencias](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [Crear una actividad de Recommendations](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## Vídeo de formación: Compositor basado en formularios ![Distintivo de tutorial](/help/main/assets/tutorial.png)

Este vídeo muestra los siguientes temas:

* Cree una actividad con **[!UICONTROL Compositor de experiencias basadas en formularios]**.
* Sepa cuándo usar **[!UICONTROL Compositor de experiencias basadas en formularios]** en lugar de **[!UICONTROL Compositor de experiencias visuales]**.
* Use refinamientos para segmentar una ubicación.

>[!VIDEO](https://video.tv.adobe.com/v/3507883?captions=spa)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
