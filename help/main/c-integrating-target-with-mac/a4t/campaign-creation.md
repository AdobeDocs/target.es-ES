---
keywords: a4t;A4T;Analytics como fuente de informes para Target
description: Obtenga información sobre cómo configurar una actividad en Adobe [!DNL Target] que use Adobe Analytics como fuente de informes (A4T).
title: ¿Cómo creo una actividad que utiliza A4T?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 24%
---
# Creación de una actividad que use Analytics como fuente de informes

Puede configurar una actividad en [!DNL Adobe Target] para que use [!DNL Adobe Analytics] como fuente de informes (A4T).

Antes de configurar una actividad que usa [!DNL Analytics] como fuente de informes, establezca el objetivo de la actividad, como mejorar los ingresos por visitante (RPV) o aumentar los clics en el carro de compras. Seleccione una métrica de éxito final para la actividad. Aunque puede seleccionar más métricas en cualquier momento en [!DNL Analytics], debe especificar una métrica concreta a la que espera que afecte esta prueba.

## Creación de la actividad

Crear una actividad [!DNL Target] que use [!DNL Analytics] como origen de informes es similar a configurar una actividad [!DNL Target] normal, con algunas diferencias importantes. Por ejemplo, no puede seleccionar un segmento para la creación de informes mientras crea la actividad, ya que todos los segmentos disponibles en [!DNL Analytics] se pueden aplicar cuando se visualiza un informe.

1. Haga clic en **[!UICONTROL Crear actividad]**.

   >[!NOTE]
   >
   >Un nombre de actividad no puede incluir el carácter &quot;%&quot; si se usa [!DNL Analytics] como fuente de informes.
   >
   >No use el mismo nombre de actividad para dos actividades de [espacios de trabajo](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) separados que usen informes de A4T.

1. Seleccione el tipo de actividad y comience a configurarla.

   Si desea crear una actividad de [!UICONTROL Asignación automática] o [!UICONTROL Segmentación automática], consulte la [compatibilidad de A4T con las actividades de Asignación automática y Segmentación automática](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md) para obtener más información.

1. Cuando llegue a la parte **[!UICONTROL Configuración]** del flujo de trabajo de creación de actividades, elija **[!UICONTROL Adobe Analytics]** y especifique su compañía.
1. Seleccione un grupo de informes.

   Puede elegir cualquier grupo de informes disponible en [!DNL Analytics]. El grupo de informes define dónde están disponibles los datos recopilados. Los grupos de informes virtuales no se incluyen en la lista de grupos de informes.

   Pueden surgir dos errores al seleccionar el grupo de informes:

   * Recibe un error que indica que no hay grupos de informes disponibles, pero su cuenta está configurada correctamente.

     Compruebe su compañía de [!DNL Analytics]. Si su cuenta de [!DNL Adobe Experience Cloud] está vinculada a más de una compañía de [!DNL Analytics], cierre la sesión de [!DNL Target] e inicie sesión en [!DNL Analytics] en la compañía correcta. Luego vuelva a [!DNL Target] y se cargarán los grupos de informes.

   * No ve el grupo de informes que esperaba.

     Solo los grupos de informes que se hayan aprovisionado para conectarse a [!DNL Target] están disponibles para su selección. Si no ve los grupos de informes que espera, primero cierre la sesión y vuelva a iniciarla en [!DNL Adobe Experience Cloud] para intentarlo de nuevo.

   Si faltan uno o más grupos de informes en la lista, [comuníquese con el Servicio de atención al cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

1. Indique el servidor de seguimiento.

   Consulte [Usar un servidor de seguimiento de Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#task_72077BA7E93C4A65A715A18F32228823).

1. Defina la experiencia.
1. Especifique la meta de la actividad.

   Debe seleccionar una métrica de éxito para utilizarla como objetivo para cada actividad. El objetivo de actividad es la actividad de conversión que indica que una actividad ha tenido éxito. Se recomienda no ejecutar nunca una prueba sin tener como objetivo mejorarla de alguna manera específica. Puede elegir cualquier métrica [!DNL Analytics] disponible en el selector de métricas [!DNL Analytics].

   >[!NOTE]
   >
   >Puede enviar una métrica personalizada basada en Target a [!DNL Analytics], en lugar de depender solamente de los datos de [!DNL Analytics]. Por ejemplo, puede supervisar que se haga clic en una página, algo que [!DNL Analytics] no suele rastrear. Esta métrica personalizada se envía a [!DNL Analytics] automáticamente desde el servidor [!DNL Target] y aparece como la métrica &quot;[!DNL Target] Conversión&quot; en el selector de métricas de [!DNL Analytics]. La métrica de conversión [!DNL Target] está vacía si elige usar las métricas [!DNL Analytics].

   Establecer un objetivo no significa que no pueda usar otra métrica para evaluar los resultados de las pruebas. Sin embargo, el objetivo es establecer un recordatorio de lo que se quiere mejorar con la actividad.

   El visitante permanece en la actividad después de alcanzar el objetivo. El visitante sigue viendo contenido de la actividad pero no se cuenta como una nueva participación en la actividad.

   >[!NOTE]
   >
   >Al configurar una actividad después de configurar [!DNL Analytics] como fuente de informes, no hay ninguna opción para configurar audiencias para los informes. [!DNL Analytics] segmentos están disponibles en el informe [!DNL Target] actividades.

1. Haga clic en **[!UICONTROL Guardar]**.

## Actividades de A4T y asignación automática y segmentación automática

Para obtener más información, consulte [Compatibilidad de A4T con actividades de asignación automática y segmentación automática](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
