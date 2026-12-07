---
keywords: público;reglas de público;combinar públicos;combinación de públicos;exclusión;añadir exclusión;excluir;público específico
description: Aprenda a combinar varias audiencias (incluidas las de Adobe Experience Cloud y las de [!DNL Target]) sobre la marcha para crear audiencias específicas.
title: ¿Puedo combinar varias audiencias para crear una nueva audiencia?
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '927'
ht-degree: 11%
---
# Combinación de varios públicos {#combine-audiences}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a combinar varias audiencias sobre la marcha para crear una audiencia ad-hoc y a dónde comenzar la combinación en una actividad.

>[!ENDSHADEBOX]

Combine varias audiencias (incluidas las audiencias [!DNL Adobe Experience Cloud], [!DNL Adobe Experience Platform] y [!DNL Target]) sobre la marcha para crear audiencias específicas. También se pueden crear reglas de exclusión y se pueden excluir audiencias de una regla.

>[!NOTE]
>
>El origen de [!DNL Adobe Experience Platform] está disponible para todos los clientes de [!DNL Target] que usan [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=en){target=_blank}. Las audiencias disponibles de [!DNL Adobe Experience Platform] se pueden usar tal cual o combinarse con audiencias existentes, como se explica en esta página.
>
>Para obtener más información, consulte [Usar audiencias de Adobe Experience Platform](/help/main/c-target/c-audiences/audiences.md#aep).

Por ejemplo, se puede combinar una audiencia &quot;Nuevos visitantes&quot; y una audiencia &quot;Usuarios de Chrome&quot; para una actividad específica y así dirigirse a los nuevos visitantes que usan los navegadores Chrome. En lugar de crear una tercera audiencia y almacenarla en la biblioteca **[!UICONTROL Audiencias]**, ambas audiencias se pueden combinar durante la creación de una actividad o al editar una actividad existente.

Otro ejemplo: todos los clientes fieles se pueden segmentar incluyendo una audiencia [!DNL Audience Manager] específica para el estado de fidelidad y combinándola con una audiencia [!DNL Target] compuesta por personas que se registraron en el programa de fidelidad durante la sesión actual. Combinar estas dos audiencias es más fácil que crear una tercera audiencia permanente.

Se pueden combinar hasta 20 audiencias mediante los operadores AND y OR. Las audiencias combinadas se pueden crear y usar en varios lugares de la interfaz de usuario de [!DNL Target].

## Combinar audiencias {#combine}

Combine audiencias en la página **[!UICONTROL Agregar audiencia]** para crear una audiencia ad hoc que no esté almacenada en la biblioteca **[!UICONTROL Audiencias]**. Para los lugares desde los que se abre esta página, vea [Abrir la página Agregar audiencia](#open-add-audience).

1. En la página **[!UICONTROL Agregar audiencia]**, haga clic en **[!UICONTROL Combinar varias audiencias]** en la esquina superior derecha.

   ![Resultado del paso](assets/combine_multiple_audiences2.png)

1. Arrastre y suelte las **[!UICONTROL audiencias]** que desee combinar.

   ![Resultado del paso](assets/combine_multiple_audiences1.png)

1. Asigne un nombre descriptivo a la audiencia combinada y haga clic en **[!UICONTROL Listo]**.

### Adición de una audiencia a una sección {#add-to-section}

Utilice la funcionalidad de arrastrar y soltar para agregar audiencias dentro de una sección existente como un bloque de creación de nivel 2.

Por ejemplo, para incluir a los usuarios de Safari en la audiencia combinada del ejemplo anterior, busque y arrastre la audiencia &quot;Explorador Safari&quot; al cuadro &quot;Explorador Firefox&quot; de la derecha, como en el ejemplo siguiente:

![combinar_múltiples_audiencias3 imagen](assets/combine_multiple_audiences3.png)

El operador entre las dos audiencias de tipo de explorador es &quot;Y&quot;. Select eliminó la lista desplegable **[!UICONTROL And]** y la cambió a &quot;OR&quot; para crear una audiencia combinada nueva para los visitantes nuevos que usan Firefox o Safari. Tenga cuidado de evitar crear reglas que excluyen todos los miembros potenciales del público. Por ejemplo, no es posible visitar una página con los navegadores Firefox y Safari simultáneamente.

>[!NOTE]
>
>El operador (AND u OR) debe ser el mismo durante la combinación de audiencias. Los operadores no se pueden mezclar.

### Adición de una exclusión a una regla {#add-exclusion}

Para agregar una exclusión a una regla, haga clic en **[!UICONTROL Excluir]**.

![combinar_múltiples_audiencias3a imagen](assets/combine_multiple_audiences3a.png)

Arrastre y suelte una audiencia. Por ejemplo, para excluir de los visitantes nuevos a los de Estados Unidos, arrastre la audiencia de Mercado: Estados Unidos al cuadro.

Esta audiencia combinada incluye a todos los visitantes nuevos del sitio que utilizan Safari o Firefox (excepto a los de San Francisco).

### Excluir una audiencia de una regla {#exclude-audience}

Para excluir una audiencia de una regla, haz clic en **[!UICONTROL Exclusión]** > **[!UICONTROL Excluir esta audiencia]**.

Por ejemplo, una audiencia combinada puede incluir a todos los visitantes nuevos del sitio, excepto a los que usan Firefox. Excluir a los visitantes que utilizan Firefox es más fácil y rápido que crear una audiencia combinada que incluya explícitamente varios navegadores (Safari, Chrome e Internet Explorer), pero no incluya Firefox.

## Abrir la página [!UICONTROL Agregar audiencia] {#open-add-audience}

La página **[!UICONTROL Agregar audiencia]** se abre desde varios lugares de una actividad. Una vez abierta, continúe con [Combinar audiencias](#combine).

### Al crear una actividad {#open-creating}

Se puede crear una audiencia combinada ad-hoc en la página **[!UICONTROL Segmentación]** de la actividad durante el flujo de trabajo guiado de tres pasos.

1. Al crear una [actividad](/help/main/c-activities/activities.md), en la página **[!UICONTROL Segmentación]**, haga clic en los tres puntos verticales y luego haga clic en **[!UICONTROL Reemplazar audiencia]**.

   ![Resultado del paso](assets/edit_audience.png)

### Para usar en segmentación de métricas {#open-metric}

Se puede crear una audiencia combinada ad-hoc en la página **[!UICONTROL Objetivos y configuración]** de la actividad para usarla en la segmentación de métricas. Los siguientes pasos crean la segmentación basada en la conversión mediante una audiencia combinada.

1. Al editar o crear una [actividad](/help/main/c-activities/activities.md), en la página **[!UICONTROL Objetivos y configuración]**, seleccione **[!UICONTROL Conversión]** para la métrica de éxito y, a continuación, seleccione **[!UICONTROL Visualizó un Mbox]** como acción.

1. Elija el mbox que quiera en el campo **[!UICONTROL Buscar mbox]**.

   ![combinar_múltiples_audiencias4 imagen](assets/combine_multiple_audiences4.png)

1. Haga clic en el icono del engranaje y luego en **[!UICONTROL Añadir destino de la audiencia]**.

1. Haga clic en el vínculo **[!UICONTROL Agregar condición de audiencia/segmentación]** para mostrar el cuadro de diálogo **[!UICONTROL Agregar audiencia]**.

   ![imagen combine_multiple_audiences5](assets/combine_multiple_audiences5.png)

### Para su uso en informes {#open-reporting}

Se puede crear una audiencia combinada ad-hoc en la página **[!UICONTROL Objetivos y configuración]** de la actividad para usarla en los informes.

1. Al editar o crear una [actividad](/help/main/c-activities/activities.md), en la página **[!UICONTROL Objetivos y configuración]**, haga clic en el icono **[!UICONTROL Agregar audiencia]** para mostrar la página **[!UICONTROL Agregar audiencia]**.

   ![combinar_múltiples_audiencias6 imagen](assets/combine_multiple_audiences6.png)

### Al editar una actividad {#open-editing}

Se puede crear una audiencia combinada ad-hoc mientras se edita una actividad existente.

1. Abra la actividad para editarla de una de las siguientes maneras:

   * En la página **[!UICONTROL Actividades]**, pase el ratón sobre la actividad que quiera y haga clic en el icono **[!UICONTROL Editar]**.
   * Haga clic en la actividad para abrirla y luego haga clic en **[!UICONTROL Editar actividad]**.

1. Haga clic en **[!UICONTROL Configurar]** > **[!UICONTROL Audiencias]** > **[!UICONTROL Varias Audiencias]**.

   ![Configurar > Públicos > Varios públicos](assets/combine_multiple_audiences7.png)

1. Haga clic en el icono de más opciones (tres puntos verticales) junto a la audiencia actual de la actividad y, a continuación, haga clic en **[!UICONTROL Cambiar audiencia]**.

   ![Cambiar público](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
