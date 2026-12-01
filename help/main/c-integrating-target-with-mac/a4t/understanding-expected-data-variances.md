---
keywords: variaciones de datos;analytics;variación;a4t;analytics para target;analytics como fuente de informes;diferencias;discrepancias;discrepancia
description: Obtenga información acerca de las variaciones de datos previstas entre Adobe [!DNL Target] y Analytics al no usar Analytics para [!DNL Target] (A4T), lo que elimina totalmente la variación de datos.
title: Variaciones de datos previstas entre Target y Analytics
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '722'
ht-degree: 13%
---
# Variaciones de datos previstas entre [!DNL Target] y [!DNL Analytics] {#expected-data-variances}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información acerca de las variaciones de datos que se esperan entre [!DNL Adobe Target] y [!DNL Adobe Analytics] cuando se usa [!DNL Analytics] y no se usa como origen de informes (A4T).

>[!ENDSHADEBOX]

Se esperan variaciones de datos entre [!DNL Target] y [!DNL Analytics] cuando Analytics *no* se usa como origen de informes. A4T reduce considerablemente la variación de datos.

## Variaciones de datos previstas al usar A4T {#expected-using-a4t}

Con A4T, los informes de actividades [!DNL Analytics] y [!DNL Target] utilizan exclusivamente datos de [!DNL Analytics], por lo que no hay variación entre las soluciones en los informes de actividad de [!DNL Target]. En algunas circunstancias, sin embargo, los clientes comparan los datos de [!DNL Target] con los datos de [!DNL Analytics] fuera del ámbito de la integración con A4T y, por lo tanto, experimentan los problemas de variación descritos en esta sección.

A4T permite que se produzca una visita de [!DNL Target] (parte superior de la página), pero no se produce ninguna visita de [!DNL Analytics] (final de página). Por ejemplo, un visitante carga la página, pero cierra el explorador antes de activar la llamada a [!DNL Analytics]. En estos casos, A4T excluye la visita de [!DNL Target] de los datos. Permitir que [!DNL Target] visitas (nuevamente, parte superior de la página) cuenten como [!DNL Analytics] visitas en ausencia de una llamada real a [!DNL Analytics] crea incoherencias con el conjunto de datos en [!DNL Analytics] (inflación de visitantes, etc.).

Si se configura una prueba de redireccionamiento en [!DNL Target] para dividir el tráfico 50/50 (o 25/25/25/25, etc.), es posible que el comportamiento del usuario no se divida uniformemente. Una división desigual significa que un grupo de usuarios no pudo ejecutar una llamada de [!DNL Analytics] en la página de aterrizaje con más frecuencia que los demás grupos. Este error al ejecutar la llamada de [!DNL Analytics] para un grupo provocó la exclusión de la visita de [!DNL Target] para ese usuario, lo que crea uniformidad.

Adobe espera abordar este problema en el futuro, a medida que los equipos de Adobe trabajen en A4T en Adobe Experience Platform. Los equipos de Adobe están determinando cómo gestionar estos diferentes eventos en diferentes momentos en la página.

## Variaciones de datos previstas al no usar A4T {#expected-not-using-a4t}

Cuando [!DNL Analytics] no se usa como origen de informes, la variación esperada depende de cómo cuenten los dos sistemas.

| Varianza | Significado |
|---|---|
| 15-20% | Normal, incluso con conjuntos de datos similares. |
| 35-50% | Es posible con sistemas que cuentan de forma diferente. |
| Superior | A veces, las variaciones pueden ser aún más altas. |

Aunque los datos reales pueden variar de forma muy considerable, las tendencias suelen ser coherentes. Siempre y cuando las diferencias y tendencias sean coherentes, los datos seguirán conservando su valor y utilidad. Si las diferencias y tendencias son incoherentes, podría significar que algo está configurado incorrectamente. En este caso, póngase en contacto con el representante de la cuenta para obtener ayuda.

[!DNL Analytics] emplea un sistema basado en visitas y transacciones, mientras que usa métricas basadas en visitantes. [!DNL Target] Cada vez que un visitante abre una página, se cuenta como una visita en [!DNL Analytics], pero [!DNL Target] no cuenta la visita hasta que se cumplen las condiciones establecidas en la actividad.

Los informes de [!DNL Target] muestran el rendimiento según el mbox de conversión seleccionado al definir la actividad. Sin embargo, estos datos de mbox de conversión no se envían a [!DNL Analytics], que tiene sus propias variables de conversión definidas según la implementación de etiquetado [!DNL Analytics]. Cuando se esperan datos idénticos (por ejemplo, si la página de confirmación de pedido de un retailer contiene un mbox de conversión y un evento de compra de [!DNL Analytics]), los datos pueden diferir debido a la colocación de estas etiquetas. En general, las tendencias en los informes de los dos productos son similares.

Las variaciones de datos previstas pueden estar originadas por variaciones de índole tanto técnica como empresarial.

### Ejemplos de variaciones técnicas {#section_C3B50ED2E2F9416FAC91437CF1A87369}

A continuación se indican las situaciones que pueden desembocar en variaciones de datos debido a diferencias técnicas:

* Los visitantes de [!DNL Target] deben permitir las cookies y JavaScript.
* Las cookies de origen y de terceros se procesan de forma diferente. Como resultado, los datos de estos tipos de cookies no coinciden.
* Ubicación relativa de las etiquetas en las páginas y la &quot;fuga&quot; provocada por los visitantes que abandonan la página antes de que se cargue completamente.
* Consideraciones sobre la zona horaria.
* Diferencias en las que se pueden contar los dispositivos.

### Ejemplos de variaciones empresariales {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

A continuación se indican las situaciones que pueden desembocar en variaciones de datos debido a diferencias empresariales:

* Diferencias entre las métricas de visitante y visita.
* La segmentación en actividades excluye a algunos visitantes.
* Un solo mbox en varias páginas, contando los visitantes en cada una de esas páginas.
* Las prioridades de actividad pueden incluir algunos visitantes y excluir otros en una página.
* Los visitantes que se hayan convertido una vez podrán volver a contarse cuando vuelvan a entrar en la actividad.
* [!DNL Analytics] cuenta todas las conversiones de todas las visitas y visitantes, pero [!DNL Target] cuenta las conversiones solamente de las visitas y visitantes que se incluyen en la actividad.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}
