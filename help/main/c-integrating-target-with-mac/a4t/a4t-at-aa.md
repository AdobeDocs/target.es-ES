---
keywords: a4t;A4T;Analytics como fuente de informes para Target;analytics para Target
description: Aprenda a crear actividades de [!UICONTROL Asignación automática] y [!UICONTROL Segmentación automática] en [!DNL Target] que usen [!DNL Analytics] como fuente de informes (A4T).
title: Compatibilidad de A4T con [!UICONTROL Asignación automática] y [!UICONTROL Segmentación automática] actividades
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# Compatibilidad de A4T con [!UICONTROL Asignación automática] y [!UICONTROL Segmentación automática] actividades {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar las actividades de **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]** que usan [!DNL Analytics] como fuente de informes (A4T), qué métricas de objetivo son compatibles y qué limitaciones se aplican.

>[!ENDSHADEBOX]

La integración de [!DNL Adobe Target] a [!DNL Adobe Analytics], conocida como [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), admite las actividades **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]**. La integración con A4T hace posible lo siguiente:

* La capacidad de bandido multibrazo de [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) dirige el tráfico a las experiencias ganadoras.
* El algoritmo de aprendizaje automático [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) elige la mejor experiencia para cada visitante. **[!UICONTROL Segmentación automática]** elige la mejor experiencia según el perfil, el comportamiento y el contexto de cada usuario, mientras usa una métrica de objetivos de [!DNL Adobe Analytics] y las capacidades de análisis e informes de [!DNL Adobe Analytics].

## Antes de empezar {#before-you-begin}

