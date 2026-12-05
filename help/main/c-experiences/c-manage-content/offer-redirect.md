---
keywords: oferta de redireccionamiento;crear oferta de redireccionamiento;añadir oferta de html;Pasar todos los parámetros de URL en el redireccionamiento
description: Obtenga información sobre cómo crear ofertas de redireccionamiento que envían a los visitantes a una página diferente y cómo aplicarlas en las actividades.
title: Crear ofertas de redireccionamiento
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# Crear ofertas de redireccionamiento {#create-redirect-offers}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear ofertas de redireccionamiento que envíen a los visitantes a una página diferente y a aplicarlas en las actividades.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Consulte con el consultor de implementación antes de iniciar pruebas que utilicen ofertas de redireccionamiento.

Una oferta de redireccionamiento envía a los visitantes a una página diferente, en lugar de cambiar fragmentos de contenido dentro de una página. Se adapta a la comparación de dos páginas completamente diferentes, donde una prueba A/B compara la página A con la página B. La actividad **[!UICONTROL Prueba A/B]** tiene dos experiencias: una apunta a la página A predeterminada y la otra usa una oferta de redireccionamiento para enviar al visitante a la página B.

La oferta de redireccionamiento ejecuta código JavaScript que redirige el explorador. El código utiliza el método `window.location.replace();`, de modo que la página desde la que se redirige al visitante no se almacena en el historial del explorador. Por lo tanto, los visitantes pueden seguir utilizando el botón Atrás del explorador. Para pasar el valor de referente de la página de aterrizaje, utilice una oferta de HTML en lugar de una oferta de redireccionamiento.

>[!NOTE]
>
>* Las ofertas de redireccionamiento se pueden crear en la página **[!UICONTROL Ofertas]** > **[!UICONTROL Ofertas de código]** o en el [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md). No se pueden crear ni aplicar en el **[!UICONTROL Compositor de experiencias visuales]** (VEC) porque el contenido se inserta en las ubicaciones de solicitud [!DNL Target], que probablemente no sean apropiadas para una solicitud [!DNL Target] global.
>
>* Las ofertas de redireccionamiento no se pueden usar en mboxes de AJAX (`mboxUpdate`).
>
>* Las ofertas de redireccionamiento en actividades que usan [**[!UICONTROL Analytics como fuente de informes]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) requieren una implementación que cumpla los requisitos mínimos y se aplica más información importante. Ver [Ofertas de redireccionamiento: preguntas más frecuentes sobre A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).
>
>* Para configurar una experiencia de redireccionamiento, consulte [Redireccionar a una dirección URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url).


## Redirigir URL y opciones {#redirect-url-and-options}

La dirección URL y las opciones de una oferta de redireccionamiento definen a dónde se envían los visitantes y qué información se pasa a la página de destino. Ambos procedimientos de creación de esta página los utilizan.

La dirección URL de redireccionamiento debe ser una dirección URL absoluta.

>[!NOTE]
>
>Una oferta de redireccionamiento provoca un bucle infinito si la dirección URL de redireccionamiento también califica al visitante para la misma actividad. Para evitar el bucle, agregue un parámetro de consulta a la dirección URL de redireccionamiento (por ejemplo, `?redirect=true`) y, a continuación, compruebe en la audiencia de la actividad o en la regla de plantilla que este parámetro no está presente. A continuación, el visitante no vuelve a ser calificado para la actividad después de la redirección.

Las siguientes opciones personalizan una oferta de redireccionamiento:

* **[!UICONTROL Incluir todos los parámetros de URL]:** Propaga todos los parámetros de URL presentes en la página anterior a la página a la que se redirige.

  Por ejemplo, una redirección de una página de hombres a una página de categoría de camisas para hombres puede mantener los parámetros dinámicos de la dirección URL, que rastrean si los visitantes llegaron al sitio por correo electrónico, anuncio de banner, anuncio de búsqueda o de forma orgánica. Con esta opción habilitada, la oferta de redireccionamiento de la página `https://www.mycompany.com/mens.html?emailId=123` se convierte automáticamente en `https://www.mycompany.com/mensShirts.html?emailId=123` cuando solo se especificó `https://www.mycompany.com/mensShirts.html` en el cuadro Dirección URL.

* **[!UICONTROL Pasar ID de sesión de mbox]:** Incluye el `sessionId` automáticamente en el redireccionamiento. Esta opción es necesaria para redirigir a un dominio diferente, pero solo cuando la prueba hace clic desde un correo electrónico o hace clic de un dominio a otro. `sessionId` coincide con la cookie del visitante, por lo que se sigue realizando un seguimiento del visitante y se muestra el contenido adecuado.

  Con la configuración de cookies de origen y de terceros, no es necesario pasar el ID de sesión de mbox al cruzar dominios. El ID persiste en la cookie de terceros, por lo que no es necesario en la dirección URL.

## Crear una oferta de redireccionamiento desde la página [!UICONTROL Ofertas de código] {#create-from-code-offers}

Una oferta de redireccionamiento creada en la página **[!UICONTROL Ofertas de código]** envía a los visitantes a una página diferente, por ejemplo, para comparar dos páginas completamente diferentes en una prueba A/B.

