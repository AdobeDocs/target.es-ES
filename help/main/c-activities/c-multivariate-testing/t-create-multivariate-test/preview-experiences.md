---
keywords: multivariable;mvt;vista previa;experiencias
description: Obtenga información sobre cómo obtener una vista previa de cada experiencia en una actividad de [!UICONTROL Prueba multivariable] (MVT) en [!DNL Adobe Target] mediante el [!UICONTROL Compositor de experiencias visuales] (VEC).
title: ¿Cómo puedo obtener una vista previa de las experiencias para una [!UICONTROL prueba multivariable] (MVT)?
feature: Multivariate Tests
role: User
level: Intermediate
exl-id: 33c3ef24-eb58-437b-bae5-fdca25317c25
TQID: 'https://experienceleague.adobe.com/IswPThtgoGod4lcCbHWbsSp6-cTzhI6hi0CvTZ1al9A'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: b934e7cf-c07f-5a64-924b-3c9da8413e3d
    internal-label: Multivariate Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '280'
ht-degree: 6%
---
# Previsualizar experiencias para una [!UICONTROL prueba multivariable] {#preview-mvt-experiences}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo obtener una vista previa de cada experiencia de una **[!UICONTROL prueba multivariable]** en el **[!UICONTROL Compositor de experiencias visuales]**, y cómo excluir o incluir experiencias.

>[!ENDSHADEBOX]

Una **[!UICONTROL prueba multivariada]** (MVT) en [!DNL Adobe Target] compara varias experiencias en una página, por lo que resulta útil previsualizar la página con cada experiencia. La vista previa muestra cómo se combinan las ofertas en cada experiencia, para que pueda decidir si excluye una experiencia antes de que la prueba se active.

1. En el **[!UICONTROL Compositor de experiencias visuales]** (VEC), haga clic en **[!UICONTROL Vista previa]** y, a continuación, haga clic en el icono **[!UICONTROL Mostrar experiencias]** ( ![icono Mostrar experiencias](/help/main/assets/icons/WebPages.svg) ) para mostrar la lista de todas las experiencias en el cuadro izquierdo.

   ![Cambiar menú de oferta de imagen](../assets/multivariate-5.png)

1. Haga clic en una experiencia específica en la lista para verla.

1. (Opcional) Para excluir o incluir experiencias, haga clic en el icono **[!UICONTROL Administrar contenido]** ( ![Icono Administrar contenido](/help/main/assets/icons/Experience.svg) ) para mostrar el cuadro de diálogo **[!UICONTROL Administrar contenido]**.

1. Puede elegir excluir una experiencia que muestre variaciones que entran en conflicto o una experiencia que no esté equilibrada desde el punto de vista estético. A continuación, realice una de las siguientes acciones:

   * Para excluir una experiencia, haga clic en el icono **[!UICONTROL Más acciones]** ( ![Icono de más acciones](/help/main/assets/icons/MoreSmallList.svg) ) junto a la experiencia y, a continuación, haga clic en **[!UICONTROL Excluir]**.
   * Para excluir varias experiencias, selecciona las casillas de verificación de las experiencias y haz clic en **[!UICONTROL Excluir]**.
   * Para incluir varias experiencias que se excluyeron, selecciona las casillas de verificación de las experiencias y haz clic en **[!UICONTROL Incluir]**.

>[!NOTE]
>
>Al crear pruebas multivariable, puede excluir más del 10 % de las experiencias de la prueba, siempre y cuando tenga en cuenta la advertencia de utilizar la creación de informes sin conexión para el análisis.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-multivariate-testing-t-create-multivariate-test-preview-experiences.md}}
