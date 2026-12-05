---
keywords: oferta remota;contenido en caché;contenido dinámico;tipo de url
description: Obtenga información sobre cómo crear ofertas remotas que proporcionen contenido alojado fuera de [!DNL Target] y cómo elegir entre ofertas remotas dinámicas y en caché.
title: Crear ofertas remotas
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# Crear ofertas remotas {#create-remote-offers}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear ofertas remotas que proporcionen contenido alojado fuera de [!DNL Target] y a elegir entre ofertas remotas dinámicas y en caché.

>[!ENDSHADEBOX]

Una oferta remota contiene contenido alojado fuera de [!DNL Adobe Target]. [!DNL Target] hace referencia a este contenido y lo envía a los sitios web. El contenido puede residir en un sistema de administración de contenido (CMS) o en otro sistema, por motivos de facilidad de uso o seguridad.

Algunos ejemplos de ofertas remotas son:

* Diferentes versiones de ventas cruzadas
* Mensajes dinámicos de carro de compras
* Formularios
* Calculadoras
* Actualizaciones de la tasa de interés
* Correos electrónicos
* Quioscos
* Asistentes de voz

>[!NOTE]
>
>Las ofertas remotas se pueden crear en la página **[!UICONTROL Ofertas]** > **[!UICONTROL Ofertas de código]** o en el [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md). No se pueden crear ni aplicar en el **[!UICONTROL Compositor de experiencias visuales]** (VEC) porque el contenido se inserta en las ubicaciones de solicitud [!DNL Target], que probablemente no sean apropiadas para una solicitud [!DNL Target] global.

## Prácticas recomendadas para utilizar ofertas remotas {#section_7718512D08E14121B6F6B8C38134F4BC}

Las siguientes prácticas recomendadas se aplican a ofertas remotas en actividades.

* Las ofertas remotas son compatibles con:

  * Actividades A/B
  * Actividades de segmentación de experiencias (XT)
  * Flujos de trabajo basados en formularios

