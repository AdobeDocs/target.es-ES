---
keywords: perfil del visitante;segmentar el perfil del visitante;
description: Aprenda a crear audiencias en [!DNL Adobe Target] para segmentar visitantes que cumplan parámetros de perfil específicos como visitante nuevo o recurrente, afinidad de la categoría, etc.
title: Perfil del visitante
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 16%
---
# Perfil del visitante {#visitor-profile}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear audiencias dirigidas a visitantes que cumplen parámetros de perfil específicos.

>[!ENDSHADEBOX]

La categoría [!UICONTROL Perfil del visitante] del generador de audiencias en [!DNL Adobe Target] se dirige a visitantes que cumplen parámetros de perfil específicos, como visitante nuevo o recurrente, afinidad de categoría, etc. Los parámetros de perfil de visitante se pasan a través del mbox (perfil).

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.

1. Asigne un nombre a la audiencia y añada una descripción opcional.

1. Arrastre y suelte **[!UICONTROL Perfil del visitante]** en el panel del generador de audiencias.

   ![Categoría de perfil del visitante en el generador de audiencias](assets/target_visitor_profile.png)

1. Haga clic en **[!UICONTROL Select]** y, a continuación, seleccione una de las siguientes opciones. Los visitantes nuevos o recurrentes pueden ser objetivos, o se puede incluir a todos los usuarios.

   * **[!UICONTROL Nuevo visitante]**
   * **[!UICONTROL Visitante que regresa]**
   * **[!UICONTROL En otras pruebas]**
   * **[!UICONTROL No Está En Otras Pruebas]**
   * **[!UICONTROL Primera página de la sesión]**
   * **[!UICONTROL No es la primera página de la sesión]**
   * **[!UICONTROL Afinidad de la categoría]**

   Se crea un perfil de visitante en la memoria perimetral local para cada llamada a mbox con el nuevo `mboxPC`. Después de 30 minutos de inactividad, el perfil se guarda en la base de datos [!DNL Target] y es accesible desde otros perímetros.

   Cuando el visitante de un sitio inicia sesión en la mitad de la sesión y obtiene un `3rdpartyId`, todos los atributos de perfil cargados previamente y asociados a `3rdPartyId` están disponibles de inmediato.

   Los parámetros de perfil personalizados y `user.` parámetros también se pueden segmentar. Elija el parámetro que desea utilizar para segmentar la actividad. Si el parámetro deseado no se muestra, un mbox no ha activado el parámetro.

   ![Categoría de perfil del visitante en el generador de audiencias](assets/target_visitor_profile_2.png)

1. (Opcional) Configure reglas adicionales para la audiencia.
1. Haga clic en **[!UICONTROL Finalizado]**.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
