---
keywords: afinidad;afinidad de la categoría
description: Obtenga información acerca de la afinidad de la categoría en [!DNL Adobe Target] que captura automáticamente las categorías que visita un usuario y, a continuación, calcula la afinidad del usuario hacia la categoría para que se pueda establecer como objetivo y se le apliquen segmentos.
title: ¿Qué Es La Afinidad De Categoría?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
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
source-wordcount: '961'
ht-degree: 16%
---
# Afinidad de la categoría {#category-affinity}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cómo la afinidad de la categoría captura las categorías que ve un visitante, cómo se calcula la puntuación de afinidad y cómo dirigirse a los visitantes en función de ella.

>[!ENDSHADEBOX]

La característica de afinidad de la categoría de [!DNL Adobe Target] captura automáticamente las categorías de un sitio al que visita un usuario y, a continuación, calcula la afinidad del usuario por cada categoría, de modo que se pueda establecer como objetivo y se le apliquen segmentos. La afinidad de la categoría ayuda a garantizar que el contenido se orienta a los visitantes que tienen más probabilidades de modificar esa información.

## Cuándo utilizar la afinidad de la categoría {#when-to-use}

La actividad de un visitante en una sesión, como qué categoría se ve con mayor frecuencia, puede utilizarse para segmentar visitas posteriores. Se registran todas las páginas de categorías que ve un visitante durante una sesión y la categoría &quot;favorita&quot; del visitante se calcula según el modelo de actualización y frecuencia. A continuación, cada vez que el visitante regresa a la página principal, el área de la imagen a pantalla completa se puede segmentar para mostrar contenido relacionado con la categoría favorita de ese usuario.

Por ejemplo, un vendedor en línea de instrumentos musicales quiere dirigir las promociones de venta de guitarras bajo a visitantes que ya han expresado interés en las guitarras en el pasado. Mediante la afinidad de la categoría, se pueden crear ofertas que se muestren solo a los visitantes con esta afinidad de la categoría.

## Pasar información de afinidad de la categoría a [!DNL Target] {#pass-category-information}

Cada vez que un usuario visita el sitio, los parámetros de perfil específicos del visitante se registran en la base de datos [!DNL Target]. Estos datos están vinculados a la cookie del usuario. Un parámetro útil es `user.categoryId`, un parámetro de mbox asignado en una página de producto. A medida que el visitante continúa la visita, o vuelve para otra sesión, se pueden registrar las categorías de productos que un usuario concreto elige ver. La información de categoría también se puede registrar pasándola de una de las siguientes maneras:

* Como parámetro de mbox `user.categoryId` en cualquier mbox (incluido un mbox anidado).
* Como parámetro de dirección URL `user.categoryId`.
* En [!DNL Target] parámetros de página con un mbox global.

Consulte al representante de cuentas para obtener más información.

Separe las categorías con una coma para incluir un elemento en varias categorías. Por ejemplo:

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

En función de la frecuencia y la actualización de las visitas a las categorías de productos, se registra la afinidad de la categoría (si la hay) de un usuario. La afinidad de la categoría se puede utilizar para dirigirse a las poblaciones para las actividades.

Use `user.categoryAffinities[]` en un script de perfil para devolver una matriz de afinidades que haya rellenado un visitante. Para obtener más información, vea [user.categoryAffinities en Objetos y métodos en Atributos de perfil](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects).

>[!IMPORTANT]
>
>El atributo `user.categoryId` utilizado para el algoritmo de afinidad de categoría es distinto del atributo `entity.categoryId` utilizado para las recomendaciones de productos y contenido de [!DNL Adobe Target Recommendations]. Se requiere `user.categoryId` para rastrear la categoría favorita de un usuario. Se requiere `entity.categoryId` para basar las recomendaciones en la categoría de la página o el elemento actual. Pase ambos valores a [!DNL Target] para utilizar ambas funciones.

## Algoritmo de afinidad de categoría {#algorithm}

El algoritmo de afinidad de la categoría funciona de la siguiente forma:

