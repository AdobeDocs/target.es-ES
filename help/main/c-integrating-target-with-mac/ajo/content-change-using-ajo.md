---
keywords: optimización;personalización;adobe recorrido optimizer;ajo;casos de uso;escenarios;cambio de contenido/prueba ab;atributo de perfil;cambiar imagen;intercambiar imagen
description: Libere los secretos para aplicar pruebas A/B a los cambios de contenido en Adobe Journey Optimizer
title: Cambios de contenido mediante pruebas A/B en [!DNL Adobe Journey Optimizer]
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#beta newtab=true" tooltip="¿Qué son las características de Beta en [!DNL Adobe Target]?"
feature: Integrations
role: User
level: Intermediate
hide: true
hidefromtoc: true
exl-id: e5aed7cd-7701-4133-ac7c-98e528c8a763
TQID: https://experienceleague.adobe.com/IqNBAHefm8J-DEo2fU-Nj19AhcZg-FUPLccs2eC9yPQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: fc314d1d-7cb9-4a38-8dbd-8f9b6478f40d
    internal-label: Content strategy
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '964'
ht-degree: 1%
---
# Cambios de contenido mediante pruebas A/B en [!DNL Adobe Journey Optimizer]

Este caso de uso le ayuda a desbloquear los secretos para aplicar cambios efectivos en el contenido de las pruebas A/B en [!DNL Adobe Journey Optimizer].

Este caso de uso muestra cómo realizar tareas familiares, como pruebas A/B con una [actividad de prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md) en [!DNL Adobe Target], utilizando [!DNL Journey Optimizer] en lugar de [!DNL Adobe Target].

## Ventajas y valor

* **Optimizar la eficacia del contenido**: descubra qué elementos y variaciones de contenido interesan más a sus clientes, lo que aumenta la participación y las conversiones.
* **Decisiones basadas en datos**: Aproveche los datos para tomar decisiones informadas en su estrategia de contenido, lo que garantiza el máximo impacto.
* **Experiencia del usuario personalizada**: Adapte el contenido para satisfacer las preferencias y necesidades únicas de todos los segmentos de audiencia.

## Posibles escenarios

* Una empresa de ropa aumentó las conversiones probando varias imágenes y personalizando las páginas de aterrizaje de la campaña con los nombres de los usuarios en el texto de call-to-action.

* Una empresa de comercio electrónico descubrió que sus miembros con lealtad Gold tenían tasas de conversión más altas probando varias descripciones de productos e imágenes en una página de aterrizaje de campaña, lo que provocó un aumento de las ventas.

## Pasos

>[!NOTE]
>
>Las instrucciones de esta sección resaltan los pasos necesarios para cambiar una imagen y utilizar atributos de perfil para personalizar los mensajes de texto. Para obtener más información sobre las opciones disponibles en el diseñador web de [!DNL Journey Optimizer], consulte [Trabajar con el diseñador web](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank} en la *documentación de Journey Optimizer*.
>
>El vídeo de la parte inferior de la página es especialmente útil.

Para optimizar una página web probando varias imágenes y personalizando mensajes con los nombres de los usuarios mediante un script de perfil:

1. En [!DNL Journey Optimizer], haga clic en **Campañas** en el carril izquierdo para mostrar la página de [!UICONTROL Campañas].

1. Haga clic en **[!UICONTROL Crear campaña]** en la esquina superior derecha de la página [!UICONTROL Campañas].

1. Seleccione **[!UICONTROL Programado - Marketing]** (el valor predeterminado) y haga clic en **Crear** para mostrar la página de detalles de [!UICONTROL Campaign].

1. En la sección **[!UICONTROL Propiedades]**, proporcione un nombre descriptivo y una descripción opcional para la campaña.

1. (Condicional) En la sección **[!UICONTROL Audiencia]**, haga clic en **[!UICONTROL Seleccionar audiencia]** y elija la audiencia que desee.

   En este caso de uso, puede activar la campaña para [!UICONTROL Todos los visitantes] (opción predeterminada).

