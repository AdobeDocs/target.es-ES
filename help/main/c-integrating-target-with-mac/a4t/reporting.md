---
keywords: analytics for target;a4t;analytics como fuente de informes;analytics
description: Aprenda a utilizar Analytics para [!DNL Target] (A4T). A4T proporciona acceso a los informes de Analytics para [!DNL Target] actividades que utilizan métricas y segmentos de audiencia de Analytics.
title: Informes de A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 14%
---
# Informes de A4T {#a4t-reporting}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cómo funcionan los informes de [!DNL Analytics for Target] (A4T) en [!DNL Analytics] y [!DNL Target], y cómo calcular la confianza sin conexión para las actividades de A4T.

>[!ENDSHADEBOX]

Si se usa [!DNL Adobe Analytics] como el origen de informes de [!DNL Adobe Target] (A4T), se proporciona acceso a [!DNL Analytics] informes para [!DNL Target] actividades. Los informes de una actividad se pueden ver tanto en [!DNL Analytics] como en [!DNL Target]. Para informar sobre las prácticas recomendadas con [!DNL Analytics] para [!DNL Target], consulte [esta página de Adobe Express](https://express.adobe.com/page/Lo3Spm4oBOvwF/).

## Información general {#section_035A62D65608423285D8A5A54731E2C5}

Los informes [!DNL Analytics] y [!DNL Target] miden los participantes (las personas que entran en las pruebas), en lugar de los visitantes del sitio.

Cada vez que un visitante ve contenido de actividad en la página, [!DNL Target] realiza una llamada directa de servidor a servidor a [!DNL Analytics], que incluye la actividad y experiencia que vio el visitante. [!DNL Target] también llama a [!DNL Analytics] cada vez que se realiza la conversión. [!DNL Analytics] agrega la conversión como un nuevo evento [!DNL Analytics] específico denominado &quot;Conversión de actividad&quot;, del que se hace seguimiento junto con los demás datos que [!DNL Analytics] recopila.

Cuando se usa la operación **[!UICONTROL Select]** y el informe se ordena en *Participantes*, solo se muestran en los informes las experiencias que recibieron participantes durante el período de tiempo seleccionado.

>[!NOTE]
>
>Los informes con tecnología de [!DNL Target] tienen una latencia de cuatro minutos. En el caso de las actividades con tecnología A4T, tanto en los informes [!DNL Target] como en el [!DNL Analytics], pueden pasar hasta 24 horas desde que se guardó inicialmente la actividad antes de que los datos del informe se puedan desglosar por experiencias. Los datos recopilados durante las primeras 24 horas siguen siendo precisos y se asignan a la experiencia correcta.

## Informes en Analytics {#analytics}

Una vez habilitada la integración de A4T, [!DNL Analytics] proporciona varias dimensiones y métricas para los informes de A4T.

### Dimensiones

| Dimensión | Descripción |
|---|---|
| **[!UICONTROL Analytics for Target]** | El ID principal que se pasa a través de la integración. El formato de esta dimensión es `Activity ID:Experience ID:3rd ID`. Las demás dimensiones son clasificaciones de esta dimensión. |
| **[!UICONTROL Actividades de Target]** | Una clasificación de la dimensión **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Experiencias de destino]** | Una clasificación de la dimensión **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Actividad de Target]** > **[!UICONTROL Experiencia]** | Una clasificación de la dimensión **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL 3er ID]** | Se puede ignorar. |

### Métricas

| Métrica | Descripción |
|---|---|
| **[!UICONTROL Impresiones de actividad]** | Coincide con el número **[!UICONTROL Participantes]** en el informe [!DNL Target]. |
| **[!UICONTROL Conversiones de actividades]** | Coincide con el número **[!UICONTROL Conversiones personalizadas]** del informe [!DNL Target]. |

En [!DNL Analysis Workspace], use el panel **[!UICONTROL Analytics for Target]** para analizar [!DNL Target] actividades y experiencias con confianza y alza. Para obtener más información, consulte [Panel de Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=es).

