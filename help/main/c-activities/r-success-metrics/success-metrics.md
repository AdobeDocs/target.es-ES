---
keywords: Segmentación;éxito;métrica de conversión;métrica de puntuación de página;métrica de vistas de página;métricas de ingresos;métrica de tiempo en el sitio;valor estimado;configuración avanzada;métricas de éxito;configuración avanzada;dependencia;dependiente;Aumentar recuento y mantener al usuario en la actividad;Aumentar recuento, liberar usuario y permitir la reentrada;Recuento de incrementos, liberar usuario y bloquear su reentrada
description: Obtenga información sobre las métricas de éxito que le ayudan a determinar el éxito de una actividad. Las métricas de éxito incluyen Conversión, Ingresos, Vistas de página, Puntuación personalizada y Tiempo en el sitio.
title: ¿Qué son las métricas de éxito?
feature: Success Metrics
role: User
level: Beginner, Intermediate
exl-id: 38d5314d-4950-4106-a058-0d221faf5a24
TQID: 'https://experienceleague.adobe.com/utsuikYtBrKHv0bbdIu1KmlFyjXMgoC-2yaOP3-QJr8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1507'
ht-degree: 16%
---
# [!UICONTROL Métricas de éxito] {#success-metrics}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información acerca de las métricas de éxito disponibles en [!DNL Adobe Target] (Conversión, ingresos y participación), cómo crear métricas personalizadas y cómo la configuración avanzada cambia la forma en que se cuenta una métrica.

>[!ENDSHADEBOX]

Las métricas de éxito de [!DNL Adobe Target] son indicadores clave que ayudan a medir el rendimiento de las actividades. Estas métricas capturan resultados comerciales importantes, como conversiones, ingresos por visitante y participación de los clientes, lo que le permite evaluar el impacto de experiencias u ofertas específicas.

Por ejemplo, puede realizar un seguimiento si una nueva promoción aumenta los ingresos por visitante o genera más elementos agregados a los carros de compras. Las métricas de éxito también ayudan a identificar problemas en los flujos de usuarios como los procesos de registro, cierre de compra o compra, a la vez que proporcionan información sobre el comportamiento general del visitante.

