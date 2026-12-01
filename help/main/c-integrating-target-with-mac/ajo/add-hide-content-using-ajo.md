---
keywords: optimización;personalización;adobe recorrido optimizer;ajo;casos de uso;escenarios;añadir contenido;ocultar contenido;añadir componentes;ocultar componentes
description: Aprenda a agregar u ocultar componentes en la página web mediante [!DNL Adobe Journey Optimizer].
title: Agregar U Ocultar Componentes A Su Página Web En [!DNL Adobe Journey Optimizer]
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#beta newtab=true" tooltip="¿Qué son las características de Beta en [!DNL Adobe Target]?"
feature: Integrations
role: User
level: Intermediate
hide: true
hidefromtoc: true
exl-id: 8c4fba88-908e-4742-ac4b-bdf7f4c882db
TQID: https://experienceleague.adobe.com/sTvR771HCE-lkk9Fg7wXkP2p2ORPYehO23d76hVCOZU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 2%
---
# Agregar u ocultar componentes a la página web

Este caso de uso le ayuda a desbloquear los secretos para aplicar cambios efectivos en el contenido de las pruebas A/B en [!DNL Adobe Journey Optimizer].

Este caso de uso muestra cómo realizar tareas familiares, como pruebas A/B con una [actividad de prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md), utilizando [!DNL Journey Optimizer] en lugar de [!DNL Adobe Target].

Este caso de uso se ha diseñado para mostrar cómo realizar tareas familiares que podría haber realizado con [!DNL Adobe Target], pruebas A/B con una [actividad de prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md), pero con [!DNL Journey Optimizer].

## Ventajas y valor

* **Mejora la participación del usuario**: Capta la atención de los usuarios con un diseño de página optimizado que resalta la información relevante, como las promociones.
* **Mejore la capacidad de detección**: coloque estratégicamente nuevos componentes o contenido en aplicaciones web o móviles para optimizar las acciones y mejorar la navegación.
* **Aumente los puntos de contacto adicionales**: guíe a los usuarios de forma eficaz hacia los eventos de conversión y los objetivos para acelerar el impacto en la empresa.

## Posibles escenarios

* Una compañía de servicios financieros planea agregar un nuevo mosaico en su página de inicio para acceder rápidamente a la calculadora de préstamos, reducir el tiempo de búsqueda y aumentar las solicitudes de préstamos.

* Una compañía de ropa aumentó las conversiones al agregar un nuevo botón de call-to-action en su página web.

## Pasos

>[!NOTE]
>
>Las instrucciones de esta sección resaltan los pasos necesarios para cambiar una imagen y utilizar atributos de perfil para personalizar los mensajes de texto. Para obtener más información sobre las opciones disponibles en el diseñador web de [!DNL Journey Optimizer], consulte [Trabajar con el diseñador web](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank} en la *documentación de Journey Optimizer*.
>
>El vídeo de la parte inferior de la página es especialmente útil.

Siga estos pasos para agregar componentes u ocultarlos en la página web:

1. En [!DNL Adobe Journey Optimizer], haga clic en **Campañas** en el carril izquierdo para mostrar la página de [!UICONTROL Campañas].

   ![Página de aterrizaje de Adobe Journey Optimizer con la pestaña Campañas resaltada.](/help/main/c-integrating-target-with-mac/ajo/assets/ajo-landing-page.png)

1. Haga clic en **[!UICONTROL Crear campaña]** en la esquina superior derecha de la página [!UICONTROL Campañas].

1. Seleccione **[!UICONTROL Programado - Marketing]** (el valor predeterminado) y haga clic en **Crear** para mostrar la página de detalles de [!UICONTROL Campaign].

   ![Página de detalles de la campaña en Adobe Journey Optimizer](/help/main/c-integrating-target-with-mac/ajo/assets/campaign-details.png)

1. En la sección **[!UICONTROL Propiedades]**, proporcione un nombre descriptivo y una descripción opcional para la campaña.

1. (Condicional) En la sección **[!UICONTROL Audiencia]**, haga clic en **[!UICONTROL Seleccionar audiencia]** y elija la audiencia que desee.

   En este caso de uso, puede activar la campaña para [!UICONTROL Todos los visitantes] (opción predeterminada).

1. En la sección **[!UICONTROL Acción]**, elija **[!UICONTROL Web]** en la lista desplegable **[!UICONTROL Acción]** y, a continuación, seleccione o cree una nueva configuración web.

   Una configuración web, o superficie de canal, es una configuración definida por un administrador del sistema. La configuración web contiene todos los parámetros técnicos para enviar el mensaje, como el parámetro de encabezado, subdominio, aplicaciones móviles, etc.

   Para obtener más información, consulte [Configurar superficies de canal](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/configuration/channel-surfaces#set-up-channel-surfaces){target=_blank} en la *documentación de Journey Optimizer*.

1. En la sección **[!UICONTROL Acción]**, haga clic en **[!UICONTROL Editar contenido]** para abrir el sitio web en el diseñador web de [!DNL Journey Optimizer].

   ![Página de aterrizaje de yoga en el sitio web de LUMA](/help/main/c-integrating-target-with-mac/ajo/assets/luma-yoga-landing.png)

1. Para agregar y ocultar un elemento, haga clic en **[!UICONTROL Editar página web]** en el carril derecho.

1. Haga clic en el elemento que desee ocultar y, a continuación, haga clic en el botón [!UICONTROL Ocultar] en el carril derecho.

   El carril derecho muestra la opción que puede realizar en el elemento seleccionado. Estas opciones varían en función del elemento seleccionado.

   ![Botón Ocultar elemento](/help/main/c-integrating-target-with-mac/ajo/assets/hide-element.png)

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

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-add-hide-content-using-ajo.md}}
