---
keywords: público;reglas de público;crear público;creación de público
description: Aprenda a crear audiencias personalizadas y a guardarlas en la biblioteca [!DNL Adobe Target] [!UICONTROL Audiencias] para usarlas en actividades.
title: ¿Cómo Se Generan Audiencias?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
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
source-wordcount: '544'
ht-degree: 18%
---
# Generar audiencias en [!DNL Target] {#create-audience}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda cómo funcionan las reglas de audiencia y cómo crear una audiencia, o copiar una existente y guardarla en la biblioteca **[!UICONTROL Audiencias]**.

>[!ENDSHADEBOX]

Las audiencias personalizadas guardadas en la biblioteca [!DNL Adobe Target] **[!UICONTROL Audiencias]** se pueden reutilizar en cualquier actividad. Una audiencia existente también se puede copiar y editar para crear una audiencia similar, y se pueden [combinar varias audiencias](/help/main/c-target/combining-multiple-audiences.md).

## Funcionamiento de las reglas de audiencia {#audience-rules}

Los públicos están definidos por reglas que determinan quién se incluye o excluye de una actividad de [!DNL Target]. Una definición de audiencia puede incluir múltiples reglas, cada una de las cuales puede incluir múltiples parámetros. Las definiciones de audiencia complejas utilizan los operadores booleanos AND y OR para combinar reglas y parámetros, lo que proporciona un control detallado sobre los visitantes del sitio que se cuentan como visitantes de la actividad.

| Operador | Se incluye un posible miembro de la audiencia como participante cuando | Ejemplo |
| --- | --- | --- |
| Y | El visitante cumple *todas* las condiciones definidas. | Con una regla de sistema operativo AND una regla de explorador, solo se incluyen en la actividad los visitantes que usan el sistema operativo definido *y* el explorador definido. |
| O | El visitante cumple *cualquier* condición definida única. | Con varias reglas móviles conectadas mediante OR, los visitantes que cumplan *cualquiera* de los criterios definidos se incluirán en la actividad. |

Ambos operadores booleanos se pueden mezclar para crear reglas complejas, pero los operadores en el mismo nivel de regla deben coincidir. La interfaz de usuario se aplica automáticamente al operador correcto.

Por ejemplo, la siguiente regla segmenta a los visitantes que usan [!DNL Chrome] *o* [!DNL Firefox] en un equipo [!DNL Windows]:

![Crear público](assets/audience_create.png)

>[!NOTE]
>
>Tenga cuidado de evitar crear reglas que excluyen todos los miembros potenciales del público. Por ejemplo, no es posible visitar una página con [!DNL Chrome] *y* [!DNL Firefox] simultáneamente.

## Creación de audiencias {#create}

Cree una audiencia para definir una vez quién debería ver una experiencia y reutilizar esa definición en otras actividades desde la biblioteca **[!UICONTROL Audiencias]**.

1. Haga clic en **[!UICONTROL Audiencias]** en la barra de menús superior.

   ![imagen audiences_list](assets/audiences_list.png)

1. En la lista **[!UICONTROL Audiencias]**, elija una de las siguientes opciones:

   * **Crear nueva audiencia:** Haga clic en **[!UICONTROL Crear audiencia]**.
   * **Copie una audiencia existente:** Haga clic en el icono **[!UICONTROL Más acciones]** ( ![Icono de más acciones](/help/main/assets/icons/MoreSmallListVert.svg) ) para que la audiencia se copie y, a continuación, haga clic en **[!UICONTROL Duplicar]**. A continuación, la copia se puede editar para crear una audiencia similar.

1. Escriba un nombre descriptivo y único para la audiencia, así como una descripción opcional. Los nombres de las audiencias deben seguir estas reglas:

   | Regla | Caracteres |
   | --- | --- |
   | Los nombres no pueden empezar con | `=  +  -  !  @` |
   | Los nombres no pueden contener ninguna de las siguientes secuencias de caracteres | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. Arrastre y suelte los atributos deseados de la lista **[!UICONTROL Atributos]** de la izquierda al panel Generador de audiencias.

   ![Arrastrar y soltar atributos](assets/drag-attribute.png)

   Cada tipo de regla tiene sus propios parámetros. Para obtener más información, consulte [Categorías para audiencias](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Defina los parámetros de la regla.

   Por ejemplo, la siguiente audiencia identifica visitantes de Utah que usan el sistema operativo [!DNL Macintosh].

   ![Audiencia de Utah/Macintosh](assets/adience-builder.png)

1. (Opcional) Siga agregando y definiendo los atributos deseados.

   Para crear otro contenedor, haga clic en **[!UICONTROL Agregar contenedor]** o arrastre otro atributo al panel Generador de audiencias. A continuación, ajuste el operador (AND u OR) en la lista desplegable.

1. Haga clic en **[!UICONTROL Finalizado]**.

   Los públicos recién creados aparecen en la lista tras unos segundos de retraso en el procesamiento. Si la audiencia no se muestra inmediatamente, búsquela o actualice la lista.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre la creación de audiencias:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
