---
keywords: segmentación;a4t;segmentación geográfica;geografía;precisión de segmentación geográfica;país;estado;ciudad;código postal;dma;operador de telefonía móvil;códigos de ciudad;códigos regionales;códigos de país;códigos de metro;scripts de perfil;scripts de perfil de segmentación geográfica;segmentación geográfica móvil
description: Aprenda a crear audiencias en [!DNL Adobe Target] para segmentar usuarios según su ubicación geográfica.
title: ¿Puedo segmentar visitantes según la ubicación?
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 21%
---
# Geografía {#geo}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a segmentar usuarios en una audiencia según su ubicación geográfica, la precisión con que se establece el targeting geográfico y cómo usar la información geográfica en scripts y tokens de perfil.

>[!ENDSHADEBOX]

Los parámetros de ubicación geográfica se dirigen a actividades y experiencias en función de la ubicación geográfica de los visitantes. Los visitantes pueden incluirse o excluirse según su país, estado/provincia, ciudad, código postal, latitud, longitud, DMA y operador de telefonía móvil. Estos datos se envían con cada solicitud [!DNL Target] y se basan en la dirección IP del visitante. Estos parámetros se seleccionan como cualquier otro valor de segmentación.

## Creación de una audiencia con segmentación geográfica {#create}

Cree la audiencia para incluir o excluir visitantes en función de desde dónde acceden a una actividad.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.

1. Asigne un nombre a la audiencia y añada una descripción opcional.

1. Arrastre y suelte **[!UICONTROL Geo]** en el panel del generador de audiencias.

1. Haga clic en **[!UICONTROL Seleccionar]** y, a continuación, elija una de estas opciones:

   * **[!UICONTROL País/Región]**
   * **[!UICONTROL Estado]**
   * **[!UICONTROL Ciudad]**
   * **[!UICONTROL Código postal]**
   * **[!UICONTROL Longitud]**
   * **[!UICONTROL Latitud]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL Operador de telefonía móvil]**

1. Especifique un operador y el valor adecuado.

1. (Opcional) Configure reglas adicionales para la audiencia.

1. Haga clic en **[!UICONTROL Finalizado]**.

La siguiente ilustración muestra una audiencia que segmenta usuarios que acceden a la actividad desde una latitud superior a 44° y una longitud inferior a 22°.

![imagen target_geo](assets/target_geo.png)

### Cómo se determina la información geográfica {#geo-determined}

La información geográfica de un visitante se determina a partir de la dirección IP de origen de una solicitud de ubicación [!DNL Target] (solicitud mbox). La resolución de IP a ubicación geográfica está lista para la primera llamada de una nueva sesión. Esto significa que si la dirección IP de un visitante cambia durante una sesión, la información geográfica sigue basándose en la dirección IP de la primera llamada.

