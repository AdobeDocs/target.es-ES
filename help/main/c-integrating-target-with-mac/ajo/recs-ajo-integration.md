---
keywords: ajo;adobe recorrido optimizer;integración de target de adobe recorrido optimizer;recommendations;recomendaciones de target;integración
description: Integrar [!DNL Adobe Target Recommendations] con [!DNL Adobe Journey Optimizer].
title: Integrar Target Recommendations y Adobe Journey Optimizer
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#beta newtab=true" tooltip="¿Qué son las características de Beta en [!DNL Adobe Target]?"
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 3%
---
# Integrar [!DNL Adobe Target Recommendations] y [!DNL Adobe Journey Optimizer] {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cómo [!DNL Adobe Target Recommendations] se integra con [!DNL Adobe Journey Optimizer], incluidos los requisitos y casos de uso de ejemplo.

>[!ENDSHADEBOX]

Esta página proporciona casos de uso y directrices para integrar [!DNL Adobe Target Recommendations] con [!DNL Adobe Journey Optimizer], a fin de ofrecer experiencias del cliente conectadas, contextuales y personalizadas.

La integración ayuda a impulsar más conversiones y muestra el impacto de los mensajes de correo electrónico que contienen recomendaciones personalizadas.

## Requisitos {#requirements}

Los siguientes requisitos se aplican a la integración de [!DNL Target Recommendations] y [!DNL Adobe Journey Optimizer].

| Requisito | Detalles |
|---|---|
| [!DNL Adobe Target] | [[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium) se implementó mediante [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}. Esta característica no está disponible con una licencia de [!DNL Target Standard] o cuando [!DNL Target] se implementa con at.js u otros SDK de [!DNL Target]. |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/ajo-home){target=_blank}. |

## Ejemplos de uso {#sample-use-cases}

Los siguientes casos de uso son algunos de los posibles casos de uso para integrar [!DNL Target Recommendations] con [!DNL Adobe Journey Optimizer].

### Correo electrónico personalizado después del abandono del carro de compras

[!DNL Adobe Journey Optimizer] envía un correo electrónico personalizado después del abandono del carro de compras. Este caso de uso se basa en un cliente que visita un sitio web, coloca artículos en el carro de compras y luego abandona el sitio sin completar el proceso de compra.

Después de un período especificado, quizás unas pocas horas o un día, una acción personalizada en [!DNL Journey Optimizer] realiza una llamada a [!DNL Target Recommendations] para determinar el contenido del carro de compras abandonado mediante un algoritmo de [recomendaciones basadas en el carro de compras](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md). [!DNL Journey Optimizer] envía a este visitante un correo electrónico personalizado como recordatorio de que el proceso de compra no se ha completado, junto con imágenes y vínculos a los elementos abandonados.

Por ejemplo, un visitante visita el sitio web de una empresa de ropa y coloca dos abrigos de invierno y una sudadera en el carro de compras. A continuación, el visitante se distrae y abandona el sitio web, o no está seguro de las compras y cierra el explorador o la aplicación.

### Correo electrónico masivo después de las visitas al sitio para recordar a los visitantes qué artículos se vieron

[!DNL Adobe Journey Optimizer] envía un correo electrónico en lotes después de las visitas al sitio para recordar a los visitantes qué artículos se vieron. Este caso de uso se basa en los visitantes que visitan un sitio web, ven varios artículos y luego abandonan el sitio o la aplicación sin colocar artículos en el carro de compras.

Después de un período especificado, una acción personalizada de [!DNL Journey Optimizer] realiza una llamada a [!DNL Target Recommendations] para determinar qué elementos vio cada visitante mediante el [!DNL Adobe Experience Cloud Identifier] (ECID) de cada visitante, el perfil [!DNL Target] del visitante y un algoritmo [basado en el usuario](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md). A continuación, [!DNL Adobe Journey Optimizer] envía a cada miembro de la audiencia cualificada un correo electrónico personalizado con imágenes y vínculos a los artículos que el visitante vio para que el visitante regresara y realizara una compra.

En este escenario, el **[!UICONTROL ID de visitante de Experience Cloud]** (ECID) y el contenido del perfil [!DNL Target] de cada visitante se utilizan para generar la recomendación en función del algoritmo visualizado recientemente.

Por ejemplo, un visitante visita un sitio web de venta minorista y ve varios relojes. El perfil [!DNL Target] de este visitante se ha actualizado con una lista de los relojes visualizados. Usando el ECID y el perfil [!DNL Target] del visitante, [!DNL Target] envía la recomendación a [!DNL Journey Optimizer]. [!DNL Journey Optimizer] envía un correo electrónico con imágenes y vínculos a los relojes que vio el visitante mediante el algoritmo de visualizaciones recientes. Otro visitante recibe un correo electrónico personalizado con imágenes y vínculos a los artículos que vio el visitante. Cada mensaje de correo electrónico está personalizado para cada visitante.

### Envíe un correo electrónico masivo a los visitantes cualificados después de las visitas al sitio para sugerir artículos populares

[!DNL Adobe Journey Optimizer] envía un correo electrónico en lotes a los visitantes calificados después de las visitas al sitio para sugerir artículos populares. Este caso de uso se basa en un visitante que visita un sitio web, pero no visualiza ningún elemento en particular. El correo electrónico se envía por lotes a todos los visitantes que cumplen los requisitos de una audiencia concreta.

Por ejemplo, un visitante no ve ningún reloj en particular. Tal vez el visitante simplemente hizo clic en el sitio y vio páginas de categorías o entradas de blog. Como resultado, el perfil [!DNL Target] no tiene información específica sobre los artículos vistos recientemente. En esta situación, [!DNL Target Recommendations] usa una [recomendación de copia de seguridad](/help/main/c-recommendations/c-algorithms/backup-recs.md) para que [!DNL Journey Optimizer] pueda enviar un mensaje de correo electrónico con imágenes y vínculos a artículos populares del sitio web, a fin de que el visitante regrese y posiblemente realice una compra.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}