* Diez puntos por la primera categoría visualizada
* Cinco puntos por cada categoría pulsada después de la primera.
* Cuando se hace clic en una categoría nueva, se resta 1 punto de todas las categorías previamente pulsadas.
* Si ya se hizo clic en una categoría (vista), volver a hacer clic en ella no resta 1 punto del resto de categorías
* Si se hace clic en una sexta categoría nueva, se abandona la categoría con menos puntos de entre las primeras cinco categorías del cálculo.
* Al final de la sesión, todos los valores se dividen entre 2

>[!NOTE]
>
>Cuando se pasan varias categorías dentro de una sola llamada de mbox, no se garantiza el orden de las categorías de `categoryAffinities`. Una categoría arbitraria se registra primero y recibe una puntuación de 10.

### Ejemplo: algoritmo de afinidad de la categoría {#algorithm-example}

En la primera sesión, un usuario ve la categoría `mens-clothing`, después `accessories`, después `jewelry` y después `accessories` de nuevo. Cuando la sesión termina y el usuario vuelve al sitio, las puntuaciones se reducen a la mitad:

| Categoría | Puntuación al final de la sesión | Cálculo | Puntuación tras la reducción a la mitad |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 - 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 - 1 - 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

En la sesión siguiente, el usuario ve, en orden, `jewelry`, `accessories`, `beauty`, `shoes` y `womens-clothing`. Cuando la sesión termina y el usuario vuelve al sitio, las puntuaciones se vuelven a reducir a la mitad:

| Categoría | Puntuación al final de la sesión | Cálculo | Puntuación tras la reducción a la mitad |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4,5 + 5 - 1 - 1 - 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2,5 + 5 - 1 - 1 - 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 - 1 | 2 (4/2) |
| `beauty` | 3 | +5 - 1 - 1 | 1.5 (3/2) |

La categoría `mens-clothing` se quita después del último clic de `womens-clothing`, como la categoría de puntuación más baja con una puntuación de 1 (4 - 1 - 1 - 1).

## Usar la afinidad de la categoría para segmentar {#targeting}

Utilice una audiencia de afinidad de la categoría para segmentar en una actividad.

### Crear una audiencia para usar la afinidad de la categoría {#create-audience}

Cree la audiencia para segmentar visitantes en función de las categorías que ven con más frecuencia.

1. Elija una de las siguientes opciones:

   * **Crear nueva audiencia:** Desde la lista **[!UICONTROL Audiencias]**, haga clic en **[!UICONTROL Crear audiencia]**.
   * **Copie una audiencia existente:** Desde la lista **[!UICONTROL Audiencias]**, pase el ratón sobre la audiencia que quiera y luego haga clic en el icono **[!UICONTROL Copiar]**. A continuación, la copia se puede editar para crear una audiencia similar.

1. Escriba un nombre descriptivo para la audiencia.

1. Haga clic en **[!UICONTROL + Agregar regla]** > **[!UICONTROL Perfil del visitante]**.

1. En la lista desplegable **[!UICONTROL Perfil del visitante]**, seleccione **[!UICONTROL Afinidad de la categoría]**.

   ![Perfil del visitante > Afinidad de la categoría](assets/affinity.png)

1. Select la categoría deseada: Categoría favorita, Primera categoría, Segunda categoría, Tercera categoría, Cuarta categoría o Quinta categoría. Las opciones &quot;Categoría favorita&quot; y &quot;Primera categoría&quot; son equivalentes.

   ![Afinidad de la categoría > Categoría](assets/affinity-category.png)

1. Elija el evaluador: Contiene (sin distinción de mayúsculas y minúsculas), No contiene (sin distinción de mayúsculas y minúsculas) o Es igual a.

1. Especifique cada nuevo valor en una línea distinta (por ejemplo, &quot;zapatos&quot;).

1. Haga clic en **[!UICONTROL Guardar]**.

### Uso de la audiencia de afinidad de la categoría en una actividad {#use-in-activity}

Las audiencias de afinidad de la categoría se pueden usar en cualquier actividad. Durante el flujo de trabajo guiado de tres pasos, en el paso **[!UICONTROL Target]**, elija la audiencia que desee.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}
