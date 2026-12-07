---
keywords: páginas de sitio;páginas de sitio de destino;segmentación;página actual;página actual de destino;página anterior;página anterior de destino;página de destino;página de destino de destino;encabezado http
description: Obtenga información sobre cómo segmentar visitantes mediante [!DNL Adobe Target] que se encuentren en una página específica del sitio.
title: ¿Puedo segmentar visitantes según las páginas del sitio?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '967'
ht-degree: 9%
---
# Páginas del sitio {#site-pages}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a segmentar visitantes en una audiencia según la página que vean, la página de la que provengan, la página en la que aterrizaron o el encabezado HTTP de la solicitud.

>[!ENDSHADEBOX]

La categoría [!UICONTROL Páginas del sitio] del generador de audiencias se dirige a los visitantes que utilizan [!DNL Adobe Target] y que acceden a una página específica de un sitio.

## Crear una audiencia dirigida a páginas de sitio {#create}

Cree la audiencia para segmentar visitantes en función de las páginas que visiten o de la información del encabezado HTTP de su solicitud.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.

1. Asigne un nombre a la audiencia y añada una descripción opcional.

1. Arrastre y suelte **[!UICONTROL Páginas de sitio]** en el panel Generador de audiencias.

   ![Público de páginas del sitio](assets/target_site_pages.png)

