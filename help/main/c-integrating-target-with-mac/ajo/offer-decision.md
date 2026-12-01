---
keywords: opciones del compositor de experiencias visuales;opciones del compositor de experiencias;opciones de experiencia;decisión de ofertas;Offer decisioning;ajo;optimizador de recorridos
description: Obtenga información sobre cómo agregar una decisión de oferta creada en [!DNL Adobe Journey Optimizer] a una actividad.
title: Uso de decisiones de oferta
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="Heredado" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 3%
---
# Uso de decisiones de oferta {#offer-decision}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar una decisión de oferta creada en [!DNL Adobe Journey Optimizer] a una actividad de [!DNL Target], incluidos los requisitos, los casos de uso de muestra y las limitaciones.

>[!ENDSHADEBOX]

[!DNL Adobe Target] con [!DNL Adobe Journey Optimizer] decisiones de oferta determina y ofrece la siguiente mejor oferta a los visitantes en la web y dispositivos móviles.

Las decisiones de oferta creadas en [!DNL Adobe Journey Optimizer] se pueden agregar a [!DNL Target] actividades (prueba manual **[!UICONTROL Prueba A/B]** o **[!UICONTROL Segmentación de experiencias]**) con el **[!UICONTROL Compositor de experiencias visuales]** (VEC) o el **[!UICONTROL Compositor basado en formularios]**, para probar y entregar ofertas personalizadas a visitantes en los canales entrantes con tecnología [!DNL Target].

Para obtener más información acerca de [!DNL Adobe Journey Optimizer] y las decisiones de oferta, consulte [Introducción a Journey Optimizer](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=es) y [Acerca de la administración de decisiones](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=es).

## Requisitos {#requirements}

Los siguientes requisitos se aplican al uso de decisiones de oferta en [!DNL Target].

