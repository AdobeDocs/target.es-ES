---
keywords: oferta json;crear oferta json
description: Obtenga información sobre cómo crear ofertas JSON en [!DNL Adobe Target] y cómo recuperar su contenido en una página o aplicación.
title: Creación de ofertas JSON
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# Creación de ofertas JSON {#create-json-offers}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear ofertas JSON en [!DNL Adobe Target] y a recuperar su contenido en una página o aplicación.

>[!ENDSHADEBOX]

Las ofertas JSON se crean en la **[!UICONTROL biblioteca de ofertas]** de [!DNL Adobe Target] para su uso en el **[!UICONTROL Compositor de experiencias basadas en formularios]**. En las actividades basadas en formularios, admiten casos de uso en los que la toma de decisiones de [!DNL Target] debe enviar una oferta en formato JSON para su consumo en un marco de SPA o en integraciones del lado del servidor.

## Consideraciones de JSON

La siguiente información se aplica a las ofertas JSON:

* Actualmente, las ofertas JSON solo están disponibles para las actividades de **[!UICONTROL Prueba A/B]**, **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Segmentación de experiencias]** (XT).
* Las ofertas JSON solo se pueden usar en [actividades basadas en formularios](/help/main/c-experiences/form-experience-composer.md).
* Las ofertas JSON se pueden recuperar directamente con las [API del servidor y los SDK de Mobile Node.js, Java, .NET y Python](https://experienceleague.adobe.com/es/docs/target-dev/developer/server-side/server-side-overview){target=_blank}.
* En el explorador, las ofertas JSON solo se pueden recuperar con at.js 1.2.3 o versiones posteriores, a través de [getOffer()](https://experienceleague.adobe.com/es/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}, filtrando las acciones según la acción `setJson`.
* Las ofertas JSON se proporcionan como objetos JSON nativos en vez de como cadenas. Los consumidores de estos objetos ya no necesitan manejarlos como cadenas y convertirlos en objetos JSON.
* A diferencia de otras ofertas, como las ofertas de HTML, las ofertas JSON no se aplican automáticamente porque no son visuales. Los desarrolladores deben escribir código que obtenga explícitamente la oferta con [getOffer()](https://experienceleague.adobe.com/es/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}.

## Crear una oferta JSON {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

Una oferta JSON contiene el contenido JSON que la toma de decisiones de [!DNL Target] envía a un marco de SPA o a una integración del lado del servidor.

1. Haga clic en **[!UICONTROL Ofertas]** > **[!UICONTROL Ofertas de código]**.

1. Haga clic en **[!UICONTROL Crear oferta]** > **[!UICONTROL Oferta JSON]**.

   ![Cambiar diálogo de oferta de redireccionamiento con una oferta de redireccionamiento seleccionada y el botón Agregar](assets/json_offer.png)

1. Introduzca un nombre para la oferta.

1. (Condicional) Para una [[!DNL Target Premium] cuenta](/help/main/c-intro/intro.md#premium), seleccione el [espacio de trabajo](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).
1. (Condicional) Select los atributos de perfil.

   Los atributos de perfil de Real-Time CDP se pueden compartir con [!DNL Target] para su uso en ofertas HTML y JSON. Ver [Compartir atributos de perfil de Real-Time CDP con [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes).

1. Escriba o pegue el código JSON en el cuadro **[!UICONTROL Código]**.

   ![Cuadro de diálogo Crear oferta JSON con los campos Nombre y Workspace, la lista Atributos de perfil con las carpetas Adobe Experience Platform y Adobe Target y el cuadro Código](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. Haga clic en **[!UICONTROL Crear]**.

Para mostrar solo ofertas JSON en la biblioteca **[!UICONTROL Ofertas]**, haga clic en el icono **[!UICONTROL Mostrar filtros]** ( ![Mostrar filtros](/help/main/assets/icons/Filter.svg) ) y, a continuación, active la casilla **[!UICONTROL Ofertas JSON]**.

## Estructura de la matriz de acciones {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

Las ofertas JSON solo son compatibles con las actividades creadas con [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md). Actualmente, las ofertas JSON solo se pueden utilizar mediante llamadas directas de API o SDK.

Las acciones pasadas a la llamada de retorno success son una matriz de objetos. Por ejemplo, una sola oferta JSON puede tener el siguiente contenido:

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

A continuación, la matriz de acciones tiene la siguiente estructura:

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

Para extraer la oferta JSON, itere a través de las acciones, busque la acción con la acción `setJson` y, a continuación, itere a través de la matriz de contenido.

## Ejemplo: acceso a un atributo {#section_85B07907B51A43239C8E3498EF58B1E5}

En este ejemplo, la siguiente oferta JSON se envía a una página web:

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

El siguiente código tiene acceso al atributo `greeting`:

```javascript
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