Se debe implementar A4T [para su uso con pruebas A/B y actividades de segmentación de experiencias](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Cuando se usa `analyticsLogging = client_side`, el valor `sessionId` también se debe pasar a [!DNL Analytics]. Para obtener más información, consulte [Informes de Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=es){target=_blank}.

## Configuración de la actividad {#set-up-activity}

Los pasos siguientes crean una actividad de **[!UICONTROL asignación automática]** o **[!UICONTROL segmentación automática]** que usa [!DNL Analytics] como fuente de informes.

1. Mientras [crea una actividad **[!UICONTROL Prueba A/B]**](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md), haz clic en el control de **[!UICONTROL Asignación de tráfico]** en la página **[!UICONTROL Segmentación]** y, a continuación, elige **[!UICONTROL Asignación automática a la mejor experiencia]** o **[!UICONTROL Segmentación automática para experiencias personalizadas]** en el panel derecho.

   ![Configuración del método de asignación de tráfico](/help/main/c-activities/assets/auto-target.png)

   Para obtener más información sobre los métodos, consulte la [[!UICONTROL descripción general de la asignación automática]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) y la [descripción general de la segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md). Para obtener instrucciones paso a paso, consulte [Crear una actividad de asignación automática](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) y [Crear una actividad de segmentación automática](/help/main/c-activities/auto-target/create-auto-target.md).

1. En la página **[!UICONTROL Objetivos y configuración]**, seleccione **[!UICONTROL Adobe Analytics]** para **[!UICONTROL Reporting Source]** y, a continuación, seleccione la empresa y el grupo de informes que corresponden al objetivo de optimización.

   ![Sección Reporting Source en la página Objetivos y configuración](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. Especifique el servidor de seguimiento y la zona protegida.

1. Elija una métrica de **[!UICONTROL Objetivo principal]**. Para los tipos de métrica, consulte [Métricas de objetivo admitidas](#supported).

   * Para usar [!DNL Adobe Target] para especificar el objetivo de optimización, elija **[!UICONTROL Conversión]**.
   * Para usar una métrica de [!DNL Analytics] como objetivo de optimización, elige **[!UICONTROL Usar una métrica de Analytics]** y luego selecciona una métrica de [!DNL Analytics]. Se puede usar una métrica de conversión [!DNL Analytics] lista para usar o un evento personalizado [!DNL Analytics].

1. Guarde y active la actividad.

   **[!UICONTROL Asignación automática]** utiliza la métrica seleccionada para optimizar la actividad, lo que lleva a los visitantes a la experiencia que maximiza la métrica de objetivo. **[!UICONTROL Segmentación automática]** usa la métrica seleccionada para optimizar la actividad y así los visitantes obtendrán una mejor experiencia personalizada.

1. Use la ficha **[!UICONTROL Informes]** para ver los informes de la actividad según las métricas [!DNL Adobe Analytics] seleccionadas. Haga clic en **[!UICONTROL Ver en Analytics]** para analizar más a fondo los datos y segmentar los datos de informes.

## Métricas de objetivo admitidas {#supported}

**[!UICONTROL A4T]** para **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]** permite cualquiera de los siguientes tipos de métricas como métrica de objetivo principal para la optimización:

* [!DNL Adobe Target] métricas de conversión
* [!DNL Adobe Analytics] métricas de conversión
* [!DNL Adobe Analytics] eventos personalizados

>[!NOTE]
>
>Una vez seleccionada la opción **[!UICONTROL Usar una métrica de Analytics]**, seleccione **[!UICONTROL Maximizar tasa de conversión de visitantes únicos]** para ver las métricas de conversión de [!DNL Adobe Analytics] disponibles y **[!UICONTROL Maximizar valor de métrica por visitante]** para explorar [!DNL Adobe Analytics] eventos personalizados.

[!DNL Target] permite métricas basadas en eventos binomiales o en eventos continuos cuando se usa **[!UICONTROL A4T]** para las actividades **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]**.

| Tipo de métrica | Descripción | Ejemplos |
|---|---|---|
| Métricas basadas en eventos binomiales | Un evento binomial se produce o no. Estos eventos también se denominan eventos Bernoulli, binarios o discretos. | Un clic, una conversión y un pedido |
| Métricas basadas en eventos continuos | Estas métricas también se denominan métricas no binomiales o no Bernoulli. | Ingresos, número de productos pedidos, duración de la sesión, número de vistas de página en la sesión |

### Métricas no admitidas {#unsupported-metrics}

>[!IMPORTANT]
>
>A partir de la versión de [!DNL Adobe Target Standard/Premium] 22.15.1 (8 y 9 de marzo de 2023), [!DNL Target] sigue admitiendo las actividades existentes con las métricas que ahora no son compatibles (enumeradas en las tablas siguientes). A partir del 9 de septiembre de 2023, estas métricas ya no serán compatibles con las actividades existentes, y todas las actividades que utilicen métricas no compatibles se suspenderán para forzar la migración de las actividades existentes al nuevo comportamiento.

+++ Impacto en [!UICONTROL actividades de asignación automática]

| Nombre de la métrica | Ya no es compatible con: |
| --- | --- |
| **[!UICONTROL averagepagedepth]** | Tasa de conversión, Maximizar valor de métrica |
| **[!UICONTROL averagetimespentonsite]** | Tasa de conversión, Maximizar valor de métrica |
| **[!UICONTROL rebotar]** | Tasa de conversión, Maximizar valor de métrica |
| **[!UICONTROL devoluciones]** | Tasa de conversión, Maximizar valor de métrica |
| **[!UICONTROL entradas]** | Tasa de conversión, Maximizar valor de métrica |
| **[!UICONTROL salidas]** | Tasa de conversión, Maximizar valor de métrica |
| **[!UICONTROL vistas de página]** | Maximizar valor de métrica |
| **[!UICONTROL recargas]** | Maximizar valor de métrica |
| **[!UICONTROL visitantes]** | Tasa de conversión, Maximizar valor de métrica |
| **[!UICONTROL visitas]** | Maximizar valor de métrica |

+++

+++ Impacto en [!UICONTROL actividades de Segmentación automática]

| Nombre de la métrica | Ya no es compatible con: |
| --- | --- |
| **[!UICONTROL movimientos de carro]** | Maximizar valor de métrica |
| **[!UICONTROL vistas de página]** | Maximizar valor de métrica |
| **[!UICONTROL visitantes]** | Tasa de conversión, Maximizar valor de métrica |
| **[!UICONTROL visitas]** | Maximizar valor de métrica |

+++

## Limitaciones y notas {#limitations}

Algunas limitaciones y notas se aplican a las actividades **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]**. Se aplican otras limitaciones y notas a un tipo de actividad u otro.

### Asignación automática y segmentación automática {#both}

* Cuando [!DNL Adobe Analytics] es la fuente de informes de **[!UICONTROL Asignación automática]** o **[!UICONTROL Segmentación automática]**, los informes siempre se deben ver en [!DNL Analytics].
* No se puede cambiar el origen de los informes de [!DNL Analytics] a [!DNL Target], o al revés, después de activar una actividad.
* Las métricas calculadas no se admiten como métricas de objetivo principal, pero el resultado deseado a menudo se puede lograr seleccionando un evento personalizado como métrica de objetivo principal. Por ejemplo, para optimizar para una métrica como &quot;finalizaciones de formulario por visitante&quot;, seleccione un evento personalizado que corresponda a &quot;finalizaciones de formulario&quot; como métrica de objetivo principal. [!DNL Target] normaliza automáticamente las métricas de conversión por visita para tener en cuenta la distribución desigual del tráfico, por lo que no se necesita una métrica calculada para realizar la normalización.