>[!IMPORTANT]
>
>Si el informe **[!UICONTROL Actividades de Target]** de [!DNL Analytics] enumera &quot;sin especificar&quot; en lugar de enumerar las actividades, se requiere una actualización de la cuenta aprovisionada. Póngase en contacto con Atención al cliente para resolver este problema.

Para obtener información detallada y ejemplos, abra el tutorial [Analytics &amp; Target: Prácticas recomendadas de análisis](https://express.adobe.com/page/Lo3Spm4oBOvwF/) proporcionado por Adobe Experience League.

## Informes en [!DNL Target] {#section_C0D1F17F88374B6690BF904D7B83B42E}

Cuando se usa [!DNL Analytics] como origen de informes, los informes de [!DNL Target] muestran los datos recopilados de [!DNL Analytics]. El informe difiere un poco de otros [!DNL Target] informes:

* La lista **[!UICONTROL Audiencias]** muestra las audiencias disponibles para el grupo de informes [!DNL Analytics].
* La lista **[!UICONTROL Métrica]** muestra todas las métricas disponibles a través de [!DNL Analytics], incluidas las métricas personalizadas o calculadas generadas en [!DNL Analytics].
* Cualquier número que aumente se muestra como positivo en el informe, incluso cuando no se desea. Por ejemplo, aunque el objetivo sea una tasa de salida hacia otro sitio menor, se muestra una tasa de salida hacia otro sitio más alta como la ganadora con la elevación más alta. Tenga en cuenta estas métricas y otras similares, y si es preferible un aumento o una disminución, al tomar decisiones basadas en los informes.

Se puede aplicar una métrica o una audiencia al informe en [!DNL Target] después de que la actividad haya comenzado o incluso después de que la prueba haya finalizado. No es necesario saber de antemano exactamente qué medir. El informe completo [!DNL Analytics] se puede ver directamente desde la página del informe de actividad.

## Creación de actividad {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

Durante la creación de la actividad, se debe especificar un objetivo para la actividad en la página **[!UICONTROL Configuración]**. Este objetivo se convierte en la métrica predeterminada para el informe y siempre se enumera como la primera opción en el selector de métricas. No se pueden seleccionar segmentos para informes como en una actividad [!DNL Target] normal, ya que una prueba con [!DNL Analytics] usa [!DNL Adobe Analytics] segmentos en lugar de [!DNL Target] audiencias. Para ver el procedimiento completo, consulte [Crear una actividad que use Analytics como fuente de informes](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md).

## Cálculos de confianza sin conexión {#section_B34BD016C8274C97AC9564F426B9607E}

Los intervalos de confianza para A4T se pueden calcular sin conexión con el archivo de Excel [!DNL Target] [Calculadora de confianza completa](/help/main/assets/complete_confidence_calculator.xlsx). El cálculo requiere una exportación de datos de [!DNL Analytics].

### Cálculo de la confianza {#offline-concept}

Para A4T, se usa un cálculo [Welch t-test](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} para variables continuas (en lugar de métricas binarias). En [!DNL Analytics], siempre se realiza el seguimiento de un visitante y se cuentan todas las acciones realizadas. Por lo tanto, si un visitante compra varias veces o alcanza una métrica de éxito varias veces, se cuentan las visitas adicionales. Esto convierte la métrica en una variable continua.

Para realizar el cálculo de la prueba t de Welch, se requiere la &quot;suma de los cuadrados&quot; para calcular la varianza, que se utiliza en el denominador de la estadística t. [Cálculos estadísticos en Pruebas A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md) explica los detalles de las fórmulas matemáticas utilizadas. La suma de los cuadrados se puede recuperar de [!DNL Analytics]. Para obtener la suma de los datos de los cuadrados, se necesita una exportación de nivel de visitante para la métrica que se está optimizando durante un período de tiempo de muestra.

Por ejemplo, al optimizar a vistas de página por visitante, exporte una muestra del número total de vistas de página por visitante durante un lapso de tiempo especificado, tal vez un par de días (unos pocos miles de puntos de datos es todo lo que se necesita). A continuación, cuadre cada valor y sume los totales (el orden de las operaciones es crítico aquí). Este valor “suma de los cuadrados” se utiliza en la calculadora de confianza completa. Para estos valores, utilice la sección “ingresos” de dicha hoja de cálculo.

### Exportar datos de nivel de visitante {#export-visitor-data}

Los pasos siguientes utilizan la característica de exportación de datos [!DNL Analytics] para solicitar los datos de nivel de visitante.

1. Iniciar sesión en [!DNL Adobe Analytics].

1. Haga clic en **[!UICONTROL Herramientas]** > **[!UICONTROL Data Warehouse]**.

1. En la pestaña **[!UICONTROL Solicitud de Data Warehouse]**, rellene los campos. Para obtener más información acerca de cada campo, consulte &quot;Descripciones de Data Warehouse&quot; en [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=es).

   +++ Campos de solicitud de Data Warehouse

   | Campo | Instrucciones |
   |---|---|
   | **[!UICONTROL Nombre de la solicitud]** | Especifique un nombre para la solicitud. |
   | **[!UICONTROL Fecha de informes]** | Especifica un periodo de tiempo y una granularidad. |
   | **[!UICONTROL Segmentos disponibles]** | Aplique un segmento, según sus necesidades. |
   | **[!UICONTROL Desgloses]** | Seleccione las dimensiones que desee. Estándar está listo para usarse (OOTB), mientras que Personalizado incluye eVars y props. |
   | **[!UICONTROL Métricas]** | Seleccione las métricas que desee. Estándar es el valor predeterminado, mientras que Personalizado incluye eventos personalizados. |
   | **[!UICONTROL Vista previa del informe]** | Revise la configuración antes de programar el informe. |
   | **[!UICONTROL Programar envío]** | Introduzca una dirección de correo electrónico a la que enviar el archivo, asigne un nombre a este y, a continuación, seleccione **[!UICONTROL Enviar inmediatamente]**. |

   **[!UICONTROL Fecha de informe]**: como práctica recomendada, elija no más de una hora o un día de datos para la primera solicitud. Los archivos Data Warehouse tardan más en procesarse cuanto más largo sea el período de tiempo solicitado, por lo que siempre es recomendable solicitar primero un período de tiempo pequeño de datos para asegurarse de que el archivo devuelva el resultado esperado. A continuación, vaya al Administrador de solicitudes, duplique la solicitud y solicite más datos la segunda vez. Además, si la granularidad se cambia a cualquier valor distinto de &quot;Ninguno&quot;, el tamaño del archivo aumenta de forma drástica.

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL Desgloses]**: Se recomienda usar &quot;ID de visitante&quot; si se necesita información de nivel de ID de visitante en lugar de &quot;ID de visitante de Experience Cloud&quot;.

   * ID de visitante es el ID final utilizado por [!DNL Analytics]. Es AID (si el cliente es heredado) o MID (si el cliente es nuevo o ha borrado las cookies desde que se inició el servicio de ID de visitante de MC).
   * El ID de visitante de Experience Cloud solo se establece para los clientes que son nuevos o que han borrado las cookies desde que se inició el servicio de ID de visitante de MC.

   **[!UICONTROL Vista previa del informe]**:

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL Programar envío]**: El archivo se puede enviar a través de FTP en **[!UICONTROL Opciones de envío avanzadas]**.

   ![Programar envío](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. Haga clic en **[!UICONTROL Solicitar este informe]**.

   El envío de archivos puede tardar hasta 72 horas, dependiendo de la cantidad de datos solicitados. El progreso de la solicitud se puede comprobar en cualquier momento haciendo clic en **[!UICONTROL Herramientas]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL Administrador de solicitudes]**. Para volver a solicitar datos que se solicitaron anteriormente, duplique la solicitud antigua del **[!UICONTROL Administrador de solicitudes]**.

Para obtener más información sobre el [!DNL Data Warehouse], vea los siguientes vínculos en la documentación de ayuda de [!DNL Analytics]:

* [Crear una solicitud del Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=es)
* [Prácticas recomendadas de Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=es)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
