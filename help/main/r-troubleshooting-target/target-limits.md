---
keywords: límite de caracteres;parámetros de mbox;api de entrega por lotes;parámetros de perfil;límites;perfiles integrados;límite;máximo;restricción;carácter;práctica recomendada;id de pedido;total del pedido;id de terceros de mbox;categoría;id de categoría;solución de problemas
description: Vea una lista de límites de caracteres y otros límites que afectan a las actividades y otros elementos de [!DNL Adobe Target].
title: ¿Cuáles son los diversos límites de caracteres, tamaños y de otro tipo de [!DNL Adobe Target]?
feature: Troubleshooting
role: Admin, Developer
level: Intermediate
mini-toc-levels: 3
exl-id: b318ab16-1382-4f3a-8764-064adf384d6b
TQID: 'https://experienceleague.adobe.com/C9NXf7sgqNPwX-vH5VmU-GhJApj-tHzQcf7t7w-P8i4'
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
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 78675558699fbebbce7e203beabc4e97da6e2d0b
workflow-type: tm+mt
source-wordcount: '1772'
ht-degree: 73%
---
# Límites

Límites de caracteres y de otro tipo (tamaño de oferta, audiencias, perfiles, valores, parámetros, etc.) que afectan a las actividades y otros elementos de [!DNL Adobe Target].

>[!NOTE]
>
>Los límites listados a continuación deben considerarse límites “duros” a menos que se especifique como “recomendado”.
>
>Cuando se aproximan o se exceden los límites designados como “recomendados”, el rendimiento puede ralentizarse. Si la interfaz tarda tiempo en cargarse también puede ser debido a una actividad muy compleja, como por ejemplo muchos públicos, objetivos y experiencias en la misma actividad.
>
>Las actividades muy complejas se deben revisar con [!DNL Adobe] Consulting y deben probarse en un entorno limitado antes de su lanzamiento en producción.

## Actividades

### Nombres de actividades

* **Límite**: 250 caracteres.

### Número de actividades por cuenta

* **Límite recomendado**: 10 000 actividades activas.

* **Límite recomendado**: 10 000 acciones guardadas (y no finalizadas).

## Llamadas a API de Target

* **Límite**: 50 llamadas por minuto para las API de administración, creación de informes y actualización de perfiles en lote. Este límite no se aplica a las API de entrega y actualización de perfil único.

  Si realiza más de 50 llamadas de API por minuto, [!DNL Target] devuelve el mensaje de error Estado HTTP 503.

## Públicos

### Nombres de público

* **Límite**: 255 caracteres.

### Públicos, reutilizables por cuenta

* **Límite recomendado**: 20,000 públicos.

### Número de públicos por mbox, métrica o experiencia

* **Límite**: 50 públicos

## Parámetro categoryId

* **Límite**: 256 caracteres.

## Entrega de contenido {#content-delivery}

* **Límite**: 100 solicitudes de entrega de contenido de [!DNL Target] concurrentes por sesión de usuario.

  Si un cliente supera las 100 solicitudes de entrega de contenido de [!DNL Target] concurrentes durante una sesión determinada, se bloquearán todas las solicitudes posteriores durante esa sesión de usuario. Dos o más solicitudes se consideran concurrentes si todas se envían al servidor de [!DNL Target] antes de recibir la respuesta de cualquiera de ellas. [!DNL Target] procesa las solicitudes concurrentes de la misma sesión de forma secuencial.

  * **Comportamiento del error**:

    * API de entrega y Mbox por lotes v2:
      * Código de error: HTTP 420 Too Many Requests
      * Mensaje de error: “Demasiadas solicitudes con el mismo ID de sesión”

    * API de mbox heredada:
      * Contenido predeterminado con el comentario “Demasiadas solicitudes con el mismo ID de sesión”

    * at.js:
      * Contenido predeterminado mostrado

