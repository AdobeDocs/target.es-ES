---
keywords: tokens de respuesta;tokens;complementos;complementos;at.js;respuesta;sdk web de platform;google analytics
description: Aprenda a utilizar tokens de respuesta en Adobe [!DNL Target] para generar información específica para la depuración y la integración con herramientas de terceros.
title: Tokens de respuesta
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: d0c1e914-3172-466d-9721-fe0690abd30b
TQID: https://experienceleague.adobe.com/Fm2VW0HmAPjf0ZCDawI-s1nPl3c-wjU-evhq-tSAKqA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1693'
ht-degree: 9%
---
# Tokens de respuesta {#response-tokens}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo los tokens de respuesta envían información de [!DNL Target] a la página, cómo activarlos y leer sus valores, cómo enviar los datos a Google Analytics y cómo depurar.

>[!ENDSHADEBOX]

Los tokens de respuesta muestran automáticamente información específica de [!DNL Adobe Target] en la página web de una marca. Esta información puede incluir detalles sobre la actividad, oferta, experiencia, perfil de usuario, información geográfica y más. Estos detalles proporcionan datos de respuesta adicionales para compartirlos con herramientas internas o de terceros, o para utilizarlos en la depuración.

Los tokens de respuesta permiten elegir qué variables (en pares clave-valor) enviar como parte de una respuesta [!DNL Target]. Una variable se habilita con un modificador y luego se envía con [!DNL Target] respuestas, donde se puede validar en llamadas de red. Los tokens de respuesta también funcionan en el modo **[!UICONTROL Vista previa]**.

Una diferencia clave entre los complementos y los tokens de respuesta es que los complementos envían JavaScript a la página que se ejecuta tras la entrega, mientras que los tokens de respuesta entregan un objeto que se puede leer y sobre el que se pueden actuar con los detectores de eventos. El método del token de respuesta es más seguro y facilita el desarrollo y mantenimiento de integraciones de terceros.

{{permissions-update}}

## Requisitos {#requirements}

Los tokens de respuesta están disponibles con [!DNL Platform Web SDK] versión 2.6.0 o posterior y con at.js versión 1.1 o posterior.

| Target SDK | Acciones sugeridas |
|---|---|
| [SDK web de Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=es){target=_blank} | Use [!DNL Platform Web SDK] versión 2.6.0 o posterior. Para obtener información acerca de cómo descargar la versión más reciente, vea [Instalar SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=es){target=_blank}. Para obtener información acerca de la nueva funcionalidad de cada versión, consulte [Notas de la versión](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=es). |
| [at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=es){target=_blank} | Utilice la versión 1.1 o posterior de at.js. Para obtener información sobre cómo descargar la versión más reciente, consulta [Descargar at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-without-a-tag-manager.html?lang=es){target=_blank}. Para obtener información sobre la nueva funcionalidad en cada versión, consulte [Detalles de la versión de at.js](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=es){target=_blank}.<br>Se recomienda a los clientes que usen at.js utilizar tokens de respuesta y abandonar los complementos. Algunos complementos que dependen de métodos internos y que existían en mbox.js (ahora obsoletos), pero no en at.js, se entregan pero fallan. |

## Uso de tokens de respuesta {#using-response-tokens}

Se envía un token de respuesta con las respuestas [!DNL Target] solo después de activarlo, de modo que su valor se pueda validar en llamadas de red y las herramientas internas o de terceros lo puedan usar.

1. Asegúrese de que se cumplen los requisitos: [!DNL Platform Web SDK] versión 2.6.0 (o posterior) o at.js versión 1.1 (o posterior).

1. En [!DNL Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Tokens de respuesta]**.

   s![Sección de configuración general](assets/response_token_create.png)

