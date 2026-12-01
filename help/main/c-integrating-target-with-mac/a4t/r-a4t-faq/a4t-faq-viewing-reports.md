---
keywords: preguntas frecuentes;faq;analytics para target;a4T;informe;informes;visualización de informes;creación de informes;metodología de contabilización;impresiones;visitantes;visitas;métrica predeterminada;conversiones de actividad;sin especificar
description: Encuentre respuestas a preguntas que se plantean a menudo sobre la visualización de informes al usar Analytics for [!DNL Target] (A4T). A4T habilita los informes de Analytics para [!DNL Target] actividades.
title: 'Visualización de informes: preguntas más frecuentes sobre A4T'
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: a02eeb34-3975-424b-a046-e51f10ae1823
TQID: 'https://experienceleague.adobe.com/H1hpX9csogL5grp85Zn1HZleM9GF85W5LU-y-k9MSyc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '2641'
ht-degree: 14%
---
# Visualización de informes: preguntas más frecuentes sobre A4T {#a4t-faq-viewing-reports}

>[!BEGINSHADEBOX]

**En esta página:** Conozca las respuestas a las preguntas más frecuentes acerca de la visualización de informes cuando [!DNL Analytics] se usa como el origen de informes para [!DNL Target] (A4T), incluyendo [!DNL Analysis Workspace], recuento y atribución, persistencia y actividades de [!UICONTROL Segmentación automática].

>[!ENDSHADEBOX]

Esta página responde a las preguntas más frecuentes sobre la visualización de informes cuando [!DNL Adobe Analytics] se utiliza como origen de informes para [!DNL Adobe Target] (A4T).

## Analysis Workspace y segmentos

+++ Visualización de datos de actividad de Target en Analysis Workspace

[!DNL Analysis Workspace] se puede usar para analizar [!DNL Target] actividades y experiencias. El panel [Analytics for Target](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=es) muestra alza y confianza hasta para tres métricas de éxito. Las tablas y visualizaciones se pueden utilizar para analizar más a fondo los datos.

