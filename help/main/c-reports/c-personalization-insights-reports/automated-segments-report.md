---
keywords: Segmentación;informes de AP;informes de personalización automatizada;segmentación automática;informe de segmentación automática;personalización;perspectivas;segmentos automatizados;faq;preguntas más frecuentes
description: Descubra cómo los distintos segmentos definidos por los modelos de personalización de Adobe [!DNL Target] responden a las ofertas y experiencias de la actividad mediante el informe Segmentos automatizados.
title: ¿Qué es el informe Segmentos automatizados?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '2351'
ht-degree: 56%
---
# Informe [!UICONTROL Segmentos automatizados]

Información sobre el informe [!UICONTROL Segmentos automatizados], uno de los dos informes especializados disponibles para los usuarios de las actividades [!UICONTROL Automated Personalization] (AP) y [!UICONTROL Segmentación automática] (AT).

>[!NOTE]
>
>Tenga en cuenta lo siguiente al usar [!UICONTROL Personalization Insights] informes:
>
>* Las actividades de AP y AT están disponibles como parte de la solución [!DNL Target Premium]. No se incluyen en [!DNL Target Standard] sin una licencia [!DNL Target Premium].
>
>* Los informes de [!UICONTROL Personalization Insights] solo están disponibles para las actividades AP y AT que usan un objetivo de optimización de conversión. Tampoco se admiten las actividades en las que el objetivo de optimización se cambió a la conversión de ingresos después de que la actividad ya estaba activa.
>
>* Los informes de [!UICONTROL Personalization Insights] solo están disponibles si el [!UICONTROL Objetivo principal] está seleccionado en la lista desplegable [!UICONTROL Métrica del informe].
>
>* Los informes de [!UICONTROL Personalization Insights] solo son compatibles con el [entorno predeterminado](/help/main/administrating-target/hosts.md).
>
>* Los informes de [!UICONTROL Personalization Insights] se generan solamente para las actividades que están en estado [!UICONTROL Activo] y que han sido activadas y reciben tráfico durante al menos 15 días.

Los distintos visitantes responden de forma diferente a las ofertas y experiencias de su actividad AP/AT. Este informe muestra cómo los distintos segmentos automatizados definidos por los modelos de personalización de Target respondieron a las ofertas y experiencias de la actividad.

## Acceso al informe Segmentos automatizados {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

1. Haga clic en **[!UICONTROL Actividades]** y luego haga clic en la actividad [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) o [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) que quiera de la lista.

   Si tiene muchas actividades, haga clic en el icono Filtro (![Icono de filtro](/help/main/assets/icons/Filter.svg) ) para filtrar la lista seleccionando opciones en las listas desplegables [!UICONTROL Tipo], [!UICONTROL Estado], [!UICONTROL Source de informes], [!UICONTROL Compositor de experiencias], [!UICONTROL Tipo de métricas] y [!UICONTROL Source de actividades].