1. Active los tokens de respuesta deseados, como `activity.id` y `offer.id`.

   Los siguientes parámetros están disponibles de forma predeterminada:

   <table>
   <thead><tr><th>Tipo</th><th>Parámetro</th><th>Notas</th></tr></thead>
   <tbody>
   <tr><td rowspan="9">Perfiles integrados</td><td><code>profile.activeActivities</code></td><td>Devuelve una matriz de <code>activityIds</code> para los que el visitante cumple los requisitos. Aumenta a medida que los usuarios se cualifican. Por ejemplo, en una página con dos solicitudes [!DNL Target] que entregan dos actividades diferentes, la segunda solicitud incluye ambas actividades.</td></tr>
   <tr><td><code>profile.isFirstSession</code></td><td>Devuelve “true” o “false”.</td></tr>
   <tr><td><code>profile.isNewSession</code></td><td>Devuelve “true” o “false”.</td></tr>
   <tr><td><code>profile.daysSinceLastVisit</code></td><td>Devuelve el número de días desde la última visita del visitante.</td></tr>
   <tr><td><code>profile.tntId</code></td><td>Devuelve el tntID del visitante.</td></tr>
   <tr><td><code>profile.marketingCloudVisitorId</code></td><td>Devuelve el ID de visitante de Experience Cloud del visitante.</td></tr>
   <tr><td><code>profile.thirdPartyId</code></td><td>Devuelve el ID de terceros del visitante.</td></tr>
   <tr><td><code>profile.categoryAffinity</code></td><td>Devuelve la categoría favorita del visitante.</td></tr>
   <tr><td><code>profile.categoryAffinities</code></td><td>Devuelve una matriz de las cinco principales categorías del visitante en forma de cadenas.</td></tr>
   <tr><td>Actividad</td><td><code>activity.name</code><br><code>activity.id</code><br><code>experience.name</code><br><code>experience.id</code><br><code>offer.name</code><br><code>offer.id</code></td><td>Detalles sobre la actividad actual.<br>Tenga en cuenta que los valores de los parámetros de oferta se evalúan en el nivel de experiencia.</td></tr>
   <tr><td>Geografía</td><td><code>geo.country</code><br><code>geo.countryCode</code><br><code>geo.state</code><br><code>geo.city</code><br><code>geo.zip</code><br><code>geo.dma</code><br><code>geo.domainName</code><br><code>geo.ispName</code><br><code>geo.connectionSpeed</code><br><code>geo.mobileCarrier</code></td><td>Para obtener más información acerca del uso de la segmentación geográfica en las actividades, consulte <a href="/help/main/c-target/c-audiences/c-target-rules/geo.md">Geografía</a>.</td></tr>
   <tr><td rowspan="2">Método de asignación de tráfico <br>(se aplica solo a las actividades <b>[!UICONTROL Segmentación automática]</b> y <b>[!UICONTROL Automated Personalization]</b>).</td><td><code>experience.trafficAllocationId</code></td><td>Devuelve 0 si un visitante recibió una experiencia por estar en tráfico de "control" y 1 si un visitante recibió una experiencia de la distribución de tráfico "segmentada".</td></tr>
   <tr><td><code>experience.trafficAllocationType</code></td><td>Devuelve "control" o "segmentado".</td></tr>
   </tbody>
   </table>

   Los atributos del perfil de usuario y los atributos de cliente también se muestran en la lista.

   >[!NOTE]
   >
   >Los parámetros con caracteres especiales no se muestran en la lista. Se admiten únicamente caracteres alfanuméricos y guiones bajos.

1. Si es necesario, agregue un parámetro de perfil que no se haya pasado a través de una solicitud [!DNL Target] y que, por lo tanto, no se haya cargado en la interfaz de usuario [!DNL Target] para utilizarlo como token de respuesta. Haga clic en **[!UICONTROL Agregar token de respuesta]**, proporcione el nombre del token y, a continuación, haga clic en **[!UICONTROL Activar]**.
1. Cree una actividad.

## Escuchar respuestas y leer tokens de respuesta {#listen}

El proceso para escuchar [!DNL Target] respuestas y leer tokens de respuesta difiere según si la implementación utiliza [!DNL Platform Web SDK] o at.js.

