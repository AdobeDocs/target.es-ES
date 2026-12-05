---
keywords: informes;metodología estadística;cálculos estadísticos;estadísticas;media;tasa de conversión;ingresos por visitante;rpv;intervalo de confianza;alza;prueba t de welch;cálculos sin conexión
description: Obtenga información acerca de los cálculos estadísticos utilizados en las actividades [!UICONTROL Prueba A/B] manuales en [!DNL Adobe Target].
title: ¿Cómo puedo obtener información sobre los cálculos estadísticos utilizados en las actividades de [!UICONTROL prueba A/B]?
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 0%
---
# Cálculos estadísticos en Pruebas A/Bn {#statistical-calculations}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda cómo [!DNL Adobe Target] calcula la tasa de conversión, el alza y la confianza de las pruebas A/Bn manuales con las metodologías bayesianas y t-test de Welch.

>[!ENDSHADEBOX]

Este artículo documenta los cálculos estadísticos detallados utilizados en las pruebas A/Bn manuales en [!DNL Adobe Target]. Proporciona definiciones para **[!UICONTROL Tasa de conversión]**, **[!UICONTROL Intervalo de confianza de la tasa de conversión]**, **[!UICONTROL Alza]**, **[!UICONTROL Intervalo de confianza para el alza]**, **[!UICONTROL Confianza]** y las métricas de decisión **[!UICONTROL Bayesianas]**.

## Metodologías estadísticas

Una actividad **[!UICONTROL Prueba A/B]** (manual) admite dos metodologías estadísticas, que se seleccionan por actividad en [Objetivos y configuración](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology):

