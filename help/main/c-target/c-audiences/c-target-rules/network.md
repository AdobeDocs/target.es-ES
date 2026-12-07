---
keywords: segmentación;red;red de target;isp;nombre de dominio;velocidad de conexión;isp de target;nombre de dominio de target;velocidad de conexión de target
description: Aprenda a crear audiencias en [!DNL Adobe Target] basadas en los detalles de la red.
title: ¿Puedo segmentar visitantes en función de las opciones de red?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 35%
---
# Red {#network}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una audiencia en [!DNL Adobe Target] basada en los detalles de la red, como el ISP, el nombre de dominio y la velocidad de conexión.

>[!ENDSHADEBOX]

La categoría [!UICONTROL Red] del generador de audiencias segmenta los visitantes en función de los detalles de la red, como el ISP, el nombre de dominio y la velocidad de conexión.

## Crear una audiencia basada en los detalles de la red {#create}

Cree la audiencia para incluir o excluir visitantes en función de la red que usen para acceder al sitio.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.

1. Asigne un nombre a la audiencia y añada una descripción opcional.

1. Arrastre y suelte **[!UICONTROL Red]** en el panel del generador de audiencias.

1. Haga clic en **[!UICONTROL Select]** y, a continuación, seleccione una de las siguientes opciones. Para obtener más información, consulte [Opciones de red](#network-options).

   * **ISP:** La organización que proporciona acceso a Internet al visitante.
   * **Nombre de dominio:** Nombre de dominio para la dirección IP del visitante.
   * **Velocidad de conexión:** Tipo de conexión a Internet del visitante.

1. (Opcional) Configure reglas adicionales para la audiencia.

1. Haga clic en **[!UICONTROL Finalizado]**.

La siguiente ilustración muestra una audiencia dirigida a visitantes que utilizan AT&amp;T con una velocidad de conexión de **[!UICONTROL Móvil]**.

![Objetivo de red](assets/target_network.png)

## Opciones de red {#network-options}

### ISP {#isp}

Un ISP es una organización que proporciona acceso a Internet a sus suscriptores, generalmente por una tarifa mensual o anual. Muchos ISP proporcionan servicios adicionales, como hospedaje web o correo electrónico. El campo ISP es un ISP comercial (como Comcast o TimeWarner) u otra entidad como una institución comercial o educativa.

>[!NOTE]
>
>Al segmentar en función del ISP, use el nombre del ISP, no el nombre popular. Asegúrese de que la regla esté diseñada para no distinguir entre mayúsculas y minúsculas o utilice siempre minúsculas.

Se pueden probar los valores de ISP y nombre de dominio. [https://www.whoismyisp.org](https://www.whoismyisp.org) es un buen recurso para fines de segmentación. Utilice las direcciones IP de ejemplo que se indican en la tabla siguiente o introduzca otra dirección IP. A continuación, use el parámetro de dirección URL `mboxOverride.browserIp=` para imitar esa dirección IP.

Los siguientes son algunos ejemplos de ISP populares en los Estados Unidos:

| Nombre popular | Nombre de ISP | Nombre de dominio | Dirección IP de ejemplo |
|---|---|---|---|
| Cablevision | Cablevision Systems Corp. | &#42;.optonline.net | 68.196.130.239 |
| CenturyLink | Qwest Communications Company, LLC | &#42;.centurylink.net | 64.40.65.0 |
| Charter Communications | Charter Communications | &#42;.charter.com | 71.85.225.124 |
| Comcast | Comcast Cable Communications, Inc. | &#42;.comcast.net | 76.27.24.28 |
| Cox | Cox Communications Inc. | &#42;cox.net | 68.224.174.22 |
| Speakeasy | MegaPath Corporation | &#42;.speakeasy.net | 66.93.240.0 |
| Time Warner | Time Warner Cable Internet LLC | &#42;.res.rr.com | 72.229.28.185 |
| Verizon FiOS | MCI Communications Services, Inc. d/b/a Verizon Business | &#42;.fios.verizon.net | 173.68.112.34 |
| Vivint | Smartrove Inc. | &#42;.vivintwireless.net | 170.72.26.105 |
| AT&amp;T Wireless | AT | &#42;.mycingular.net |  |
| Sprint mobile | Sprint Personal Communications Systems | dirección IP |  |
| T-Mobile | T-Mobile USA, Inc. | dirección IP | 208.54.86.0 |
| Verizon Wireless | Cellco Partnership DBA Verizon Wireless | &#42;.myvzw.com | 70.195.74.199 |

### Nombre de dominio {#domain-name}

El nombre de dominio es el nombre de dominio de la dirección IP del visitante. No es el nombre de dominio del sitio web usado con [!DNL Target]. Este nombre de dominio está relacionado con la dirección IP del visitante y, a veces, se denomina nombre de host. Es similar al nombre del ISP. A veces, el nombre de host hace referencia a nombres antiguos de empresas que han cambiado la marca de su nombre de ISP, pero no al nombre de dominio.

### Velocidad de conexión {#connection-speed}

La velocidad de conexión es la velocidad de conexión del visitante a Internet. Las opciones incluyen: banda ancha, cable, marcado, móvil, oc3, oc12, satélite, t1, t2, inalámbrico y xdsl.

Este campo está basado en el tipo de conexión y no en la velocidad real. [!DNL Target] no puede determinar las velocidades exactas de la conexión. El tipo de conexión Banda ancha se utiliza cuando no hay indicación de otros tipos de conexión, por lo que no se puede elegir un tipo específico.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}
