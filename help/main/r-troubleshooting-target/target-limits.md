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
source-git-commit: d0d868ba40d84043a1ca27146e363cc9c2675baf
workflow-type: tm+mt
source-wordcount: '1814'
ht-degree: 28%
---

# Límites {#target-limits}

>[!BEGINSHADEBOX]

**En esta página:** Busque los límites de caracteres y de otro tipo (tamaño de oferta, audiencias, perfiles, valores, parámetros, etc.) que afectan a las actividades y otros elementos de [!DNL Adobe Target], agrupados por área.

>[!ENDSHADEBOX]

Conocer los límites de [!DNL Adobe Target] le ayuda a diseñar actividades, audiencias e implementaciones que funcionan según lo esperado. En las tablas, la columna **Type** muestra si un límite es estricto o recomendado.

>[!NOTE]
>
>Los límites enumerados en esta página son límites duros a menos que se especifiquen como recomendados.
>
>Cuando se aproxima o se supera un límite recomendado, el rendimiento puede ralentizarse. Si la interfaz tarda tiempo en cargarse también puede ser debido a una actividad muy compleja, como por ejemplo muchos públicos, objetivos y experiencias en la misma actividad.
>
>Revise las actividades de alta complejidad con la asesoría de [!DNL Adobe] y pruébelas en un entorno limitado antes de lanzarlas a producción.

## Actividades y experiencias

| Elemento | Límite | Tipo | Detalles |
|---|---|---|---|
| Nombres de actividades | 250 caracteres | Mensajes devueltos no válidos | |
| Actividades activas por cuenta | 10,000 | Recomendado | |
| Actividades guardadas (y no finalizadas) activas por cuenta | 10,000 | Recomendado | |
| Nombres de experiencias | 50 caracteres | Mensajes devueltos no válidos | |
| Experiencias por actividad de **[!UICONTROL Segmentación de experiencias]** (XT), **[!UICONTROL Prueba A/B]**, **[!UICONTROL Prueba multivariable]** (MVT) y **[!UICONTROL Segmentación automática]** | 2,000 | Mensajes devueltos no válidos | |
| Experiencias por actividad de Automated Personalization (AP) | 30,000 | Mensajes devueltos no válidos | |
| Modificaciones por experiencia | 50 | Mensajes devueltos no válidos | Se aplica a cualquier actividad. |
| Métricas de éxito por actividad | 200 | Mensajes devueltos no válidos | |

## Audiencias, direccionamiento y sistema de informes

| Elemento | Límite | Tipo | Detalles |
|---|---|---|---|
| Nombres de público | 255 caracteres | Mensajes devueltos no válidos | |
| Audiencias reutilizables por cuenta | 20,000 | Recomendado | |
| Audiencias por mbox, métrica o experiencia | 50 | Mensajes devueltos no válidos | |
| Informes de audiencias/segmentos por actividad | 50 | Mensajes devueltos no válidos | |
| Valores de condición de destino | 1,000 | Recomendado | El número de valores separados por líneas en el área de texto de destino como, por ejemplo, introducir 1000 códigos postales en un destino de código postal. |

### Reglas de segmentación {#targeting-rules}

| Elemento | Límite | Tipo |
|---|---|---|
| Caracteres por valor de regla de segmentación | 2,500 | Recomendado |
| Valores únicos por audiencia en reglas de segmentación | 50,000 | Recomendado |
| Valores únicos de reglas de segmentación por actividad | 100,000 | Recomendado |

## Mboxes y parámetros

| Elemento | Límite | Tipo |
|---|---|---|
| Nombres de perfiles In-mbox | 128 caracteres | Mensajes devueltos no válidos |
| Direcciones URL de peticiones de mbox | 2,083 caracteres | Mensajes devueltos no válidos |
| Parámetro mbox3rdPartyId | 256 caracteres | Mensajes devueltos no válidos |

### nombres de mbox {#mbox-names}

El límite de nombres de mbox es de 250 caracteres (límite estricto).

Para integraciones de [!DNL Delivery API] (at.js 2.*x*), Batch mbox V2 y [!DNL Adobe Experience Platform Web SDK] (alloy.js), los nombres de mbox *can* contienen caracteres alfanuméricos (A-Z, a-z, 0-9) y cualquiera de los siguientes caracteres:

