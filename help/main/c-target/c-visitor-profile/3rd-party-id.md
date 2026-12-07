---
keywords: mbox;mbox3rdPartyId;sincronización de perfiles;sinc. de perfiles;PCID
description: Aprenda a utilizar el mbox3rdPartyId, que es el ID de visitante de su organización, como el ID de pertenencia o el programa de lealtad de su organización.
title: ¿Cómo utilizo la sincronización de perfiles en tiempo real para mbox3rdPartyId?
feature: Audiences
role: Developer
level: Intermediate, Experienced
exl-id: ed409225-fa35-49da-87d1-1770221f2ae0
TQID: https://experienceleague.adobe.com/72tenrUdLD52p36hO1O70-zhr1Cg0jTVLfKXUR7iNhU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 31%
---
# Sincronización de perfiles en tiempo real para mbox3rdPartyId {#real-time-profile-syncing}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda cómo [!DNL Adobe Target] combina el perfil de un visitante que inicia sesión con `mbox3rdPartyId` y cómo enviar los ID de cliente a [!DNL Target].

>[!ENDSHADEBOX]

El `mbox3rdPartyId` de [!DNL Adobe Target] es el identificador de visitante de una compañía, como el identificador de pertenencia para el programa de fidelidad de la compañía.

Cuando un visitante inicia sesión en el sitio de una empresa, esta generalmente crea un ID vinculado a la cuenta, la tarjeta de fidelidad, el número de pertenencia u otros identificadores aplicables del visitante.

Cuando un visitante tiene acceso a una página en la que está habilitado [!DNL Target], se asigna al visitante un PCID de [!DNL Target]. Si el visitante luego inicia sesión, y la implementación pasa `mbox3rdPartyId` a [!DNL Target], [!DNL Target] conecta el `mbox3rdPartyId` de ese visitante con el PCID [!DNL Target].

## Cómo se combinan los perfiles {#how-merged}

Cuando el PCID y el `mbox3rdPartyId` de un visitante están conectados, se aplican las siguientes reglas:

* Las actualizaciones se sincronizan con el almacén de perfiles cada 5-10 minutos.
* Cuando finaliza la sesión del visitante, los datos combinados reemplazan a los datos anteriores asociados con el `mbox3rdPartyId`, lo que crea un registro completo de las acciones de ese visitante.
* Si el mismo atributo existe en ambos identificadores, el atributo almacenado en `mbox3rdPartyId` sobrescribe el atributo del PCID. Por ejemplo, el PCID tiene category=hats y el `mbox3rdPartyId` tiene category=skis, o el visitante vio la experiencia A antes de iniciar sesión, pero la experiencia B está almacenada en el `mbox3rdPartyId`.
* Si el visitante estaba en una actividad o experiencia antes de iniciar sesión, pero una actividad y experiencia diferentes están almacenadas en el `mbox3rdPartyId`, tras iniciar sesión ese visitante se coloca en la actividad y experiencia del `mbox3rdPartyId`.

| PCID (sin sesión iniciada) | mbox3rdPartyId (con sesión iniciada) | Combinado y guardado en el mbox3rdPartyId |
|---|---|---|
| category=hats | category=skis | category=skis |
|   | store=94103 | store=94103 |
| Actividad 1, experiencia A | Actividad 1, experiencia B | Actividad 1, experiencia B |
| Actividad 1 |  | Actividad 1 |

Cuando el visitante cierra sesión, se conserva el perfil combinado.

## Limitaciones con otros identificadores {#limitations}

Para distinguir entre usuarios autenticados (que han iniciado sesión) y no autenticados, use [!DNL Adobe Experience Cloud Identity Service] (ECID) en lugar de mbox3rdPartyID. Una vez que un usuario está asociado con mbox3rdPartyID, permanece asociado con el usuario incluso después de cerrar la sesión.

[!DNL Adobe Analytics] metas no se rastrearán cuando cambie el [!DNL Adobe Experience Cloud] ID (ECID) (por ejemplo, el visitante cambia de dispositivos), aunque el perfil [!DNL Target] se pueda combinar en función del mbox3rdPartyId y tenga aún información de actividad. Para los visitantes identificados con el mismo ECID (los que acceden a la página con el mismo dispositivo), [!DNL Analytics for Target] (A4T) debería funcionar según lo esperado.

## Consideraciones {#considerations}

### Páginas con varios mboxes {#several-mboxes}

Si una página contiene varios mboxes y solo algunos utilizan `3rdPartyID`, [!DNL Target] no tiene un perfil o contexto de visitante independiente para cada solicitud de visitante. El contexto `3rdPartyID` tiene prioridad sobre el contexto PCID. Es suficiente con que un mbox pase `3rdPartyId` para que su contexto tenga prioridad sobre PCID.

Por ejemplo, un visitante accede a una página antes de iniciar sesión y ve una experiencia. El mbox global no utiliza `3rdPartyID`. Tras iniciar sesión, el visitante ve una de las tres experiencias con mboxes secundarios, algunos de los cuales utilizan `3rdPartyID`. El visitante navega por varias páginas del sitio y luego utiliza el botón Atrás para regresar a la página principal, a la que se accede antes de iniciar sesión, y ve una experiencia diferente. En este escenario, el mbox global no pasó `3rdPartyID`, pero sí lo hicieron uno o más de los mboxes secundarios. `3rdPartyID` tuvo prioridad sobre PCID.

### Enviar ID de cliente a [!DNL Target] {#send-customer-ids}

Los ID de cliente de los visitantes se pueden enviar a [!DNL Target] mediante dos métodos:

| | `mbox3rdPartyId`/`thirdPartyId` | `setCustomerId`/`customerIds` |
| --- | --- | --- |
| **Nombres de parámetros** | `mbox3rdPartyId` es el nombre del parámetro al usar `targetPageParams` o `targetPageParamsAll`. `thirdPartyId` es el nombre del parámetro establecido directamente en la carga útil de la API de entrega. | `setCustomerId` es una función que se puede usar en implementaciones del lado del cliente (explorador) cuando VisitorAPI.js está disponible en la página. `customerIds` es el nombre del parámetro que se utiliza cuando se establece directamente en la carga útil de la API de entrega, normalmente en implementaciones del lado del servidor o IOT (Internet de las cosas). |
| **Número de ID** | En este parámetro solo se puede enviar un valor. | Se pueden enviar varios ID como una lista. [!DNL Target] solo admite un único ID de cliente por ID de TnT, por lo que utiliza el primer ID de la lista con un alias conocido (alias configurado en la interfaz de usuario de Atributos del cliente). |
| **Cuándo usar** | Si [!DNL Target] es la única solución de [!DNL Adobe Experience Cloud] y no se usan los Atributos del cliente. | Para todos los demás casos, use `setCustomerId`/`customerIds` para enviar los ID de cliente. |

>[!IMPORTANT]
>
>El uso de ambos enfoques de forma intercambiable para un único visitante puede dar como resultado combinaciones de perfiles incorrectas de los perfiles [!DNL Target] no autenticados y autenticados.
>
>Adobe no recomienda usar `mbox3rdPartyId`/`thirdPartyId` y `setCustomerID`/`customerIds` juntos.
>
>Si ambos métodos deben utilizarse indistintamente, asegúrese de que el primer identificador de la lista utilizado por `setCustomerID`/`customerIds` sea el que utilizan `thirdPartyId`/`mbox3rdPartyId` y viceversa.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-3rd-party-id.md}}
