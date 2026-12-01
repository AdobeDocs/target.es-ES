---
keywords: spa vec;getOffers;applyOffers;A4T;entrega de página;vistas
description: Obtenga información sobre cómo recuperar vistas con datos de perfil actualizados, utilizar A4T y configurar las opciones de Entrega de páginas para el VEC de SPA de Adobe [!DNL Target].
title: Temas avanzados del VEC de SPA
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 2%
---
# Temas avanzados del VEC de SPA {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a recuperar vistas con datos de perfil actualizados, utilice Analytics for Target (A4T) y configure las opciones de Entrega de páginas para el VEC de SPA.

>[!ENDSHADEBOX]

## Recuperación de vistas con datos de perfil actualizados {#getoffers-applyoffers}

Con at.js 2.x, todas las vistas y acciones se almacenan en caché cuando se carga el sitio, de modo que las acciones subsiguientes del usuario no almacenan en déclencheur las llamadas al servidor para recuperar ofertas. Para recuperar las vistas que dependen de los datos de perfil más actualizados, que las acciones subsiguientes del usuario podrían haber cambiado, llame a `getOffers()` y `applyOffers()` con los datos de audiencia o perfil más recientes.

+++ Ejemplo: un SPA de telecomunicaciones

Por ejemplo, una empresa de telecomunicaciones tiene una SPA que utiliza at.js 2.x y tiene los siguientes objetivos:

* Para un usuario anónimo o con sesión cerrada: mostrar la última promoción de la compañía, como una oferta de &quot;Primer mes gratis&quot; en `http://www.telecom.com/home`.
* Para un usuario que ha iniciado sesión: mostrar una oferta promocional de actualización a usuarios cuyos contratos están surgiendo, como &quot;Tiene derecho a un teléfono gratis&quot; en `http://www.telecom.com/loggedIn/home`.

Los desarrolladores asignan nombres a las vistas y llaman a `triggerView()` de la siguiente manera:

* Para `http://www.telecom.com/home`, el nombre de la vista es &quot;Logged Out Home&quot; (Inicio de sesión cerrada) y se invoca `triggerView("Logged Out Home")`.
* Para `http://www.telecom.com/loggedIn/home`, el nombre de la vista es &quot;Inicio de sesión&quot; y se invoca a `triggerView("Logged In Home")` al cambiar la ruta.

Los especialistas en marketing ejecutan las siguientes actividades A/B en el VEC:

* Una actividad A/B con la oferta &quot;Primer mes gratis&quot;, para audiencias con el parámetro &quot;`loggedIn= false`&quot;, mostrada en `http://www.telecom.com/home`, donde el nombre de la vista es Logged Out Home.
* Una actividad A/B con la oferta &quot;Tiene derecho a un teléfono gratis&quot; para audiencias con el parámetro &quot;`loggedIn=true`&quot;, mostrado en `http://www.telecom.com/loggedIn/home`, donde el nombre de la vista es Inicio de sesión.

Tenga en cuenta el siguiente flujo de usuario:

1. Un usuario que ha iniciado sesión anónima aterriza en la página.
1. Con at.js 2.x, el parámetro &quot;`loggedIn = false`&quot; se pasa al cargar la página para recuperar todas las vistas de las actividades activas que cumplen con los requisitos para ese parámetro.
1. at.js 2.x recupera la vista Inicio de sesión cerrada y la acción que muestra la oferta &quot;Primer mes gratis&quot; y la almacena en la caché.
1. Cuando se invoca `triggerView("Logged Out Home")`, la oferta &quot;Primer mes gratis&quot; se recupera de la caché y se muestra sin una llamada al servidor.
1. El usuario hace clic en **Iniciar sesión** y proporciona credenciales.
1. El sitio web es un SPA, por lo que no se carga la página completa. El usuario está enrutado a `http://www.telecom.com/loggedIn/home`.

El problema se produce en este punto. El código que invoca `triggerView("Logged In Home")` se coloca en el cambio de ruta. Indica a at.js 2.x que recupere la vista y las acciones de la caché, pero la única vista de la caché es la página de inicio cerrada. Se debe recuperar la Vista de Inicio de sesión para mostrar el mensaje &quot;Tiene derecho a un teléfono gratis&quot;. oferta. Además, todas las acciones posteriores se realizan desde una perspectiva de inicio de sesión, por lo que también deben dar como resultado ofertas personalizadas para usuarios que iniciaron sesión.

Las funciones `getOffers()` y `applyOffers()` de at.js 2.x resuelven este problema:

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

Pasar la respuesta de `getOffers()` a `applyOffers()`. Todas las vistas y acciones asociadas con &quot;loggedIn = true&quot; y, a continuación, actualice la caché at.js. En otras palabras, at.js 2.x recupera vistas, acciones y ofertas con los datos de audiencia más actualizados bajo demanda.

+++

## Analytics for Target (A4T) {#spa-a4t}

at.js 2.x es compatible con A4T para SPA a través de la función `triggerView()`, siempre que Adobe Analytics y el servicio de ID de visitante de Experience Cloud estén implementados. El diagrama siguiente muestra el flujo y la tabla describe cada paso.

![Flujo de destino](/help/main/c-experiences/assets/atjs-spa-flow.png)

| Paso | Descripción |
| --- | --- |
| 1 | Se llama a `triggerView()` en la SPA para procesar una vista y aplicar las acciones que modifican los elementos visuales asociados con la vista. |
| 2 | El contenido dirigido para la vista se lee desde la caché. |
| 3 | El contenido dirigido se muestra lo más rápido posible, sin parpadeo del contenido predeterminado. |
| 4 | Se envía una solicitud de notificación al Almacén de perfiles de Target para contar al visitante en la actividad e incrementar las métricas. |
| 5 | Los datos de Analytics se envían a los servidores de recopilación de datos. |
| 6 | Se comparan los datos de Target con los datos de Analytics mediante el SDID y se procesan en el almacén de informes de Analytics. Por lo tanto, los datos de Analytics se pueden visualizar tanto en Analytics como en Target mediante los informes de A4T. |