### ![distintivo de Adobe Experience Platform Web SDK](/help/main/assets/platform.png) [!DNL Platform Web SDK] que usa la clase de objeto Handle {#platform-web-sdk}

Utilice la clase de objeto Handle, que tiene un objeto de metadatos y un objeto de datos, para detectar [!DNL Target] respuestas y leer los tokens de respuesta.

El siguiente ejemplo de respuesta agrega directamente un controlador de eventos personalizado [!DNL Platform Web SDK] a la página de HTML. En la tabla se explican los objetos utilizados en el código.

| Objeto | Información |
|---|---|
| Tipo: Personalization.decision | Si la decisión fue tomada por el proveedor [!DNL Target] o Offer Decisioning. |
| DecisionProvider - TGT | TGT-[!DNL Target]. [!DNL Target] proporciona los metadatos y valores del token de respuesta a la página. |
| Meta | Metadatos que se pasan a la página. |
| Datos | Valores de los metadatos pasados a la página. |

```html
<html>

<head>
 ...
 <script src="alloy.js"></script>
 <script>
  {
   "requestId": "4d0a7cfd-952c-408c-b3b8-438edc38250a",
   "handle": [{
    "type": "personalization:decisions",
    "payload": [{
     "id": "....",
     "scope": "__view__",
     "scopeDetails": {
      "decisionProvider": "TGT",
      "activity": {
       "id": "..."
      },
      "experience": {
       "id": "...."
      }
     },
     "items": [{
      "id": "123",
      "schema": "https://ns.adobe.com/personalization/dom-action",
      "meta": {
       "activity.id": "...",
       "activity.name": "...",
       "profile.foo": "...",
       "profile.bar": "..."
      },
      "data": {
       "id": "123",
       "type": "setHtml",
       "selector": "#foo",
       "prehidingSelector": "#foo",
       "content": "<div>Hello world</div>"
      }
     }]
    }]
   }]
  }
  });
 </script>
</head>

<body>
 ...
</body>

</html>
```

### ![distintivo de at.js](/help/main/assets/atjs.png) at.js con eventos personalizados {#atjs-custom-events}

Use [eventos personalizados de at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/atjs-custom-events.html?lang=es){target=_blank} para detectar la respuesta [!DNL Target] y leer los tokens de respuesta.

El siguiente ejemplo de código añade un controlador de evento personalizado [!DNL at.js] directamente a la página HTML:

```html
<html> 
  <head> 
    .... 
    <script src="at.js"></script> 
    <script> 
      document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) { 
        console.log("Request succeeded", e.detail); 
      }); 
    </script> 
  <head> 
  <body> 
  ... 
  </body> 
</html>
```

## Preguntas frecuentes sobre token de respuesta {#response-token-faqs}

+++ ¿Qué función se necesita para activar o desactivar los tokens de respuesta?

Solo los usuarios con el rol [!DNL Target] **[!UICONTROL Administrador]** pueden activar o desactivar los tokens de respuesta.

+++

+++ ¿Qué sucede si estoy ejecutando [!DNL Platform Web SDK] 2.6.0 (o una versión anterior)?

No hay acceso a los tokens de respuesta.

+++

+++ ¿Qué sucede si utilizo at.js 1.0 (o una versión anterior)?

Los tokens de respuesta son visibles, pero at.js no puede utilizarlos.

+++

+++ ¿Puedo tener [!DNL Target Classic] complementos y tokens de respuesta activos al mismo tiempo?

Los complementos y los tokens de respuesta están disponibles en paralelo. Sin embargo, los complementos quedarán obsoletos en el futuro.

+++

+++ ¿Los tokens de respuesta se entregan a través de todas las respuestas de [!DNL Target] o solo a través de respuestas de [!DNL Target] que entregan una actividad?

Los tokens de respuesta se entregan solamente a través de [!DNL Target] respuestas que entregan una actividad.

