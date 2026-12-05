---
keywords: ingresos;alza de ingresos;aumento estimado de ingresos;estimar alza;valor estimado
description: Calcule el alza que se podría lograr si todos los visitantes ven la experiencia ganadora, si las tendencias continúan como lo han hecho durante la prueba.
title: Estimar el aumento de ingresos
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# Estimar el aumento de ingresos {#estimating-lift}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cómo [!DNL Target] calcula el aumento de ingresos si todos los visitantes ven la experiencia ganadora y si no se muestra la estimación.

>[!ENDSHADEBOX]

>[!NOTE]
>
>El alza estimada no está disponible para las **[!UICONTROL actividades de segmentación de experiencias]** (XT) en este momento.

[!DNL Adobe Target] puede calcular el aumento de ingresos que se lograría si todos los visitantes vieran la experiencia ganadora y las tendencias continuaran como lo hicieron durante la prueba. La estimación se basa en el alza conseguida por la experiencia ganadora y en el número total de visitantes a lo largo de la duración de la actividad.

>[!IMPORTANT]
>
>El alza estimada es solo una aproximación. Su precisión depende de varios factores, como las cifras previstas si continuaran las tendencias actuales. Los valores se basan en el rendimiento anterior y no deben utilizarse como orientación financiera. Los resultados futuros pueden variar.

La característica de alza estimada está desactivada de manera predeterminada. Solo los usuarios administradores de [!DNL Experience Cloud] pueden habilitarlo o deshabilitarlo en las preferencias de cuenta. Para obtener más información, consulte [Configurar informes](/help/main/administrating-target/reporting.md). Cuando la función está desactivada, los campos correspondientes no aparecen en la interfaz. Si se deshabilita no se pierden datos, incluidos los datos utilizados para las estimaciones, porque esos datos se recopilan independientemente de si la función está habilitada o no.

## Cómo se calcula la estimación

El alza estimada de ingresos se basa en los ingresos por visita (RPV) de la métrica **[!UICONTROL Objetivo principal]**, usando la siguiente fórmula:

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

El resultado se condensa y se redondea a un máximo de un decimal cuando la forma condensada tiene un solo dígito antes del decimal. Por ejemplo: 1,6 millones de dólares, 60 mil dólares, 900 dólares, 8500 dólares, 205 mil dólares.

Veamos los siguientes ejemplos:

* La experiencia ganadora muestra un alza de 0,59 $ y la experiencia de control muestra un alza de 0,15 $, una diferencia de 0,44 $ por visitante. Con 75 000 visitantes, el aumento de ingresos es de 33 000 $ si todos los visitantes ven la experiencia ganadora y las tendencias actuales continúan.
* La experiencia ganadora muestra un alza de 0,17 $ sobre la experiencia de control y la prueba ha tenido 192 000 visitantes. El aumento de ingresos previsto es de 32.640 dólares si continúan las tendencias actuales.

Los ingresos estimados si el 100% de los visitantes ven la experiencia ganadora aparecen en la parte superior de los informes de [!DNL Target].

## Valor estimado de una meta

Al configurar los objetivos de una actividad, el campo **[!UICONTROL Valor estimado]** proporciona un valor monetario para la meta. Este valor permite que [!DNL Target] calcule el alza estimada de ingresos. El campo es opcional, pero los ingresos incrementales de cualquier métrica que no sea de ingresos no se pueden calcular sin él. El tipo de datos es moneda y el campo se muestra progresivamente después de que el usuario indique la acción realizada para satisfacer el objetivo.

El alza estimada en el campo de ingresos muestra &quot;—&quot; en las siguientes circunstancias:

* No ha habido suficientes visitantes para calcular una estimación razonable.
* No se ha proporcionado ningún valor estimado para la métrica en la página de configuración de métrica.
* La experiencia con mejor rendimiento es el control.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