| Metodología | Detalles | Disponibilidad |
|--- |--- |--- |
| [Prueba t de Welch](#welchs-t-test) | Metodología frecuentista que informa de un porcentaje de **[!UICONTROL confianza]** y un intervalo de confianza, según una prueba de hipótesis de tamaño de muestra fijo. | Se usa para actividades con un objetivo principal **[!UICONTROL Ingresos]** o **[!UICONTROL Participación]**. |
| [bayesiano](#bayesian-statistics) | Una metodología que reporta resultados como probabilidades, tales como **[!UICONTROL Posibilidad de control de pulsaciones]** e intervalos creíbles, calculados a partir de la distribución posterior completa de la métrica de objetivo de cada experiencia. | Disponible solo para actividades cuya métrica de objetivo principal es **[!UICONTROL Conversión]**. |

## Prueba T de Welch {#welchs-t-test}

En las siguientes secciones se explican los cálculos que se encuentran detrás de las columnas del informe que se muestran en la siguiente ilustración.

![Informe de destino que muestra la [!UICONTROL tasa de conversión], el [!UICONTROL intervalo promedio de alza y confianza] y la [!UICONTROL confianza] de una actividad de prueba A/B.](/help/main/c-reports/statistical-methodology/img/target_report.png)

### Tasa de conversión e ingresos por visitante (RPV)

La siguiente ilustración muestra la **[!UICONTROL tasa de conversión]**, el **[!UICONTROL intervalo de confianza de la tasa de conversión]** y el número de **[!UICONTROL conversiones]** en un informe de [!DNL Target]. Por ejemplo, la primera línea muestra que, para la Experiencia A, la **[!UICONTROL Tasa de conversión]** es del 25,81%, el **[!UICONTROL Intervalo de confianza]** es del ±7,7% y se registraron 32 conversiones. Dado que 124 visitantes vieron la experiencia, esto equivale a 32/124 = 25,81 %.

<p style="text-align:center;"><img width="25%" src="img/conv_rate.png"></p>

La tasa de conversión, o **media**, *<sub></sub>*, de cada experiencia ** de un experimento se define como la proporción entre la suma de la métrica y el número de unidades asignadas a esa métrica, *N<sub></sub>*:

<p style="text-align:center;"><img width="125px" src="img/mean_definition.png"></p>

En esta fórmula:

* *Y<sub>i</sub>* es el valor de la métrica para cada unidad *i* que se ha asignado a una experiencia determinada **.

* La suma sobre las unidades *i* depende de la elección de la metodología de conteo:

  * Si se usa **[!UICONTROL Visitantes]** como metodología de conteo, cada unidad es un visitante único, definido como un participante único en la actividad durante toda la actividad.
  * Si se usa **[!UICONTROL Visitas]** como metodología de conteo, cada unidad es una visita única, definida como un participante único en una experiencia durante una sesión de [!DNL Target] (con un(a) `sessionId` único(a). Cuando `sessionId` cambia o el visitante llega al paso de conversión, se cuenta una nueva visita.
  * Si se usa **[!UICONTROL Impresiones de actividad]** como metodología de contabilización, cada unidad es una impresión única, definida como cada vez que un visitante carga una página de la actividad.

### Intervalo de confianza de la media (tasa de conversión)

El intervalo de confianza de la tasa de conversión es el rango de posibles tasas de conversión que es consistente con los datos subyacentes.

Al ejecutar un experimento, la tasa de conversión de una experiencia es *estimada* de la tasa de conversión &quot;verdadera&quot;. Para cuantificar la incertidumbre de esta estimación, [!DNL Target] utiliza un intervalo de confianza. [!DNL Target] siempre informa de un intervalo de confianza del 95 %, lo que significa que, al final, el 95 % de los intervalos de confianza calculados incluyen la tasa de conversión real de la experiencia.

Un intervalo de confianza del 95 % de la tasa de conversión *<sub></sub>* se define como el intervalo de valores:

<p style="text-align:center;"><img width="30%" src="img/confidence_interval.png"></p>

El error estándar de la media se define como:

<p style="text-align:center;"><img width="75px" src="img/se_conv_continuous.png"></p>

Se utiliza una estimación imparcial de la desviación estándar de la muestra:

<p style="text-align:center;"><img width="200px" src="img/stdev_definition.png"></p>

Cuando la campaña es una campaña de tasa de conversión (es decir, cuando la métrica de conversión es binaria), el error estándar se reduce a:

<p style="text-align:center;"><img width="150px" src="img/se_conv.png"></p>

### Alza

La siguiente ilustración muestra el **[!UICONTROL alza]** y el **[!UICONTROL intervalo de confianza del alza]** en un informe de [!DNL Target]. El número representa la media del rango de los límites del alza, y la flecha refleja si el alza es positiva o negativa. La flecha se muestra en gris hasta que la confianza pasa el 95 %. Una vez que la confianza ha superado este umbral, la flecha aparece en verde o rojo, según un alza positiva o negativa.

<p style="text-align:center;"><img width="35%" src="img/lift.png"></p>

El alza entre una experiencia ** y la experiencia de control *<sub>0</sub>* es el &quot;delta&quot; relativo en las tasas de conversión, definido como:

<p style="text-align:center;"><img width="15%" src="img/lift_definition.png"></p>

Las tasas de conversión individuales son las definidas anteriormente. Más sencillamente:

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

Si la tasa de conversión de la experiencia de control *<sub>0</sub>* es 0, no hay alza.

### [!DNL Confidence Interval of Lift]

El gráfico de gráfico de cuadro de la columna **[!UICONTROL Intervalo promedio de alza y confianza]** representa el valor promedio y el intervalo de confianza del 95 % **[!UICONTROL del alza]**. El gráfico del cuadro aparece en gris cuando el intervalo de confianza de una experiencia sin control se superpone con el intervalo de confianza de la experiencia de control. El gráfico del cuadro es de color verde o rojo cuando el intervalo de confianza de una experiencia está por encima o por debajo del intervalo de confianza de la experiencia de control.

El error estándar del alza entre una experiencia ** y la experiencia de control *<sub>0</sub>* se define de la siguiente manera:

<p style="text-align:center;"><img width="35%" src="img/se_lift.png" alt="metric-average"></p>

El intervalo de confianza del 95 % del alza es entonces:

<p style="text-align:center;"><img width="40%" src="img/lift_CI.png"></p>

Este cálculo usa el método &quot;Delta&quot;, que se describe [con más detalle en este documento](/help/main/assets/confidence_interval_lift.pdf).

### [!UICONTROL Confianza]

La última columna de un informe [!DNL Target] muestra la confianza. Se ha notificado un número de **[!UICONTROL Confianza]** junto a la experiencia ganadora o que dirige actualmente. Se informa de esta cifra solamente hasta que la **[!UICONTROL confianza]** de la experiencia líder alcance al menos el 60%. Si hay dos experiencias presentes en la actividad, el número representa el nivel de confianza de que la experiencia tiene un mejor rendimiento que la otra experiencia. Si hay más de dos experiencias, el número representa el nivel de confianza de que la experiencia tiene un mejor rendimiento que la experiencia de &quot;control&quot; definida. Si la experiencia &quot;Control&quot; está ganando, no se informa de ninguna cifra de **[!UICONTROL Confianza]**.

La confianza de una experiencia es una probabilidad (denotada como porcentaje) de obtener un resultado tan extremo como el que se observa, dado que la hipótesis nula es cierta. En términos de valores p, la confianza mostrada es *1 - valor p*. De forma intuitiva, una mayor confianza significa que es menos probable que las experiencias de control y sin control tengan tasas de conversión iguales.

[!DNL Target] realiza una prueba t de **Welch** de dos colas entre la experiencia de prueba y la experiencia de control para probar si los medios de las dos experiencias son los mismos. Normalmente no se sabe que los tamaños de muestra y las variaciones de los dos grupos sean los mismos antes de que se ejecute el experimento, y [!DNL Target] también le permite enviar porcentajes desiguales de tráfico a cada experiencia. Por estas razones, no se asume que la varianza de cada experiencia sea igual, y se elige la prueba T de Welch en lugar de la prueba T de estudiante.

El cálculo tiene cuatro pasos:

1. Calcular la estadística *t*. Se define como la diferencia de las medias de dos variables aleatorias independientes, ** y *<sub>0</sub>*, divididas por el error estándar de la diferencia:

   <p style="text-align:center;"><img width="100px" src="img/t_value.png"></p>

   En este caso, *<sub>v</sub>* y *<sub>v0</sub>* son los medios de ** y *<sub>0</sub>* respectivamente, y el error estándar de la diferencia entre *<sub>v</sub>* y *<sub>v0</sub>* lo proporciona:

   <p style="text-align:center;"><img width="150px" src="img/standard_error_diff.png"></p>

   Aquí, *<sup>2</sup><sub>v</sub>* y *<sup>2</sup><sub>v<sub>0</sub></sub>* son las variaciones de las dos experiencias **&#x200B; y *12&rbrace;0</sub>* respectivamente, y *N<sub>v</sub>* y *N<sub>v<sub>0</sub></sub>* son los tamaños de muestra de &#x200B;** y *<sub>0</sub>* respectivamente.<sub>

1. Calcule los grados de libertad. Para la prueba T de Welch, los grados de libertad se calculan de la siguiente manera:

   <p style="text-align:center;"><img width="180px" src="img/degree_of_freedom.png"></p>

   Los grados de libertad de ** y *<sub>0</sub>* se definen como:

   <p style="text-align:center;"><img width="100px" src="img/df_v.png"></p>

   <p style="text-align:center;"><img width="100px" src="img/df_v0.png"></p>

1. Calcular el valor p a partir del área en colas de la distribución *t*:

   <p style="text-align:center;"><img width="20%" src="img/p_value.png"></p>

1. Calcular la confianza notificada en [!DNL Target]:

   <p style="text-align:center;"><img width="20%" src="img/confidence.png"></p>

## Estadísticas bayesianas {#bayesian-statistics}

En lugar de calcular un valor p a partir de una distribución aproximada, el informe de una actividad **[!UICONTROL bayesiana]** expresa los resultados como probabilidades, calculados a partir de la distribución posterior completa de la métrica de objetivo de cada experiencia. Como resultado, puede supervisar un informe **[!UICONTROL bayesiano]** continuamente, ya que no hay una penalización estadística para comprobar los resultados antes de alcanzar un tamaño de muestra fijo, y puede converger más rápido en muestras más pequeñas que **[!UICONTROL prueba t de Welch]**.

La metodología **[!UICONTROL Bayesiana]** también permite a los especialistas en mercadotecnia alimentarse de una hipótesis basada en su experimentación anterior y en los resultados de la variante de control.

La metodología **[!UICONTROL bayesiana]** solo está disponible para actividades cuya métrica de objetivo principal es **[!UICONTROL Conversión]**. Las actividades con un objetivo principal de **[!UICONTROL Ingresos]** o **[!UICONTROL Participación]** siempre usan la prueba t de **[!UICONTROL Welch]**. Para obtener más información acerca de cómo seleccionar una metodología, vea [Objetivos y configuración](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology).

### Alza media e intervalo creíble

<p style="text-align:center;"><img width="35%" src="img/bayesian_1.png"></p>

El promedio de alza y el intervalo creíble miden juntos la mejora del rendimiento y su incertidumbre en una actividad **[!UICONTROL bayesiana]**. El alza media es el cambio porcentual medio entre un tratamiento y el control, mientras que el intervalo creíble define el intervalo dentro del cual el alza real se encuentra en una probabilidad especificada.

### [!UICONTROL Posibilidad de control de pulsaciones]

<p style="text-align:center;"><img width="35%" src="img/bayesian_2.png"></p>

**[!UICONTROL Posibilidad de batir el control]** es la probabilidad de que la métrica de objetivo de una experiencia supere a la experiencia **[!UICONTROL Control]**; por ejemplo, &quot;probabilidad B del 92 % supera a A&quot;. Esta es la métrica de decisión principal para una actividad **[!UICONTROL Bayesiana]**: una experiencia de aspirante es candidata para reemplazar a **[!UICONTROL Control]** cuando su **[!UICONTROL oportunidad de vencer al control]** cumple el umbral de decisión de la actividad.

## Realizar cálculos sin conexión

El [informe CSV descargado](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) solo incluye datos sin procesar. No incluye métricas calculadas, como los ingresos por visitante, el alza o la confianza utilizada para las pruebas A/B.

Para calcular estas cantidades estadísticas, descargue el archivo de Excel [!DNL Target] [Calculadora de confianza completa](/help/main/assets/complete_confidence_calculator.xlsx) e introduzca los valores de la actividad.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}