* [Métricas de éxito disponibles](#overview): conversión, ingresos y participación
* [Métricas de éxito personalizadas](#custom-metrics)
* [Configuración avanzada](#section_7CE95A2FA8F5438E936C365A6D43BC5B): dependencias, qué sucede después de un objetivo y cómo se incrementa el recuento

## Métricas de éxito disponibles {#overview}

En [!DNL Target], las métricas de éxito están preconfiguradas con la configuración recomendada para garantizar un sistema de informes preciso y un seguimiento eficaz.

De manera predeterminada, los eventos de conversión utilizan la configuración **[!UICONTROL Aumentar recuento y mantener al usuario en la actividad].** Esta configuración significa que cada visitante se cuenta como una conversión solo una vez. No se cuentan las conversiones repetidas. Estos visitantes siguen viendo el contenido de la actividad durante toda la sesión.

Para las métricas de ingresos que utilizan la misma configuración, solo el primer pedido de un visitante registra los detalles de pedido. Aunque los pedidos subsiguientes aumentan el recuento de conversiones, no contribuyen a métricas basadas en ingresos como **[!UICONTROL Ingresos por visitante (RPV)]**, **[!UICONTROL Valor de pedido promedio (AOV)]** o [!DNL Total Sales]. Estos pedidos adicionales también se excluyen del informe **[!UICONTROL Detalles del pedido]**.

>[!NOTE]
>
>Para las actividades que usan [Analytics como fuente de informes](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), la métrica de objetivo siempre usa la configuración &quot;**[!UICONTROL Aumentar recuento y mantener al usuario en la actividad]**&quot; y &quot;**[!UICONTROL En cada impresión]**&quot;. Estas configuraciones *no* se pueden configurar.

Las siguientes métricas de éxito se pueden configurar en la sección **[!UICONTROL Configuración de informes]** de la página **[!UICONTROL Configuración de actividades]**, en el paso **[!UICONTROL Objetivos y configuración]**.

| Métrica de éxito | Método de medición | Definición |
|--- |--- |--- |
| **[!UICONTROL Conversión]** | Basado en la conversión | La conversión se produce cuando un visitante realiza una acción en el sitio que haya definido, como <ul><li>Visualizó una página</li><li>Visualizó un mbox</li><li>Se hizo clic en un elemento</li></ul>Las conversiones se pueden contabilizar una vez por visitante o cada vez que un visitante completa una conversión. |
| **[!UICONTROL Ingresos]** | Basado en la conversión | Ingresos generados por la visita. Solo puede elegir una métrica de ingresos en función de un mbox visualizado. La vista de ingresos (RPV, AOV, Ventas totales o Pedidos) se selecciona en la sección **[!UICONTROL Informes]** en lugar de durante la configuración de la actividad. Ver [Cambio entre las vistas de informes de ingresos](#revenue-views). |
| **[!UICONTROL Participación]** | Basado en la participación | Participación generada por la visita. Puede elegir entre las siguientes métricas de participación:<ul><li>**[!UICONTROL Vistas de página]**: Cada visita única se cuenta como una conversión.</li><li>**[!UICONTROL Puntuación personalizada]**: puntuación agregada basada en el valor asignado a páginas visitadas del sitio, desde el momento en que el visitante ve por primera vez la primera solicitud [!DNL Target] de visualización de la actividad. Ver [Puntuación de captación](/help/main/c-activities/r-success-metrics/capture-score.md).</li><li>**[!DNL Time on Site]**: tiempo empleado en la visita (en segundos) desde el momento en que el visitante ve la primera solicitud de visualización de la actividad [!DNL Target] hasta la carga de la última página con una solicitud de la sesión.</li></ul> |

En el caso de las métricas basadas en la participación (al contrario que las basadas en la conversión o en los ingresos), los visitantes deben volver a clasificarse para la actividad en cada visita para incrementar el recuento. La métrica asociada comienza a aumentar tras la recalificación y se detiene al terminar la sesión del visitante. Una sesión termina tras 30 minutos de inactividad. Por lo tanto, no ve los resultados inmediatamente durante la prueba; sin embargo, todos los resultados de esa sesión están disponibles unos minutos después de la finalización de la sesión.

## Métricas de éxito personalizadas {#custom-metrics}

También puede crear métricas de éxito personalizadas para adaptarse a sus necesidades comerciales. Después de seleccionar la métrica de éxito, seleccione la acción realizada por un visitante para alcanzar el objetivo. Por ejemplo, elija una métrica **[!UICONTROL Conversión]**, configúrela para que se cuente una vez por visitante y, a continuación, establezca si se logra el éxito cuando un visitante ve una determinada página (o conjunto de páginas), ve una solicitud [!DNL Target] específica o hace clic en un vínculo específico. Para ver los pasos, consulte [Definir métricas](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md).

Si se habilita, el **[!UICONTROL Valor estimado de una conversión]** proporciona un valor para el objetivo, pero no para otras métricas:

* El valor permite que [!DNL Target] calcule un alza estimada de ingresos.
* El campo es opcional; sin embargo, los ingresos incrementales de cualquier métrica que no sea de ingresos no se pueden calcular sin él.
* El campo no está disponible para las métricas **[!UICONTROL Puntuación de página]**.
* Para todas las métricas de ingresos (**[!UICONTROL Ingresos por visitante]**, **[!UICONTROL Valor promedio de pedido]**, **[!UICONTROL Ventas totales]** y **[!UICONTROL Pedidos]**), la estimación usa **[!UICONTROL Ingresos por visitante]**. El tipo de datos es moneda.

Para obtener más información, consulte [Alza estimada en ingresos](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

Las métricas de éxito que elija para su actividad están disponibles en la configuración del informe al ver un informe de la actividad. Algunas métricas, como **[!UICONTROL Puntuación personalizada]** e **[!UICONTROL Ingresos por visitante]**, requieren una implementación personalizada que pase información, como totales de pedidos e ID de pedidos.

### Cambiar entre vistas de informes de ingresos {#revenue-views}

Los informes de ingresos se abren en la vista **[!UICONTROL Ingresos por visita (RPV)]** de manera predeterminada, por lo que no es necesaria ninguna selección durante la configuración de la actividad. Puede cambiar a otra vista en cualquier momento mientras revisa los resultados.

Para cambiar entre las vistas de informes de ingresos:

1. Abra su **[!UICONTROL Actividad]** y vaya a la sección **[!UICONTROL Informes]**.

1. Haga clic en ![](assets/Smock_Gears_18_N.png) y seleccione la vista de métrica requerida:

   * **[!UICONTROL Ingresos por visitante (RPV)]**
   * **[!UICONTROL Valor de pedido promedio (AOV)]**
   * **[!UICONTROL Ventas totales]**
   * **[!UICONTROL Tasa de pedidos]**

   ![](assets/change-view.png)

**[!UICONTROL Ingresos por visita (RPV)]** permanece como la vista mostrada a menos que se seleccione otra opción. Esta selección solo afecta a la métrica que se muestra en el informe y no afecta a las métricas de envío.

## Configuración avanzada {#section_7CE95A2FA8F5438E936C365A6D43BC5B}

Use la configuración avanzada para administrar la forma de medir la métrica de éxito. Las opciones incluyen añadir dependencias, elegir si se debe mantener al usuario en la actividad o eliminarlo, y si se debe contar la métrica una vez por participante o en cada impresión.

Para obtener acceso a las opciones de **[!UICONTROL Configuración avanzada]**, haga clic en el icono **[!UICONTROL Más acciones]** ( ![Icono de más acciones](/help/main/assets/icons/MoreSmallListVert.svg) ) y, a continuación, haga clic en **[!UICONTROL Configuración avanzada]**.

![Menú Configuración avanzada](/help/main/c-activities/r-success-metrics/assets/advanced-settings-refresh.png)

>[!NOTE]
>
>Si usa [!DNL Adobe Analytics] como fuente de informes, el servidor [!DNL Analytics] es el que administra la configuración. La opción **[!UICONTROL Configuración avanzada]** no está disponible. Para obtener más información, consulte [Adobe Analytics como fuente de informes para Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

Para obtener más información acerca de las opciones &quot;**[!UICONTROL ¿Qué ocurrirá después de que un usuario encuentre esta meta]**&quot; y &quot;**[!UICONTROL ¿Cómo se incrementará el recuento]**&quot;, vea [¿Qué ocurrirá después de que un usuario encuentre esta métrica de objetivo?](#what-happens).

### Agregar dependencia {#add-dependency}

Puede usar la configuración avanzada para crear métricas de éxito dependientes, incrementando una métrica solo si el visitante llega a otra métrica primero. Por ejemplo, una conversión de prueba podría ser válida únicamente si el visitante hace clic en la oferta o si entra en una página concreta antes de la conversión.

La funcionalidad de dependencia *no* es compatible con lo siguiente:

* Actividades de **[!UICONTROL Recommendations]**. La funcionalidad admite los demás tipos de actividad.
* Si usa [Analytics como fuente de informes](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T).
* El tipo de métrica &quot;Visualizó una página&quot;.
* El tipo de métrica &quot;Se hizo clic en un elemento&quot; para actividades del Compositor de experiencias visuales (VEC).
* Una métrica de éxito cuya opción avanzada **[!UICONTROL Cómo se incrementará el recuento]** se establece en &quot;con cada impresión&quot; o en &quot;con cada impresión (excluyendo actualizaciones)&quot;, cuando otra métrica depende de ella.

  Cuando una métrica de éxito se establece para que se incremente con cada impresión, [!DNL Target] vuelve a contar el visitante cada vez que visita esa métrica de éxito. [!DNL Target] restablece la métrica de éxito &quot;abono&quot; a 0 para que pueda contar de nuevo la siguiente impresión. Por lo tanto, si otra métrica requiere que esta métrica se haya visto primero, [!DNL Target] nunca reconocerá que el usuario ha visto la métrica primero.

Las métricas de éxito dependientes no se convierten en los casos siguientes:

* Si se crea una dependencia circular en la que la métrica1 depende de la métrica2 y esta, a su vez, depende de aquella, ninguna de las dos se puede convertir.
* Las actividades **[!UICONTROL Automated Personalization]** liberan usuarios y reinician la actividad cuando se alcanzan las métricas de conversión, por lo que cualquier métrica que dependa de la métrica de conversión no se convierte.

### ¿Qué ocurrirá después de que un usuario encuentre esta métrica de objetivo? {#what-happens}

Use la configuración avanzada para determinar qué sucede después de que un usuario llegue a la métrica de objetivo. En la tabla siguiente se muestran las opciones disponibles:

| Después de que un usuario encuentra la métrica de objetivo | Opciones |
|--- |--- |
| **[!UICONTROL Aumentar recuento y mantener el usuario en la actividad]** | Especifique cómo se incrementa el recuento:<ul><li>Una vez por participante (predeterminado)</li><li>En cada impresión, excluidas las actualizaciones de páginas</li><li>En cada impresión</li></ul> |
| **[!UICONTROL Aumentar recuento, liberar usuario y permitir la reentrada]** | Seleccione la experiencia que el visitante ve si vuelve a participar en la actividad:<ul><li>Misma experiencia (predeterminado)</li><li>Una experiencia aleatoria</li><li>Una experiencia no vista</li></ul> |
| **[!UICONTROL Aumentar recuento, liberar usuario y bloquear su reentrada]** | Determine lo que el usuario ve en lugar del contenido de actividad:<ul><li>Misma experiencia, sin seguimiento (predeterminado)</li><li>Un contenido predeterminado, u otro contenido de actividad</li></ul> |

>[!NOTE]
>
>Si configura una métrica a una de las **[!UICONTROL opciones de Recuento de incrementos]** (mencionadas anteriormente), el recuento de métricas se incrementa correctamente una vez por participante únicamente en el nivel de visitante. El recuento de métricas aumenta una vez por visita en cada nueva sesión a nivel de visita.

### ¿Cómo se incrementa el recuento? {#count-increment}

Elija el comportamiento deseado:

* Una vez por participante
* En cada impresión (excluidas las actualizaciones de páginas)
* En cada impresión

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-success-metrics.md}}
