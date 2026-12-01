---
keywords: a4t;A4T;Analytics como fuente de informes para Target
description: Obtenga información sobre cómo configurar una actividad en Adobe [!DNL Target] que use Adobe Analytics como fuente de informes (A4T).
title: Creación de una actividad que use Analytics como fuente de informes
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 9%
---
# Creación de una actividad que use Analytics como fuente de informes {#create-a4t-activity}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo crear una actividad en [!DNL Adobe Target] que use [!DNL Adobe Analytics] como fuente de informes (A4T).

>[!ENDSHADEBOX]

Una actividad en [!DNL Adobe Target] puede usar [!DNL Adobe Analytics] como origen de informes (A4T). Crear una actividad de este tipo es similar a configurar una actividad [!DNL Target] normal, con algunas diferencias importantes. Por ejemplo, no se puede seleccionar un segmento para informes mientras se crea la actividad, porque todos los segmentos disponibles en [!DNL Analytics] se pueden aplicar cuando se visualiza un informe.

## Antes de empezar {#before-you-begin}

Antes de configurar una actividad que usa [!DNL Analytics] como fuente de informes, establezca el objetivo de la actividad, como mejorar los ingresos por visitante (RPV) o aumentar los clics en el carro de compras. Seleccione una métrica de éxito final para la actividad. Se pueden seleccionar más métricas en cualquier momento en [!DNL Analytics], pero se debe especificar una métrica en particular a la que se espera que afecte la prueba.

## Consideraciones {#a4t-activity-considerations}

Los siguientes puntos describen las diferencias entre una actividad de A4T y una actividad normal.

### Nombres de actividades

* Un nombre de actividad no puede incluir el carácter &quot;%&quot; si se usa [!DNL Analytics] como fuente de informes.
* No se debe usar el mismo nombre de actividad para dos actividades de [espacios de trabajo](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) separados que usen informes de A4T.

### Objetivo de actividad {#activity-goal}

Cada actividad requiere una métrica de éxito como objetivo. El objetivo es la actividad de conversión que indica una actividad de éxito. Como práctica recomendada, evite ejecutar una prueba sin tener como objetivo mejorar de una manera específica. Establecer un objetivo no impide el uso de otra métrica cuando se evalúan los resultados de la prueba. Sin embargo, el objetivo es recordar una cosa para mejorar con la actividad.

Se puede enviar una métrica personalizada basada en [!DNL Target] a [!DNL Analytics] en lugar de depender solamente de los datos de [!DNL Analytics]. Por ejemplo, se puede supervisar hacer clic en una página, que [!DNL Analytics] no suele rastrear. Esta métrica personalizada se envía a [!DNL Analytics] automáticamente desde el servidor [!DNL Target] y aparece como la métrica &quot;[!DNL Target] Conversión&quot; en el selector de métricas de [!DNL Analytics]. La métrica de conversión [!DNL Target] está vacía cuando se usan [!DNL Analytics] métricas.

### Visitantes después de la meta

El visitante permanece en la actividad después de alcanzar el objetivo. El visitante sigue viendo el contenido de la actividad, pero no se cuenta como una entrada de actividad nueva.

### Audiencias para informes

Cuando se configura una actividad después de que [!DNL Analytics] se haya establecido como fuente de informes, no hay ninguna opción para configurar audiencias para los informes. [!DNL Analytics] segmentos están disponibles en el informe [!DNL Target] actividades.

## Creación de la actividad {#create-activity}

Los pasos siguientes crean una actividad cuyo informe se basa en [!DNL Analytics] datos. Para ver las reglas de nomenclatura de A4T, consulte [Consideraciones](#a4t-activity-considerations).

1. Haga clic en **[!UICONTROL Crear actividad]**.

1. Seleccione el tipo de actividad y comience a configurarla.

   Para crear una actividad de **[!UICONTROL Asignación automática]** o **[!UICONTROL Segmentación automática]**, consulte la [compatibilidad de A4T con las actividades de Asignación automática y Segmentación automática](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

1. En el paso **[!UICONTROL Configuración]** del flujo de creación de actividad, elige **[!UICONTROL Adobe Analytics]** y especifica la empresa.
   ![](assets/campaign_creation_1.png)

1. Seleccione un grupo de informes.

   Se puede elegir cualquier grupo de informes disponible en [!DNL Analytics]. El grupo de informes define dónde están disponibles los datos recopilados. Los grupos de informes virtuales no se incluyen en la lista de grupos de informes.

   +++ Solucionar problemas de selección de grupos de informes

   **No hay grupos de informes disponibles, aunque la cuenta esté configurada correctamente.** Compruebe la empresa [!DNL Analytics]. Si la cuenta de [!DNL Adobe Experience Cloud] está vinculada a más de una compañía de [!DNL Analytics], cierre la sesión de [!DNL Target] e inicie sesión en [!DNL Analytics] en la compañía correcta. Luego vuelva a [!DNL Target] y se cargarán los grupos de informes.

   **El grupo de informes esperado no aparece en la lista.** Solo los grupos de informes que se hayan aprovisionado para conectarse a [!DNL Target] están disponibles para su selección. Primero cierre la sesión y vuelva a iniciarla en [!DNL Adobe Experience Cloud]; después, vuelva a intentarlo. Si faltan uno o más grupos de informes en la lista, [póngase en contacto con el Servicio de atención al cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

   +++

1. Especifique el servidor de seguimiento. Ver [Usar un servidor de seguimiento de Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server).

1. Defina la experiencia.

1. Especifique la meta de la actividad. Se puede elegir cualquier métrica de [!DNL Analytics] que esté disponible en el selector de métricas [!DNL Analytics]. Para obtener más información, consulte [Objetivo de la actividad](#activity-goal).

1. Haga clic en **[!UICONTROL Guardar]**.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
