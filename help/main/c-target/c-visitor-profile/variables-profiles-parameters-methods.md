---
keywords: variables;perfiles;parámetros;perfiles integrados;métodos;variables de url;perfiles geográficos;perfiles de terceros;variables de mbox;variables de campaña;atributos de cliente
description: Vea una lista de varios perfiles, variables y parámetros que son útiles en los scripts de perfil en Adobe Target.
title: ¿Qué perfiles, variables y parámetros se usan en [!DNL Target]?
feature: Audiences
role: User, Developer
level: Experienced
exl-id: 96ef9a56-fe76-428e-a164-c01829fdf45d
TQID: https://experienceleague.adobe.com/YMF4eXnu758kloK--c2mBzP-rwLBNRO2jLoV6s-P5JM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 42%
---
# Glosario de perfiles y variables {#profile-variable-glossary}

>[!BEGINSHADEBOX]

**En esta página:** Busque los perfiles, variables y parámetros integrados que son útiles en los scripts de perfil de [!DNL Adobe Target].

>[!ENDSHADEBOX]

Esta página enumera perfiles, variables y parámetros que son útiles en los scripts de perfil.

## Perfiles integrados {#built-in-profiles}

### Perfiles de usuario {#user-profiles}

| Perfil | Notas |
|--- |--- |
| user.activeActivities<br>user.activeCampaigns | Devuelve el ID de campaña de todas las campañas o actividades en las que se encuentra el usuario aunque este no haya interactuado con la campaña o actividad en cuestión durante la sesión actual. |
| user.pcId |  |
| user.sessionId |  |
| user.categoryAffinity |  |
| user.categoryAffinities | Devuelve una matriz de afinidades que ha rellenado el visitante |
| user.isFirstSession |  |
| user.isNewSession |  |
| user.daysSinceLastVisit |  |
| user.browser | El agente de usuario |
| user.browserType | Devuelve el tipo de explorador, por ejemplo, safari, chrome, etc. |
| user.parameter | Atributos de perfil persistentes creados desde scripts de perfil. También hace referencia a perfiles del &quot;sistema&quot; como la geolocalización, el recuento de visitas, etc. |

### Solicitar perfiles de encabezado {#header-profiles}

