---
keywords: Información de IA;Experimentation Accelerator;oportunidades;resumen de la actividad
description: Aprenda a utilizar las perspectivas y oportunidades de optimización generadas por IA desde Experimentation Accelerator en la Información general de actividad de Adobe Target.
title: Información sobre IA en la Información general de actividad
feature: Activities
role: User
level: Intermediate
badge: label="Beta" type="Informative"
source-git-commit: 5c3a0070479fafcf7a8f7591c1afba29adbf6449
workflow-type: tm+mt
source-wordcount: '881'
ht-degree: 31%
---
# Información de IA {#ai-insights}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a usar el menú de **[!UICONTROL perspectivas de IA]** de [!DNL Adobe Target] **[!UICONTROL Información general de la actividad]** para revisar las lecciones aprendidas durante los experimentos, comparar tratamientos e identificar oportunidades de optimización.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Actualmente, la función de perspectivas de IA está disponible como función beta.
></br>
>La sección **[!UICONTROL Información de IA]** solo está disponible para las actividades de **[!UICONTROL Prueba A/B]** con asignación de tráfico **[!UICONTROL Manual]**.

El menú **[!UICONTROL Información de IA]** de su **[!UICONTROL Información general de actividad]** le proporciona acceso a información y oportunidades de optimización. Utilice esta pestaña para revisar las lecciones aprendidas durante los experimentos, comparar tratamientos e identificar cambios que puedan mejorar las tasas de conversión.

El titular **[!UICONTROL Estado de actividad]** de la ficha **[!UICONTROL Información de IA]** muestra el estado de la actividad, las recomendaciones y las advertencias para ayudarle a decidir el siguiente paso:

* **Estado**: La relevancia estadística, la experiencia inicial y el tiempo estimado hasta la relevancia.
* **[!UICONTROL Recomendación]**: el paso siguiente sugerido, por ejemplo detener la actividad e implementar la experiencia ganadora, o detener una actividad que probablemente no alcance importancia.
* **Advertencias**: Problemas como la falta de vistas o resultados, la lentitud del tráfico o el alza negativa alta.

Las recomendaciones son solo informativas. [!DNL Target] no detiene una actividad ni implementa una experiencia automáticamente.

![](assets/ai-insights-activity-status.png)

## Configuración de los datos y oportunidades de la IA

>[!CONTEXTUALHELP]
>id="target_ai_insights"
>title="Datos"
>abstract="Los datos son resultados generados por la IA que están disponibles cuando su experimento alcanza relevancia estadística."

>[!CONTEXTUALHELP]
>id="target_ai_insights_primary_metric"
>title="Métrica principal"
>abstract="La métrica principal se extrae automáticamente de la configuración de creación de informes. Para realizar cambios, modifique la métrica de objetivos en Objetivos y Configuración."

>[!CONTEXTUALHELP]
>id="target_ai_insights_hypothesis"
>title="Hipótesis"
>abstract="La hipótesis es una afirmación que usted define que explica el resultado esperado del experimento. Incluya una descripción de lo que se está cambiando y dónde. Posteriormente, indique qué métrica espera cambiar y cómo."

>[!CONTEXTUALHELP]
>id="target_ai_insights_treatment_details"
>title="Detalles de la experiencia"
>abstract="Los detalles de la experiencia muestran cómo es una experiencia cuando un usuario cumple sus requisitos. Puede revisar estas imágenes para todos los experimentos. Algunos experimentos pueden pedirle que confirme la imagen o que la sustituya si es necesario."

>[!CONTEXTUALHELP]
>id="target_ai_insights_primary_metric"
>title="Métrica principal"
>abstract="La métrica principal se extrae automáticamente de la configuración de creación de informes. Para realizar cambios, modifique la métrica de objetivos en Objetivos y Configuración."

>[!CONTEXTUALHELP]
>id="target_ai_insights_hypothesis"
>title="Hipótesis"
>abstract="La hipótesis es una afirmación que usted define que explica el resultado esperado del experimento. Incluya una descripción de lo que se está cambiando y dónde. Posteriormente, indique qué métrica espera cambiar y cómo."

>[!CONTEXTUALHELP]
>id="target_ai_insights_opportunities"
>title="Oportunidades"
>abstract="Las oportunidades de experimento son ideas de tratamiento sugeridas por la IA basadas en patrones de IA encontrados en las capturas de pantalla y resultados del experimento."