1. En la sección **[!UICONTROL Acción]**, elija **[!UICONTROL Web]** en la lista desplegable **[!UICONTROL Acción]** y, a continuación, seleccione o cree una nueva configuración web.

   Una configuración web, o superficie de canal, es una configuración definida por un administrador del sistema. La configuración web contiene todos los parámetros técnicos para enviar el mensaje, como el parámetro de encabezado, subdominio, aplicaciones móviles, etc.

   Para obtener más información, consulte [Configurar superficies de canal](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/configuration/channel-surfaces#set-up-channel-surfaces){target=_blank} en la *documentación de Journey Optimizer*.

1. En la sección **[!UICONTROL Acción]**, haga clic en **[!UICONTROL Editar contenido]** para abrir el sitio web en el diseñador web de [!DNL Journey Optimizer].

   Se necesitan dos o más experimentos para las pruebas A/B. Puede utilizar la página de inicio existente como el primer experimento. Los pasos siguientes explican cómo configurar un segundo experimento.

   ![Página de aterrizaje de yoga en el sitio web de LUMA](/help/main/c-integrating-target-with-mac/ajo/assets/luma-yoga-landing.png)

1. Para crear un experimento con el que determinar qué contenido tiene un mejor rendimiento, haga clic en **[!UICONTROL Crear experimento]**.

   Los experimentos de contenido permiten variar el contenido, el asunto o el remitente del mensaje para definir varios tratamientos y determinar la mejor combinación para las audiencias. Para obtener más información, consulte [Crear un experimento de contenido](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/content-management/content-experiment/content-experiment){target=_blank} en la *documentación de Journey Optimizer*.

1. Seleccione una métrica de éxito y haga clic en Acción.

   Haga clic en los iconos de Ayuda para obtener más información y vínculos a artículos relevantes.

1. Haga clic en **[!UICONTROL Agregar tratamiento]** y luego haga clic en **[!UICONTROL Crear]**.

   En este caso de uso, puede dejar la distribución en el 50 % para cada experimento.

1. En la página de detalles de [!UICONTROL Campaign], en **[!UICONTROL Acción]**, haga clic en **[!UICONTROL Editar contenido]**.

1. Haga clic en Web en Tratamiento B.

   Para este caso de uso, mantén [!UICONTROL Tratamiento A] sin cambios para usar la experiencia original como la primera experiencia en la prueba A/B.

1. Haga clic en **[!UICONTROL Editar página web]** en el carril derecho.

   ![Editar página de contenido en la página de aterrizaje de Yoga](/help/main/c-integrating-target-with-mac/ajo/assets/edit-yoga-page.png)

1. Para cambiar la imagen a pantalla completa, haga clic en la imagen que desee cambiar y, a continuación, haga clic en el botón **[!UICONTROL Elegir imagen]**.

   ![Elegir botón de imagen](/help/main/c-integrating-target-with-mac/ajo/assets/choose-image.png)

1. Busque y seleccione la imagen que desee y luego haga clic en **[!UICONTROL Usar esta imagen]**.

   ![Nueva imagen en la página de Yoga](/help/main/c-integrating-target-with-mac/ajo/assets/new-hero-image.png)

1. Para personalizar el mensaje con los nombres de los usuarios mediante atributos de perfil, haga clic en el texto que desee personalizar y, a continuación, haga clic en **[!UICONTROL Agregar Personalization]** para mostrar la página [!UICONTROL Agregar Personalization].

   ![Botón Agregar Personalization.](/help/main/c-integrating-target-with-mac/ajo/assets/add-personalization-button.png)

   Para obtener más información sobre los atributos de perfil, consulte [Introducción al editor de personalización](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/content-management/personalization/expression-editor/personalization-build-expressions){target=_blank} en la *documentación de Journey Optimizer*.

1. Busque y haga clic en el signo más para agregar el atributo de perfil &quot;nombre&quot;, ajuste el texto como desee y haga clic en **[!UICONTROL Guardar]**.

   ![Agregar atributo de perfil para el nombre](/help/main/c-integrating-target-with-mac/ajo/assets/add-profile-attribute-for-name.png)

   Para obtener más información, consulte [Introducción al editor de personalización](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/content-management/personalization/expression-editor/personalization-build-expressions){target=_blank} en la *documentación de Journey Optimizer*.

1. Haga clic en la flecha hacia atrás de la esquina superior izquierda para volver al diseñador web.

   ![Flecha atrás](/help/main/c-integrating-target-with-mac/ajo/assets/back-arrow.png)

1. Haz clic en **[!UICONTROL Revisar para activar]**, asegúrate de que todo se ve según lo esperado y luego haz clic en **Activar**.

## Ver informes

Haga clic en el botón [!UICONTROL Informes] y luego haga clic en el período de informe deseado:

* [!UICONTROL Ver informe de todo el tiempo]
* [!UICONTROL Ver el informe de las últimas 24 horas]

Para obtener más información, consulte [Introducción a la nueva interfaz de informes](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/channel-report/report-gs-cja){target=_blank} en la *documentación de Journey Optimizer*.

>[!MORELIKETHIS]
>
>[Trabaje con el diseñador web](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank} en la *documentación de Journey Optimizer*
>[Crear una campaña](https://experienceleague.adobe.com/es/docs/journey-optimizer-learn/tutorials/create-campaigns/create-a-campaign){target=_blank} en *Tutoriales de Journey Optimizer*

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-content-change-using-ajo.md}}
