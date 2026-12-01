---
keywords: faq;preguntas frecuentes;analytics para target;a4T;alza;específicos;creador de informes;confianza
description: Encuentre respuestas a preguntas sobre el alza y la confianza al usar Analytics for [!DNL Target] (A4T). A4T habilita los informes de Analytics para [!DNL Target] actividades.
title: 'Alza y confianza: preguntas más frecuentes sobre A4T'
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# Alza y confianza: preguntas más frecuentes sobre A4T {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**En esta página:** Conozca las respuestas a las preguntas más frecuentes acerca del alza y la confianza cuando [!DNL Analytics] se usa como fuente de informes para [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Esta página responde a las preguntas más frecuentes sobre el alza y la confianza cuando [!DNL Adobe Analytics] se utiliza como fuente de informes para [!DNL Adobe Target] (A4T).

+++ Cálculos sin conexión para A4T

Se pueden realizar cálculos sin conexión para A4T, pero requieren un paso de exportaciones de datos en [!DNL Analytics]. Para obtener más información, consulte [Cálculos estadísticos en Pruebas A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Cálculo del alza y la confianza

**Alza** es la diferencia porcentual entre los resultados de la página de control y una variante de prueba con éxito.

**Confianza** es una probabilidad, expresada como porcentaje, igual a `1 - p-value`, donde `p-value` se calcula a partir de una prueba T. Para obtener más información, consulte [Cálculos estadísticos en Pruebas A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Alza y confianza no disponibles en métricas calculadas

Actualmente, las métricas calculadas no son compatibles con las funciones de alza y confianza. [!DNL Analytics] calcula las métricas a nivel agregado, en lugar de a nivel de visitante. La confianza, en particular, es un cálculo a nivel de visitante.

Los eventos no calculados (estándar) son compatibles con el alza y la confianza. Se convierten en el numerador de la función de elevación. El numerador no puede ser un cálculo en sí mismo. El denominador es la métrica de normalización (impresiones, visitas o visitantes). Algunos ejemplos de eventos estándar son pedidos, ingresos, conversiones de actividad, eventos personalizados 1-1000, etc. Las métricas de optimización comunes, como la tasa de conversión (pedidos/visitante) y RPV (ingresos/visitante), son compatibles con el alza y la confianza.

Algunos ejemplos de métricas o casos de uso no admitidos son:

* Valor de pedido promedio (ingresos/pedido, por visitante). AOV no es compatible porque el numerador es una métrica calculada. En su lugar, se recomienda tener en cuenta las dos métricas que influyen en AOV: los ingresos por visitante y la tasa de conversión.
* Métricas calculadas que son la suma de eventos estándar. Por ejemplo, se pueden rastrear diez formularios de posibles clientes diferentes en diez eventos independientes y, a continuación, agregarlos para obtener el total de envíos de posibles clientes. Un método recomendado para realizar el seguimiento de estos eventos es implementar un único evento de envío de posibles clientes en [!DNL Analytics] y, a continuación, utilizar una eVar para recopilar el tipo de formulario de posibles clientes. Este método requiere menos variables y garantiza que la métrica de envío de un solo posible cliente se pueda utilizar en las funciones de alza y confianza.

+++

+++ Cálculos de confianza en A4T

[!DNL Adobe Analytics] trata todas las métricas como no binarias y, por lo tanto, calcula la confianza y los valores p de una manera diferente al uso de las métricas binarias en una prueba T normal. En concreto, los cálculos utilizados por A4T permiten que cada usuario tenga un resultado de métrica continuo (no solo 1 o 0 para cada usuario), de modo que la varianza (o, en relación, la desviación estándar) para cada experiencia debe calcularse correctamente. No se tienen en cuenta los pedidos extremos. Además, el cálculo de confianza no aplica una corrección de Bonferroni para varias ofertas.

+++

+++ Alza y confianza en Ad Hoc Analysis y Report Builder

El alza y la confianza no funcionan en Ad Hoc Analysis o Report Builder, y no se pueden calcular manualmente para variables continuas. Es posible calcularlas manualmente para métricas binarias.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