>[!CONTEXTUALHELP]
>id="target_ai_insights_treatment_details"
>title="Detalles del tratamiento"
>abstract="Los detalles del tratamiento muestran imágenes de cómo es un tratamiento cuando un usuario cumple sus requisitos. Puede revisar estas imágenes para todos los experimentos. Algunos experimentos pueden pedirle que confirme la imagen o que la sustituya si es necesario."

Antes de poder acceder a las perspectivas y oportunidades generadas por la IA, primero debe configurar su actividad confirmando la métrica, la hipótesis y las capturas de pantalla de experiencia principales.

La métrica principal se extrae automáticamente de la configuración de creación de informes y depende de cómo configure los Objetivos y la configuración. Debe crear la hipótesis en el panel de perspectivas de IA. [Más información](../c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

1. Abra su actividad en [!DNL Adobe Target].

1. Select usa el menú **[!UICONTROL Información de IA]** para abrir el panel de configuración.

1. Haga clic en ![](assets/do-not-localize/Smock_Edit_18_N.svg) para crear una hipótesis para su experimento.

   ![](assets/ai-insights-7.png)

1. Escriba su hipótesis describiendo los cambios realizados y cómo afectarán a la métrica principal.

   Haga clic en **[!UICONTROL Guardar]**.

1. En **[!UICONTROL Detalles de la experiencia]**, haga clic en una tarjeta para agregar una captura de pantalla para sus experiencias.

   >[!NOTE]
   >Es posible que algunas imágenes ya se hayan capturado automáticamente. Si es así, confirma la captura de pantalla haciendo clic en **[!UICONTROL Confirmar]**.

   ![](assets/ai-insights-1.png)

1. Select **[!UICONTROL Cargue la imagen]** para cargar una captura de pantalla preferida de sus archivos locales para cada experiencia.

   ![](assets/ai-insights-2.png)

1. Copie el vínculo de vista previa o ábralo directamente para previsualizar la experiencia.

1. Una vez que cada experiencia tenga una captura de pantalla, revisa los detalles y haz clic en **[!UICONTROL Confirmar]** para completar la configuración.

Una vez completada la configuración, la actividad estará lista para generar oportunidades. Las perspectivas están disponibles después de que el experimento tenga datos suficientes para la validación estadística y de que se hayan confirmado los detalles necesarios del experimento.

## Datos {#insights}

>[!CONTEXTUALHELP]
>id="target_ai_insights_insights"
>title="Datos"
>abstract="Los datos del experimento son aprendizajes generados por la IA que están disponibles cuando el experimento alcanza relevancia estadística."

Las perspectivas del experimento son aprendizajes generados por IA derivados de este experimento. Estas perspectivas están disponibles una vez que el experimento alcanza la relevancia estadística y proporcionan un contexto sobre lo que ha contribuido a su éxito. Resaltan los atributos clave presentes en la experiencia ganadora que son distintos del control y que probablemente influyeron en el resultado.

1. Haga clic en la tarjeta para acceder al menú **[!UICONTROL Perspectivas]**.

   ![](assets/ai-insights-3.png)

1. Examine sus perspectivas generadas por IA para revisar el aprendizaje del experimento y comparar la experiencia ganadora con el control.

   ![](assets/ai-insights-4.png)

1. En **[!UICONTROL ¿Qué hizo que esta experiencia ganara?]**, revise los detalles que explican por qué esta experiencia superó al control.

## Oportunidades

>[!CONTEXTUALHELP]
>id="target_ai_insights_opportunities"
>title="Oportunidades"
>abstract="Las oportunidades del experimento son ideas de experiencias sugeridas por la IA basadas en patrones de IA encontrados en capturas de pantalla y resultados del experimento."

El panel **[!UICONTROL Oportunidades]** muestra recomendaciones generadas por IA diseñadas para mejorar el rendimiento de las pruebas y alinearse con objetivos y KPI empresariales más amplios.

1. Examine las oportunidades sugeridas y seleccione la que desee revisar.

   ![](assets/ai-insights-5.png)

1. Select ofrece la oportunidad de abrir la ventana Detalles de la oportunidad, que describe una experiencia o variación específica. Esta vista incluye:

   * La imagen de la experiencia actual utilizada para generar la oportunidad.

   * Una hipótesis generada por IA que explica el resultado esperado de la experiencia sugerida y por qué puede mejorar el rendimiento.

   * Directrices sobre cómo implementar la recomendación en su experiencia y medir el efecto en la métrica seleccionada.

   ![](assets/ai-insights-6.png)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-ai-insights.md}}
