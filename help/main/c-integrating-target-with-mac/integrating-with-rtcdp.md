---
keywords: Real-time Customer Data Platform;rtcdp;personalización;aep audiences;adobe experience platform audiences;atributos de perfil
description: Aprenda a utilizar la integración de [!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP) para proporcionar datos de clientes más completos y una personalización más impactante.
title: Integración con Real-Time Customer Data Platform
feature: Integrations
role: User, Admin, Developer
level: Intermediate
exl-id: 1c066b62-91a2-4b8c-807a-3cc56fca7778
TQID: https://experienceleague.adobe.com/0Zw98ulFxHFH-PdV8tmocpOXYCKR2ciKtqFKwD44iiM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1141'
ht-degree: 40%
---
# Integrar con [!DNL Real-Time Customer Data Platform] {#rtcdp-integration}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cómo la integración de [!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP) proporciona datos de clientes más completos y una personalización más impactante, incluidos los escenarios de implementación, el tiempo de evaluación de segmentos, los atributos de perfil y los vídeos.

>[!ENDSHADEBOX]

## Información general {#overview}

Integrado en [!DNL Adobe Experience Platform], [!DNL Real-Time Customer Data Platform] (RTCDP) ayuda a las empresas a reunir datos conocidos y anónimos de múltiples fuentes empresariales. RTCDP permite crear perfiles de clientes que se pueden utilizar para ofrecer experiencias de cliente personalizadas en todos los canales y dispositivos en tiempo real.

Para obtener más información sobre RTCDP, consulte [Información general de Real-Time Customer Data Platform](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=es){target=_blank}.

