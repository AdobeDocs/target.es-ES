---
keywords: faq;preguntas frecuentes;analytics para target;a4t;aprovisionamiento;adobe Experience Cloud
description: Encuentre respuestas a preguntas que se plantean a menudo sobre el aprovisionamiento de Analytics para [!DNL Target] (A4T), que habilita los informes de Analytics para las actividades [!DNL Target].
title: 'Aprovisionamiento inicial: preguntas más frecuentes sobre A4T'
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '410'
ht-degree: 9%
---
# Aprovisionamiento inicial: preguntas más frecuentes sobre A4T {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo configurar una actividad de A4T de varias páginas, cómo comprobar que A4T está habilitado y cómo resolver problemas de aprovisionamiento.

>[!ENDSHADEBOX]

Esta página responde a las preguntas más frecuentes sobre el aprovisionamiento de [!DNL Adobe Analytics] como origen de informes para [!DNL Adobe Target] (A4T).

+++ Configuración de una actividad de A4T de varias páginas

Se implementa un caso de uso básico de A4T de varias páginas de la siguiente manera:

* Implemente las bibliotecas JavaScript para [!DNL Target] y [!DNL Analytics] en la dirección URL o página de aterrizaje de la actividad. Al implementar ambas soluciones, los datos de [!DNL Target] se acoplan con los datos de [!DNL Analytics] de cada visitante. Estos datos permanecen en [!DNL Analytics] hasta que caducan, con la caducidad predeterminada establecida en 90 días.

* Para las páginas restantes del sitio, donde solo se rastrearán las métricas [!DNL Analytics], implemente [!DNL Analytics]. No es necesario implementar [!DNL Target] en esas páginas. Las métricas [!DNL Analytics] capturadas en esas páginas se vinculan automáticamente a la actividad [!DNL Target] para la que el visitante estaba cualificado inicialmente, según la información [!DNL Target] adjunta a ese visitante desde la página de aterrizaje.

+++

+++ Compruebe si A4T está habilitado en una cuenta de Target {#section_4437D284448F4313BF953D4B6EDBACA6}

Para poder seleccionar un grupo de informes cuando se define una actividad [!DNL Analytics], se requieren tanto una cuenta de usuario [!DNL Analytics] como una cuenta de usuario [!DNL Target]. Las cuentas de usuario deben configurarse tal como se describe en [Permisos para A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions).

Una vez que el usuario sea miembro de uno o más [!DNL Experience Cloud] grupos que tienen acceso a [!DNL Analytics] y [!DNL Target], y que tenga acceso a todos los grupos de informes, la opción para crear una prueba A/B que use [!DNL Analytics] debería aparecer en **[!UICONTROL Crear actividad]**.

Si hay problemas de aprovisionamiento, compruebe si A4T se está aprovisionando correctamente.

+++

+++ Los grupos de informes no se cargan, faltan las opciones de Analytics o los informes de A4T, o los informes de Target están vacíos

Los siguientes problemas tienen la misma causa raíz:

* Los grupos de informes no se cargan.
* Las opciones de [!DNL Analytics] no aparecen en [!DNL Target].
* Los informes de A4T no aparecen en [!DNL Analytics].
* Los informes de [!DNL Target] están vacíos.

Compruebe lo siguiente cuando se produzca cualquiera de estos problemas:

* Asegúrese de que las cuentas [!DNL Analytics] y [!DNL Target] estén vinculadas en [!DNL Experience Cloud].
* Algunos clientes usan varios inicios de sesión de compañía de [!DNL Analytics] en la misma compañía de [!DNL Experience Cloud]. Con varios inicios de sesión, asegúrese de que la última empresa de [!DNL Analytics] que inició sesión en sea la que esté vinculada a la cuenta de [!DNL Target] para la integración.
* Después de varias horas de haber iniciado sesión en [!DNL Experience Cloud], la sesión [!DNL Analytics] a veces puede caducar. Cierre sesión y vuelva a iniciarla para intentarlo de nuevo.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
