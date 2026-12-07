---
keywords: segmentación;móvil;segmentar por móvil;deviceatlas;iPhone;modelos de iPhone;device atlas;anchuradepantalla;anchura de pantalla;altura de pantalla;tipo de dispositivo;alturadepantalla;teléfono;tablet;modelo de dispositivo
description: Aprenda a crear audiencias en [!DNL Adobe Target] para segmentar dispositivos móviles.
title: ¿Puedo segmentar visitantes según las opciones de dispositivos móviles?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 23%
---
# Móvil {#mobile}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a segmentar dispositivos móviles en una audiencia, cómo funciona la segmentación móvil y qué debe tener en cuenta al segmentar dispositivos específicos.

>[!ENDSHADEBOX]

La categoría [!UICONTROL Móvil] del generador de audiencias se dirige a dispositivos móviles en función de parámetros como dispositivo móvil, tipo de dispositivo, proveedor de dispositivo, dimensiones de pantalla y mucho más.

Por ejemplo, para mostrar contenido distinto a los usuarios que visitan una página con un teléfono y a los usuarios que visitan con un equipo, selecciona la audiencia de **[!UICONTROL Móvil]** y, a continuación, selecciona la opción **[!UICONTROL Es un teléfono móvil]**. A continuación, se pueden añadir detalles específicos importantes para la actividad, como el tipo de teléfono y el tamaño de la pantalla (en píxeles).

## Creación de una audiencia dirigida a dispositivos móviles {#create}

Cree la audiencia para mostrar contenido diferente a los visitantes en función del dispositivo que utilicen.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.

1. Asigne un nombre a la audiencia y añada una descripción opcional.

1. Arrastre y suelte **[!UICONTROL Mobile]** en el panel del generador de audiencias.

1. Haga clic en **[!UICONTROL Select]** y, a continuación, seleccione una de las siguientes opciones. Se puede elegir más de una propiedad de dispositivo móvil y las selecciones múltiples se unen con un operador OR.

   * Nombre de marketing del dispositivo
   * Modelo de dispositivo
   * Proveedor de dispositivo
   * Es dispositivo móvil
   * Es un teléfono móvil
   * Es una tableta
   * Sistema operativo
   * Altura de la pantalla (px)
   * Anchura de la pantalla (px)

   >[!NOTE]
   >
   >La segmentación por operador de dispositivo móvil está disponible en [Configuración geográfica](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo).

1. (Opcional) Configure reglas adicionales para la audiencia.

1. Haga clic en **[!UICONTROL Finalizado]**.

La siguiente ilustración muestra una audiencia segmentada para visitantes que utilizan dispositivos fabricados por Google que son dispositivos móviles.

![Segmentar dispositivos móviles](assets/target_mobile.png)

## Funcionamiento de la segmentación móvil {#how-it-works}

El destino para móviles se ofrece a través de [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester), un servicio de DotMobi. DeviceAtlas es una completa base de datos de dispositivos móviles creada a partir de datos compilados de numerosas fuentes, entre las que se incluyen fabricantes y operadores de red. Estos datos se verifican, se hacen referencias cruzadas y se validan para crear una base de datos de dispositivos móviles grande y precisa.

La detección de dispositivos se efectúa analizando las cadenas User-Agent. Algunos fabricantes de dispositivos, como Apple, proporcionan poca información en las UA para deshabilitar esta funcionalidad. Por ejemplo, los dispositivos Apple no comparten tokens específicos de modelos de dispositivos en el UA. Como resultado, no es posible detectar modelos de iPhone (como iPhone 12 Pro, iPhone 12 y iPhone 11 Pro Max) mediante un método simple basado en palabras clave.

### Parámetros recopilados para dispositivos Apple {#apple-parameters}

Para detectar iPhone y otros dispositivos Apple con precisión, [!DNL Target] recopila datos adicionales mediante los siguientes parámetros:

| Parámetro | Tipo | Descripción |
|--- |--- |--- |
| devicePixelRatio | Cadena | Proporción entre píxeles físicos y píxeles independientes del dispositivo (dips) en el navegador. Por ejemplo, &quot;1,5&quot; o &quot;2&quot; |
| screenOrientation | Cadena | El dispositivo y el motor JavaScript del navegador admiten la orientación del dispositivo. Puede ser horizontal o vertical. |
| webGLRenderer | Cadena | Procesador del controlador de gráficos del navegador. |

>[!NOTE]
>
>Los clientes que utilicen Mobile SDK no tienen que hacer nada para aplicar esta funcionalidad. Los clientes que utilizan at.js deben [actualizar a la versión 1.5.0 de at.js](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=es){target=_blank} (o posterior).

Los clientes que utilicen una integración personalizada (sin usar at.js o el SDK móvil) pueden recopilar estos parámetros ellos mismos y pasarlos como parámetros de mbox.

## Consideraciones {#considerations}

Tenga en cuenta la siguiente información al segmentar dispositivos móviles.

### Dispositivos de destino que ejecuten iOS 12.2 o posterior

Debido a los nuevos cambios introducidos en iOS 12.2, la creación de una audiencia con reglas definidas por **[!UICONTROL Nombre de marketing de dispositivo]** y **[!UICONTROL Modelo de dispositivo]** que especifique modelos de iPhone se ve afectada. [!DNL Target] ya no puede segmentar usuarios que tengan iPhone con iOS 12.2 (o posterior) instalado. Sin embargo, si estos usuarios no tienen iOS 12.2 (o posterior), la segmentación del modelo iPhone seguirá funcionando correctamente.

La actualización de iOS 12.2 (o posterior) no afecta a la identificación de los modelos siguientes, ya que estos modelos no son compatibles con la actualización a iOS 12.2: iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, iPad/Pantalla Retina, iPad Retina (4ª generación), iPod Touch 4 y iPod Touch 5.

### Segmentación de dispositivos que ejecuten Safari 14.0.2 (o posterior)

Cuando se usan reglas móviles para dispositivos de destino que ejecutan Safari versión 14.0.2 (o posterior) en macOS, debido a un problema conocido que implica a los agentes de usuario de Apple y DeviceAtlas, [!DNL Target] identifica incorrectamente Safari en dispositivos Mac y iPad. Este problema se abordará en el futuro.

### Scripts personalizados que sobrescriben el agente de usuario {#custom-scripts-overwrite-user-agent}

La segmentación de dispositivos móviles se basa en la cadena del agente de usuario, por lo que cualquier script personalizado de la página que modifique `navigator.userAgent` antes de que [!DNL Target] lo lea puede provocar un error en la segmentación de dispositivos.

Si un sitio web tiene un script personalizado que escucha todos los eventos en lugar del evento específico que necesita, el script podría interceptar accidentalmente un evento [!DNL Web SDK] y sobrescribir `navigator.userAgent`. Como resultado, [!DNL Target] recibe información incorrecta del dispositivo en lugar del dispositivo real del visitante y no se entrega la experiencia esperada.

Si la segmentación de dispositivos móviles no se comporta como se espera, compruebe si algún script personalizado o agente de escucha de eventos de la página modifica `navigator.userAgent` y aplique el ámbito a esos agentes de escucha lo más estrictamente posible para que no intercepten [!DNL Target] o eventos de Web SDK de forma involuntaria.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