+++

+++ Mi complemento [!DNL Target Classic] incluía JavaScript. ¿Cómo duplico su funcionalidad mediante tokens de respuesta?

Al migrar a tokens de respuesta, este tipo de JavaScript debe mantenerse en la solución de código base o de administración de etiquetas. El código se puede activar con [!DNL Platform Web SDK] o [!DNL at.js] eventos personalizados, pasando los valores de token de respuesta a las funciones de JavaScript.

+++

+++ ¿Por qué mi perfil o parámetro de atributos del cliente no se muestra en la lista de tokens de respuesta?

[!DNL Target] normalmente actualiza los parámetros cada 15 minutos. La actualización depende de la acción del usuario y los datos solo se actualizan cuando se ve la página de tokens de respuesta. Cuando los parámetros no se muestran en la lista de token de respuesta, [!DNL Target] aún no ha actualizado los datos.

Un parámetro tampoco aparece en la lista cuando contiene caracteres que no sean alfanuméricos o guiones bajos. En este momento, solo se admiten caracteres alfanuméricos y guiones bajos.

+++

+++ ¿El token de respuesta sigue entregando contenido si utiliza un script de perfil eliminado o un parámetro de perfil?

Los tokens de respuesta extraen y posteriormente envían información de los perfiles de usuario. Al eliminar un script o un parámetro de perfil, no se elimina la información de los perfiles de usuario, que aún tienen los datos correspondientes al script de perfil. El token de respuesta sigue entregando el contenido. Para los usuarios que no tienen esa información guardada en sus perfiles, o para los nuevos visitantes, el token no se entrega porque los datos no están presentes en sus perfiles.

[!DNL Target] no desactiva el token automáticamente. Cuando se elimine un script de perfil y ya no deba entregarse el token, desactive el token.

+++

+++ He cambiado el nombre de mi script de perfil. ¿Por qué el token que utiliza ese script sigue activo con el nombre antiguo?

Como se explicó en la respuesta anterior, los tokens de respuesta funcionan en la información de perfil guardada para los usuarios. Incluso cuando se cambia el nombre de un script de perfil, los usuarios que han visitado el sitio web tienen el valor del script de perfil antiguo guardado en sus perfiles y el token sigue recogiendo ese valor antiguo. Para enviar contenido al nuevo nombre, desactive el token anterior y active el nuevo.

+++

+++ ¿Cuándo se eliminan de la lista los atributos que han cambiado?

[!DNL Target] actualiza los atributos a intervalos regulares, y cualquier atributo que no esté activado se elimina durante la siguiente actualización. Sin embargo, un atributo que se haya activado y que se haya eliminado permanece en la lista de atributos hasta que se desactiva. Por ejemplo, un script de perfil que se utilizó como token y luego se eliminó permanece en la lista hasta que se desactiva el token. [!DNL Target] quita únicamente los atributos desactivados de la lista cuando se eliminan o se les cambia el nombre.

+++

## Envío de datos a Google Analytics {#google-analytics}

En las secciones siguientes se describe cómo enviar datos de [!DNL Target] a Google Analytics 4. Los datos enviados por tokens de respuesta también se pueden enviar a otras integraciones de terceros.

### ![distintivo de AEP](/help/main/assets/platform.png): se envían datos a Google Analytics a través de Platform Web SDK. {#ga-platform-web-sdk}

Se pueden enviar datos a Google Analytics a través de [!DNL Platform Web SDK] versión 2.6.0 (o posterior) agregando el siguiente código a la página de HTML.

>[!NOTE]
>
>Asegúrese de que el par clave-valor del token de respuesta esté en el objeto `alloy("sendEvent"`.

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>
<script type="text/javascript">
    alloy("sendEvent", {
 
 
    })
    .then(({ renderedPropositions, nonRenderedPropositions }) => {
        // concatenate all the propositions
        const propositions = [...renderedPropositions, ...nonRenderedPropositions];
        // extractResponseTokens() extract the meta from item -> meta
        const tokens = extractResponseTokens(propositions);
        const activityNames = [];
        const experienceNames = [];
        const uniqueTokens = distinct(tokens);
    
    
        uniqueTokens.forEach(token => {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });
 
        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });
