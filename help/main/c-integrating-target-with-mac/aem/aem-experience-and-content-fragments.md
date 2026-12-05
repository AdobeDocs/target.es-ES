---
keywords: aem;experience manager;adobe experience manager;integrar;integración;fragmentos de experiencia;fragmentos de contenido
description: Aprenda a utilizar [!DNL Adobe Experience Manager] fragmentos de contenido y experiencia en [!DNL Adobe Target] actividades.
title: Introducción a [!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido] de AEM
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 12%
---
# Introducción a [!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido] de AEM {#aem-fragments}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda cómo se usan [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Fragmentos de experiencias]** y **[!UICONTROL Fragmentos de contenido]** en las actividades [!DNL Target], y dónde está disponible cada tipo de fragmento.

>[!ENDSHADEBOX]

Los **[!UICONTROL fragmentos de experiencias]** (XF) y los **[!UICONTROL fragmentos de contenido]** (CF) creados en [!DNL Adobe Experience Manager] (AEM) se pueden usar en las actividades [!DNL Target] para ayudar en la optimización y personalización.

## Información general {#overview}

El uso de **[!UICONTROL fragmentos de experiencias]** y **[!UICONTROL fragmentos de contenido]** creados en [!DNL AEM] en actividades de [!DNL Target] combina la facilidad de uso y la potencia de [!DNL AEM] con las capacidades de inteligencia artificial (IA) y aprendizaje automático (ML) de [!DNL Target] para probar y personalizar experiencias a escala.

[!DNL AEM] reúne todo el contenido y los recursos en una ubicación central, lo que potencia la estrategia de personalización. [!DNL AEM] permite crear contenido para equipos de escritorio, tabletas y dispositivos móviles en una ubicación sin tener que escribir código. No es necesario crear páginas para cada dispositivo, ya que [!DNL AEM] ajusta automáticamente cada experiencia para cada dispositivo que use el contenido.

[!DNL Target] ofrece experiencias personalizadas a escala en función de una combinación de enfoques de aprendizaje automático basados en reglas y controlados por IA que incorporan variables de comportamiento, contextuales y sin conexión.

**[!UICONTROL Fragmentos de experiencias]** y **[!UICONTROL Fragmentos de contenido]** vinculan los administradores y creadores de contenido y experiencia con los profesionales de la optimización y la personalización que obtienen resultados empresariales con [!DNL Target].

## Disponibilidad y requisitos {#availability}

Estas características requieren una cuenta de cliente de [!DNL Adobe Experience Manager] (AEM). Los requisitos y los compositores difieren para cada tipo de fragmento.

| Tipo de fragmento | Requisitos | Compositores que pueden consumir el fragmento |
|---|---|---|
| **[!UICONTROL Fragmentos de experiencias]** | [Requisitos de fragmentos de experiencias](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | [Compositor de experiencias visuales](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) y [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL Fragmentos de contenido]** | [Requisitos de fragmentos de contenido](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | Solo el [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md) |

La disponibilidad de **[!UICONTROL Fragmentos de experiencias]** y **[!UICONTROL Fragmentos de contenido]** depende del tipo de actividad.

| Tipo de actividad | Disponible |
|---|---|
| [**[!UICONTROL Prueba A/B]**](/help/main/c-activities/t-test-ab/test-ab.md) | Sí |
| [**[!UICONTROL Asignación automática]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sí |
| [**[!UICONTROL Segmentación automática]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Sí |
| [**[!UICONTROL Automated Personalization &#x200B;]**(AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Sí |
| [**[!UICONTROL Segmentación de experiencias &#x200B;]**(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Sí |
| [**[!UICONTROL Prueba multivariable &#x200B;]**(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | No |
| [**[!UICONTROL Recommendations]**](/help/main/c-recommendations/recommendations.md) | No |

## Diferencia entre fragmentos de experiencias y fragmentos de contenido {#difference}

[!DNL Adobe Experience Manager] **[!UICONTROL Fragmentos de experiencia]** y **[!UICONTROL Fragmentos de contenido]** pueden parecer similares en la superficie, pero cada tipo de fragmento desempeña funciones clave en diferentes casos de uso.

Para obtener más información sobre cómo los **[!UICONTROL fragmentos de experiencias]** y **[!UICONTROL fragmentos de contenido]** son similares y diferentes, y sobre cuándo y cómo usarlos, consulte [Comprender los [!UICONTROL fragmentos de contenido] y [!UICONTROL Fragmentos de experiencias]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=es){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