* Las ofertas remotas no son compatibles con:

  * [Características principales](/help/main/c-intro/intro.md#premium): Automated Personalization (AP), Segmentación automática y Recommendations
  * Multivariate Testing (MVT), que depende del VEC, y el VEC no admite ofertas remotas

* Cuando la oferta reside en el mismo dominio que las solicitudes de [!DNL Target], la opción **[!UICONTROL En el sitio en la caché]** permite direcciones URL relativas para la ubicación de la oferta. Cuando la actividad pasa de los servidores de ensayo a la producción, el contenido permanece accesible sin un cambio manual de la dirección URL.

* Para una prueba que involucre datos generados dinámicamente por el servidor, la opción **[!UICONTROL Dinámica in situ]** podría ser la correcta.
* Para probar solamente la apariencia del contenido de ofertas remotas existente, use **[!UICONTROL Compositor de experiencias visuales]** para cambiar la apariencia del contenido devuelto desde el sistema de administración de contenido.
* La [matriz de selección de ofertas remotas](#reference_B23BEDD29DDD47709A7651AFD27E776B) ayuda a elegir el tipo de oferta que mejor se adapte a un caso específico. Si tiene alguna pregunta, consulte con el representante de cuentas.

## [!UICONTROL Direcciones URL en caché] y [!UICONTROL dinámicas en el sitio] {#url-type}

El tipo de dirección URL de una oferta remota determina si el contenido se proporciona desde [!DNL Target] o desde el sistema que lo aloja.

### [!UICONTROL Dirección URL almacenada en caché] in situ {#onsite-cached}

El contenido de una oferta remota en caché se suministra desde [!DNL Target].

Cada dos horas, [!DNL Target] busca el contenido en la dirección URL remota y lo almacena dentro de [!DNL Target]. Cuando los visitantes cargan un sitio con una experiencia que incluye la oferta remota, [!DNL Target] ofrece la oferta.

Las ofertas remotas en caché proporcionan una seguridad mejorada: un usuario que haya iniciado sesión en [!DNL Target] no podrá cambiar el contenido. Para cambiar el contenido, es necesario iniciar sesión en el sistema de gestión de contenido o en otro sistema y cambiarlo desde allí.

Una oferta remota en caché acepta una dirección URL absoluta o relativa.

### [!UICONTROL Dirección URL dinámica en el sitio] {#onsite-dynamic}

Una oferta remota dinámica se suministra desde el sistema de administración de contenido o desde otro sistema en lugar de desde [!DNL Target].

En lugar de contenido que se almacena en caché periódicamente y que [!DNL Target] entrega cada vez que los visitantes cargan el sitio, una oferta remota dinámica llama al sistema que aloja el contenido. Se puede pasar información específica en esa llamada, por lo que la oferta devuelta puede ser dinámica o diferente para cada usuario. Por ejemplo, cuando un usuario inicia sesión en un sitio web de tarjeta de crédito con una experiencia que incluye una oferta remota dinámica, se pueden pasar a la dirección URL parámetros con la información de cuenta del usuario. El sitio web puede proporcionar información específica del usuario, como el saldo de la cuenta.

Para agregar una o más [!DNL Target] solicitudes o parámetros de solicitud, haga clic en **[!UICONTROL Agregar parámetro]**.

### Funcionamiento de las ofertas remotas dinámicas {#concept_CC2A969420B34364A9FA78C1CE251818}

Las ofertas remotas dinámicas utilizan la tecnología de página dinámica del sitio para pasar valores a la oferta.

La oferta se ejecuta después de que se represente la página. Un iFrame invisible recopila los datos, los copia fuera del marco y los inserta en la página con los valores pasados.

![Diagrama de los cinco pasos de una oferta remota dinámica entre el explorador del visitante, el sitio web y Target](assets/remote_offer_howitworks_2.png)

1. El explorador del visitante solicita una página del servidor.
1. El explorador procesa la página, incluidos los mboxes.
1. La llamada `mboxCreate` incluye los parámetros necesarios para procesar el contenido dinámico.
1. [!DNL Target] devuelve una dirección URL con la ubicación del contenido dinámico y sus parámetros, y establece un iFrame en el área de mbox.
1. El explorador solicita la dirección URL y procesa el contenido en la página.

### Matriz de selección de ofertas remotas {#reference_B23BEDD29DDD47709A7651AFD27E776B}

La matriz de selección de ofertas remotas ayuda a decidir qué tipo de oferta remota elegir: **[!UICONTROL En caché]** o **[!UICONTROL Dinámica in situ]**.

| Función | Almacenamiento en caché in situ | Dinámico in situ |
|--- |--- |--- |
| Se actualiza cada vez que un visitante hace una solicitud | No | Sí |
| Actualizaciones de contenido | En caché cada dos horas | Se actualiza de forma inmediata en cada solicitud |
| Tiempo de carga | Más rápido | Más lento debido al procesamiento de solicitudes |
| Se puede ver JavaScript en la página | Sí | No, pero se puede transmitir por URL |
| Las ofertas pueden incluir JavaScript | Sí | Sí |
| URL de la oferta | Absoluto o relativo | Relativo |
| Equipo solicitante | Servidores de Adobe | El equipo del visitante, que lleva las cookies del visitante |

## Crear una oferta remota desde la página [!UICONTROL Ofertas de código] {#create-from-code-offers}

Una oferta remota creada en la página **[!UICONTROL Ofertas de código]** hace referencia al contenido alojado en un CMS o en otro sistema, para que [!DNL Target] pueda entregar este contenido en las actividades.

1. Haga clic en **[!UICONTROL Ofertas]** y seleccione la pestaña **[!UICONTROL Ofertas de código]**.
1. Haga clic en **[!UICONTROL Crear oferta]** > **[!UICONTROL Oferta remota]**.

   ![Cambiar diálogo de oferta de redireccionamiento con una oferta de redireccionamiento seleccionada y el botón Agregar](assets/remote_offer_2.png)

1. En el cuadro de diálogo **[!UICONTROL Crear oferta remota]**, escriba un nombre descriptivo para la oferta.

   Un nombre descriptivo ayuda a los usuarios a localizar rápidamente la oferta en la biblioteca **[!UICONTROL Ofertas]**.

1. (Condicional) Para una [[!DNL Target Premium] cuenta](/help/main/c-intro/intro.md#premium), seleccione el [espacio de trabajo](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Select el tipo de dirección URL **[!UICONTROL En la caché del sitio]** o **[!UICONTROL Dinámica en el sitio]**. Ver [URL dinámicas en el sitio y en caché](#url-type).

   ![Cambiar diálogo de oferta de redireccionamiento con una oferta de redireccionamiento seleccionada y el botón Agregar](assets/remote_offer_1.png)

1. Introduzca la dirección URL remota de la oferta.

1. Haga clic en **[!UICONTROL Crear]**.

## Crear una oferta remota en [!UICONTROL Compositor de experiencias basadas en formularios] {#create-from-form-composer}

También se puede crear una oferta remota mientras se crea una actividad en [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md) para usar el contenido alojado directamente en una ubicación de esa actividad.

1. Al crear la actividad, seleccione la ubicación para mostrar la sección **[!UICONTROL Contenido]**.

1. Haga clic en la lista desplegable **[!UICONTROL Contenido]**, haga clic en el icono **[!UICONTROL Más acciones]** ( ![Más acciones](/help/main/assets/icons/MoreSmallList.svg) ) y, a continuación, haga clic en **[!UICONTROL Cambiar oferta remota]**.

   ![Cambiar diálogo de oferta de redireccionamiento con una oferta de redireccionamiento seleccionada y el botón Agregar](assets/remote_offer_3.png)

1. Haga clic en **[!UICONTROL Crear oferta]** > **[!UICONTROL Oferta remota]**.

   ![Cambiar diálogo de oferta de redireccionamiento con una oferta de redireccionamiento seleccionada y el botón Agregar](assets/remote_offer_4.png)

1. Introduzca un nombre descriptivo para la oferta.

   Un nombre descriptivo ayuda a los usuarios a localizar rápidamente la oferta en la biblioteca **[!UICONTROL Assets]**.

1. (Condicional) Para una [[!DNL Target Premium] cuenta](/help/main/c-intro/intro.md#premium), seleccione el [espacio de trabajo](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Select el tipo de dirección URL **[!UICONTROL En la caché del sitio]** o **[!UICONTROL Dinámica en el sitio]**. Ver [URL dinámicas en el sitio y en caché](#url-type).

   ![Cambiar diálogo de oferta de redireccionamiento con una oferta de redireccionamiento seleccionada y el botón Agregar](assets/remote_offer_1.png)

1. Introduzca la dirección URL remota de la oferta.

1. Haga clic en **[!UICONTROL Crear]**.

## Usar ofertas remotas en actividades {#use-remote-offers}

Las ofertas remotas se aplican con [[!UICONTROL Compositor de experiencias basadas en formularios]](/help/main/c-experiences/form-experience-composer.md), una interfaz no visual para crear experiencias y ofertas. El compositor es útil en las actividades **[!UICONTROL Pruebas A/B]**, **[!UICONTROL Segmentación de experiencias]** (XT), **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Recommendations]** cuando el **[!UICONTROL Compositor de experiencias visuales]** no está disponible o es práctico, por ejemplo para crear experiencias que usan ofertas remotas. Actualmente, las ofertas remotas no se pueden aplicar en el **[!UICONTROL Compositor de experiencias visuales]** (VEC).

1. Cree o edite una actividad en **[!UICONTROL Compositor de experiencias basadas en formularios]**.

   Consulte [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md) para obtener instrucciones detalladas paso a paso.

1. Especifique la ubicación y añada los ajustes de audiencia necesarios.

1. Haga clic en la lista desplegable **[!UICONTROL Contenido]**, haga clic en el icono **[!UICONTROL Más acciones]** ( ![Más acciones](/help/main/assets/icons/MoreSmallList.svg) ) y, a continuación, haga clic en **[!UICONTROL Cambiar oferta remota]**.

   ![Cambiar diálogo de oferta de redireccionamiento con una oferta de redireccionamiento seleccionada y el botón Agregar](assets/remote_offer_3.png)

1. Select la oferta remota en el cuadro de diálogo **[!UICONTROL Cambiar oferta remota]** y, a continuación, haga clic en **[!UICONTROL Agregar]**.

1. Termine de configurar la actividad.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
