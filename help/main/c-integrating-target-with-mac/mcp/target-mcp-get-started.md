---
solution: Target
product: target
title: Introducción al servidor MCP de Adobe Target
description: Obtenga información sobre cómo conectar el servidor MCP de Adobe Target a un asistente de IA, incluidos los requisitos previos, la configuración del cliente y la resolución de problemas.
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '771'
ht-degree: 0%
---
# Introducción al servidor MCP [!DNL Adobe Target] {#target-mcp-get-started}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a conectar el servidor MCP de [!DNL Adobe Target] a un asistente de IA, comprobar la conexión y resolver problemas comunes de conexión.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>El servidor MCP [!DNL Adobe Target] está disponible para todos los clientes en **Public Beta**. Actualmente es compatible con **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** y **ChatGPT**.

Al conectar el servidor MCP [!DNL Adobe Target] a un asistente de IA, las herramientas [!DNL Target] estarán disponibles en ese asistente, de modo que las actividades, audiencias y ofertas se puedan inspeccionar y administrar mediante mensajes.

>[!IMPORTANT]
>
>El Modelo de Protocolo de Contexto (MCP) es un estándar de código abierto emergente y puede presentar riesgos de seguridad o fiabilidad. Las integraciones del servidor de Adobe MCP y la documentación relacionada se proporcionan &quot;tal cual&quot;, sin garantías de ningún tipo.
>
>La conexión de clientes o servidores MCP a los productos de Adobe es una configuración elegida por el cliente, y los clientes son responsables de evaluar la seguridad y la idoneidad de cualquier integración MCP. Adobe no se responsabiliza de los problemas que se deriven de una configuración incorrecta, un uso incorrecto del MCP, vulnerabilidades en implementaciones de terceros o acciones no deseadas realizadas a través de flujos de trabajo habilitados para MCP.
>
>Para reducir el riesgo, Adobe recomienda probar las integraciones en un entorno de zona protegida antes de usarlas de forma productiva y revisar y validar cuidadosamente todas las acciones y respuestas iniciadas por MCP antes de confirmarlas o depender de ellas.

## Requisitos previos {#mcp-prerequisites}

Deben cumplirse las siguientes condiciones antes de que el servidor MCP [!DNL Adobe Target] se conecte a un cliente MCP:

* Una licencia activa de [!DNL Adobe Target] (suscripción de Adobe Experience Cloud) con una organización de Adobe Experience Platform.
* Una aplicación compatible con MCP (actualmente Claude Web, Claude Desktop, Claude Code, Cursor o ChatGPT).
* [!DNL Adobe Target] permisos configurados en Adobe Admin Console. La función requerida depende de las operaciones que se realicen:
  * Función **Observer** o superior: acceso a todas las herramientas de solo lectura (inspeccionar, informar, auditar)
  * Función **Editor** o superior: acceso a las herramientas de lectura y escritura (crear, actualizar)
  * Función **Aprobador**: acceso a todas las herramientas, incluidas las de activación y desactivación

## Conectar el servidor MCP [!DNL Adobe Target] {#mcp-connect}

Cada cliente MCP registra el servidor con la misma dirección URL y la autenticación se completa con el primer uso de una herramienta.

>[!NOTE]
>
>El servidor MCP [!DNL Adobe Target] utiliza OAuth 2.0 para la autenticación. La primera vez que use una herramienta MCP de [!DNL Target], el explorador le redirigirá a Adobe Experience Cloud para iniciar sesión, seleccionar la organización y conceder los permisos solicitados. No se requieren credenciales estáticas.

**Para conectarse desde Claude Desktop o Claude Web:**

1. Abra la configuración del cliente MCP y agregue un servidor MCP.
1. Escriba la dirección URL del servidor: `https://targetmcp.adobe.io/mcp`
1. Cuando se le solicite, complete el inicio de sesión de OAuth de Adobe IMS con las credenciales de Adobe Experience Cloud.
1. Después de la autenticación, todas las herramientas están disponibles. Para comprobar la conexión, pruebe con el mensaje &quot;Enumerar todas las actividades de Target activas&quot;.

**Para conectarse desde el código Claude:**

Agregue lo siguiente a la configuración MCP del código Claude:

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

En el primer uso, complete el flujo del explorador OAuth cuando se le solicite.

**Para conectarse desde el cursor:**

1. Abra **Cursor** y vaya a **Configuración** > **MCP** > **Agregar nuevo servidor MCP global**.
1. Añada la siguiente configuración:

   ```json
   {
     "mcpServers": {
       "target": {
         "type": "streamable-http",
         "url": "https://targetmcp.adobe.io/mcp"
       }
     }
   }
   ```

1. Guarde la configuración. El servidor MCP [!DNL Target] aparece entonces entre los servidores MCP disponibles.

## Resolución de problemas {#mcp-troubleshooting}

+++El flujo de OAuth falla o redirige incorrectamente

1. Cierre la sesión de Adobe Experience Cloud por completo.
1. Borre las cookies del explorador de los dominios adobe.com.
1. Vuelva a intentar el flujo de autenticación.
1. Seleccione la organización correcta cuando se le solicite.
+++

+++Aparecen actividades o datos de la organización incorrecta

1. Cierre la sesión de Adobe Experience Cloud por completo.
1. Desconecte y vuelva a conectar el servidor MCP en la configuración del cliente.
1. Seleccione cuidadosamente la organización correcta durante la reautenticación.
+++

+++Una herramienta de devuelve un mensaje de error

1. Compruebe que el usuario tiene el rol [!DNL Adobe Target] necesario para la operación (consulte [Requisitos previos](#mcp-prerequisites)). Las herramientas de solo lectura requieren Observer o superior, las herramientas de escritura requieren Editor o superior, y la activación y desactivación requieren Approver.
1. Compruebe que los recursos a los que se hace referencia (actividades, ofertas y audiencias) existan en la organización.
1. Confirme que los ID de actividad y otros identificadores son correctos.
+++

+++No se puede conectar con el servidor MCP

1. Compruebe la conexión a Internet.
1. Compruebe que la URL del servidor MCP se haya introducido correctamente en la configuración del cliente.
1. Quite el servidor y agréguelo de nuevo en la configuración del cliente MCP.
+++

## Seguridad y permisos {#mcp-security}

El servidor MCP [!DNL Adobe Target] solo puede tener acceso a los datos para los que la cuenta de usuario de Adobe tiene permiso de visualización o modificación. Todas las operaciones respetan las asignaciones de funciones [!DNL Target] y los permisos de área de trabajo de ese usuario.

El servidor solicita los siguientes ámbitos de OAuth:

* `AdobeID`: identidad básica de Adobe
* `openid`: autenticación de OpenID Connect
* `additional_info.projectedProductContext`: detección de inquilino
* `read_organizations`: operaciones a nivel de organización
* `additional_info.roles`: control de acceso basado en roles

Los tokens de OAuth se validan con Adobe IMS en cada solicitud y el servidor MCP no los almacena de forma persistente. Todas las comunicaciones utilizan HTTPS.

## Recursos relacionados {#mcp-get-started-related}

* [Información general](target-mcp.md)
* [Casos de uso y tutoriales](target-mcp-use-cases.md)
* [Referencia de herramientas del servidor MCP](target-mcp-tools-reference.md)
* [Documentación del protocolo de contexto de modelo](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Referencia de la API de administración [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