```
- , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
```

Para las integraciones de at.js 1.*x*, los nombres de mbox *no pueden* contener ninguno de los siguientes caracteres:

```
' " %22 %27 < > %3C %3E 
```

### Valor de atributo de perfil In-mbox {#in-mbox}

El límite de los valores de atributos de perfil en mbox es de 256 caracteres (límite estricto).

Los valores con más de 256 caracteres se truncan al usar at.js 1.*x*. Al usar at.js 2.*x* o [!DNL Adobe Experience Platform Web SDK], el envío de valores con más de 256 caracteres devuelve un mensaje de error. Los valores no se truncan automáticamente.

### Parámetros de mbox {#mbox-parameters}

Los límites siguientes se aplican a los parámetros de mbox (límites duros).

+++ Para llamadas de mbox estándar

| Tipo de parámetro | Límite |
|---|---|
| Parámetros de mbox | 500 por mbox |
| Parámetros de perfil | 500 por mbox |
| Otros parámetros (URL, URL de referencia, etc.) | 50 por mbox para cada otro tipo de parámetro |

Estos límites se aplican a menos que la solicitud se acorte debido a limitaciones del navegador.

+++

+++ Para la API de envío por lotes

Para la API de envío por lotes, se aplican los límites siguientes:

| Solicitud | Límite |
|---|---|
| API de envío por lotes | 50 mboxes por solicitud de lote |
| API de envío por lotes en Mobile Services SDK | 50 parámetros de mbox, 50 parámetros de perfil y 50 para cada tipo de parámetro |

Los límites de Mobile Services SDK son limitaciones de la propia API, por lo que no es posible enviar una solicitud que contenga más de estos números. Si una solicitud supera estos límites, la API devuelve el siguiente mensaje de error:

&quot;El número de mboxParameters no puede superar los 50.&quot;
+++

+++ Para los extremos de **Batch mbox v2** y **Delivery API**

Los límites siguientes se han establecido para los extremos de **Batch mbox v2** y **Delivery API** (los límites son idénticos para ambos):

| Parámetro | Límite |
|---|---|
| Parámetros de mbox | 100 |
| Nombre del parámetro de mbox | Longitud máxima de 128 |
| Valor del parámetro de mbox | No puede ser nulo. Límite de 5000. |
| Parámetros de perfil | 50 |
| Nombre del parámetro del perfil | Longitud máxima de 128 |
| Valor del parámetro de perfil | No puede ser nulo. Longitud máxima de 256. |

+++

### sessionID

El identificador de sesión puede ser cualquier cadena imprimible, excepto un espacio, un signo de interrogación ( ? ), llaves ( { } ) o una barra diagonal ( / ). La longitud debe estar entre 1 y 128 caracteres.

## Entrega de contenido y llamadas API

### Llamadas a API de Target

El límite es de 50 llamadas por minuto para las API de administración, creación de informes y actualización de perfiles en lote (límite estricto). Este límite no se aplica a las API de entrega y actualización de perfil único.

Si realiza más de 50 llamadas de API por minuto, [!DNL Target] devuelve el mensaje de error Estado HTTP 503.

### Entrega de contenido {#content-delivery}

| Elemento | Límite | Tipo |
|---|---|---|
| [!DNL Target] solicitudes de entrega de contenido simultáneas por sesión de usuario | 100 | Mensajes devueltos no válidos |
| mboxes por [!DNL Target] solicitud de mbox de lote de entrega de contenido | 50 | Mensajes devueltos no válidos |
| Tamaño del cuerpo de HTTP POST para [!DNL Target] solicitudes de entrega de contenido | 60 MB | Mensajes devueltos no válidos |
| Notificaciones por [!DNL Target] solicitud de lote de envíos | 50 | Recomendado |

#### Solicitudes simultáneas

Si se envían más de 100 solicitudes de entrega de contenido de [!DNL Target] simultáneas para una sesión determinada, se bloquearán todas las solicitudes posteriores para esa sesión de usuario. Dos o más solicitudes se consideran concurrentes si todas se envían al servidor de [!DNL Target] antes de recibir la respuesta de cualquiera de ellas. [!DNL Target] procesa las solicitudes concurrentes de la misma sesión de forma secuencial.

