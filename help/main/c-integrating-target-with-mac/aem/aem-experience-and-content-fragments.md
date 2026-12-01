---
keywords: aem;experience manager;adobe experience manager;integrar;integración;fragmentos de experiencia;fragmentos de contenido
description: Aprenda a utilizar [!DNL Adobe Experience Manager] fragmentos de contenido y experiencia en [!DNL Adobe Target] actividades.
title: ¿Cómo utilizo [!DNL Adobe Experience Manager] (AEM) [!UICONTROL Fragmentos de experiencia] y [!UICONTROL Fragmentos de contenido]?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 35%
---
# Introducción a [!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido] de AEM

Use [!UICONTROL Fragmentos de experiencia] (XF) y [!UICONTROL Fragmentos de contenido] (CF) creados en [!DNL Adobe Experience Manager] (AEM) en actividades [!DNL Target] para ayudar en la optimización y personalización.

El uso de [!UICONTROL fragmentos de experiencias] y [!UICONTROL fragmentos de contenido] creados en [!DNL AEM] en actividades de [!DNL Target] le permite combinar la facilidad de uso y la potencia de [!DNL AEM] con potentes capacidades de inteligencia artificial (IA) y aprendizaje automático (ML) en [!DNL Target] para probar y personalizar experiencias a escala.

[!DNL AEM] aúna todos sus contenidos y recursos en una ubicación centralizada que potencia su estrategia de personalización. [!DNL AEM] le permite crear fácilmente contenido para equipos de escritorio, tabletas y dispositivos móviles en una misma ubicación y sin tener que escribir código. No es necesario crear páginas para cada dispositivo. [!DNL AEM] ajusta automáticamente cada experiencia de cada dispositivo con su contenido.

[!DNL Target] le permite ofrecer experiencias personalizadas a escala empleando una combinación de enfoques de aprendizaje automático basados en reglas y dirigidos por IA que incorporan variables de comportamiento, contextuales y sin conexión.

[!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido] representan un enorme paso adelante en el vínculo entre, por un lado, los creadores y administradores de contenido/experiencia y, por otro, los profesionales de la optimización y la personalización que mejoran los resultados empresariales con [!DNL Target].

## Consideraciones

Tenga en cuenta lo siguiente al trabajar con AEM [!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido] en [!DNL Target]:
* Estas funciones requieren que sea cliente de [!DNL Adobe Experience Manager] (AEM). Asegúrese de cumplir los requisitos para cada tipo de fragmento: [Fragmento de experiencia](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) o [Fragmento de contenido](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements).
* [!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido] están disponibles para los siguientes tipos de actividades:

  * [[!UICONTROL Prueba A/B]](/help/main/c-activities/t-test-ab/test-ab.md)
  * [[!UICONTROL Asignación automática]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
  * [[!UICONTROL Segmentación automática]](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
  * [[!UICONTROL Automated Personalization] (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md)
  * [[!UICONTROL Segmentación de experiencias] (XT)](/help/main/c-activities/t-experience-target/experience-target.md)

* [!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido] no están disponibles para los siguientes tipos de actividades:

  * [[!UICONTROL Prueba multivariada] (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)
  * [[!UICONTROL Recommendations]](/help/main/c-recommendations/recommendations.md)

* Puede consumir [!UICONTROL Fragmentos de experiencias] en [!DNL Target] actividades usando el [Compositor de experiencias visuales](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) y el [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md).
* Solo puede consumir [!UICONTROL fragmentos de contenido] en [!DNL Target] actividades usando el [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md).

## ¿Cuál es la diferencia entre [!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido]?

[!DNL Adobe Experience Manager] [!UICONTROL Fragmentos de experiencia] y [!UICONTROL Fragmentos de contenido] pueden parecer similares en la superficie, pero cada tipo de fragmento desempeña funciones clave en diferentes casos de uso.

Para obtener más información sobre cómo [!UICONTROL Fragmentos de experiencias] y [!UICONTROL Fragmentos de contenido] son similares, diferentes, y cuándo y cómo usar cada uno, consulte [Comprender los [!UICONTROL Fragmentos de contenido] y [!UICONTROL Fragmentos de experiencias]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=es){target=_blank} en la [guía de vídeos y tutoriales de AEM Sites](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/overview.html?lang=es){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