>[!NOTE]
>
>Esta página se centra en la integración de [!DNL Target]/RTCDP. En agosto de 2026, el destino **[!UICONTROL Adobe Target]** subyacente en el catálogo de destinos de Experience Platform también está disponible para las organizaciones con [!DNL Adobe Journey Optimizer] que no tienen Real-Time CDP. Para obtener detalles sobre qué capacidades están disponibles para cada tipo de derecho, consulte [Derecho](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=es#entitlement){target=_blank}.

Las funciones clave incluyen las siguientes:

* Integración directa de [!DNL Target] con Real-Time CDP/[!DNL Adobe Experience Platform] en Edge (se elimina la dependencia de [!DNL Audience Core services], AAM)
* **[!UICONTROL Tarjeta de destino de Edge de Target]** con control y aplicación de políticas
* Segmentos y atributos de perfil compartidos de Real-Time CDP

## Situaciones de implementación {#implementation-scenarios}

La siguiente tabla muestra qué tipo de caso de uso de personalización (próxima sesión o misma página) está disponible para cada combinación de soluciones y métodos de implementación.

| Implementación | Soluciones | Caso de uso habilitado |
| --- | --- | --- |
| **[!UICONTROL at.js]** | [!DNL Adobe Audience Manager] (AAM) y [!DNL Target] | Personalización de próxima sesión |
| **[!UICONTROL at.js]** | [!DNL RTCDP] (Premium o Ultimate) y [!DNL Target] | Personalización de próxima sesión |
| **[!UICONTROL at.js]** | [!DNL RTCDP] (cualquier SKU), [!DNL AAM] y [!DNL Target] | Personalización de próxima sesión |
| [!DNL Adobe Experience Platform Web SDK] ni [!DNL Experience Platform Server-Side API] | [!DNL RTCDP] (cualquier SKU) y [!DNL Target] | <ul><li>Personalización de próxima sesión</li><li>Personalización de la misma página mediante Edge</li><li>Gobernanza aplicada al compartir segmentos</li></ul> |
| [!DNL Adobe Experience Platform Web SDK] ni [!DNL Experience Platform Server-Side API] | [!DNL RTCDP] (cualquier SKU), [!DNL AAM] y [!DNL Target] | <ul><li>Personalización de próxima sesión<ul><li>[!DNL AAM] segmentos</li><li>Segmentos de terceros a través de [!DNL AAM]</li></ul></li><li>Personalización de la misma página mediante Edge<ul><li>[!DNL RTCDP] segmentos</li><li>Gobernanza aplicada al compartir segmentos</li></ul></li></ul> |
| Mezcla de **[!UICONTROL at.js]** y [!DNL Platform Web SDK] | [!DNL RTCDP] (cualquier SKU) y [!DNL Target] | <ul><li>Personalización de próxima sesión<ul><li>Para todas las páginas con **[!UICONTROL at.js]**</li></ul></li><li>Personalización de la misma página<ul><li>Para todas las páginas con [!DNL Platform Web SDK]</li></ul></li></ul> |
| Mezcla de **[!UICONTROL at.js]** y [!DNL Platform Web SDK] | [!DNL RTCDP] (cualquier SKU), [!DNL AAM] y [!DNL Target] | <ul><li>Personalización de próxima sesión<ul><li>Para todas las páginas con **[!UICONTROL at.js]**</li><li>[!DNL AAM] segmentos</li><li>Segmentos de terceros a través de [!DNL AAM]</li></ul></li></ul> |

## Tiempo de evaluación de segmentos {#segment-evaluation-time}

La tabla siguiente muestra el tiempo de evaluación de segmentos para eventos que provienen de diferentes escenarios de implementación:

| Escenario | Segmento de Edge (evaluación de milisegundos) | Segmento de streaming (evaluación por minuto) | Evaluación de segmentos por lotes |
| --- | --- | --- | --- |
| Eventos/datos de SDK de [!DNL Adobe Experience Platform] | Sí | Sí | N/A |
| Eventos de **[!UICONTROL at.js]** | No | Sí | N/A |
| Eventos de SDK de [!DNL Target Mobile] | No | Sí | N/A |
| Eventos de carga por lotes | No | No | Sí |
| Eventos de datos sin conexión (flujo) | No | Sí | Sí |

## Uso de públicos de [!DNL Adobe Experience Platform] {#aep}

El uso de [audiencias](/help/main/c-target/c-audiences/audiences.md) creadas en [!DNL Adobe Experience Platform] proporciona datos de clientes más completos que conducen a una personalización más impactante.

Conectando [!DNL Target] a [!DNL Real-Time Customer Data Platform], los clientes pueden enriquecer su personalización web. Esta integración desbloquea nuevos segmentos que anteriormente podrían haber sido inaccesibles para [!DNL Target], para habilitar la personalización en tiempo real en la primera página de la visita web de un cliente. El uso de audiencias y atributos de perfil creados en [!DNL Adobe Experience Platform] amplía los puntos de datos disponibles para una mejor personalización.

Esta integración desbloquea los casos de uso clave con Real-Time CDP:

* Personalización de la misma página/siguiente hit
* Personalización de usuarios nuevos/desconocidos

## Uso compartido de atributos de perfil de Real-Time CDP con [!DNL Target] {#rtcdp-profile-attributes}

Los atributos de perfil de Real-Time CDP se pueden compartir con [!DNL Target] para su uso en ofertas de HTML y [JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md).

### Limitaciones y consideraciones de las funciones {#limitations}

Tenga en cuenta lo siguiente:

* Los atributos de una oferta determinada deben pertenecer a la misma zona protegida de **[!UICONTROL Experience Platform]**. En otras palabras, una oferta no puede contener atributos de diferentes zonas protegidas de **[!UICONTROL Experience Platform]**.
* Los atributos de una oferta determinada pueden provenir de diferentes fuentes, a saber, el perfil [!DNL Target] y el perfil **[!UICONTROL Experience Platform]**. En otras palabras, los atributos se pueden combinar tanto si proceden de [!DNL Target] como del perfil **[!UICONTROL Experience Platform]**.
* Cuando se define una oferta, se pueden asignar valores predeterminados para **[!UICONTROL Atributos de perfil de Real-Time CDP]**, en caso de que el atributo no tenga un valor explícito. Por ejemplo, si un consentimiento o una política de gobernanza bloquean el atributo que se está utilizando en el servicio de personalización, se puede utilizar el valor predeterminado en su lugar.
* [!DNL Target] solo admite el tipo de datos &quot;string&quot; para los atributos de perfil [!DNL Adobe Experience Platform] que se van a usar en las ofertas. Los atributos de tipo &quot;Mapa&quot; y &quot;Matriz&quot; aún no son compatibles.

### Caso de uso de muestra de JSON {#json-sample}

Un experto en marketing en línea desea que el perfil unificado de AEP comparta valores de atributo con [!DNL Target] para proporcionar personalización en tiempo real. Mediante **[!UICONTROL Atributos de perfil de Real-Time CDP]**, el valor del atributo **[!UICONTROL Experience Platform]** se puede mostrar en una oferta [!DNL Target] mediante la sustitución de tokens. Por ejemplo, la personalización según el color favorito de un cliente utiliza `${aep.profile.favoriteColor}`, y el nivel de lealtad y el valor del punto de lealtad utilizan los tokens `${aep.loyalty.tier}` y `${aep.loyalty.points}`.

Se crea una oferta JSON que comparte atributos de AEP/Unified Profile con [!DNL Target] de la siguiente manera:

1. Mientras [crea una oferta JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md), en la lista **[!UICONTROL Select, un nombre de zona protegida de perfil]**, seleccione la zona protegida que desee.

1. En la lista **[!UICONTROL Select un atributo de perfil]**, seleccione los atributos que desee.

1. (Opcional) En la lista **[!UICONTROL Insertar un valor predeterminado]**, seleccione los valores que desee.

1. Haga clic en **[!UICONTROL Agregar]**.

## Más información {#more-information}

Para obtener más información, consulte los temas siguientes:

* [Notas de versión de destinos](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=es#destinations){target=_blank}
* [Configurar destinos de personalización para la personalización de la misma página y de la página siguiente](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=es){target=_blank}
* [Conexión de Adobe Target](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=es){target=_blank}
* [Asignar atributos](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=es#map-attributes){target=_blank}
* [Activación de audiencias en destinos de personalización de Edge](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=es){target=_blank}
* [Personalización de la misma página y de la página siguiente mediante los destinos  [!DNL Adobe Target]  y Personalization personalizados](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=es#same-next-page-personalization){target=_blank}

## Vídeos y publicaciones en blogs {#videos-blogs}

Los siguientes vídeos y entradas de blog proporcionan más información sobre la personalización mejorada con [!DNL Target] y RTCDP.

+++ Vídeo: Personalización de próximo hit con Real-Time CDP y [!DNL Adobe Target]

Este vídeo muestra cómo personalizar la siguiente visita con [!DNL Real-Time Customer Data Platform] y [!DNL Adobe Target]. El destino [!DNL Adobe Target] en [!DNL Real-Time CDP] permite usar [!DNL Experience Platform] segmentos en [!DNL Adobe Target] para la personalización de la misma página y de la página siguiente con soporte de gobernanza y privacidad.

Para obtener más información, consulte [Personalización de próxima visita con Real-Time CDP y Adobe Target](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=es){target=_blank}.

>[!VIDEO](https://video.tv.adobe.com/v/342976?captions=spa&quality=12&learn=on)

+++

+++ Vídeo: Configuración de destino de [!DNL Adobe Target] en [!DNL Real-Time Customer Data Platform]

Este vídeo muestra cómo configurar el destino [!DNL Adobe Target] en [!DNL Real-Time Customer Data Platform] para que comience a enviar segmentos y atributos de perfil de [!DNL Real-Time CDP] a [!DNL Target].

>[!VIDEO](https://video.tv.adobe.com/v/3449796/?captions=spa&learn=on)

+++

+++ Vídeo: Activar segmentos y atributos de perfil

Este vídeo muestra cómo activar segmentos y atributos de perfil de [!DNL Adobe Real-Time Customer Data Platform] a [!DNL Adobe Target] para mostrar contenido personalizado en tiempo real en sitios web, aplicaciones móviles y otras propiedades digitales.

>[!VIDEO](https://video.tv.adobe.com/v/3447358/?captions=spa&learn=on)

+++

+++ Vídeo: Usar segmentos de [!DNL Real-Time CDP] en [!DNL Target]

Este vídeo muestra cómo usar [!DNL Real-Time Customer Data Platform] segmentos en [!DNL Adobe Target] para ofrecer experiencias personalizadas en sitios web y aplicaciones móviles.

>[!VIDEO](https://video.tv.adobe.com/v/3446830/?captions=spa&learn=on)

+++

+++ Vídeo: Uso de atributos de perfil de [!DNL Real-Time CDP] en [!DNL Adobe Target]

Este vídeo muestra cómo usar atributos de perfil [!DNL Adobe Real-Time Customer Data Platform] en [!DNL Adobe Target] para ofrecer experiencias personalizadas en sitios web y aplicaciones móviles.

>[!VIDEO](https://video.tv.adobe.com/v/3451896/?captions=spa&learn=on)

+++

+++ Blog y vídeo de [!DNL Adobe Target]: personalización mejorada de la misma página

[[!DNL Adobe] anuncia Personalization mejorado en la misma página con [!DNL Adobe Target] y [!DNL Real-time Customer Data Platform]](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}
