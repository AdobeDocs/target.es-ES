---
keywords: parámetros personalizados;parámetros personalizados de target;targetpageparams;segmentación de parámetros mbox
description: Aprenda a pasar parámetros personalizados a [!DNL Adobe Target] para su uso en audiencias.
title: ¿Puedo segmentar visitantes en función de parámetros personalizados?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '572'
ht-degree: 11%
---
# Parámetros personalizados {#custom-parameters}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una audiencia basada en parámetros personalizados pasados a [!DNL Adobe Target] y qué debe tener en cuenta al segmentarlos.

>[!ENDSHADEBOX]

Los parámetros personalizados son parámetros de mbox en [!DNL Adobe Target]. Cualquier parámetro de mbox que se pase a mboxes o que se pase con la función `targetPageParams` aparecerá en la categoría **[!UICONTROL Personalizado]** para su uso en audiencias. Para obtener más información, consulte [Pasar parámetros a un mbox global](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=es){target=_blank}.

Al crear una audiencia personalizada basada en un parámetro de mbox, `mboxParameter` ya no solicita `mboxName`. El nombre del mbox es ahora opcional. Este cambio permite usar parámetros de varios mboxes o hacer referencia a un parámetro que aún no se haya registrado en el perímetro.

## Crear una audiencia basada en un parámetro personalizado {#create}

Cree la audiencia para segmentar visitantes en función del valor de un parámetro de mbox, independientemente de qué mbox lo pase.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.

1. Asigne un nombre a la audiencia y añada una descripción opcional.

1. Arrastre y suelte **[!UICONTROL Custom]** en el panel del generador de audiencias y, a continuación, seleccione el parámetro que desee de una de las siguientes maneras:

   * Select un nombre de parámetro de la lista, empiece a escribir los primeros caracteres del nombre del parámetro o escriba el nombre completo del parámetro.
   * Si el nombre del mbox es conocido pero no el nombre del parámetro, usa la lista desplegable **[!UICONTROL Filtrar por]** para filtrar por un mbox conocido que pase el parámetro deseado.

   Con cualquiera de los métodos de selección, no hay ningún vínculo entre el mbox y el parámetro. La audiencia funciona según el parámetro en todos los mboxes que pasan dicho parámetro. Si se edita una audiencia existente, los criterios de filtrado se muestran con el nombre de mbox proporcionado durante la creación.

   >[!NOTE]
   >
   >El mbox seleccionado de la lista desplegable **[!UICONTROL Filtrar por]** no se guardará al crear la actividad. Esta opción solo filtra los parámetros basados en el mbox seleccionado.

1. Elija un evaluador:

   * Para comparar valores: Contiene (sin distinción de mayúsculas y minúsculas), No contiene (sin distinción de mayúsculas y minúsculas), Es igual a, No es igual a, Es mayor que, Es mayor o igual que, Es menor que, Es menor o igual que, Comienza con, Finaliza con.
   * Para comprobar si existe un parámetro o su valor: el parámetro está presente, el parámetro no está presente, el valor del parámetro está presente, el valor del parámetro no está presente, el parámetro o el valor no está presente.

   ![Público de parámetros personalizados](assets/custom.png)

1. Introduzca cada valor en una línea nueva.

1. (Opcional) Configure reglas adicionales para la audiencia.

1. Haga clic en **[!UICONTROL Finalizado]**.

## Tarjeta de definición de audiencia {#definition-card}

La tarjeta emergente de detalles de [definición](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780) de la audiencia muestra el nombre del parámetro en la sección **[!UICONTROL Reglas]**. No hay ninguna referencia al mbox utilizado para el filtrado.

>[!NOTE]
>
>Para audiencias personalizadas creadas antes de la versión 18.5.1 de [!DNL Target] (22 de mayo de 2018), los nombres de mbox no se muestran en la tarjeta emergente de definición de la audiencia. Vuelva a guardar la audiencia personalizada para mostrar el nombre del mbox en la tarjeta.

## Consideraciones {#considerations}

* Los públicos y actividades se evalúan para un mbox específico. Por ejemplo, si el mbox global pasa un determinado parámetro pero el mbox regional no, la actividad o la audiencia orientada a ese parámetro no será calificada para el mbox regional.
* La segmentación no se evalúa en parámetros de mbox internos como mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId y mboxVersion.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