| Requisito | Detalles |
|---|---|
| Implementación | [!DNL Adobe Target Standard] o [!DNL Adobe Target Premium] implementados usando [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=es){target=_blank}. La característica no está disponible cuando [!DNL Target] se implementa con at.js u otros SDK de [!DNL Target]. |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning) o [!DNL Adobe Experience Platform] y el complemento del servicio de aplicaciones **[!UICONTROL Offer Decisioning]**. |
| Tipos de actividades. | La integración de [!DNL Target]/[!DNL Adobe Journey Optimizer] solo admite [pruebas **[!UICONTROL A/B manuales]**](/help/main/c-activities/t-test-ab/test-ab.md#types) y [**[!UICONTROL actividades de segmentación de experiencias]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT). La función no está disponible para otros tipos de actividades. |

## Ejemplos de uso {#sample-use-cases}

Los siguientes ejemplos muestran cómo se puede utilizar la integración de [!DNL Target]/[!DNL Adobe Journey Optimizer] para entregar decisiones de oferta en [!DNL Target] actividades.

### Comercialización deportiva

Un experto en marketing de una liga deportiva desea personalizar el contenido de la página principal (tanto en el escritorio como en el sitio web móvil). El contenido se personaliza en función de múltiples dimensiones, y se presenta una oferta para comprar mercancía relacionada con la franquicia. Las dimensiones son:

* El equipo favorito del visitante
* Actividad reciente del atleta o jugador (por ejemplo, movimiento del equipo, actualizaciones de contrato o lesiones)

Por ejemplo, se ofrece una experiencia personalizada para cada una de las siguientes regiones: Dortmund, Frankfurt y Bochum, y para los usuarios que son seguidores implícitos y explícitos de estos equipos. Como métrica, el experto en marketing busca las visitas y los clics en el sitio de mercancía.

El especialista en marketing diseña una actividad **[!UICONTROL Prueba A/B]** (división 50/50) entre la experiencia predeterminada y la experiencia personalizada (que incluye una decisión de oferta con ofertas para cada región y equipo). Esta actividad determina la conversión y el alza de la experiencia personalizada en comparación con el control.

### Plataformas de transmisión de juegos

Un experto en marketing de una organización de juegos desea ofrecer una oferta personalizada para una plataforma de transmisión de juegos a usuarios de equipos de escritorio y móviles de diferentes regiones geográficas: Alemania, Francia, México y Brasil. Cuando un visitante accede al sitio web de escritorio o móvil desde una de esas ubicaciones geográficas, se ofrece una oferta de streaming de juegos en el idioma local y con el precio correspondiente en la moneda local.

En [!DNL Adobe Journey Optimizer], se puede crear una oferta personalizada de página de inicio a pantalla completa para cada una de las regiones segmentadas, además de una oferta de reserva con una página de inicio a pantalla completa predeterminada. A continuación, se puede crear una decisión de oferta que incorpore estas ofertas y sus reglas de elegibilidad. A continuación, en [!DNL Target], se puede crear una actividad [!DNL Experience Targeting] (XT) y esa decisión de oferta se puede insertar en el sitio web de escritorio o móvil para ofrecer la experiencia personalizada a los visitantes.

## Crear una experiencia que utilice una decisión de oferta {#create-experience}

Para probar y entregar ofertas personalizadas, agregue una decisión de oferta a una experiencia de una actividad [!DNL Target].

1. Mientras edita o crea una actividad **[!UICONTROL Prueba A/B]** o **[!UICONTROL Segmentación de experiencias]** (XT) manual en el **[!UICONTROL Compositor de experiencias visuales]** (VEC), haga clic en un elemento de página para mostrar el [menú de opciones](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md).

   ![Menú Opciones del Compositor de experiencias visuales](assets/options-menu1.png)

   >[!NOTE]
   >
   >También se puede crear una experiencia que use **[!UICONTROL Decisiones de oferta]** en el [**[!UICONTROL Compositor de experiencias basadas en formularios]**](/help/main/c-experiences/form-experience-composer.md).

1. Haga clic en **[!UICONTROL Reemplazar contenido]** y luego haga clic en **[!UICONTROL Decisión de oferta]**.

   La opción **[!UICONTROL Decisión de oferta]** está disponible al editar o crear [prueba **[!UICONTROL A/B manual]**](/help/main/c-activities/t-test-ab/test-ab.md#types) o [**[!UICONTROL Segmentación de experiencias]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT) solamente. Esta opción no está disponible para otros tipos de actividades. Las opciones disponibles en el menú varían según el elemento seleccionado.

   ![Menú Opciones del Compositor de experiencias visuales](assets/options-menu.png)

1. En el carril **[!UICONTROL Agregar decisión de oferta]** que hay a la derecha del VEC, seleccione la zona protegida que desee y, a continuación, haga clic en **[!UICONTROL Seleccionar decisión de oferta]**.

   Una [zona protegida](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=es){target=_blank} en [!DNL Adobe Experience Platform] divide una instancia en entornos virtuales. Por ejemplo, puede existir un entorno de producción y un entorno de ensayo. Una [ubicación](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=es){target=_blank} en [!DNL Adobe Journey Optimizer] ayuda a garantizar que el contenido de la oferta correcta se muestre en la ubicación correcta.

   ![Listas desplegables de zona protegida y ubicaciones en el cuadro de diálogo Agregar decisión de oferta](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Seleccione la ubicación de oferta y la decisión de oferta que desee y haga clic en **[!UICONTROL Agregar]**.

   ![Seleccionar cuadro de diálogo de decisión de oferta](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. El sitio web se muestra en el VEC, donde la decisión de oferta recién creada se muestra en el carril **[!UICONTROL Modificaciones]**. Se puede hacer clic en una oferta de **[!UICONTROL Vista previa de oferta]** en la parte inferior del carril de **[!UICONTROL Decisión de oferta]** para examinar la decisión de la oferta.

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![Vista previa de la oferta](assets/offer-preview2.png)

1. Termine de crear la actividad completando los pasos de **[!UICONTROL Segmentación]** y **[!UICONTROL Objetivos y configuración]** del flujo de trabajo guiado de tres partes.

   >[!IMPORTANT]
   >
   >Para asegurarse de que la actividad [!DNL Target] esté personalizada, asegúrese de que las fechas de inicio y finalización de la actividad actual estén sincronizadas con las fechas de inicio y finalización de la decisión de oferta en [!DNL Adobe Journey Optimizer]. Si las fechas de inicio y finalización de [!DNL Target] están fuera del intervalo de fechas de la decisión de oferta, se muestra el contenido predeterminado [!DNL Target] a los visitantes.

## Notas y limitaciones {#limitations}

Tenga en cuenta la siguiente información al trabajar con decisiones de oferta:

* [[!UICONTROL Analytics como fuente de informes]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) no se puede usar cuando las decisiones de oferta se usan en una actividad. Elija [!DNL Target] como fuente de informes en la página **[!UICONTROL Objetivos y configuración]** durante la configuración de la actividad si se utilizan decisiones de oferta en la actividad.
* Las ofertas con el tipo de contenido text/html no admiten la entrega de contenido deliveryURL. deliveryURL solo es compatible a través de [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md), donde el cliente es responsable de recuperar y maquetar explícitamente el contenido.
* Los informes de [!DNL Target] no proporcionan informes de nivel de decisión de oferta.
* La visualización de [vínculos de control de calidad](/help/main/c-activities/c-activity-qa/activity-qa.md) para [!DNL Target] experiencias que contienen decisiones de oferta afecta al límite de frecuencia establecido en [!DNL Adobe Journey Optimizer] para esas decisiones de oferta.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
