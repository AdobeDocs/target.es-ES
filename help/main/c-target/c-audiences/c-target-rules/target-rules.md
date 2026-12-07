---
keywords: Segmentación;categorías de objetivos;condiciones de segmentación;administrador de audiencias;parámetros de perfil personalizados;perfil de visitante;parámetros de usuario personalizados;reglas de segmentación
description: Aprenda a utilizar categorías (como Explorador, Geografía, Red, Sistema operativo, Perfil del visitante) para segmentar contenido.
title: Introducción a las categorías para audiencias
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 11%
---
# Introducción a las categorías para audiencias {#get-started-categories}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a segmentar visitantes con las categorías del generador de audiencias, cómo se combinan las reglas, y cómo buscar y ordenar la lista de audiencias.

>[!ENDSHADEBOX]

[!DNL Adobe Target] puede segmentar cualquiera de los atributos de categoría. Para crear reglas de segmentación (o grupos) para cada atributo, arrastre y suelte los atributos deseados en el panel Generador de audiencias.

![Atributos para audiencias](/help/main/c-target/c-audiences/assets/attributes.png)

Cuando se selecciona una categoría en particular, se pueden aplicar una o más condiciones de segmentación. Por ejemplo, en la categoría **[!UICONTROL Geo]**, defina una regla como Ciudad=San Francisco. Una vez creada la regla, haz clic en **[!UICONTROL Listo]**. Un resumen de la regla se muestra junto al vínculo de objetivo para el nivel de destino.

## Combinación de condiciones y reglas {#combine-rules}

Una regla se puede refinar añadiendo más condiciones o creando reglas adicionales en otras categorías:

* **Varios valores en una categoría:** Si se agregan varios valores, se crea una condición OR. El visitante solo necesita cumplir uno de los valores para satisfacer la condición de segmentación. Para condiciones AND en el mismo parámetro, cree un objetivo de expresiones personalizado.
* **Reglas entre categorías:** Las reglas creadas entre categorías se combinan con el operador AND. Por ejemplo, para segmentar solamente a los usuarios de Firefox de San Francisco que acceden al sitio desde Google, establezca la categoría **[!UICONTROL Geo]** para segmentar a los usuarios de San Francisco, la categoría **[!UICONTROL Browser]** para segmentar a los usuarios que usan Firefox y la categoría **[!UICONTROL Traffic Sources]** para segmentar a los usuarios que vienen de **[!UICONTROL From Google]**. Para crear reglas de segmentación complejas que incluyan operaciones O entre categorías, cree un objetivo de expresión.

## Parámetros de perfil de destinatario {#profile-parameters}

Los parámetros de perfil personalizados y `user.` parámetros también se pueden segmentar. Al agregar una audiencia, arrastra y suelta **[!UICONTROL Perfil del visitante]** y, a continuación, elige el parámetro que se usará para segmentar la actividad. Si el parámetro deseado no se muestra, un mbox no ha activado el parámetro.

## Buscar y ordenar la lista de audiencias {#search-sort}

Utilice el cuadro de búsqueda para buscar en la lista **[!UICONTROL Audiencias]**. Una búsqueda puede utilizar cualquier parte de un nombre de audiencia o una cadena específica entre comillas.

La lista **[!UICONTROL Audience]** se puede ordenar por nombre de audiencia o por la fecha de la última modificación. Para ordenar por nombre o fecha, haga clic en el encabezado de columna y, a continuación, seleccione para mostrar las audiencias en orden ascendente o descendente.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