### Asignación automática {#aa}

+++ Frecuencia de formación

**[!UICONTROL Asignación automática]** modelos continúan entrenándose cada hora, como de costumbre.

+++

+++ Modelos de atribución

[!DNL Target] usa el modelo de atribución predeterminado [!DNL Adobe Analytics] para las actividades **[!UICONTROL Asignación automática]** que usan A4T.

+++

+++ Confianza

La fórmula de confianza que utilizan las actividades **[!UICONTROL Asignación automática]** es diferente de la fórmula que se muestra de forma predeterminada en el panel [!DNL Adobe Analytics] **[!UICONTROL A4T]**. [Como se describe aquí](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), **[!UICONTROL Asignación automática]** usa intervalos de confianza más conservadores que las actividades de **[!UICONTROL Prueba A/B]** normales. Estos niveles de confianza conservadores compensan las repetidas evaluaciones (picos) de los datos. Como resultado, el informe predeterminado de [!DNL Adobe Analytics] muestra intervalos de confianza más estrechos que los intervalos que usa el algoritmo de **[!UICONTROL Asignación automática]**. La experiencia que favorecen los algoritmos se puede determinar a partir de la experiencia que recibe visitantes más únicos.

+++

+++ Estado del ganador

Actualmente, las insignias [&quot;Ningún ganador aún&quot; y &quot;Ganador&quot;](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) no están disponibles en el panel **[!UICONTROL A4T]** en [!DNL Analysis Workspace]. Estas insignias tampoco están disponibles cuando se ve el mismo informe en [!DNL Target]. Se debe ignorar un distintivo de &quot;estrella&quot; ganador que se muestra en un informe [!DNL Target] para una actividad de **[!UICONTROL Asignación automática]** que usa A4T. Este distintivo refleja cálculos de confianza regulares, no los cálculos que usa **[!UICONTROL Asignación automática]**.

+++

### Segmentación automática {#at}

+++ Frecuencia de formación y retraso de datos

**[!UICONTROL Segmentación automática]** modelos continúan entrenando cada 24 horas, como de costumbre. Sin embargo, los datos de evento de conversión procedentes de [!DNL Analytics] se retrasan de seis a 24 horas más. Como resultado, la distribución del tráfico por [!DNL Target] rastrea los últimos eventos registrados en [!DNL Analytics]. Este retraso tiene el mayor efecto en las primeras 48 horas después de activar una actividad por primera vez. Transcurridos cinco días, el rendimiento de la actividad se asemeja más al comportamiento de conversión de [!DNL Analytics].

Considere utilizar **[!UICONTROL Asignación automática]** en lugar de **[!UICONTROL Segmentación automática]** para actividades de corta duración en las que la mayor parte del tráfico se produce dentro de los primeros cinco días de la actividad.

+++

+++ Duración de la sesión

Cuando [!DNL Analytics] es el origen de datos de una actividad de **[!UICONTROL segmentación automática]**, las sesiones finalizan después de que hayan transcurrido seis horas. Las conversiones que se producen después de seis horas no se cuentan.

Para obtener más información, consulte [Modelos de atribución y ventanas retroactivas](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=es).

+++

## Tutoriales {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]** proporciona amplias funcionalidades de análisis, pero se requieren algunas modificaciones en el panel predeterminado de **[!UICONTROL Analytics for Target]** para interpretar correctamente las actividades de **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]**. Las modificaciones son necesarias debido a las diferencias entre las actividades de experimentación (manual A/B y **[!UICONTROL Asignación automática]**) y las actividades de personalización (**[!UICONTROL Segmentación automática]**). Cada uno de los siguientes tutoriales muestra las modificaciones recomendadas para analizar las actividades de [!DNL Analysis Workspace].

| Tipo de actividad | Tutorial |
|---|---|
| **[!UICONTROL Asignación automática]** | [Cómo configurar informes de A4T en Analysis Workspace para actividades de asignación automática](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=es){target=_blank} |
| **[!UICONTROL Segmentación automática]** | [Cómo configurar informes de A4T en Analysis Workspace para actividades de segmentación automática](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=es){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