1. Haga clic en **[!UICONTROL Informes]**.

   Se muestra el informe [Resumen de Automated Personalization](/help/main/c-reports/personalization-reports/reports-ap.md) o [Resumen de segmentación automática](/help/main/c-reports/personalization-reports/auto-target-summary-report.md), que proporciona información sobre el rendimiento de sus actividades, representadas por el primer icono de pantalla. Los dos iconos adicionales representan los dos informes de [!UICONTROL Personalization Insights]: **[!UICONTROL Segmentos automatizados]** ( ![Informe de segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) y **[!UICONTROL Atributos importantes]** ( ![Icono de Atributos importantes](/help/main/assets/icons/ViewList.svg) ). La segmentación automática tiene un icono de gráfico adicional para la vista gráfica del informe [!UICONTROL Summary].

   >[!IMPORTANT]
   >
   >El informe [!UICONTROL Segmentos automatizados] no estará disponible hasta al menos 15 días después de que haya activado su actividad. Durante este período inicial, no podrás acceder a este informe ni hacer clic en el icono [!UICONTROL Segmentos automatizados]. Después de que hayan transcurrido 15 días, suponiendo que haya suficiente tráfico personalizado en su actividad, el informe [!UICONTROL Segmentos automatizados] estará disponible.

1. Transcurridos 15 días a partir de la activación de la actividad, puede hacer clic en el icono **[!UICONTROL Segmentos automatizados.]**

1. Seleccione el intervalo de fechas deseado.

   A diferencia del informe [!UICONTROL Resumen] (informes de rendimiento), [!UICONTROL Personalization Insights], incluidos [!UICONTROL Segmentos automatizados], solo están disponibles para intervalos de fechas fijos: 15 días, 30 días y 60 días. Estos intervalos de fechas fijos permiten que [!UICONTROL Perspectivas de personalización] utilice un intervalo de datos lo bastante grande como para reducir la probabilidad de que se obtengan perspectivas a partir de un patrón de actividad breve. Las dos opciones que tiene para el intervalo de fechas son “Fecha de finalización” y “Duración”. Observará que &quot;Inicio&quot; está atenuado. La fecha de inicio cambia automáticamente según las selecciones que realice para la fecha de finalización y la duración.

   Puede acceder a los intervalos de fechas fijos disponibles desde la lista desplegable [!UICONTROL Intervalo de fechas preestablecido].

1. Revise los datos del informe [!UICONTROL Segmentos automatizados].

1. (Opcional) Haga clic en el icono **[!UICONTROL Descargar]** (![Icono de descarga](/help/main/assets/icons/Download.svg) ) para [descargar el informe en formato CSV](/help/main/c-reports/c-report-settings/report-settings.md#section_77E65C50BAAF4AB79242DB3A8778ADEF) para su análisis en Excel y otras herramientas.

   >[!NOTE]
   >
   >El informe de la interfaz de usuario de Perspectivas de personalización contiene información seleccionada. La descarga de CSV para el informe Segmentos automatizados contiene detalles adicionales. La descarga del informe Segmentos automatizados incluye segmentos automatizados adicionales que se suman a los ya incluidos en la interfaz de usuario, así como información sobre el comportamiento de dichos segmentos ante sus ofertas o experiencias.

## Interpretación del informe Segmentos automatizados

La tabla siguiente explica cómo se interpreta el informe y describe sus elementos:

| Elemento | Detalles |
|--- |--- |
| Panel lateral izquierdo | El panel lateral izquierdo enumera hasta 100 de los &quot;segmentos automatizados&quot; más grandes identificados por los modelos de personalización de Target para esta actividad. Un “segmento automatizado” es como un público, pero se define mediante modelos de personalización de Target en vez de hacerlo el experto en marketing. Cada segmento automatizado está formado por valores (o intervalos de valores) específicos de atributos específicos.<br>Los segmentos automatizados pueden superponerse. Los segmentos automatizados se pueden definir mediante uno, dos, tres o cuatro atributos. Consulte los ejemplos siguientes para obtener más detalles.<br>Para obtener más información sobre los modelos de personalización de Target, consulte [Algoritmo de bosque aleatorio](/help/main/c-activities/t-automated-personalization/algo-random-forest.md). Para obtener más información sobre los atributos que utilizan los modelos de personalización de Target para crear segmentos automatizados, consulte [Recopilación de datos para algoritmos de personalización de Target](/help/main/c-activities/t-automated-personalization/ap-data.md). |
| Gráfico central | Los gráficos centrales muestran el rendimiento del contenido de su actividad para el segmento automatizado resaltado. Cuando hace clic en diferentes segmentos del panel izquierdo, los gráficos centrales se actualizan. |
| Gráficos circulares | Los gráficos circulares de la parte superior del panel central muestran el tamaño del segmento automatizado, así como la cantidad total de visitas personalizadas en la actividad. Las visitas personalizadas solo incluyen el tráfico para el que el modelo de personalización de Target seleccionó la oferta o experiencia. Excluyen el tráfico de control, el tráfico servido por el modelo ganador general y el tráfico aleatorio utilizado para continuar la formación de los modelos. El tamaño del segmento se basa únicamente en las visitas personalizadas.<br>![Gráfico circular](/help/main/c-reports/assets/pie.png) |
| Gráfico de barras de eje doble | El gráfico de barras de eje doble incluye información sobre visitas y conversiones para cada oferta o experiencia y para ese segmento automatizado específico. |
| Barra rosa | La barra rosa representa la tasa de conversión y utiliza el eje inferior del gráfico. Puede pasar el puntero del ratón sobre la barra para obtener más información. |
| Barra azul | La barra azul representa el número de visitas y utiliza el eje superior del gráfico. Puede pasar el puntero del ratón sobre la barra para obtener más información. |
| Línea de puntos gris | La línea de puntos gris representa la tasa de conversión para todas las visitas personalizadas en la actividad, todas las ofertas/experiencias y todos los segmentos automatizados. |

**Ejemplo 1 de segmento automatizado**

Este segmento automatizado se define mediante un único atributo. Los visitantes incluidos en este segmento automatizado vieron esta actividad de AP en un día laborable, pero fuera de los horarios de trabajo habituales, o en un fin de semana.

![Ejemplo de informe Segmentos automatizados 1](/help/main/c-reports/assets/automated_segment_example_1.png)

**Ejemplo 2 de segmento automatizado**

Este segmento automatizado se define mediante dos atributos. Los visitantes incluidos en este segmento automatizado que vieron esta actividad de AP tenían menos de tres visualizaciones de página en su visita actual y se encontraban entre las latitudes 42,57 y 47,29 (aproximadamente, entre New Hampshire/Oregón y Washington/Maine para una empresa estadounidense).

![Ejemplo de informe Segmentos automatizados 2](/help/main/c-reports/assets/automated_segment_example_2.png)

## PF sobre Segmentos automatizados {#section_740910A52FA646B4AC9452F98C2F5719}

**Los informes de Perspectivas de personalización aún no están disponibles para mi actividad. ¿A qué se debe?**

Existen varias razones para que los informes de [!UICONTROL Perspectivas de personalización] aún no estén disponibles para su actividad:

* No han transcurrido 15 días desde que activó la actividad. Los informes Segmentos automatizados y Atributos importantes no estarán disponibles hasta al menos 15 días después de que haya iniciado la actividad. Durante este periodo inicial, no podrá acceder a estos informes ni hacer clic en los iconos Segmentos automatizados y Atributos importantes.
* La actividad no tuvo suficiente tráfico durante el periodo de tiempo especificado. Transcurridos 15 días, y suponiendo que haya tráfico personalizado suficiente en la actividad para crear los modelos de personalización, estarán disponibles los informes Segmentos automatizados y Atributos importantes.
* Su actividad tiene un objetivo de optimización de ingresos. En la actualidad, [!UICONTROL Personalization Insights] solo está disponible para las actividades de objetivos de optimización de conversión. Adobe añadirá compatibilidad para las actividades de objetivos de optimización de ingresos en una versión futura.

¿**Qué es un atributo?**

Un atributo es información sobre un visitante o sobre su visita específica que los algoritmos de personalización utilizan para aprender a personalizar el tráfico. Por ejemplo, un atributo podría ser el tipo de navegador, la ubicación, la hora del día de la visita, etcétera.

Para obtener más información sobre qué atributos utiliza [!DNL Target] en sus modelos de personalización, consulte [Recopilación de datos para algoritmos de personalización de Target](/help/main/c-activities/t-automated-personalization/ap-data.md). Para obtener más información sobre cómo cargar nuevos atributos en Target para usarlos en modelos de personalización de Target, consulte [Métodos para introducir datos a Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=es){target=_blank}.

**¿Qué es un segmento automatizado?**

Un “segmento automatizado” es como un público, pero se define mediante modelos de personalización de Target en vez de hacerlo el experto en marketing.

Un segmento automatizado está formado por valores (o intervalos de valores) específicos de atributos específicos. Consulte el paso 5 anterior para ver ejemplos de segmentos automatizados. Los segmentos pueden superponerse.

Para obtener más información acerca del algoritmo de personalización de bosque aleatorio, que es la base de los modelos de personalización de Target, vea [Algoritmo de bosque aleatorio](/help/main/c-activities/t-automated-personalization/algo-random-forest.md).

**¿Qué decide el orden de los segmentos automatizados?**

Para cada segmento se calcula una puntuación en función de su tamaño y de su desempeño ante el contenido de la actividad. La combinación de estas entradas determina el orden de los segmentos automatizados, de manera que los segmentos más grandes y con diferencias mayores en la respuesta ante los distintos contenidos aparecen más arriba en la lista de segmentos.

**¿Por qué todas las tarjetas en una experiencia AP de varias tarjetas muestran la misma tasa de conversión cuando se usa &quot;Cualquier tarjeta en la que se hizo clic&quot;?**

En [!UICONTROL Automated Personalization], la optimización y la creación de informes se evalúan en el nivel de experiencia, no en el nivel de componente o tarjeta individual. La métrica de éxito [!UICONTROL Cualquier tarjeta en la que se hizo clic] registra una conversión cuando un visitante hace clic al menos en una tarjeta de la experiencia.
Dado que el clic se atribuye a la experiencia en su conjunto, todas las tarjetas de dicha experiencia pueden mostrar los mismos recuentos de conversión y tasas de conversión en los informes, incluidos los [!UICONTROL segmentos automatizados]. Este comportamiento es esperable y refleja la manera en que [!UICONTROL Automated Personalization] optimiza las combinaciones de contenido en lugar de las tarjetas individuales.

**¿Por qué solo algunas de mis ofertas y experiencias aparecen en el informe Segmentos automatizados?**

Las actividades de AP y AT crean un modelo por oferta (en el caso de AP) y un modelo por experiencia (en el caso de AT). Estas actividades comienzan a servir tráfico personalizado y crean sus [!UICONTROL Perspectivas de personalización] con solo dos modelos construidos. Si no ve todas sus ofertas o experiencias en [!UICONTROL Personalization Insights], es probable que no tenga modelos creados para esas ofertas o experiencias específicas. Puede comprobar el informe [!UICONTROL Resumen] de su actividad y ver si hay un icono de reloj junto a esa oferta o experiencia. Este icono indica que los modelos aún no están creados para esa oferta o experiencia.

**¿Por qué, para un determinado segmento automatizado, algunas ofertas o experiencias con una tasa de conversión menor que otras reciben una mayor cantidad de tráfico?**

Existen varias causas potenciales para que una oferta o experiencia con una tasa de conversión menor pueda tener más visitas dentro de un segmento automatizado, como las siguientes:

* Hay un número de vistas pequeño para algunas o para todas las ofertas o experiencias en un segmento automatizado concreto.
* Actividades de menor volumen en las que determinadas ofertas y experiencias carecen de modelos construidos, o para las que se construyeron modelos antes para unas ofertas y experiencias que para otras.
* Las reglas de segmentación de una oferta específica indican qué visitantes pueden ver cada oferta o experiencia.

**¿La información que aparece en los informes [!UICONTROL Segmentos automatizados] y [!UICONTROL Atributos importantes] es la misma que la que aparece en la descarga CSV?**

No, el informe Interfaz de usuario contiene información seleccionada. La descarga de CSV contiene detalles adicionales. La descarga del informe Perspectivas de segmentos automatizados incluye segmentos automatizados adicionales que se suman a los ya incluidos en la interfaz de usuario, así como información sobre el comportamiento de dichos segmentos ante sus ofertas o experiencias. El informe Atributos importantes incluye los 100 principales atributos de visitante y su importancia relativa, mientras que Interfaz de usuario solo incluye los 10 principales atributos de visitante.

**¿Puedo ver [!UICONTROL Personalization Insights] para un intervalo de fechas personalizado?**

Los informes de Personalization Insights (tanto [!UICONTROL Segmentos automatizados] como [!UICONTROL Atributos importantes]) solo están disponibles para intervalos de fechas fijos: 15 días, 30 días y 60 días. Estos intervalos de fechas fijos permiten que [!UICONTROL Perspectivas de personalización] utilice un intervalo de datos lo bastante grande como para reducir la probabilidad de que se obtengan perspectivas a partir de un patrón de actividad breve. Puede seleccionar estas duraciones para cualquier fecha de finalización (mientras haya datos suficientes en la actividad para satisfacer la duración).

**¿Cómo se crea [!UICONTROL Personalization Insights]?**

[!UICONTROL Perspectivas de personalización] se crea empleando una técnica de Adobe con patente en trámite llamada MAGIX (Model Agnostic Globally Interpretable Explanations). Puede obtener más información sobre MAGIX en el artículo publicado por el equipo de investigación de Adobe en el [sitio web de arXiv.org](https://arxiv.org/abs/1706.07160).

**¿Por qué los datos totales de tráfico de visitantes en el informe [!UICONTROL Segmentos automatizados] no coinciden con mi informe de resumen/rendimiento de AP o AT?**

Los informes de [!UICONTROL Personalization Insights] solo incluyen visitantes que vieron un fragmento de contenido seleccionado por los modelos de personalización de Target (es decir, no considera el tráfico de control ni el tráfico servido por el modelo ganador general). Este tipo de tráfico se denomina tráfico &quot;personalizado&quot;. El informe Resumen de rendimiento de AP/AT incluye el tráfico de control y el tráfico &quot;segmentado&quot;. El tráfico segmentado incluye el tráfico personalizado, así como también el tráfico servido mediante el modelo ganador general y elementos de tráfico aleatorios que se utilizan para profundizar en el aprendizaje.

**¿Los segmentos automatizados son mutuamente excluyentes?**

No, existe superposición entre los segmentos automatizados.

**¿Está disponible la información de [!UICONTROL Personalization Insights] para los objetivos de modelado basados en los ingresos o para el objetivo principal?**

En este momento, [!UICONTROL Perspectivas de personalización] solo está disponible para actividades de optimización de la conversión. Adobe añadirá compatibilidad para las actividades de objetivos de optimización de ingresos en una versión futura.

**¿De qué maneras puedo aprovechar la información de Perspectivas de personalización?**

* Descubra nuevas audiencias a las que dirigirse: Si ve un segmento automatizado concreto que funciona bien, puede considerar la posibilidad de crear una audiencia para poder reutilizar ese segmento en otros informes.
* Pruebe su hipótesis sobre qué tipo de visitantes responden a cuál de sus experiencias.
* Descubra qué contenido funcionó para cada tipo de visitante: ¿qué ofertas fueron las responsables de atraer a un tipo concreto de visitantes?
* Identifique el contenido de bajo rendimiento.
* Averigüe qué atributos resultaron más importantes para el aprendizaje del modelo.
* Vea qué atributos se utilizan en los modelos de personalización y qué importancia tienen.
* Identifique oportunidades para incluir nuevos puntos de datos que puede pasar a Target para profundizar en la personalización.

**¿Hay alguna lógica en el orden en que aparecen los atributos en una tarjeta de segmento?**

No, el orden de las tarjetas se basa solamente en una clasificación descrita anteriormente. El orden de los atributos dentro de una tarjeta no se basa en ninguna lógica.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
