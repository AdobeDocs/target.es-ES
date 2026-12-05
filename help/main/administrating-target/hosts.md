---
keywords: host;hosts;grupo de hosts;solución de problemas;prácticas recomendadas;ubox;redirecciones;redireccionamiento;lista blanca;lista de permitidos;lista negra;lista de bloqueados
description: Aprenda a organizar los sitios web y los entornos de preproducción para facilitar la administración y la creación de informes separados en Adobe [!DNL Target].
title: Hosts
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 6%
---
# Hosts {#hosts}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo [!DNL Target] reconoce los hosts, cómo administrarlos mediante ordenación, búsqueda, listas de permitidos y eliminación, y cómo solucionar problemas comunes de los hosts.

>[!ENDSHADEBOX]

Organice los sitios y entornos de preproducción para facilitar la administración y la creación de informes separados en [!DNL Adobe Target]. El objetivo primordial de la administración de hosts reside en garantizar que ningún contenido inactivo se muestre por error en los sitios web. La administración de hosts también separa los datos del informe en [entorno](/help/main/administrating-target/environments.md).

Un host es cualquier dominio desde el que se realiza una solicitud [!DNL Target]. En un sitio web, normalmente es la propiedad `location.hostname` de la dirección URL que realiza la solicitud [!DNL Target].

De manera predeterminada, [!DNL Target] no limita los hosts que pueden realizar [!DNL Target] solicitudes y recibir [!DNL Target] respuestas. Cuando los nuevos hosts realizan solicitudes, funcionan automáticamente. Este proceso también permite realizar pruebas en distintos dominios que son desconocidos o que no se pueden anticipar. Para invalidar este comportamiento predeterminado, configure una lista de permitidos o una lista de bloqueados de para limitar los hosts que funcionan con [!DNL Target].

{{permissions-update}}

Para administrar los hosts, haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Hosts]**.

## Reconocer hosts {#recognizing-hosts}

>[!NOTE]
>
>No se puede eliminar el entorno **[!UICONTROL Production]** aunque se le haya cambiado el nombre. Se supone que este entorno es donde se sirven las actividades y pruebas finales activas. El entorno predeterminado no permite la visualización de campañas inactivas.

Para reconocer un host y agregarlo a la lista **[!UICONTROL Hosts]**, se deben cumplir las siguientes condiciones:

* Debe existir al menos una solicitud [!DNL Target] en el host.
* Una página del host debe tener una referencia at.js precisa y una solicitud [!DNL Target] o una solicitud [!DNL Target] global generada automáticamente.
* La página con la solicitud [!DNL Target] debe verse en un explorador.

Una vez vista la página, el host aparece en la lista **[!UICONTROL Hosts]**. Esto permite administrar el host en un entorno y previsualizar e iniciar actividades y pruebas. Esto engloba todos los servidores de desarrollo personal.

Para asegurarse de que se reconoce un host después de agregarlo a la lista **[!UICONTROL Hosts]**:

1. Haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Hosts]**.

   ![Menú host](assets/hosts.png)

1. Si el host no aparece en la lista, actualice el explorador.

   De manera predeterminada, un host recién reconocido se coloca en el entorno **[!UICONTROL Production]**. El entorno **[!UICONTROL Production]** es el entorno más seguro porque no permite que se vean actividades inactivas desde estos hosts.

1. Si es necesario, haga clic en el icono **[!UICONTROL Mover]** ( ![mover icono](/help/main/assets/icons/MoveTo.svg) ) para mover el host al entorno **[!UICONTROL Desarrollo]**, **[!UICONTROL Ensayo]** u otro.

1. Para ordenar la lista **[!UICONTROL Hosts]**, haga clic en el encabezado de cualquier columna (**[!UICONTROL Nombre]**, **[!UICONTROL Entorno]** o **[!UICONTROL Última solicitud]**) para ordenar la lista en orden ascendente o descendente.

1. Para buscar en la lista **[!UICONTROL Hosts]**, escriba un término de búsqueda en el cuadro **[!UICONTROL Buscar hosts]**.

1. En la lista **[!UICONTROL Hosts]**, haga clic en el icono **[!UICONTROL Eliminar]** ( ![Eliminar icono](/help/main/assets/icons/DeleteOutline.svg) ).

1. Haga clic en **[!UICONTROL Eliminar]** para confirmar la acción.

   >[!NOTE]
   >
   >El host vuelve a aparecer en la lista si alguien abre una página que contiene una solicitud [!DNL Target] en el host.

## Creación de una lista de permitidos {#allowlist}

