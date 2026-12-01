---
keywords: preguntas más frecuentes;faq;analytics para target;a4T;métrica;definiciones de métricas
description: Encuentre respuestas a preguntas sobre definiciones de métricas y uso de Analytics para [!DNL Target] (A4T). A4T habilita los informes de Analytics para [!DNL Target] actividades.
title: 'Definiciones de métricas: preguntas más frecuentes sobre A4T'
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 10%
---
# Definiciones de métricas: preguntas más frecuentes sobre A4T {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre las respuestas a las preguntas más frecuentes acerca de las definiciones de métricas cuando [!DNL Analytics] se usa como fuente de informes para [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Esta página responde a las preguntas más frecuentes sobre las definiciones de métricas cuando [!DNL Adobe Analytics] se utiliza como fuente de informes para [!DNL Adobe Target] (A4T).

+++ Caducidad de la pertenencia a la actividad

La caducidad predeterminada de la actividad es de 90 días después de la última interacción de un visitante con la actividad. Las acciones de un visitante se cuentan en la actividad hasta entonces, incluso si el visitante no vuelve a ver la actividad. Atención al cliente puede ajustar esta configuración si es necesario. Sin embargo, esta configuración es global para todas las actividades, por lo que no se debería cambiar para un caso.

+++

+++ No se puede acceder a la configuración avanzada para métricas de objetivo

Las opciones de **[!UICONTROL Configuración avanzada]** no están disponibles para las actividades que usan [!DNL Analytics] como fuente de informes (A4T).

Para las actividades que usan A4T, la métrica de objetivo siempre usa la configuración **[!UICONTROL Aumentar recuento y mantener al usuario en la actividad]** y **[!UICONTROL En cada impresión]**. Estas configuraciones *no* se pueden configurar.

Para las actividades que no son de A4T, las [opciones de configuración avanzada](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B) administran cómo se mide el éxito. Las opciones incluyen añadir dependencias, elegir si se debe mantener al usuario en la actividad o eliminarlo, y si se debe contar la métrica una vez por participante o en cada impresión. Se accede a las opciones de **[!UICONTROL Configuración avanzada]** en una actividad que no es de A4T al hacer clic en los puntos suspensivos verticales > **[!UICONTROL Configuración avanzada]**, como se muestra a continuación:

![Configuración avanzada](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ Métricas calculadas y el mbox SiteCatalyst:Event

Las métricas calculadas crean métricas personalizadas que se derivan de segmentos o cálculos matemáticos. En el pasado, el mbox `SiteCatalyst:Event` se usaba donde `evar27=shoes` y el evento es `purchase`. Ahora, se crea un segmento donde `evar27=shoes` y, a continuación, se crea una métrica calculada donde el evento es `purchase`, con el segmento aplicado. Estas métricas se pueden crear en cualquier momento, incluso después de que la actividad esté en curso. Pueden utilizarse en cualquier informe de [!DNL Analytics].

+++

+++ Atribución de conversiones a varias campañas

Sí, A4T atribuye conversiones a varias campañas cuando se utiliza la configuración Asignación completa.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