* **Límite**: 50 mboxes por [!DNL Target] solicitud de mbox de lote de entrega de contenido.

  Si se superan los 50 mboxes por [!DNL Target], la solicitud de mbox de lote de entrega de contenido generará un código de error de respuesta `HTTP 400` con el mensaje de error `size must be between 0 and 50`.

  Las solicitudes mbox por lotes se procesan secuencialmente, lo que aumenta el tiempo de respuesta general con cada iteración. Cuantos más mboxes haya en la solicitud de lote, más latencia de respuesta se puede esperar y, por lo tanto, más tiempo de espera se puede esperar. Si el procesamiento de experiencias está bloqueado en estas solicitudes por lotes de alta latencia, la latencia podría provocar una experiencia del usuario degradada a medida que los usuarios esperan a que se procesen las experiencias.

* **Límite**: tamaño del cuerpo de POST HTTP de 60 MB para [!DNL Target] solicitudes de entrega de contenido.

  Si se superan los 60 MB en el tamaño del cuerpo de POST HTTP de una solicitud de entrega de contenido de [!DNL Target], se generará un código de error de respuesta `HTTP 413 Request Entity Too Large`.

* **Límite recomendado**: 50 notificaciones por [!DNL Target] solicitud de lote de entrega.

  Si se superan las 50 notificaciones por cada [!DNL Target] solicitud de lote de envíos, probablemente se produzca un aumento de la latencia de respuesta y los tiempos de espera.

  Las solicitudes de notificación por lotes se procesan secuencialmente, lo que aumenta el tiempo de respuesta general con cada iteración. Cuantas más notificaciones haya en la solicitud de lote, mayor será la latencia de respuesta esperada y, por lo tanto, el potencial de tiempos de espera. Algunos clientes pueden aceptar cierta latencia adicional en las solicitudes de notificación por lotes, pero tenga en cuenta que los tiempos de espera y los reintentos posteriores podrían causar una latencia aún mayor.

## Atributos del cliente

### Nombres de atributos del cliente

* **Límite**: 250 caracteres mediante fuente o API.

### ID de alias de atributo de cliente

* **Límite** 50 caracteres.

### Atributos del cliente, carga

* **Tamaño de archivo máximo para cada carga con el método HTTP**: 100 MB.
* **Tamaño máximo de archivo para cada carga con el método FTP**: 4 GB
* **Número de atributos a los que puede suscribirse**: 5 para [!DNL Target Standard] y 200 para [!DNL Target Premium]

## Entidades

### Número de entidades

* El número máximo de entidades a las que se puede hacer referencia en un diseño, tanto codificadas como mediante bucles, es de 99.
* El límite recomendado para un mejor rendimiento es mantener el catálogo con menos de un millón de elementos por entorno y menos de diez millones de elementos en todos los entornos.
* El límite máximo es de diez millones de elementos por entorno y 100 millones de elementos en todos los entornos. Si tiene entre un millón y diez millones de elementos por entorno, el rendimiento de la interfaz de usuario de [!UICONTROL Catalog Search] se verá afectado. [!DNL Target Recommendations], sin embargo, sigue produciendo y formulando recomendaciones.

### Atributos personalizados de entidad

* **Atributos de entidad personalizados**: 100.

* **Límite de caracteres**: La longitud máxima de caracteres depende del idioma.

  * 15 000 caracteres (un solo valor, uno y dos bytes)
  * 500 valores, 100 caracteres por valor (varios valores)

  La longitud máxima de los atributos personalizados de entidad de un solo valor es de 15 000 caracteres (para lenguajes con codificación UTF-8 de uno y dos bytes, como inglés y otros alfabetos latinos) o 10 000 caracteres (para lenguajes con codificación UTF-8 de 3 bytes como chino, japonés y coreano).

  Los atributos personalizados de entidad de varios valores no pueden contener más de 500 valores. Cada valor individual está limitado a 100 caracteres. El número total de caracteres en todos los valores debe cumplir las limitaciones de la longitud máxima de atributos personalizados de entidad de un solo valor (véase arriba).

### entity.id

* **Límite para implementaciones que requieren capturar información de compra**: 50 caracteres.

  Este límite se impone porque el parámetro de mbox `productPurchasedId` captura entity.ids, lo que limita el recuento de caracteres a 50.

* **Límite para implementaciones que solo requieren algoritmos basados en vistas**: 1000 caracteres.

  Los algoritmos basados en vistas incluyen vista/vista, más visto, recientemente visto, etc.