| Perfil | Notas |
|--- |--- |
| user.header | Todos los perfiles `user.header` están integrados en los datos de encabezado de las peticiones de mbox |
| user.header(&#39;x-forwarded-for&#39;) | La dirección IP pública de la conexión de red en que se encuentra el visitante.<br>Esta dirección se puede obtener de varias formas, por ejemplo [whatismyip.com](https://www.whatismyip.com/). La dirección IP no es la dirección NAT (dirección interna), que empieza por 10., 192.168. o 172.<br>Nota: user.header(&#39;x-cluster-client-ip&#39;) ha quedado obsoleta. |
| user.header(&#39;host&#39;) | Nombre de host del visitante |
| user.header(&#39;cookie&#39;) | Datos de cookies del visitante |
| user.header(&#39;user-agent&#39;) | Agente de usuario del navegador del visitante |
| user.header(&#39;accept-language&#39;) | Idioma del visitante |
| user.header(&#39;accept-encoding&#39;) | Codificación de caracteres del visitante |
| user.header(&#39;accept&#39;) | Idioma del visitante y codificación de caracteres |
| user.header(&#39;connection&#39;) | Conexión del servidor. Por ejemplo: keep-live |
| user.header(&#39;referrer&#39;) | Dirección URL del sitio web de la página actual del visitante. No funciona con Internet Explorer. |

### Métodos {#methods}

| Método | Notas |
|--- |--- |
| user.getLocal(&#39;param_name&#39;); | Recupere el valor establecido mediante `user.setLocal`. |
| user.setLocal(&#39;param_name&#39;,&#39;value&#39;) | Cree valores de perfil persistentes dentro de un script de perfil. Estos valores persisten del mismo modo que un script de perfil, pero solo se puede acceder a ellos dentro del script en el que se establecieron. |
| user.get(&#39;param_name&#39;) |  |
| profile.get(&#39;param_name&#39;) | La forma correcta de obtener un parámetro de perfil para utilizarlo en un script de perfil es el método profile.get(&#39;param_name&#39;). |
| profile.param(&#39;param_name&#39;); |  |
| profile.parameter(&#39;parameter_name&#39;); | Los parámetros de mbox que se vuelven persistentes debido a su prefijo perfil.   |

### Otros perfiles {#other-profiles}

| Perfil | Notas |
|--- |--- |
| profile.browserTime | La hora local del navegador del visitante. Para la hora del sistema, cree un nuevo objeto de fecha en la secuencia de comandos del perfil |
| profile.averageDaysBetweenVisits |  |
| profile.sessionCount |  |
| profile.mobile.isTablet | El dispositivo del visitante es una tableta.<P>**NOTA**: este perfil reemplaza el explorador heredado obsoleto en la categoría de audiencia de iPad. Consulte [Explorador](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts) para obtener más información. |
| profile.mobile.isMobilePhone | El dispositivo del visitante es un teléfono móvil.<P>**NOTA**: este perfil reemplaza el explorador heredado obsoleto en la categoría de audiencia de iPhone. Consulte [Explorador](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts) para obtener más información. |
| parameter= | Término genérico para los valores adicionales que se transmiten con un mbox, normalmente con el formato de pares de nombre-valor. No es persistente a menos que así se defina con `profile.parameter` o `user.parameter`. |

## Variables de URL {#url-variables}

| `landing` | `referrer` | `page` |
|---|---|---|
| `landing.url` | `referrer.url` | `page.url` |
| `landing.domain` | `referrer.domain` | `page.domain` |
| `landing.protocol` | `referrer.protocol` | `page.protocol` |
| `landing.param` | `referrer.param` | `page.param` |
| `landing.query` | `referrer.query` | `page.query` |

## Perfiles de operadores geográficos y móviles {#geo-profiles}

Los siguientes perfiles están disponibles. Para obtener más información, consulte [Información geográfica](/help/main/c-target/c-audiences/c-target-rules/geo.md#profile-scripts-tokens).

* `profile.geolocation.country`
* `profile.geolocation.state`
* `profile.geolocation.city`
* `profile.geolocation.zip`
* `profile.geolocation.dma`
* `profile.geolocation.domainName`
* `profile.geolocation.ispName`
* `profile.geolocation.connectionSpeed`
* `profile.geolocation.mobileCarrier`
* `profile.geolocation.latitude`
* `profile.geolocation.longitude`

## Variables de mbox {#mbox-variables}

| Variable | Notas |
|--- |--- |
| `mbox.name` |  |
| mbox.param(&#39;param_name&#39;) |  |
| Parámetros que se transfieren automáticamente en todas las peticiones<ul><li>mbox.param(&#39;browserHeight&#39;)</li><li>mbox.param(&#39;browserTimeOffset&#39;)</li><li>mbox.param(&#39;browserWidth&#39;)</li><li>mbox.param(&#39;colorDepth&#39;)</li><li>mbox.param(&#39;mboxXDomain&#39;)</li><li>mbox.param(&#39;mboxTime&#39;)</li><li>mbox.param(&#39;screenHeight&#39;)</li><li>mbox.param(&#39;screenWidth&#39;)</li></ul> |  |
| Parámetros transferidos con mboxes de pedidos:<ul><li>mbox.param(&#39;orderId&#39;)</li><li>mbox.param(&#39;orderTotal&#39;)</li><li>mbox.param(&#39;productPurchasedId&#39;)</li></ul> |  |
| mbox3rdPartyId | Un parámetro de mbox para sincronizar un ID de cliente con el mboxPCID de Target. Un ID de cliente es un ID que utiliza una empresa para rastrear visitantes, como un ID de CRM, un ID de pertenencia o algo similar. Este identificador se puede usar para agregar información a través de las API del perfil y los [Atributos del cliente](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=es){target=_blank}. |
| mboxPageValue | En cada llamada de mbox, la página se asigna a un valor. |
| mboxDebug | Solo se utiliza para información de depuración. Se añade a la dirección URL de la página donde at.js lo busca. |
| mboxOverride.browserIp | Establece una ubicación geográfica diferente a la real para probar el aspecto que tendría algo en otra ubicación. Consulte la nota siguiente. |

>[!NOTE]
>
>El uso de `mboxOverride` parámetros debe realizarse solamente mientras se prueba la actividad y no en la producción. El uso de cualquier parámetro `mboxOverride` puede provocar discrepancias en los informes al usar [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Use [Modo de control de calidad de la actividad](/help/main/c-activities/c-activity-qa/activity-qa.md) durante las pruebas para asegurarse de que la actividad funciona según lo esperado antes de insertarla en el entorno en vivo.

## Atributos del cliente {#customer-attributes}

Se puede hacer referencia a los atributos del cliente en las secuencias de comandos de perfil con el formato `crs.get('<Datasource Name>.<Attribute name>')`.

Estos atributos también están disponibles como tokens en secuencias de comandos de perfil y directamente en ofertas sin que resulte necesario requerir primero una secuencia de comandos de perfil. El token debe tener el siguiente formato: `${crs.datasourceName.attributeName}`. Tenga en cuenta que los espacios en `datasourceName` deben eliminarse de cualquier llamada de API.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-variables-profiles-parameters-methods.md}}