El comportamiento del error depende de la integración:

| Integración | Comportamiento del error |
|---|---|
| API de entrega y Mbox por lotes v2 | Código de error: HTTP 420 Too Many Requests<br>Mensaje de error: &quot;Demasiadas solicitudes con el mismo ID de sesión&quot; |
| API de mbox heredada | Contenido predeterminado con el comentario “Demasiadas solicitudes con el mismo ID de sesión” |
| at.js | Contenido predeterminado mostrado |

#### Solicitudes mbox por lotes

Si se superan los 50 mboxes por [!DNL Target], la solicitud de mbox de lote de entrega de contenido generará un código de error de respuesta `HTTP 400` con el mensaje de error `size must be between 0 and 50`.

Las solicitudes mbox por lotes se procesan secuencialmente, lo que aumenta el tiempo de respuesta general con cada iteración. Cuantos más mboxes haya en la solicitud de lote, más latencia de respuesta se puede esperar y, por lo tanto, mayor potencial de tiempos de espera. Si el procesamiento de experiencias está bloqueado en estas solicitudes por lotes de alta latencia, la latencia podría provocar una experiencia del usuario degradada a medida que los usuarios esperan a que se procesen las experiencias.

#### Solicitar tamaño de cuerpo

Si se superan los 60 MB en el tamaño del cuerpo de POST HTTP de una solicitud de entrega de contenido de [!DNL Target], se generará un código de error de respuesta `HTTP 413 Request Entity Too Large`.

#### Notificaciones por lotes

Si se superan las 50 notificaciones por cada [!DNL Target] solicitud de lote de envíos, probablemente se produzca un aumento de la latencia de respuesta y los tiempos de espera.

Las solicitudes de notificación por lotes se procesan secuencialmente, lo que aumenta el tiempo de respuesta general con cada iteración. Cuantas más notificaciones haya en la solicitud de lote, más latencia de respuesta se puede esperar y, por lo tanto, mayor potencial de tiempos de espera. Algunos clientes pueden aceptar cierta latencia adicional en las solicitudes de notificación por lotes, pero tenga en cuenta que los tiempos de espera y los reintentos posteriores podrían causar una latencia aún mayor.

## Ofertas

| Elemento | Límite | Tipo | Detalles |
|---|---|---|---|
| Nombres de ofertas | 250 caracteres | Mensajes devueltos no válidos | |
| Número de ofertas | 150.000 ofertas totales | Mensajes devueltos no válidos | Los errores de sincronización de actividad se producen si se supera el límite de 150 000 ofertas. |

### Tamaño de oferta {#offer-size}

Los límites de tamaño siguientes se aplican a las ofertas (límites duros):

* 1024 kB para ofertas HTML.
* 1024 KB (para cada experiencia) para ofertas visuales desde la interfaz de usuario.
* 1024 kB de la API.

Si usa un mbox global, el límite es para todo el conjunto de contenidos devueltos de la página. La limitación del tamaño de la oferta mejora los tiempos de carga de la página. Si se supera el límite, aparece un mensaje como este:

El contenido de la experiencia es demasiado grande para su entrega. Modifique la experiencia para afectar a menos código de página.

## Perfiles y scripts

| Elemento | Límite | Tipo | Detalles |
|---|---|---|---|
| Scripts de perfil activos (los que están habilitados) | 300 | Recomendado | |
| Total de scripts de perfil por cuenta | 2,000 | Recomendado | |
| Cuadro de entrada de perfil de script en la IU de [!DNL Target] | 2,000 caracteres | Recomendado | El límite depende del tamaño de la cadena codificada, que puede ser mucho más larga que la cadena sin procesar. Si la cadena es demasiado grande, se produce un error antes de que llegue a [!DNL Adobe Target]. |
| Nombres de perfiles de secuencia | 50 caracteres | Mensajes devueltos no válidos | |
| Valores de perfil de secuencia de comandos | 2.048 caracteres | Mensajes devueltos no válidos | Consulte la siguiente sección. |

