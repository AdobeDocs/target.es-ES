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
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '1223'
ht-degree: 30%
---

# Informe [!UICONTROL Segmentos automatizados] {#automated-segments-report}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a acceder e interpretar el informe **[!UICONTROL Segmentos automatizados]**, que muestra cómo diferentes visitantes responden a las ofertas y experiencias de una actividad AP o AT.

>[!ENDSHADEBOX]

El informe **[!UICONTROL Segmentos automatizados]** es uno de los dos informes de **[!UICONTROL Personalization Insights]** disponibles para los usuarios de las actividades **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Segmentación automática]** (AT). Los distintos visitantes responden de forma diferente a las ofertas y experiencias de su actividad AP o AT y este informe muestra la forma en que los distintos segmentos automatizados definidos por los modelos de personalización de [!DNL Target] respondieron a ellas.

Para conocer los requisitos que debe cumplir una actividad para mostrar el informe, consulte [Consideraciones](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Acceso al informe {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Para obtener acceso al informe, siga los pasos indicados en [Acceso a los informes](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) y haga clic en el icono **[!UICONTROL Segmentos automatizados]** ( ![Informe de segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ). El informe no estará disponible hasta al menos 15 días después de que haya activado la actividad.

Los intervalos de fechas disponibles son 15 días, 30 días y 60 días. Al descargar el informe en formato CSV, la descarga incluye segmentos automatizados adicionales que se suman a los ya incluidos en la interfaz de usuario, así como información sobre el comportamiento de dichos segmentos ante sus ofertas o experiencias.

## Interpretación del informe

La tabla siguiente explica cómo se interpreta el informe y describe sus elementos:

| Elemento | Detalles |
|--- |--- |
| Panel lateral izquierdo | El panel lateral izquierdo enumera hasta 100 de los segmentos automatizados más grandes identificados por los modelos de personalización [!DNL Target] para esta actividad. Un segmento automatizado es como una audiencia, pero se define mediante los modelos de personalización de [!DNL Target] en lugar de hacerlo el experto en marketing. Cada segmento automatizado está formado por valores (o intervalos de valores) específicos de atributos específicos.<br>Los segmentos automatizados pueden superponerse. Los segmentos automatizados se pueden definir mediante uno, dos, tres o cuatro atributos. Consulte los ejemplos siguientes para obtener más detalles.<br>Para obtener más información acerca de los modelos de personalización de [!DNL Target], consulte [Algoritmo de bosque aleatorio](/help/main/c-activities/t-automated-personalization/algo-random-forest.md). Para obtener más información sobre los atributos que utilizan los modelos para crear segmentos automatizados, consulte [Recopilación de datos para algoritmos Personalization de Target](/help/main/c-activities/t-automated-personalization/ap-data.md). |
| Gráfico central | Los gráficos centrales muestran el rendimiento del contenido de su actividad para el segmento automatizado resaltado. Cuando hace clic en diferentes segmentos del panel izquierdo, los gráficos centrales se actualizan. |
| Gráficos circulares | Los gráficos circulares de la parte superior del panel central muestran el tamaño del segmento automatizado, así como la cantidad total de visitas personalizadas en la actividad. Las visitas personalizadas solo incluyen el tráfico para el cual el modelo de personalización [!DNL Target] seleccionó la oferta o experiencia. Excluyen el tráfico de control, el tráfico servido por el modelo ganador general y el tráfico aleatorio utilizado para continuar la formación de los modelos. El tamaño del segmento se basa únicamente en las visitas personalizadas.<br>![Gráfico circular](/help/main/c-reports/assets/pie.png) |
| Gráfico de barras de eje doble | El gráfico de barras de eje doble incluye información sobre visitas y conversiones para cada oferta o experiencia y para ese segmento automatizado específico. |
| Barra rosa | La barra rosa representa la tasa de conversión y utiliza el eje inferior del gráfico. Puede pasar el puntero del ratón sobre la barra para obtener más información. |
| Barra azul | La barra azul representa el número de visitas y utiliza el eje superior del gráfico. Puede pasar el puntero del ratón sobre la barra para obtener más información. |
| Línea de puntos gris | La línea de puntos gris representa la tasa de conversión de todas las visitas personalizadas en la actividad, en todas las ofertas o experiencias y en los segmentos automatizados. |

### Ejemplo 1 de segmento automatizado

Este segmento automatizado se define mediante un único atributo. Los visitantes incluidos en este segmento automatizado vieron esta actividad de AP en un día laborable, pero fuera de los horarios de trabajo habituales, o en un fin de semana.

![Ejemplo de informe Segmentos automatizados 1](/help/main/c-reports/assets/automated_segment_example_1.png)

### Ejemplo 2 del segmento automatizado

Este segmento automatizado se define mediante dos atributos. Los visitantes incluidos en este segmento automatizado que vieron esta actividad de AP tenían menos de tres visualizaciones de página en su visita actual y se encontraban entre las latitudes 42,57 y 47,29 (aproximadamente, entre New Hampshire/Oregón y Washington/Maine para una empresa estadounidense).

![Ejemplo de informe Segmentos automatizados 2](/help/main/c-reports/assets/automated_segment_example_2.png)

## Preguntas más frecuentes

Las siguientes preguntas se aplican al informe **[!UICONTROL Segmentos automatizados]**. Para ver las preguntas que se aplican a ambos informes de **[!UICONTROL Personalization Insights]**, consulte [Preguntas más frecuentes](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ ¿Qué es un segmento automatizado?

Un segmento automatizado es como una audiencia, pero se define mediante los modelos de personalización de [!DNL Target] en lugar de hacerlo el experto en marketing.

Un segmento automatizado está formado por valores (o intervalos de valores) específicos de atributos específicos. Ver los ejemplos de [Interpretar el informe](#interpret-the-report). Los segmentos automatizados no se excluyen mutuamente: hay superposición entre ellos.

Para obtener más información acerca del algoritmo de personalización de bosque aleatorio, que es la base de los modelos de personalización de [!DNL Target], vea [Algoritmo de bosque aleatorio](/help/main/c-activities/t-automated-personalization/algo-random-forest.md).

+++

+++ ¿Qué decide el orden de los segmentos automatizados?

Para cada segmento se calcula una puntuación en función de su tamaño y de su desempeño ante el contenido de la actividad. La combinación de estas entradas determina el orden de los segmentos automatizados, de modo que los segmentos más grandes con diferencias mayores en la forma en que respondieron a los distintos contenidos aparecen más cerca de la parte superior de la lista de segmentos.

El orden de los atributos dentro de una tarjeta de segmento no se basa en ninguna lógica. El orden de las tarjetas se basa únicamente en la clasificación descrita anteriormente.

+++

+++ ¿Por qué todas las tarjetas de una experiencia de AP de varias tarjetas muestran la misma tasa de conversión al utilizar &quot;Cualquier tarjeta en la que se hizo clic&quot;?

En **[!UICONTROL Automated Personalization]**, la optimización y la creación de informes se evalúan en el nivel de experiencia, no en el nivel de componente o tarjeta individual. La métrica de éxito **[!UICONTROL Cualquier tarjeta en la que se hizo clic]** registra una conversión cuando un visitante hace clic al menos en una tarjeta de la experiencia.

Dado que el clic se atribuye a la experiencia en su conjunto, todas las tarjetas de dicha experiencia pueden mostrar los mismos recuentos de conversión y tasas de conversión en los informes, incluidos los **[!UICONTROL segmentos automatizados]**. Este comportamiento es esperable y refleja la manera en que **[!UICONTROL Automated Personalization]** optimiza las combinaciones de contenido en lugar de las tarjetas individuales.

+++

+++ ¿Por qué en el informe Segmentos automatizados solo se muestran algunas de mis ofertas o experiencias?

Las actividades de AP y AT crean un modelo por oferta (en el caso de AP) y un modelo por experiencia (en el caso de AT). Estas actividades comienzan a servir tráfico personalizado y crean sus **[!UICONTROL Perspectivas de personalización]** con solo dos modelos construidos. Si no ve todas sus ofertas o experiencias en **[!UICONTROL Personalization Insights]**, es probable que los modelos no estén creados para esas ofertas o experiencias específicas. Para comprobarlo, vea el informe **[!UICONTROL Resumen]** de su actividad. Un icono de reloj junto a una oferta o experiencia indica que su modelo aún no está creado.

+++

+++ ¿Por qué el tráfico total de visitantes en el informe Segmentos automatizados no coincide con mi informe Resumen de AP o AT?

Los informes de **[!UICONTROL Personalization Insights]** solo incluyen visitantes que vieron un fragmento de contenido seleccionado por los modelos de personalización de [!DNL Target]. No tienen en cuenta el tráfico de control ni el tráfico servido por el modelo ganador general. Este tipo de tráfico se denomina tráfico personalizado.

El informe Resumen de rendimiento de AP y AT incluye el tráfico de control y el tráfico objetivo. El tráfico segmentado incluye el tráfico personalizado, así como también el tráfico servido mediante el modelo ganador general y elementos de tráfico aleatorios que se utilizan para profundizar en el aprendizaje.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