</script>
```

### ![distintivo de at.js](/help/main/assets/atjs.png): se envían datos a Google Analytics a través de at.js {#ga-atjs}

Se pueden enviar datos a Google Analytics a través de at.js añadiendo el siguiente código a la página de HTML:

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>

<script type="text/javascript">
    document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) {
        var tokens = e.detail.responseTokens;

        if (isEmpty(tokens)) {
            return;
        }

        var activityNames = [];
        var experienceNames = [];
        var uniqueTokens = distinct(tokens);

        uniqueTokens.forEach(function(token) {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });

        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });

    function isEmpty(val) {
        return (val === undefined || val == null || val.length <= 0) ? true : false;
    }

    function key(obj) {
        return Object.keys(obj)
        .map(function(k) { return k + "" + obj[k]; })
        .join("");
    }

    function distinct(arr) {
        var result = arr.reduce(function(acc, e) {
            acc[key(e)] = e;
            return acc;
        }, {});

        return Object.keys(result)
        .map(function(k) { return result[k]; });
    }
</script>
```

## Depuración {#debugging}

Los tokens de respuesta se pueden depurar con Google Analytics usando el código de [Envío de datos a Google Analytics mediante at.js](#ga-atjs).

Puede crearse el equivalente del complemento ttMeta para depuración añadiendo el siguiente código a la página de HTML:

```javascript
<script type="text/javascript" > 
  document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function (e) { 
    window.ttMETA= typeof(window.ttMETA)!="undefined" ? window.ttMETA : []; 
 
    var tokens=e.detail.responseTokens; 
 
    if (isEmpty(tokens)) { 
      return; 
    } 
     
    var uniqueTokens = distinct(tokens); 
 
    uniqueTokens.forEach(function(token) { 
      window.ttMETA.push({ 
        'CampaignName': token["activity.name"], 
        'CampaignId' : token["activity.id"], 
        'RecipeName': token["experience.name"], 
        'RecipeId': token["experience.id"], 
        'OfferId': token["offer.id"], 
        'OfferName': token["offer.name"], 
        'MboxName': e.detail.mbox}); 
      console.log(ttMETA); 
    }); 
  }); 
 
  function isEmpty(val){ 
    return (val === undefined || val == null || val.length <= 0) ? true : false; 
  } 
 
  function key(obj) { 
     return Object.keys(obj) 
    .map(function(k) { return k + "" + obj[k]; }) 
    .join(""); 
  } 
 
  function distinct(arr) { 
    var result = arr.reduce(function(acc, e) { 
      acc[key(e)] = e; 
      return acc; 
    }, {}); 
   
    return Object.keys(result) 
    .map(function(k) { return result[k]; }); 
  } 
</script>
```

## Vídeo de formación {#training-video}

+++ Tokens de respuesta y eventos personalizados de at.js

En el siguiente vídeo se explica cómo utilizar tokens de respuesta y eventos personalizados de at.js para compartir información de perfil de [!DNL Target] con sistemas de terceros.

La interfaz de usuario del menú [!DNL Target] **[!UICONTROL Administración]** (anteriormente **[!UICONTROL Configuración]**) se ha rediseñado para proporcionar un rendimiento mejorado, reducir el tiempo de mantenimiento necesario al lanzar nuevas características y mejorar la experiencia del usuario en todo el producto. La información del vídeo es correcta, pero las opciones están en ubicaciones ligeramente diferentes. El vídeo menciona `option.name` y `option.id`, que han sido reemplazados con `offer.name` y `offer.id`, respectivamente.

>[!VIDEO](https://video.tv.adobe.com/v/33709?captions=spa)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-response-tokens.md}}
