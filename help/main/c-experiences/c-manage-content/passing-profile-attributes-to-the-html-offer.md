---
keywords: datos dinámicos;activos;datos;ofertas;ofertas personalizadas;ofertas personales;reemplazo del token
description: Obtenga información sobre cómo mostrar la información de visitantes y actividades en ofertas con valores dinámicos que [!DNL Adobe Target] reemplaza en el servidor.
title: Transmisión dinámica de datos en ofertas
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 12%
---
# Transmisión dinámica de datos en ofertas {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a mostrar la información de visitantes y actividades en ofertas con valores dinámicos que [!DNL Adobe Target] reemplaza en el servidor.

>[!ENDSHADEBOX]

Las ofertas pueden mostrar la información del visitante almacenada en el perfil [!DNL Adobe Target]. La información de la actividad, como el nombre de la actividad o de la experiencia, se puede utilizar de la misma manera. A continuación, una sola oferta devuelve contenido personalizado en función de los intereses, el comportamiento anterior y el perfil general de cada visitante.

Las preferencias, los comportamientos y el estado de un visitante se pueden almacenar en el perfil para que el mensaje se pueda repetir en las próximas visitas. Las ofertas dinámicas también se escalan: una sola oferta dentro de una actividad muestra mensajes personalizados para todos los visitantes. A medida que cambia la intención de un visitante, el contenido del sitio web refleja dichos cambios automáticamente.

## Casos comerciales

* Promocione una oferta de descuento para reorganizar o reponer el último producto comprado. En lugar de una oferta independiente para cada artículo del catálogo, una oferta con texto dinámico muestra el último producto comprado del perfil y un vínculo en la oferta.
* Un visitante llega a la página de aterrizaje con `keyword=world cup`. La oferta muestra el término *World cup*.
* Personalice una etiqueta de recomendaciones con información como (1) el último elemento agregado al carro de compras del visitante (Nike Air Max 1000 s), (2) la preferencia de color del visitante (negro) y (3) la categoría favorita del visitante, sin tener en cuenta los zapatos (sudaderas). Ejemplo: «Use estas fantásticas sudaderas con capucha negra para complementar sus Nike Air Max 1000.»

## Ejemplo

Con at.js 2.x, el parámetro de perfil se pasa en la solicitud de carga de página con [targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html?lang=es):

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

A continuación, la oferta utiliza el parámetro:

* Código de oferta de HTML: `Get your ${profile.keyword} information here!`
* Texto mostrado al visitante: ¡Obtenga su información de la Copa del Mundo aquí!

## Valores disponibles para reemplazo de token {#token-values}

Los siguientes valores se pueden reemplazar por su contenido en una oferta:

| Valor | Ejemplos |
|--- |--- |
| Parámetros de perfil en mbox | `${profile.age}` |
| Parámetros de perfil de secuencia de comandos | `${user.lifetimeSpend}` |
| Parámetros de mbox | `${mbox.favoriteColor}` |
| Información de la campaña | `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}` y `${campaign.recipe.trafficType}` |
| ID único de visitante | `${user.pcId}` |
| ID de sesión único | `${user.sessionId}` |
| Primera sesión del visitante (verdadero o falso) | `${user.isFirstSession}` |
| Comportamiento anterior | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

Con fines de depuración, se puede registrar información como `${campaign.name}`, `${campaign.id}`, `${campaign.recipe.name}`, `${campaign.recipe.id}`, `${offer.name}` y `${offer.id}` en la consola.

Para diseños de [!DNL Recommendations], vea los ejemplos adicionales en [Información general de diseño](/help/main/c-recommendations/c-design-overview/design-overview.md).

## Implementación

Los parámetros de perfil transferidos a un mbox utilizan la siguiente sintaxis:

```text
${profile.parameter}
```

Los parámetros de perfil creados en un script de perfil utilizan la siguiente sintaxis:

```text
${user.parameter}
```

En un diseño de [!DNL Recommendations], un atributo dinámico se representa correctamente sólo con una barra invertida ( \ ) antes del signo de dólar ( $ ):

```text
\${user.endpoint.lastViewedEntity}
```

Estas variables se sustituyen por su valor en el servidor, por lo que la visualización no requiere comillas ni otro tipo de JavaScript.

Los valores expuestos a ofertas también pueden tener un valor predeterminado, con la siguiente sintaxis:

```text
${user.testAttribute default="All Items!"}
```

Cuando `testAttribute` no existe o está en blanco, &quot;¡Todos los elementos!&quot; está escrito. Cuando un valor de atributo vacío es válido y debe escribirse en lugar del predeterminado, utilice:

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

Los valores mostrados también se pueden escapar y no escapar. Por ejemplo, un valor con un apóstrofo se puede escapar para que no interrumpa el JavaScript en la página: las ofertas se escriben en JavaScript, por lo que un solo apóstrofo se puede confundir con una comilla. Por ejemplo:

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

Los parámetros de oferta (`offer.name`, `offer.id`) utilizados en el contenido de una oferta se evalúan en el nivel de experiencia. Cuando la oferta es una de varias ofertas configuradas en una experiencia, el parámetro toma el valor de la última oferta añadida.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