## Excludedids {#excludedid}

* **Límite**: 5 KB para solicitudes POST. 2.083 caracteres menos la longitud de la URL para las solicitudes GET.

  Para las solicitudes GET, aunque el límite del back-end es 5 KB, debido al hecho de que Microsoft Internet Explorer limita la dirección URL a 2.083 caracteres, el límite realista es de 2.083 caracteres menos la longitud actual de la dirección URL.

## Experiencias

### Nombres de experiencias

* **Límite**: 50 caracteres.

### Experiencias por actividad

* **Límite**: 2000 experiencias por [!UICONTROL Segmentación de experiencias] (XT), [!UICONTROL Prueba A/B], [!UICONTROL Prueba multivariada] (MVT) y actividad de [!UICONTROL Segmentación automática].

  30 000 experiencias por actividad de Automated Personalization (AP).

### Modificaciones por experiencia

* **Límite**: 50 por experiencia en cualquier actividad

## mboxes regionales clásicos

### Valor de atributo de perfil In-mbox {#in-mbox}

* **Límite**: 256 caracteres.

  Los valores con más de 256 caracteres se truncan al usar at.js 1.*x*. Recibirá un mensaje de error al enviar valores con más de 256 caracteres al usar at.js 2.*x* o [!DNL Adobe Experience Platform Web SDK]. Los valores no se truncan automáticamente.

### Nombres de perfiles In-mbox

* **Límite**: 128 caracteres.

### nombres de mbox {#mbox-names}

* **Límite**: 250 caracteres.

  Para integraciones de [!DNL Delivery API] (at.js 2.*x*), Batch mbox V2 y [!DNL Adobe Experience Platform Web SDK] (alloy.js), los nombres de mbox *can* contienen caracteres alfanuméricos (A-Z, a-z, 0-9) y cualquiera de los siguientes caracteres:

  ```
  - , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
  ```

  Para las integraciones de at.js 1.*x*, los nombres de mbox *no pueden* contener ninguno de los siguientes caracteres:

  ```
  ' " %22 %27 < > %3C %3E 
  ```

### Parámetros de mbox {#mbox-parameters}

* **Límite**: Los límites siguientes se aplican a los parámetros de mbox:

  Para llamadas de mbox estándar:

  * Parámetros de mbox: 500 parámetros por mbox.
  * Parámetros de perfil: 500 parámetros de perfil por mbox.
  * Otros parámetros (URL, URL de referencia, etc.): 50 por mbox para cada tipo de parámetro.

  Estos límites se aplican a menos que la solicitud se acorte debido a limitaciones del navegador.

  Si utiliza la API de envíos por lotes, el límite es de 50 mboxes por solicitud de lote.

  Si utiliza la API de envío por lotes en Mobile Services SDK, el límite de 50 parámetros de mbox, 50 parámetros de perfil y 50 el resto de tipos de parámetros es una limitación de la propia API. No es posible enviar una solicitud que supere estos valores mediante la API de envío por lotes. Si una solicitud supera estos límites, la API devolverá el mensaje de error siguiente:

  &quot;El número de mboxParameters no puede superar los 50.&quot;

  Límites establecidos para extremos:

  **Lote de mbox v2**:

  * Parámetros de mbox 100
  * Longitud máxima del nombre del parámetro de mbox 128
  * El valor del parámetro de mbox no puede ser nulo
  * Valor del parámetro de mbox 5000
  * Parámetros de perfil: 50
  * Longitud máxima del nombre del parámetro de perfil 128
  * El valor del parámetro del perfil no puede ser nulo
  * Longitud máxima del valor del parámetro del perfil 256

  **Extremo de API de envíos**:

  * Parámetros de mbox 100
  * Longitud máxima del nombre del parámetro de mbox 128
  * El valor del parámetro de mbox no puede ser nulo
  * Valor del parámetro de mbox 5000
  * Parámetros de perfil: 50
  * Longitud máxima del nombre del parámetro de perfil 128
  * El valor del parámetro del perfil no puede ser nulo
  * Longitud máxima del valor del parámetro del perfil 256