Los scripts de perfil pueden ejecutar un número limitado de instrucciones. Para obtener más información sobre cómo limitar la complejidad del script de perfil, consulte [Prácticas recomendadas](/help/main/c-target/c-visitor-profile/profile-parameters.md#best).

### Valores de perfil de secuencia de comandos

Por motivos de rendimiento, se recomienda un valor de retorno que no tenga más de 256 caracteres.

* Para un valor de retorno de cadena, si el tamaño del valor devuelto supera los 2048 caracteres, el sistema desactiva la secuencia de comandos.
* Para un valor de devolución de matriz, si el tamaño de los valores concatenados de la matriz supera los 2048 caracteres, el sistema desactiva la secuencia de comandos.

## Recommendations

| Elemento | Límite | Tipo | Detalles |
|---|---|---|---|
| Parámetro categoryId | 256 caracteres | Mensajes devueltos no válidos | |
| Parámetro orderId | 120 caracteres | Recomendado | |
| Parámetro orderTotal | 120 caracteres | Recomendado | |
| Parámetro productPurchasedId | 50 caracteres por valor separado por coma y 250 caracteres en total | Mensajes devueltos no válidos | El sistema trunca los valores individuales de más de 50 caracteres. Las longitudes totales de más de 250 caracteres provocan un error 400. |

### Número de entidades

| Elemento | Límite | Tipo | Detalles |
|---|---|---|---|
| Entidades a las que se hace referencia en un diseño, tanto codificadas como mediante bucles | 99 | Máximo | |
| Tamaño de catálogo para un mejor rendimiento | Menos de un millón de elementos por entorno y menos de diez millones de elementos en todos los entornos | Recomendado | |
| Tamaño del catálogo | Diez millones de elementos por entorno y 100 millones de elementos en todos los entornos | Máximo | Si tiene entre un millón y diez millones de elementos por entorno, el rendimiento de la interfaz de usuario de **[!UICONTROL Catalog Search]** se verá afectado. [!DNL Target Recommendations], sin embargo, sigue produciendo y formulando recomendaciones. |

### Atributos personalizados de entidad

El número máximo de atributos de entidad personalizados es 100. La longitud máxima depende del tipo de atributo y del idioma.

| Tipo de atributo | Límite |
|---|---|
| Valor único | 15.000 caracteres para idiomas con codificación UTF-8 de uno y dos bytes, como inglés y otros alfabetos latinos<br>10.000 caracteres para idiomas con codificación UTF-8 de tres bytes, como chino, japonés y coreano |
| De varios valores | 500 valores, con 100 caracteres por valor |

El número total de caracteres en todos los valores de un atributo de varios valores debe cumplir los límites de la longitud máxima de atributos personalizados de entidad de un solo valor.

### entity.id

| Implementación | Límite |
|---|---|
| Implementaciones que requieren capturar información de compra | 50 caracteres |
| Implementaciones que solo requieren algoritmos basados en vistas | 1,000 caracteres |

Se impone el límite de 50 caracteres porque el parámetro de mbox `productPurchasedId` captura entity.ids, lo que limita el recuento de caracteres a 50.

Los algoritmos basados en vistas incluyen vista/vista, más visto, recientemente visto, etc.

### Excludedids {#excludedid}

El límite es de 5 KB para solicitudes POST y 2083 caracteres menos la longitud de la URL para solicitudes GET.

Para las solicitudes GET, aunque el límite del back-end es 5 KB, Microsoft Internet Explorer limita la dirección URL a 2083 caracteres, por lo que el límite realista es de 2083 caracteres menos la longitud actual de la dirección URL.

## Atributos y propiedades del cliente

| Elemento | Límite | Tipo | Detalles |
|---|---|---|---|
| Nombres de atributos del cliente | 250 caracteres | Mensajes devueltos no válidos | A través de fuentes o API. |
| ID de alias de atributo de cliente | 50 caracteres | Mensajes devueltos no válidos | |
| Tamaño máximo de archivo para cada carga de atributos del cliente mediante el método HTTP | 100 MB | Mensajes devueltos no válidos | |
| Tamaño máximo de archivo para cada carga de atributos del cliente mediante el método FTP | 4 GB | Mensajes devueltos no válidos | |
| Atributos del cliente con permiso para suscribirse | 5 para [!DNL Target Standard] y 200 para [!DNL Target Premium] | Mensajes devueltos no válidos | |
| Propiedades | 5,000 | Recomendado | |

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