1. Haga clic en **[!UICONTROL Ofertas]** y seleccione la pestaña **[!UICONTROL Ofertas de código]**.

1. Haga clic en **[!UICONTROL Crear oferta]** > **[!UICONTROL Oferta de redireccionamiento]**.

   ![Pestaña Ofertas de código de la página Ofertas con el menú Crear oferta abierto y la oferta de redireccionamiento resaltada](assets/offer_redirect_1.png)

1. Introduzca un nombre descriptivo para la oferta.

   Un nombre descriptivo ayuda a los usuarios a localizar rápidamente la oferta en la biblioteca **[!UICONTROL Assets]**.

1. (Condicional) Para una [[!DNL Target Premium] cuenta](/help/main/c-intro/intro.md#premium), seleccione el [espacio de trabajo](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Introduzca la dirección URL absoluta del contenido o del destino al que redirigir.

1. Select muestra las opciones para personalizar la oferta de redireccionamiento. Consulte [URL de redireccionamiento y opciones](#redirect-url-and-options).

   ![Cuadro de diálogo Crear oferta de redireccionamiento con los campos Nombre, Workspace y URL de redireccionamiento, y las opciones Incluir todos los parámetros de URL y Pasar ID de sesión de mbox resaltadas](assets/offer_redirect_2.png)

1. Haga clic en **[!UICONTROL Crear]**.

## Crear una oferta de redireccionamiento en [!UICONTROL Compositor de experiencias basadas en formularios] {#create-from-form-composer}

También se puede crear una oferta de redireccionamiento mientras se crea una actividad en [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md), para enviar a los visitantes de una ubicación en esa actividad a una página diferente.

1. Al crear la actividad, seleccione la ubicación para mostrar la sección **[!UICONTROL Contenido]**.

1. Haga clic en la lista desplegable **[!UICONTROL Contenido]**, haga clic en el icono **[!UICONTROL Más acciones]** ( ![Más acciones](/help/main/assets/icons/MoreSmallList.svg) ) y, a continuación, haga clic en **[!UICONTROL Cambiar oferta de redirección]**.

   ![Menú de contenido de una ubicación en el Compositor de experiencias basadas en formularios con oferta de redirección de cambio resaltada](assets/offer_redirect_3.png)

1. Haga clic en **[!UICONTROL Crear oferta]** > **[!UICONTROL Oferta de redireccionamiento]**.

   ![Cambiar cuadro de diálogo de oferta de redireccionamiento con el menú Crear oferta abierto y Oferta de redireccionamiento resaltada](assets/offer_redirect_4.png)

1. Introduzca un nombre descriptivo para la oferta.

   Un nombre descriptivo ayuda a los usuarios a localizar rápidamente la oferta en la biblioteca **[!UICONTROL Assets]**.

1. Introduzca la dirección URL absoluta del contenido o del destino al que redirigir.

1. Select muestra las opciones para personalizar la oferta de redireccionamiento. Consulte [URL de redireccionamiento y opciones](#redirect-url-and-options).

   ![Cuadro de diálogo Crear oferta de redireccionamiento con los campos Nombre, Workspace y URL de redireccionamiento, y las opciones Incluir todos los parámetros de URL y Pasar ID de sesión de mbox resaltadas](assets/offer_redirect_2.png)

1. Haga clic en **[!UICONTROL Crear]**.

## Usar ofertas de redireccionamiento en actividades {#use-redirect-offers}

Las ofertas de redireccionamiento se aplican con [[!UICONTROL Compositor de experiencias basadas en formularios]](/help/main/c-experiences/form-experience-composer.md), una interfaz no visual para crear experiencias y ofertas. El compositor resulta útil en las actividades **[!UICONTROL Pruebas A/B]**, **[!UICONTROL Segmentación de experiencias]** (XT), **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Recommendations]** cuando **[!UICONTROL Compositor de experiencias visuales]** no está disponible o es práctico, por ejemplo para crear experiencias que usan ofertas de redireccionamiento. Actualmente, las ofertas de redireccionamiento no se pueden aplicar en el **[!UICONTROL Compositor de experiencias visuales]** (VEC).

1. Cree o edite una actividad en **[!UICONTROL Compositor de experiencias basadas en formularios]**.

   Consulte [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md) para obtener instrucciones detalladas paso a paso.

1. Especifique la ubicación y añada los ajustes de audiencia necesarios.

1. Haga clic en la lista desplegable **[!UICONTROL Contenido]**, haga clic en el icono **[!UICONTROL Más acciones]** ( ![Más acciones](/help/main/assets/icons/MoreSmallList.svg) ) y, a continuación, haga clic en **[!UICONTROL Cambiar oferta de redirección]**.

   ![Menú de contenido de una ubicación en el Compositor de experiencias basadas en formularios con oferta de redirección de cambio resaltada](assets/offer_redirect_3.png)

1. Select cambió la oferta de redireccionamiento en el cuadro de diálogo **[!UICONTROL Cambiar oferta de redireccionamiento]** y luego hizo clic en **[!UICONTROL Agregar]**.

   ![Cambiar diálogo de oferta de redireccionamiento con una oferta de redireccionamiento seleccionada y el botón Agregar](assets/offer_redirect_5.png)

1. Termine de configurar la actividad.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