>[!NOTE]
>
>Para evitar enviar una notificación a Adobe Analytics para el recuento de impresiones cada vez que se activa una vista, pase `{page: false}` a la función `triggerView()`. Esta opción evita recuentos de impresiones inflados cuando una vista se activa varias veces para un componente que se vuelve a procesar constantemente. Por ejemplo:
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## Configuración de entrega de páginas para el VEC de SPA {#page-delivery-settings}

La configuración de **[!UICONTROL Entrega de páginas]** configura las reglas que determinan cuándo se califica y ejecuta una actividad de [!DNL Target] para una audiencia. Para abrirlas desde el flujo de trabajo de creación de actividades guiadas de tres pasos del VEC, vaya al paso **[!UICONTROL Experiencias]** y, a continuación, haga clic en **[!UICONTROL Configurar]** (el icono del engranaje) > **[!UICONTROL Entrega de páginas]**.

![Cuadro de diálogo Opciones de Entrega de páginas](/help/main/c-experiences/assets/page-delivery.png)

Con la configuración de **[!UICONTROL Entrega de páginas]** que se muestra arriba, una actividad de [!DNL Target] se califica y se ejecuta cuando un visitante aterriza directamente en `https://www.adobe.com/es` *o* en cualquier dirección URL que contenga `https://www.adobe.com/es/products`. Esta configuración funciona para cualquier aplicación de varias páginas en la que cada interacción con la página invoca una recarga de página, porque at.js recupera las actividades que cumplen con la URL a la que va el usuario.

Las SPA funcionan de manera diferente, por lo que la configuración de **[!UICONTROL Entrega de páginas]** debe estar configurada de manera que permita aplicar todas las acciones a las vistas definidas en la actividad del VEC de SPA.

### Ejemplo de caso de uso

En este ejemplo, se han realizado los siguientes cambios:

![Panel Modificaciones del VEC SPA](/help/main/c-experiences/assets/page-delivery-example.png)

* El color de fondo se cambió en la vista Inicio, ubicada en la dirección URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* El color del botón se cambió en la vista Productos, ubicada en la dirección URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

Tomemos como ejemplo el caso en el que la configuración de **[!UICONTROL Entrega de páginas]** incluye solo `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` en un SPA con at.js 2.*x*.

![Cuadro de diálogo Entrega de páginas](/help/main/c-experiences/assets/spa-page-delivery.png)

La siguiente ilustración muestra el flujo de Target para una solicitud de carga de página en at.js 2.*x*.

![Flujo de Target: Solicitud de carga de página de at.js 2.0](/help/main/c-experiences/assets/page-load-request.png)

+++ Recorrido de usuario 1

* Un usuario navega directamente a `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* at.js 2.*x* consulta al Edge para averiguar si se debe ejecutar alguna actividad para esa dirección URL.
* En el paso 6, la Edge [!DNL Target] devuelve las acciones para la página de inicio y las vistas de productos, de modo que se almacenen en la caché del explorador.

**Resultado**: el usuario ve el color de fondo verde en la vista Inicio. Cuando el usuario navega a `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`, se muestra el color de fondo azul del botón, ya que la acción se almacena en la caché del explorador en la vista Productos.

La navegación a la página Productos no almacenaba en déclencheur la carga de una página.

+++

+++ Recorrido de usuario 2

* Un usuario navega directamente a `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.
* at.js 2.*x* consulta al Edge para averiguar si se debe ejecutar alguna actividad para esa dirección URL.
* Ninguna actividad cumple los requisitos para esa dirección URL.
* No se califica ninguna actividad, por lo que no se almacenan en caché acciones ni vistas para at.js 2.*x* en el déclencheur.

**Resultado**: incluso cuando `triggerView()` está definido para la vista Productos y se realizó una acción en la vista Productos en el VEC de SPA, la acción esperada no se muestra. Ninguna regla en la configuración de **[!UICONTROL Entrega de páginas]** incluye `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

+++

### Práctica recomendada

Los usuarios pueden aterrizar en cualquier URL de una SPA y navegar a cualquier otra página, lo que dificulta la administración del recorrido del usuario. Especifique una regla de **[!UICONTROL Entrega de páginas]** que incluya la dirección URL base, de modo que la regla cubra todo el SPA. A continuación, no es necesario tener en cuenta todos los recorridos y rutas que un usuario puede seguir para llegar a una página en la que se ejecute una prueba A/B o una actividad de segmentación de experiencias (XT).

Por ejemplo, para resolver el problema del ejemplo anterior, especifique la dirección URL base en la configuración **[!UICONTROL Entrega de páginas]**.

![Cuadro de diálogo Entrega de páginas](/help/main/c-experiences/assets/conclusion.png)

Con esta regla, las acciones se aplican dondequiera que un visitante aterrice en la SPA y luego navegue hasta la página de inicio o la vista de productos.

Cada vez que se agrega una acción a una Vista en el VEC de SPA, un mensaje emergente recuerda al usuario que tenga en cuenta las reglas de **[!UICONTROL Entrega de páginas]**. El mensaje se muestra cuando se agrega la primera acción a una Vista, para cada nueva actividad, y ayuda a garantizar que todos los miembros de la organización aprendan a aplicar estas reglas correctamente.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
