---
keywords: Segmentación;fuentes de tráfico;fuentes de tráfico de Target;motor de búsqueda Target;motor de búsqueda;página de destino;página de destino Target;página de destino de referencia
description: Aprenda a crear audiencias en Adobe [!DNL Target] para segmentar visitantes en función del motor de búsqueda o de la página de aterrizaje que les lleve a su sitio.
title: ¿Puedo segmentar visitantes según el motor de búsqueda o el sitio de referencia?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 61902d29-36ea-4d9a-8650-f6f6690a545b
TQID: https://experienceleague.adobe.com/rRGb2gG1f43Y3lapuZlQMdVYx7cc-fe1IMCjLS2km5I
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b432211b33d700e8a06c8433734f465fd80481e2
workflow-type: tm+mt
source-wordcount: '268'
ht-degree: 51%
---
# Informe de

Cree audiencias en [!DNL Adobe Target] para segmentar visitantes en función del motor de búsqueda o de la página de aterrizaje que les lleve a su sitio.

Por ejemplo, puede segmentar según el navegador, el motor de búsqueda o la página de destino de referencia del visitante. La página de destino de referencia es la página en la que el visitante hace clic para llegar al sitio actual de la sesión. (Por ejemplo, si el visitante hace clic en un anuncio que se encuentra en Google y se le dirige a la página principal de `adobe.com`, entonces la página de destino de referencia es `google.com`).

Puede combinar varias fuentes de tráfico para crear una regla de segmentación compleja.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.
1. &#x200B;
   1. Asigne un nombre a la audiencia y añada una descripción opcional.
1. Arrastre y suelte **[!UICONTROL Fuentes de tráfico]** en el panel Generador de audiencias.

   ![imagen target_traffic_source](assets/target_traffic_source.png)

1. Haga clic en **[!UICONTROL Seleccionar]** y, a continuación, elija una de estas opciones:

   * **[!UICONTROL De Baidu]**
   * **[!UICONTROL De Bing]**
   * **[!UICONTROL De Google]**
   * **[!UICONTROL De Yahoo]**
   * **[!UICONTROL Página de aterrizaje de referencia: URL]**
   * **[!UICONTROL Página de aterrizaje de referencia: Dominio]**
   * **[!UICONTROL Página de aterrizaje de referencia: Consulta]**

   Según su selección, puede que deba proporcionar información adicional (evaluador o valores).

1. (Opcional) Configure reglas adicionales para la audiencia.
1. Haga clic en **[!UICONTROL Finalizado]**.

Puede segmentar usuarios dirigidos a su sitio por un motor de búsqueda específico o desde una página de destino concreta.

## Vídeo de formación: Creación de audiencias ![Distintivo de información general](/help/main/assets/overview.png)

Este vídeo contiene información sobre el uso de las categorías de audiencias.

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
