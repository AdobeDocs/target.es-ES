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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '508'
ht-degree: 39%
---
# Parámetros personalizados

Los parámetros personalizados son parámetros de mbox en [!DNL Adobe Target]. Si pasa algún parámetro de mbox a mboxes, o usa la función `targetPageParams`, ese parámetro aparecerá aquí para su uso en audiencias.

Para obtener más información, consulte [Pasar parámetros a un mbox global](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=es){target=_blank}.

Al crear un público personalizado basado en un parámetro de mbox, `mboxParameter` ya no le pide que especifique un valor para `mboxName`. El nombre del mbox es ahora opcional. Este cambio le permite usar parámetros de varios mboxes o hacer referencia a un parámetro que aún no se haya registrado en el perímetro.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.
1. Asigne un nombre a la audiencia y añada una descripción opcional.
1. Arrastre y suelte **[!UICONTROL Custom]** en el Generador de audiencias.

   Para seleccionar el parámetro deseado:

   * Al crear una audiencia, seleccione un nombre de parámetro en la lista, empiece a escribir los primeros caracteres del nombre de parámetro deseado o escriba el nombre completo del parámetro deseado.
   * Si recuerda el nombre del mbox, pero no el nombre del parámetro, use la lista desplegable **[!UICONTROL Filtrar por]** para filtrar por un mbox conocido que pase el parámetro deseado.

   Con ninguno de estos métodos existe vínculo entre el mbox y el parámetro. La audiencia funciona según el parámetro en todos los mboxes que pasan dicho parámetro.

   >[!NOTE]
   >
   >El mbox que seleccione en la lista desplegable **[!UICONTROL Filtrar por]** no se guardará al crear la actividad. Esta opción le permite filtrar los parámetros en función del mbox seleccionado.

   Si edita una audiencia existente, el criterio de filtrado se muestra con el nombre de mbox que se suministró durante la creación.

1. Elija un evaluador:

   * Contiene (sin distinción de mayúsculas y minúsculas)
   * No contiene (sin distinción de mayúsculas y minúsculas)
   * Es igual a
   * No es igual a
   * Es mayor que
   * Es mayor que o igual a
   * Es menor que
   * Es menor que o igual a
   * El parámetro está presente
   * El parámetro no está presente
   * El valor del parámetro está presente
   * El valor del parámetro no está presente
   * El parámetro o valor no está presente
   * Empiece por
   * Finaliza con

   ![Público de parámetros personalizados](assets/custom.png)

1. Introduzca cada valor en una línea nueva
1. (Opcional) Configure reglas adicionales para la audiencia.
1. Haga clic en **[!UICONTROL Finalizado]**.

La tarjeta emergente de detalles de [definición de la audiencia](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780) muestra el nombre del parámetro en la sección **[!UICONTROL Reglas]**. No hay ninguna referencia al mbox utilizado para el filtrado.

>[!NOTE]
>
>Para audiencias personalizadas creadas antes de la versión 18.5.1 de [!DNL Target] (22 de mayo de 2018), los nombres de mbox no se muestran en la tarjeta emergente de definición de la audiencia. Vuelva a guardar la audiencia personalizada para obtener el nombre de mbox que se mostrará en la tarjeta.

## Consideraciones {#considerations}

* Los públicos y actividades se evalúan para un mbox específico. Por ejemplo, si el mbox global pasa un determinado parámetro pero el mbox regional no, la actividad o la audiencia orientada a ese parámetro no será calificada para el mbox regional.
* La segmentación no se evalúa en parámetros de mbox internos como mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId y mboxVersion.

## Vídeo de formación: Creación de audiencias ![Distintivo de tutorial](/help/main/assets/tutorial.png)

Este vídeo contiene información sobre el uso de las categorías de audiencias.

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
