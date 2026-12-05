---
keywords: Administración;función de aprobador;aprobador
description: Realice las primeras tareas que los administradores de Adobe Target deben realizar después de recibir por correo electrónico la invitación de Adobe Experience Cloud.
title: Primeros pasos del administrador
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 4%
---
# Primeros pasos del administrador {#start-target}

>[!BEGINSHADEBOX]

**En esta página:** Conozca las primeras tareas que un administrador de [!DNL Target] completa después de recibir la invitación para [!DNL Adobe Experience Cloud].

>[!ENDSHADEBOX]

Las primeras tareas son recibir una invitación, aceptar la invitación, vincular la cuenta de [!DNL Target] y asignar el rol de **[!UICONTROL Aprobador]**. Después de estas tareas, configure los usuarios de [!DNL Target Standard] o [!DNL Target Premium] tal como se describe en [Administrar usuarios](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

Cuando esté listo para configurar los valores predeterminados de la cuenta, consulte [Introducción a la administración de Target](/help/main/administrating-target/administrating-target.md). Para obtener ayuda para encontrar **[!UICONTROL Administration]** en la interfaz de usuario, consulte [Comprender la [!DNL Target] interfaz de usuario](/help/main/c-intro/understand-the-target-ui.md).

## Obtener invitación para [!DNL Target] {#get-invited}

Un administrador del sistema de [!DNL Adobe Admin Console] debe agregar al administrador como usuario de [!DNL Target] invitándolo a unirse. El administrador del sistema también debe añadirlos a uno o más perfiles de producto específicos de funciones (grupos de usuarios). Ambas tareas se realizaron en [Adobe Admin Console](https://adminconsole.adobe.com).

Para obtener instrucciones paso a paso, consulte [Obtenga información sobre cómo administrar usuarios y perfiles de producto](https://helpx.adobe.com/es/enterprise/using/users.html) en la documentación de Adobe Enterprise.

Una vez que el administrador del sistema completa estos pasos, se envía un correo electrónico de invitación.

## Aceptar la invitación {#accept-invitation}

Cuando llegue la invitación para unirse a [!DNL Adobe Experience Cloud], acéptela, inicie sesión y acepte el **[!UICONTROL Contrato de licencia para el usuario final]** (EULA).

Siga estos pasos para aceptar la invitación y vincular [!DNL Target] a la cuenta [!DNL Experience Cloud]:

1. Acepte la invitación a [!DNL Adobe Experience Cloud].
1. Cuando se le pida, cree una Adobe ID si todavía no la tiene, o inicie sesión con la Adobe ID existente.
1. Acepte las **[!UICONTROL Condiciones de uso]**.
1. Revise el resumen de los pasos completados hasta el momento y haga clic en **[!UICONTROL Continuar a Experience Cloud]**.
1. Inicie sesión en [!DNL Adobe Experience Cloud] y haga clic en **[!UICONTROL Vincular cuenta]**.

   >[!NOTE]
   >
   >Si la cuenta no está vinculada, no se puede tener acceso a [!DNL Target].

   Todos los productos de **[!UICONTROL Experience Cloud]** aparecen en la página de vinculación. Haga clic en **[!UICONTROL Destino del vínculo]** y, a continuación, escriba el nombre de usuario y la contraseña de [!DNL Target].
1. Haga clic en **[!UICONTROL Continuar a Experience Cloud]**.

   En este punto, es posible que aún no haya perfiles de producto con derechos para vincular. El administrador del sistema puede asignarlos en [!DNL Adobe Admin Console].
1. Opcionalmente, vea el vídeo que presenta [!DNL Adobe Experience Cloud].
1. Para actualizar los privilegios y abrir el producto, cierre la sesión de [!DNL Adobe Experience Cloud] y vuelva a iniciarla.

La siguiente tarea es [asignar el rol de aprobador](#assign-approver).

## Asignar la función Aprobador {#assign-approver}

Después de aceptar la invitación e iniciar sesión, confirme que [!DNL Target] aparece en la cuenta de [!DNL Experience Cloud] y, a continuación, asigne el rol de **[!UICONTROL Aprobador]** para [!DNL Target].

La guía depende de la licencia de la organización:

* Para obtener una licencia de [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905), consulte [Obtener información sobre cómo especificar funciones y permisos](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions).
* Para obtener una licencia de [Target Premium](/help/main/c-intro/intro.md#premium), consulte [Paso 6: Especificar funciones y permisos](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles).



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
