---
keywords: Información general y referencia
description: Obtenga información sobre cuándo caduca un perfil de visitante en Adobe Target y cómo ampliar la duración del perfil.
title: Duración del perfil del visitante
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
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
source-wordcount: '150'
ht-degree: 35%
---
# Duración del perfil del visitante {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cuándo caduca un perfil de visitante en [!DNL Adobe Target] y cómo extender la duración del perfil.

>[!ENDSHADEBOX]

De manera predeterminada, un perfil de visitante en [!DNL Adobe Target] caduca después de 14 días de inactividad para ese visitante. Esta duración del perfil se puede ampliar hasta 90 días sin coste adicional. Para ampliarla, [póngase en contacto con el servicio de atención al cliente o con el consultor de Adobe](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Para extender la duración del perfil no es necesario descargar un nuevo archivo [!DNL Platform Web SDK] o at.js.

La fecha de caducidad no se restablece para los perfiles existentes:

* Si un visitante previo no regresa durante 15 días, ese perfil caduca.
* Si un visitante previo regresa antes de que el perfil de dos semanas original caduque, el perfil se restablece con la duración extendida.
* Todos los perfiles del visitante nuevos se establecen con el perfil de duración extendida.
