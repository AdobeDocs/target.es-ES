---
keywords: público;reglas de público;crear público;creación de público;solo actividad;específica
description: Aprenda a crear audiencias solo de actividad en Adobe Target que solo se utilicen en una actividad.
title: Crear una audiencia solo de actividad
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# Crear una audiencia solo de actividad {#activity-only-audience}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una audiencia que solo se use en una actividad, y qué considerar al trabajar con audiencias solo de actividad.

>[!ENDSHADEBOX]

Las audiencias solo de actividad se crean en el flujo de trabajo guiado de tres pasos de [!DNL Adobe Target] al crear una actividad. Estas audiencias ad-hoc pueden reutilizarse dentro de la misma actividad, pero no se almacenan en la **[!UICONTROL Biblioteca de audiencias]**, por lo que otras actividades no pueden utilizarlas.

Los públicos solo de actividad proporcionan las siguientes ventajas:

* Resultan útiles cuando una audiencia solo se necesita una vez. Evitan que la **[!UICONTROL Biblioteca de audiencias]** se llene de elementos que no se volverán a usar nunca más.
* No son visibles en la **[!UICONTROL Biblioteca de audiencias]**, por lo que están protegidos frente a cambios no deseados por parte de otros miembros de la organización.

## Crear un público solo de actividad {#create}

Cree una audiencia solo de actividad cuando la audiencia solo sea necesaria en una actividad, de modo que no se almacene en la **[!UICONTROL Biblioteca de audiencias]** y otros miembros de la organización no puedan cambiarla.

1. Al crear una [actividad](/help/main/c-activities/activities.md), en la página **[!UICONTROL Segmentación]**, seleccione su audiencia y haga clic en **[!UICONTROL Reemplazar audiencia]** en el menú del panel derecho.

   ![Opción Reemplazar público](assets/edit_audience.png)

1. Haga clic en **[!UICONTROL Crear audiencia]**.

1. Haga clic en **[!UICONTROL Esta actividad solamente]**.

   ![Esta opción solo de actividad](assets/activity-only-aud.png)

1. Escriba un nombre descriptivo para el público.

1. Arrastre y suelte los atributos deseados en el generador de audiencias.

   Las reglas permiten limitar la audiencia a un subconjunto de los visitantes del sitio. Cada tipo de regla tiene sus propios parámetros. Para obtener más información, consulte [Categorías para audiencias](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Haga clic en **[!UICONTROL Finalizado]**.

## Consideraciones {#considerations}

Tenga en cuenta la siguiente información cuando trabaje con audiencias solo de actividad.

### Donde se crean audiencias solo de actividad {#where-created}

* Se pueden crear audiencias solo de actividad en **[!UICONTROL Compositor de experiencias visuales]** (VEC) o en **[!UICONTROL Compositor de experiencias basadas en formularios]**. Esta funcionalidad reemplaza las reglas de refinamiento de versiones anteriores de [!DNL Target].
* Los refinamientos de actividades existentes se migran a audiencias solo de actividad.
* El tipo de audiencia (biblioteca o solo de actividad) no se puede cambiar una vez guardada la audiencia.

### Estado y visibilidad {#status}

* Las audiencias solo de actividad tienen un estado de **[!UICONTROL Usado]** o **[!UICONTROL No usado]**. Las audiencias solo de actividad no utilizadas se muestran hasta que la actividad se guarda. Si una audiencia no se utiliza cuando se guarda la actividad, un mensaje de advertencia indica que se eliminarán las audiencias solo de actividad no utilizadas.
* Los detalles de definición de la audiencia se pueden ver en una tarjeta emergente a la que se accede desde el selector de audiencias sin necesidad de abrir la audiencia.

### Combinación de audiencias y exclusión de reglas {#combine-exclude}

* Se pueden [combinar](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) varias audiencias para crear audiencias solo de actividad.
* Las audiencias solo de actividad no admiten reglas de exclusión. Las siguientes alternativas permiten el uso de reglas de exclusión:

  * [Cree y use una audiencia de biblioteca](/help/main/c-target/c-audiences/create-audience.md) en lugar de una audiencia solo de actividad.
  * [Combine varias &#x200B;](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) audiencias de biblioteca (hasta 20) en una audiencia solo de actividad. Al combinar audiencias, se pueden utilizar reglas de inclusión y exclusión en audiencias de biblioteca individuales incluso cuando la audiencia combinada se guarda como una audiencia solo de actividad.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