### Direcciones URL de peticiones de mbox

* **Límite**: 2.083 caracteres.

  Este límite se debe a las restricciones de longitud de URL de Microsoft Internet Explorer.

### Parámetro mbox3rdPartyId

* **Límite**: 256 caracteres.

## Ofertas

### Nombres de ofertas

* **Límite**: 250 caracteres.

### Número de ofertas

* **Límite**: 150 000 ofertas totales.

  Los errores de sincronización de actividad se producen si se supera el límite de 150 000 ofertas.

### Tamaño de oferta {#offer-size}

A continuación se describen los límites de tamaño que se aplican a las ofertas:

* 1024 kB para ofertas HTML.
* 1024 KB (para cada experiencia) para ofertas visuales desde la interfaz de usuario.
* 1024 kB de la API.

  Si usa un mbox global, el límite es para todo el conjunto de contenidos devueltos de la página. La limitación del tamaño de la oferta mejora los tiempos de carga de la página. Si se supera el límite, aparece un mensaje como este:

  El contenido de la experiencia es demasiado grande para su entrega. Modifique la experiencia para afectar a menos código de página.

## Parámetro orderId

* **Límite recomendado**: 120 caracteres.

## Parámetro orderTotal

* **Límite recomendado**: 120 caracteres.

## Parámetro productPurchasedId

* **Límite**: 50 caracteres por valor separado por coma y 250 caracteres en total. El sistema trunca los valores individuales de más de 50 caracteres. Las longitudes totales de más de 250 caracteres provocan un error 400.

## Scripts de perfil

* **Límite recomendado de scripts de perfil activos (los que están habilitados)**: 300

* **Límite recomendado de total de scripts de perfil por cuenta**: 2000

* **Recomendaciones de limitación de la complejidad de los scripts de perfiles**: Los scripts de perfiles pueden ejecutar un número limitado de instrucciones. Para obtener más información, consulte las [Prácticas recomendadas](/help/main/c-target/c-visitor-profile/profile-parameters.md#best) en *Atributos de perfil*.

## Propiedades

* **Límite recomendado**: 5000 propiedades.

## Informes de públicos o segmentos

* **Límite**: 50 públicos/segmentos por actividad.

## sessionID

El identificador de sesión puede ser cualquier cadena imprimible, excepto un espacio, un signo de interrogación ( ? ), llaves ( { } ) o una barra diagonal ( / ). Debe tener entre 1 y 128 caracteres de longitud.

## Cuadro de entrada de perfil de script en la IU de [!DNL Target]

* **Límite recomendado**: 2000 caracteres.

  Depende del tamaño de la cadena codificada, que puede ser mucho mayor que la cadena sin procesar. Si la cadena es demasiado grande, se produce un error antes de que llegue a [!DNL Adobe Target].

## Perfiles de scripts de comandos

### Nombres de perfiles de secuencia

* **Límite**: 50 caracteres.

### Valores de perfil de secuencia de comandos

* **Límite**: 2.048 caracteres.

  Por motivos de rendimiento, recomendamos un valor de retorno que no tenga más de 256 caracteres.

  Para un valor de retorno de cadena, si el tamaño del valor devuelto supera los 2048 caracteres, el sistema desactiva la secuencia de comandos.

  Para un valor de devolución de matriz, si el tamaño de los valores concatenados de la matriz supera los 2048 caracteres, el sistema desactiva la secuencia de comandos.

## Métricas de éxito

* **Límite**: 200 por actividad.

## Segmentación

### Condiciones de segmentación

* **Límite recomendado**: 1000 valores.

  Esto hace referencia al número de valores separados por líneas en el área de texto de determinación de objetivos. Por ejemplo, si se escriben 1000 códigos postales en un solo objetivo de código postal.

### Reglas de segmentación {#targeting-rules}

* **Límite recomendado**: 2500 caracteres por valor de regla de direccionamiento.
* **Límite recomendado**: 50 000 valores únicos por audiencia en reglas de segmentación.
* **Límite recomendado**: 100 000 valores únicos de reglas de segmentación por actividad.

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