Para obtener información detallada y ejemplos, abra el [tutorial de Analytics y Target: Prácticas recomendadas de análisis](https://express.adobe.com/page/Lo3Spm4oBOvwF/), proporcionado por [!UICONTROL Adobe Experience League].

+++

+++ Aplicación de segmentos en Analysis Workspace

Los segmentos se utilizan principalmente en la parte superior de un panel, en la zona de colocación de segmentos. El segmento se aplica a todas las tablas y visualizaciones del panel. Esta técnica es más útil para ver cómo afecta la prueba a un subconjunto de personas (por ejemplo, cómo se realizó la prueba para personas en el Reino Unido).

Un segmento también se puede superponer directamente en la tabla de forma libre. Para conservar los cálculos de alza y confianza dentro del panel A4T, el segmento debe superponerse en toda la tabla. Los segmentos de nivel de columna no son compatibles actualmente con el panel.

+++

+++ Modelo de Attribution IQ utilizado en Analysis Workspace

Cuando se usan las impresiones y conversiones de la actividad [!DNL Target] en [!DNL Analysis Workspace], el modelo de Attribution IQ &quot;Mismo contacto&quot; es el modelo predeterminado aplicado a las métricas para garantizar un recuento preciso. Este modelo funciona bien en el 99% de los casos. Sin embargo, esta atribución estándar se puede anular en Attribution IQ.

+++

+++ Experiencias no relacionadas devueltas cuando se aplica un segmento de visita para una actividad de Target

La variable de [!DNL Target] enviada a [!DNL Analytics] caduca, de forma predeterminada, en un plazo de 90 días. El Servicio de atención al cliente puede ajustar este periodo de caducidad si es necesario. A medida que los visitantes navegan por el sitio durante este período de caducidad, forman parte de muchas actividades [!DNL Target], que se acumulan en la dimensión.

Cuando se aplica un segmento para que una actividad esté presente en una visita, se devuelven todas las experiencias que forman parte de esa actividad *además* de cualquier otra experiencia que persista en esa visita.

+++

+++ Seguimiento de impresiones de actividad en Analysis Workspace

Las impresiones de actividad se cuentan con precisión en [!DNL Analysis Workspace] cuando se aplica el modelo de atribución del mismo contacto.

1. En la interfaz de usuario [!DNL Target], haga clic en **[!UICONTROL Ver en Analytics]**.

1. Agregue la columna **[!UICONTROL Impresiones de actividad]** al informe [[!DNL Analytics Workspace]](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/home.html?lang=es){target=_blank}.

1. En la columna **[!UICONTROL Impresiones de actividad]**, haga clic en el icono **[!UICONTROL Engranaje]**.

1. Haga clic en **[!UICONTROL Usar modelo de atribución no predeterminado]**.

1. Seleccione **[!UICONTROL Mismo modelo táctil]** > **[!UICONTROL Aplicar]**.

+++

## Recuento y atribución

+++ Métrica de normalización (metodología de contabilización): visitantes, visitas o impresiones de la actividad

Existen varias opciones para normalizar métricas en la creación de informes de A4T. Esta métrica, también denominada metodología de contabilización, se convierte en el denominador del cálculo del alza. También afecta a la manera en que se agregan los datos antes de que se calcule la confianza.

* ***Los visitantes únicos*** aumentan una vez cuando un usuario cumple los requisitos por primera vez para una actividad.
* ***Las visitas*** aumentan en cada sesión una vez que un usuario (visitante único) entra en una actividad, aunque la actividad no se vea en visitas posteriores.
* ***Impresiones de actividad*** aumenta cada vez que se sirve el contenido de la actividad. (Medido por [!DNL Target].)

Cuando un visitante ve una página que contiene una actividad, se establece una variable para ese visitante que incluye el nombre de esa actividad.

Tenga en cuenta lo siguiente:

* Las métricas anteriores entran en déclencheur cuando un usuario cumple los requisitos para una actividad y el contenido se devuelve de [!DNL Target]. Esto no significa necesariamente que el usuario haya visto la oferta. Si una experiencia de actividad está por debajo del pliegue y el usuario no se desplaza hacia abajo en la página, la oferta la proporcionó [!DNL Target] pero el usuario no la vio.
* **[!UICONTROL Impresiones de actividad]** (medidas por [!DNL Target]) y **[!UICONTROL Instancias]** (medidas por [!DNL Analytics]) son iguales, a menos que haya varias llamadas de mbox en la misma página de la misma actividad. Esto hace que se cuenten varias impresiones de actividad, pero solo una instancia.

Para obtener más información, consulte [Cómo configurar informes de A4T en Analysis Workspace para actividades de segmentación automática](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=es) en *Tutoriales de Adobe Target*.

+++

+++ Impresiones de actividad y conversiones de actividad más altas en Analysis Workspace que en Reports &amp; Analytics

[!DNL Reports & Analytics] aplica un modelo de atribución del mismo contacto a las &quot;impresiones de actividad&quot; y a las &quot;conversiones de actividad&quot;, mientras que [!DNL Analysis Workspace] muestra las métricas sin procesar, que pueden aparecer infladas debido a la persistencia de la dimensión [!DNL Target].

Para evaluar las métricas precisas de **[!UICONTROL Impresiones de actividad]** y **[!UICONTROL Conversiones de actividad]** en [!DNL Analysis Workspace], asegúrese de que ambas métricas tengan aplicado el modelo de atribución **[!UICONTROL Mismo contacto]**. Los modelos se pueden aplicar haciendo clic en el engranaje de configuración de columna, habilitando **[!UICONTROL Modelos de atribución no predeterminados]** y, a continuación, seleccionando **[!UICONTROL Mismo contacto]**. Para obtener más información sobre la atribución, consulte [Información general de Attribution IQ](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/attribution.html?lang=es) en la *Guía de herramientas de Analytics*.

+++

+++ Significado de &quot;conversiones de la actividad&quot; cuando se selecciona una métrica de Analytics durante la configuración de la actividad

&quot;Conversiones de la actividad&quot; está vacío si se seleccionó una métrica de [!DNL Analytics] como métrica de conversión de la actividad.

+++

+++ Diferentes números de visitantes únicos en Analytics y A4T

Cuando se ejecuta una prueba A/B que usa la prueba T de [Welch](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} (la métrica de confianza) para elegir a un ganador de la prueba, una de las suposiciones es que hay un horizonte de tiempo fijo. La prueba no es estadísticamente válida a menos que se observe ese tamaño de muestra fijo.

La métrica **[!UICONTROL Visitantes únicos]** es diferente en [!DNL Analytics] y [!DNL Target] solo cuando se visualiza un período más corto que la prueba real. Si no se ha alcanzado el tamaño de la muestra, la prueba no es tan fiable. Para obtener más información, consulte [Cómo no ejecutar una prueba A/B](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) en el sitio web de [Evan Miller](https://www.evanmiller.org/index.html).

La métrica **[!UICONTROL Visitantes únicos]** muestra el número de personas que han estado expuestas a la prueba y que han visitado el sitio durante el período de tiempo especificado. Esas personas son parte de la prueba y deben ser contadas. Para ver solo el número de personas que estuvieron expuestas durante una sola semana, cree un segmento de visitantes que tuvieron una impresión de actividad y aplíquelo al informe.

El tiempo que la variable [!DNL Target] persiste se puede reducir a una sesión. Sin embargo, esto puede resultar problemático en pruebas en las que el evento de conversión no es tan probable que se produzca dentro de la misma sesión.

+++

+++ El mismo visitante se cuenta en varias experiencias en Analytics

Se puede contar el mismo visitante en varias experiencias en [!DNL Analytics] por los siguientes motivos:

* El perfil [!DNL Target] expiró pero la cookie [!DNL Analytics] sigue ahí. En este caso, [!DNL Target] vuelve a evaluar al usuario, pero [!DNL Analytics] considera que el visitante es la misma persona.
* Si el visitante usa `mbox3rdPartyId`, cuando el visitante anónimo se combina con el perfil de ID de terceros, [!DNL Target] podría poner al visitante en una experiencia diferente para emparejarlo con el ID de terceros. Para obtener más información, consulte [Sincronización de perfiles en tiempo real para mbox con ID de terceros](/help/main/c-target/c-visitor-profile/3rd-party-id.md#concept_BF4113593F614987B1D3E359AE1C5732).
* [!DNL Analytics] podría rastrear diferentes dispositivos como si fuera el mismo visitante de forma distinta a como lo hace [!DNL Target] con esos dispositivos: la configuración del ID de terceros en [!DNL Target] es diferente a la de [!DNL Analytics].

+++

## Datos y persistencia no especificados

+++ &quot;No especificado&quot; en los informes de Analytics

En otros informes, &quot;sin especificar&quot; significa que los datos no cumplían una regla de clasificación, pero esto no debería suceder nunca en A4T. Si se muestra &quot;sin especificar&quot;, el servicio de clasificación aún no se ha ejecutado. Los datos de la actividad suelen tardar entre 24 y 72 horas en aparecer en los informes. Aunque las actividades no aparecen en este informe hasta llegado ese momento, todos los datos de visitantes asociados a esas actividades se capturan y aparecen cuando se completa la clasificación.

Tras el periodo de clasificación, los datos aparecen en estos informes aproximadamente una hora después de recabarse del sitio web. Todas las métricas, segmentos y valores de los informes provienen del grupo de informes seleccionado al configurar la actividad.

Si la clasificación se realizó para la actividad y aún se muestra una fila &quot;No especificado&quot; en el informe, asegúrese de que el informe no esté usando una métrica que no sea [!DNL Target] para mostrar los datos. A menos que el informe esté usando una métrica específica de [!DNL Target], esa fila &quot;Sin especificar&quot; contiene eventos para llamadas que no están asociadas con [!DNL Target]. Esa fila no contiene información asociada a [!DNL Target] (por ejemplo, visitantes, visitas o impresiones).

+++

+++ Métricas de Target enviadas a Analytics después de desactivar la actividad

La variable de [!DNL Target] enviada a [!DNL Analytics] caduca, de forma predeterminada, en un plazo de 90 días. El Servicio de atención al cliente puede ajustar este periodo de caducidad si es necesario. Sin embargo, esta configuración es global para todas las actividades, por lo que no se debería cambiar para un caso.

Las variables [!DNL Target] se pueden enviar a [!DNL Analytics] después del período de caducidad, ya que la caducidad es de 90 días, pero solo si el usuario nunca ve otra actividad [!DNL Target] habilitada para A4T. Si un usuario regresa al sitio el día 45 y ve otra actividad, el contador del valor de la eVar de A4T se restablece a 90 días. Esto significa que la primera campaña desde el día 1 ahora podría persistir hasta 45 + 90 = 135 días. Si el usuario sigue regresando, las métricas de actividades mucho más antiguas pueden aparecer en los informes. A medida que los usuarios eliminan las cookies y no regresan al sitio, los números de esa actividad disminuyen, pero aún se pueden ver.

Esto significa que las actividades siguen teniendo vistas de página, visitas, etc., durante un máximo de 90 días después de que finalice la actividad, para los visitantes que se convirtieron en parte de la actividad mientras estaba activa. Sin embargo, la métrica **[!UICONTROL Impresiones de actividad]** no debería mostrar ninguna impresión una vez finalizada la actividad.

Este comportamiento es normal. La variable de A4T funciona como cualquier otra eVar: el valor se asocia con el usuario hasta que alcanza el periodo de caducidad (90 días). Como resultado, si una actividad está activa solo durante dos semanas, el valor sigue asociado con el usuario durante al menos los próximos 90 días.

Como práctica recomendada, vea los informes de esa actividad solo durante el período de tiempo en el que estaba activa la actividad. Las fechas están configuradas correctamente de forma predeterminada cuando la actividad se visualiza en [!DNL Analytics], por lo que a menos que la fecha se haya ampliado manualmente, no debería ser un problema desde el punto de vista de la creación de informes.

A modo de ejemplo, supongamos que la variable de A4T caduca pasados 90 días y que la prueba está activa del 1 al 15 de enero.

El 1 de enero, el usuario llega al sitio, ve la actividad XYZ una vez y, después, efectúa cinco vistas de página. En las dos semanas siguientes, el usuario no regresa al sitio. Los datos tienen este aspecto para este usuario:

| Nombre de la actividad | Instancias (impresiones) | Vistas de páginas | Visitas | Visitantes únicos |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 5 | 1 | 1 |

El usuario regresa el 1 de febrero, ve cinco páginas más y no encuentra más actividades [!DNL Target], y la actividad original ya no está activa. Aunque ya no está activa, la actividad todavía sigue al usuario mediante la persistencia de eVar. Los datos de este momento son estos:

| Nombre de la actividad | Instancias (impresiones) | Vistas de páginas | Visitas | Visitantes únicos |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 10 | 2 | 1 |

El usuario vuelve el 1 de marzo y ve una actividad nueva: ABC. Esta vez el usuario también ve cinco páginas. La actividad XYZ sigue al usuario a través de la persistencia y este usuario tiene ABC establecido, por lo que aparecen dos elementos de línea en los informes:

| Nombre de la actividad | Instancias (impresiones) | Vistas de páginas | Visitas | Visitantes únicos |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 15 | 3 | 1 |
| ABC | 1 | 5 | 1 | 1 |

El usuario regresa el 1 de abril, ve otras cinco páginas y realiza una compra. La caducidad de 90 días de ese primer valor de eVar se restablece el 1 de abril, lo que se refleja en los informes. Todas las [!DNL Target] actividades que el usuario ve reciben el crédito por la conversión, pero se deduplica el número total de conversiones:

| Nombre de la actividad | Instancias (impresiones) | Vistas de páginas | Visitas | Visitantes únicos | Pedidos |
|--- |--- |--- |--- |--- |--- |
| XYZ | 1 | 20 | 4 | 1 | 1 |
| ABC | 1 | 10 | 2 | 1 | 1 |
| Total | 2 | 20 | 3 | 1 | 1 |

Ambas experiencias se vieron antes de la conversión, por lo que ambas reciben &quot;crédito&quot; por el pedido. Sin embargo, solo se realizó un pedido en el sistema, y el total refleja eso. Para los informes de [!DNL Target], no se compara una actividad de [!DNL Target] con otra actividad para ver cuál tiene más éxito, por lo que no importa que todas las actividades que el usuario haya visto obtengan crédito. Se comparan los resultados de dos elementos dentro de la misma actividad. Un usuario no puede ver diferentes experiencias en la misma actividad, por lo que la contaminación cruzada del crédito de pedidos no es motivo de preocupación.

Para obtener más información, consulte [Variables de conversión (eVar)](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/conversion-var-admin.html?lang=es) en la *Guía de administración de Analytics*.

+++

+++ Más impresiones después de desactivar la actividad

Una fuente de impresiones en el informe de una actividad de A4T después de la desactivación puede ser el tráfico en modo de control de calidad. [!DNL Target] no suele registrar eventos para una actividad desactivada, pero [!DNL Analytics] no tiene forma de saber que las impresiones provienen del modo de control de calidad. Cuando se recupera el informe de actividad [!DNL Target] de [!DNL Analytics], muestra estas impresiones. Esto funciona según lo diseñado, ya que los clientes necesitan una forma de comprobar los informes de A4T con el modo de control de calidad, aunque la actividad no esté activa.

+++

## Configuración de actividades y grupos de informes

+++ No se puede acceder a la configuración avanzada para métricas de objetivo

Para las actividades que usan [!DNL Analytics] como fuente de informes (A4T), la métrica de objetivo usa la configuración **[!UICONTROL Aumentar recuento y mantener al usuario en la actividad]** y **[!UICONTROL En cada impresión]**. Estas configuraciones *no* se pueden configurar.

Para obtener más información, consulte &quot;No se puede acceder a la configuración avanzada para métricas de objetivo&quot; en [Definiciones de métricas: preguntas más frecuentes sobre A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

+++ Grupos de informes virtuales

Aunque los grupos de informes virtuales no se incluyen en la lista **[!UICONTROL Grupo de informes]**, cualquier dato de A4T compartido con un grupo de informes vinculado a un grupo de informes virtuales en [!DNL Analytics] tiene acceso a esos datos. Tenga en cuenta que cualquier audiencia creada a partir de un grupo de informes virtuales no se puede compartir de nuevo con [!DNL Target].

+++

+++ Modificación del porcentaje de asignación de tráfico una vez activada la actividad

Cambiar el porcentaje de asignación de tráfico en una actividad después de la activación puede generar informes incoherentes en [!DNL Analytics], ya que el cambio solo afecta a los nuevos visitantes. Los visitantes que regresan no se ven afectados.

Como práctica recomendada, detenga la actividad existente y luego cree una nueva actividad en lugar de cambiar el porcentaje después de la activación. Los informes de la nueva actividad comienzan con los nuevos visitantes y los datos de los visitantes que regresan no generan informes incoherentes.

+++

## Segmentación automática

+++ Recuento de visitas y asignación de crédito de conversión en una actividad de segmentación automática que utiliza A4T

Cuando un visitante califica para una actividad de A4T, ve contenido en ella o se convierte en ella, [!DNL Target] envía datos de evento a [!DNL Analytics]. Estos datos de evento permiten que [!DNL Analytics] atribuya eventos de conversión y otros eventos de flujo de navegación que se producen en la página a las actividades y experiencias de [!DNL Target] relevantes.

Tenga en cuenta los siguientes puntos al ver los informes de [!DNL Analytics]:

* En general, como práctica recomendada, la ventana de creación de informes debe comenzar desde la fecha de inicio de la actividad.
* Si se produce una conversión fuera de la ventana del informe, la conversión no será visible en [!DNL Analytics].
* En la porción de tráfico &quot;segmentada&quot; para las actividades de [!UICONTROL segmentación automática], los visitantes pueden ver diferentes experiencias de una sesión a la siguiente. Por ejemplo, el perfil o el contexto de un visitante pueden haber cambiado y los algoritmos de aprendizaje automático de [!DNL Target] determinan que es más probable que el visitante realice la conversión en una nueva experiencia. A medida que los visitantes pasan de una experiencia a otra, el recuento de visitas aumenta con cada experiencia vista. Esto es distinto a las actividades normales de las pruebas A/B, donde las experiencias se pegan a un visitante en todas las visitas.
* Si un visitante ve varias experiencias en todas las visitas, cualquier conversión siempre se atribuye a la última experiencia que vio el visitante. Como se ha mencionado, el recuento de visitas aumenta para cada experiencia que vio el visitante. Esto puede reducir artificialmente las tasas de conversión por experiencia al ver experiencias con la dimensión **[!UICONTROL Segmentado]** en [!DNL Adobe Analytics] informes.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-viewing-reports.md}}