Para **[!UICONTROL Operador de telefonía móvil]**, [!DNL Target] usa los datos de registro de la dirección IP (a quien pertenece el bloque de direcciones IP) para determinar el operador de telefonía móvil apropiado mediante [Códigos de país móviles (MCC) y Códigos de red móviles (MNC)](https://www.mcc-mnc.com).

## Precisión {#accuracy}

La precisión de la segmentación geográfica depende de varios factores:

* Las conexiones WiFi son más precisas que las redes móviles. Las conexiones de redes basadas en torres celulares pueden ser menos precisas que las conexiones cableadas o WiFi.
* Cuando un visitante está usando una conexión de datos móviles, la precisión de la búsqueda geográfica puede verse afectada por la ubicación, la relación de datos del proveedor con [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester) y otros factores.
* La dirección IP de un visitante puede asignarse a la ubicación del ISP del visitante, que puede no ser la misma que la ubicación real del visitante.

Algunos problemas de localización geográfica móvil se pueden resolver con la [API de geolocalización](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

En la tabla siguiente se muestra la precisión de la información geográfica basada en IP desde [DigitalEnvoy](https://www.digitalelement.com/solutions/) para conexiones a Internet cableadas o WiFi. La precisión global es de más del 99,9 por ciento a nivel de país y hasta el 97 por ciento a nivel de ciudad. La información de precisión no se aplica a redes basadas en torres celulares.

| País | Estado | Ciudad | Región |
|--- |--- |--- |--- |
| US | 99,99 % | 96 % | 94 % |
| Canadá | 99,99 % | 96 % | 94 % |
| Europa | 99,99 % |  |  |
| RU | 99,99 % |  | 87 % |
| Alemania | 99,99 % | 95 % | 93 % |
| Escandinavia | 99 % | Entre el 90 % y el 95 % | Alrededor de 85 % |
| España | 99,99 % | Alrededor del 90 % | Entre el 95 % y el 100 % |
| Asia | 99 % | Alrededor de 95 % | Entre el 90 % y el 95 % |
| Japón | 99,99 % | Alrededor de 95 % | Entre el 90 % y el 95 % |
| Australia | 99,99 % | 94 % | 91 % |

## Uso de información geográfica en scripts y tokens de perfil {#profile-scripts-tokens}

La información geográfica se puede usar en scripts de perfil, y los valores `profile.geolocation` se pueden usar directamente como tokens en ofertas, complementos y otros lugares.

| Valor | Script de perfil | Token |
| --- | --- | --- |
| País | `profile.geolocation.country` | `${profile.geolocation.country}` |
| Estado | `profile.geolocation.state` | `${profile.geolocation.state}` |
| Ciudad | `profile.geolocation.city` | `${profile.geolocation.city}` |
| Código postal | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| Nombre de dominio | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| Nombre de ISP | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| Velocidad de conexión | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| Operador de telefonía móvil | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| Latitud | | `${profile.geolocation.latitude}` |
| Longitud | | `${profile.geolocation.longitude}` |

Por ejemplo, una expresión de destino denominada &quot;De Norteamérica&quot; se puede escribir con el siguiente código:

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## Preguntas frecuentes sobre la segmentación geográfica {#faq}

Con frecuencia se plantean las siguientes preguntas sobre la segmentación geográfica.

+++ ¿Cómo se especifica la latitud y la longitud?

* El valor de latitud y longitud debe ser un valor numérico en grados.
* El valor de latitud y longitud puede tener una precisión máxima de cinco decimales.
* El valor de latitud debe situarse entre -90 y 90.
* El valor de longitud debe situarse entre -180 y 180.

+++

+++ ¿Cómo funciona la segmentación geográfica en los dispositivos móviles?

La mayoría de los usuarios de dispositivos móviles acceden al contenido a través de WiFi, lo que significa que la segmentación geográfica basada en IP de [!DNL Target] es tan precisa como en un equipo de escritorio. Es posible que las conexiones basadas en torre de celdas sean menos precisas porque la dirección IP del visitante se basa en la torre donde se está captando la señal. Algunos problemas de localización geográfica móvil se pueden resolver con la [API de geolocalización](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

+++

+++ ¿Cómo gestiona la función geográfica los visitantes de AOL?

Debido a la forma en que AOL proporciona su tráfico, [!DNL Target] solo puede dirigirlos a nivel de país. Por ejemplo, una campaña dirigida a Francia se dirige correctamente a los usuarios de AOL en Francia. Sin embargo, una campaña dirigida a París no tiene como objetivo exitoso a los usuarios de AOL en París. Para dirigirse específicamente a usuarios de AOL, establezca el campo de región en &quot;aol&quot;. Por ejemplo, los usuarios de AOL de EE. UU. se pueden segmentar especificando dos condiciones de segmentación: un país que coincida exactamente con &quot;united states&quot; (Estados Unidos) y una región que coincida exactamente con &quot;aol&quot;.

+++

+++ ¿Qué granularidad de ubicación ofrece la segmentación geográfica?

* País: global
* Estado/provincia/región: global
* Ciudad: global
* Código postal: EE. UU., Alemania, Canadá
* DMA/ITV (Reino Unido): EE. UU., Reino Unido
* Operador de telefonía móvil - global

+++

+++ ¿Cómo se pueden probar las actividades si el visitante proviene de una ubicación diferente?

* **at.js 1.*x***: reemplace la dirección IP por una dirección IP de una ubicación diferente mediante el parámetro de dirección URL `mboxOverride.browserIp`. Por ejemplo, si una empresa está en el Reino Unido, pero su campaña global está dirigida a visitantes de Auckland, Nueva Zelanda, use este estilo de dirección URL, suponiendo que `60.234.0.39` sea una dirección IP de Auckland:

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  Borre las cookies antes de probar la actividad.

  >[!NOTE]
  >
  >`mboxOverride.browserIp` solo es compatible con at.js 1.*x*. Esta funcionalidad no se admite en at.js 2.*x*.

* **at.js 2.*x***: para anular la dirección IP con at.js 2.*x*, instale una extensión/complemento para explorador (como X-Forwarded-For Header para Chrome o Firefox). Esta extensión pasa el encabezado x-forwarded-for en las solicitudes de página.

+++

+++ ¿Cómo se asignan los territorios, como Puerto Rico y Hong Kong, a la estructura de targeting geográfico?

Puerto Rico, Hong Kong y otros territorios se tratan como valores de “País” independientes.

+++

+++ ¿[!DNL Target] captura (y almacena) información como el código postal cuando la actividad está segmentada con capacidades de segmentación por ubicación geográfica?

No, [!DNL Target] utiliza datos geográficos solo durante la sesión, por lo que los datos se descartan.

+++

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