1. Haga clic en la lista desplegable **[!UICONTROL Select]**, seleccione una de las opciones descritas en [Opciones de página del sitio](#site-page-options) y, a continuación, configure la regla como desee.

   Las opciones y los evaluadores disponibles en las siguientes listas desplegables de la regla varían según la opción seleccionada. La siguiente ilustración muestra las opciones disponibles si se elige **[!UICONTROL Página actual]**:

   ![Página actual](assets/current-page.png)

1. (Opcional) Configure reglas adicionales para la audiencia.

1. Haga clic en **[!UICONTROL Finalizado]**.

## Opciones de página del sitio {#site-page-options}

Las siguientes opciones están disponibles en la lista desplegable inicial cuando se elige **[!UICONTROL Select]**.

| Opción | Objetivos | Opciones en la segunda lista desplegable |
| --- | --- | --- |
| **[!UICONTROL Página actual]** | La página que está viendo el usuario. | **[!UICONTROL URL]**, **[!UICONTROL Dominio]**, **[!UICONTROL Consulta]**, **[!UICONTROL Subdominio]**, **[!UICONTROL Dominio de nivel superior]**, **[!UICONTROL Ruta]**, **[!UICONTROL Fragmento de almohadilla (#)]** |
| **[!UICONTROL Página anterior]** | La página que el usuario estaba viendo antes de hacer clic para acceder a la página actual. | **[!UICONTROL URL]**, **[!UICONTROL Dominio]**, **[!UICONTROL Consulta]**, **[!UICONTROL Subdominio]**, **[!UICONTROL Dominio de nivel superior]**, **[!UICONTROL Ruta]** |
| **[!UICONTROL Página de aterrizaje]** | Primera página que ve el visitante al acceder al sitio. | **[!UICONTROL URL]**, **[!UICONTROL Dominio]**, **[!UICONTROL Consulta]**, **[!UICONTROL Subdominio]**, **[!UICONTROL Dominio de nivel superior]**, **[!UICONTROL Ruta]**, **[!UICONTROL Fragmento de almohadilla (#)]** |
| **[!UICONTROL Encabezado HTTP]** | La información en el encabezado HTTP de la solicitud [!DNL Target]. | Los encabezados HTTP enumerados en [Encabezado HTTP](#http-header) |

Para obtener más información sobre cómo evalúa [!DNL Target] las direcciones URL, consulte [Preguntas frecuentes sobre objetivos y audiencias](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).

### Página anterior {#previous-page}

El usuario debe hacer clic desde la página anterior hasta la página actual para que se realice el seguimiento de la página. La página anterior no se rastrea si el usuario escribe una nueva dirección URL en el explorador. El contenido real de esta página depende del diseño del sitio. Por ejemplo, si la página actual muestra información sobre un producto específico, la página anterior podría ser una página de categoría en la que el visitante selecciona el elemento específico (por ejemplo, una página que muestra varias cámaras de un tipo determinado), o podría ser la página de inicio que lleva a la página final.

### Página de destino {#landing-page}

La página de aterrizaje es la primera página que ve el visitante al acceder al sitio. Por ejemplo, si el visitante hace clic en un vínculo de Google que le lleva a la página de categorías, entonces la página de categorías es la página de aterrizaje. Si el vínculo lleva a la página principal, esta será la página de aterrizaje. La página de aterrizaje es recordada por la sesión del visitante, por lo que la segmentación más profunda en el sitio se puede basar en la página de aterrizaje del visitante en esta sesión.

>[!NOTE]
>
>El objeto `landing.url` se restablece en un cambio de subdominio o sustitución directa de la dirección URL.

### Encabezado HTTP {#http-header}

Esta opción evalúa la información en el encabezado HTTP de la solicitud [!DNL Target]. Por ejemplo, si el encabezado HTTP contiene información de idioma, una regla que contenga la condición `Accept-Language: es` se dirigirá a los visitantes que accedan a la página en español.

+++ Encabezados HTTP disponibles

**[!UICONTROL Accept]**, **[!UICONTROL Accept-Charset]**, **[!UICONTROL Accept-Encoding]**, **[!UICONTROL Accept-Language]**, **[!UICONTROL Autorización]**, **[!UICONTROL Cache-Control]**, **[!UICONTROL Conexión]**, **[!UICONTROL Content-Length]**, **[!UICONTROL Content-MDS]**, **[!UICONTROL Content-Type]**, **[!UICONTROL Fecha]**, **[!UICONTROL Esperar]**, **[!UICONTROL De]**, **[!UICONTROL Host]**, **[!UICONTROL Si-Coincide]**, **[!UICONTROL Si-Modificado-Desde]**, **[!UICONTROL Si-Ninguno-Coincide]**, **[!UICONTROL Si-Intervalo]**, **[!UICONTROL Si-No Modificado-Desde]**, **[!UICONTROL Máx-Reenvíos]**, **[!UICONTROL Pragma]** **[!UICONTROL Autorización de proxy]**, **[!UICONTROL Intervalo]**, **[!UICONTROL Referente]**, **[!UICONTROL TE]**, **[!UICONTROL Actualización]**, **[!UICONTROL Agente de usuario]**, **[!UICONTROL Via]** y **[!UICONTROL Advertencia]**

+++

### Dominio y consulta {#domain-query}

Si se elige **[!UICONTROL Página actual]**, **[!UICONTROL Página anterior]** o **[!UICONTROL Página de aterrizaje]**, las opciones **[!UICONTROL Dominio]** y **[!UICONTROL Consulta]** están disponibles. Tenga en cuenta lo siguiente al elegir estas opciones:

* **Dominio:** el dominio completo de la página. Al especificar un dominio, se recomienda utilizar “contains” (contiene). Por ejemplo, &quot;Dominio igual a facebook.com&quot; no acepta `m.facebook.com` ni `www.facebook.com`. &quot;El dominio contiene facebook.com&quot; acepta cualquier variante de facebook.com.
* **Consulta:** El contenido de la dirección URL después del primer signo de interrogación (?).

  `foo.html?e0a72cb2a2c7`

### Parámetros de consulta definidos por el usuario y encabezados {#user-defined}

Las audiencias de páginas del sitio también se pueden crear con un &quot;parámetro de consulta definido por el usuario&quot; o un &quot;encabezado definido por el usuario&quot;. Utilice un:

* Parámetro de consulta si la regla seleccionada por el usuario es **[!UICONTROL Página actual]**, **[!UICONTROL Página de aterrizaje]** o **[!UICONTROL Página anterior]**
* Header si la regla seleccionada por el usuario es un encabezado HTTP

## Resolución de problemas {#ts}

* Para que las audiencias de página de aterrizaje funcionen correctamente, las solicitudes deben tener el parámetro `mboxReferrer` establecido (para la API de entrega, el parámetro `context.address.referringUrl`) que la biblioteca JavaScript de at.js toma de la página con el atributo `document.referrer`. Este atributo `HTMLDocument` devuelve el URI de la página desde la que el usuario ha navegado. El valor de este atributo es una cadena vacía cuando el usuario navega directamente a la página (no a través de un vínculo, sino, por ejemplo, a través de un marcador).

  Si este comportamiento no coincide con los requisitos, considere la posibilidad de realizar una de las siguientes acciones:

  * Pase [parámetros de mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=es){target=_blank} a [!DNL Target] para usarlos con fines de segmentación.
  * Use una [actividad de prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md) en lugar de una actividad de página de aterrizaje. Las actividades de prueba A/B no cambian de experiencia para el mismo visitante.
  * En su lugar, usa un [perfil del visitante](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md).

* Cuando se utilizan evaluadores &quot;comienza/termina con&quot; en cadenas que contienen comas, estas cadenas se evalúan como una matriz de valores, en la que se evalúa cada valor separado por una coma. Por ejemplo, el valor `Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7` de un encabezado cumple los requisitos para condiciones como:

  * empieza por zh,
  * empieza por en,
  * termina con 0,7,
  * termina con 0,8.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