Una lista de permitidos especifica los hosts (dominios) con autorización para enviar [!DNL Target] solicitudes a [!DNL Target]. Todos los demás hosts que generan solicitudes obtienen una respuesta de error de autorización comentada.

De manera predeterminada, cualquier host que contenga una solicitud [!DNL Target] se registra con [!DNL Target] en el entorno **[!UICONTROL Production]** y tiene acceso a todas las actividades activas y aprobadas. Si no desea este método, utilice la lista de permitidos para registrar los hosts específicos que pueden realizar [!DNL Target] solicitudes y recibir contenido de [!DNL Target]. Todos los hosts seguirán mostrándose en la lista **[!UICONTROL Hosts]**, y los entornos aún podrán agrupar estos hosts y asignarles niveles diferentes, por ejemplo, si el host puede ver actividades activas e inactivas.

>[!IMPORTANT]
>
>**Prácticas recomendadas de seguridad:** Cuando se usa la funcionalidad ubox de [!DNL Target], esta lista de permitidos también controla la lista de dominios a los que pueden navegar los [redirectores](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=es){target=_blank}. Agregue los dominios a los que desee redirigir cuando ubox forme parte de la implementación. Si no se especifica la lista de permitidos, [!DNL Adobe] no podrá comprobar las direcciones URL de redireccionamiento ni protegerse contra posibles redireccionamientos malintencionados.
>
>La lista de permitidos tiene prioridad sobre los entornos. Borre todos los hosts antes de utilizar la función de lista de permitidos, de modo que solo los hosts permitidos por la lista de permitidos aparezcan en la lista de hosts. Los hosts se pueden mover al entorno deseado.

Para crear una lista de permitidos:

1. En la lista **[!UICONTROL Hosts]**, haga clic en **[!UICONTROL Autorizar hosts]**.

   ![Menú host](assets/host_create.png)

1. Active la opción **[!UICONTROL Habilitar hosts autorizados para la entrega de contenido]**.

1. Agregue los hosts que desee en el cuadro **[!UICONTROL El host contiene]**.

   Se pueden agregar varios hosts, cada uno en una línea.

   ![Menú host](assets/host_create_2.png)

1. Para crear una lista de bloqueados de hosts (dominios) que no puede enviar [!DNL Target] solicitudes a [!DNL Target], agregue los hosts que desee en el cuadro **[!UICONTROL El host no contiene]**.

   Se pueden agregar varios hosts, cada uno en una línea.

1. Haga clic en **[!UICONTROL Guardar]**.

Si se realiza una solicitud [!DNL Target] en un host sin autorización, la llamada responde con `/* no display - unauthorized mbox host */`.

Cuando se pasa `mboxHost` en una llamada de API, la conversión se registra para el entorno que se pasa. Si no se pasa ningún entorno, el valor predeterminado del host de la llamada será **[!UICONTROL Producción]**.

>[!NOTE]
>
>La lista **[!UICONTROL Hosts autorizados]** se usa tanto para los hosts de [!DNL Target] como para los hosts de redirección predeterminados. Agregue todos los dominios existentes aprobados para utilizar [!DNL Adobe Target] JavaScript SDK (at.js) *y* todos los dominios utilizados en las URL de redireccionamiento predeterminadas de ubox. Añada nuevos dominios similares a la lista de permitidos en el futuro.


## Solucionar problemas de hosts {#troubleshooting-hosts}

Pruebe las siguientes sugerencias para la resolución de problemas cuando se produzcan problemas con los hosts:

* **El host no aparece en la lista de la cuenta.**

  * Actualice la página **[!UICONTROL Hosts]** en el explorador.
  * Confirme que la solicitud [!DNL Target] es correcta, incluida la referencia de at.js.
  * Intente navegar a una de las [!DNL Target] solicitudes en el host. Es posible que nunca se haya procesado ninguna solicitud [!DNL Target] del host en un explorador.

* **Los dominios aleatorios o desconocidos aparecen en la lista Hosts.**

  Un dominio aparece en la lista cuando se realiza una solicitud a [!DNL Target] desde el dominio, es decir, cuando el dominio llama a at.js. Por ejemplo, cuando alguien copia una página web en otro servidor, ese dominio aparece en la lista. También pueden aparecer dominios de motores de araña, sitios de traductores de idiomas o unidades de disco locales. Cuando el dominio de la lista no sea uno que utilice el equipo, haga clic en **[!UICONTROL Eliminar]** para eliminarlo.

* **Una solicitud [!DNL Target] devuelve `/* no display - unauthorized mbox host */`.**

  Esta respuesta significa que la solicitud se realizó en un host no autorizado. Ver [Crear una lista de permitidos](#allowlist).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
