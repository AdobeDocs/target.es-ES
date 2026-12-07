---
keywords: público;inclinación;atributo de perfil;comparar;comparación;crear público;creación de público
description: Obtenga información sobre cómo definir una audiencia para comparar dos atributos de perfil.
title: ¿Puedo comparar dos atributos de perfil para usarlos en audiencias?
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# Crear un público de comparación de atributos de perfil {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a definir una audiencia que compare dinámicamente los valores de dos atributos de perfil.

>[!ENDSHADEBOX]

Defina una audiencia en [!DNL Adobe Target] para comparar dos atributos de perfil, ya sea para la [biblioteca de audiencias](/help/main/c-target/c-audiences/audiences.md) o como una [audiencia solo de actividad](/help/main/c-target/creating-activity-only-audience.md). Los operadores como mayor que, menor o igual que para comparar dinámicamente los valores de dos atributos de perfil diferentes.

>[!NOTE]
>
>Esta funcionalidad solo está disponible para la categoría [**[!UICONTROL Perfil del visitante]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile).

## Cuándo utilizar una comparación de atributos de perfil {#when-to-use}

Si una de las reglas de una audiencia usa la categoría **[!UICONTROL Perfil del visitante]**, la regla puede basarse en un valor específico de un atributo de perfil de visitante o puede comparar el valor de ese atributo con otro atributo de perfil de visitante.

Por ejemplo, una compañía de muebles ha cargado dos puntuaciones de tendencia de clientes en [!DNL Target]:

* Probabilidad de comprar mobiliario de comedor en los próximos 90 días
* Probabilidad de comprar mobiliario de salón en los próximos 90 días

Una audiencia puede definirse como la tendencia a comprar mobiliario de comedor mayor que la tendencia a comprar mobiliario de salón. [!DNL Target] compara dinámicamente las puntuaciones de inclinación de un visitante específico para el comedor y la sala de estar a fin de determinar si ese visitante cumple los requisitos para esta audiencia.

Para obtener más información, vea [Métodos para obtener datos en Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=es){target=_blank}.

## Crear un público de comparación de atributos de perfil {#create}

Cree la audiencia con el fin de comparar dos atributos del perfil del visitante de forma dinámica, de modo que los visitantes se clasifiquen en función de cómo se relacionan entre sí sus propios valores.

1. Haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.
1. Asigne un nombre a la audiencia y añada una descripción opcional.
1. Arrastre y suelte **[!UICONTROL Perfil del visitante]** en el panel del generador de audiencias.
1. En la lista desplegable **[!UICONTROL Perfil del visitante]**, elija un atributo.

   ![Puntuación de propensión 1](assets/propensity_score_1.png)

1. Elija el evaluador.

   ![Puntuación de propensión 2](assets/propensity_score_2.png)

1. En la lista desplegable **[!UICONTROL Elegir tipo de comparación]**, seleccione **[!UICONTROL Atributo]**.

   El tipo de comparación &quot;valor estático&quot; compara el atributo de perfil del visitante con valores específicos.

   ![Puntuación de propensión 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >Las categorías predeterminadas de perfil del visitante, por ejemplo Nuevo visitante o Visitante que regresa, solo admiten la opción del valor estático. Las opciones de comparación dinámica no están disponibles para las categorías predeterminadas. Otros ejemplos en los que las opciones de comparación dinámica no están disponibles son “Primera página de la sesión”, “No está en otras pruebas”, “No es primera página de la sesión” y “Afinidad de la categoría”.

1. Elija el atributo adicional que desea comparar con el atributo inicial.

   ![imagen propensity_score_4](assets/propensity_score_4.png)

1. Haga clic en **[!UICONTROL Finalizado]**.

## Vídeo de formación {#training-video}

+++ Comparación de atributos de perfil

Vea el siguiente vídeo para obtener más información y ver un caso en el que se puede utilizar esta función:

>[!VIDEO](https://video.tv.adobe.com/v/328109?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
