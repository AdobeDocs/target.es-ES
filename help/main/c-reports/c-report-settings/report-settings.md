---
keywords: Target;informes;configuración de informes;ajuste preestablecido;ajuste preestablecido de Target;métrica;público;intervalo de fechas;configuración;descarga;vista de tabla;vista de gráfico;alza promedio;alza;límite de alza;intervalo de confianza;confianza;contribución de ubicación;promedio actual;metodología de recuento
description: Obtenga información sobre cómo definir la configuración de informes en Adobe Target, incluidas las métricas, las audiencias, los intervalos de fechas y mucho más.
title: ¿Cómo configuro la configuración de los informes?
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 15%
---
# Introducción a la configuración de informes {#report-settings}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a guardar los ajustes preestablecidos de informe, a elegir la métrica, la audiencia y el intervalo de fechas de un informe y a usar la configuración, la vista de tabla y las opciones de vista de gráfico.

>[!ENDSHADEBOX]

La configuración del informe determina los elementos que aparecen en un informe de [!DNL Adobe Target], como la métrica, la audiencia, el intervalo de fechas, la metodología de recuento y la vista. La configuración del informe se puede guardar como ajustes preestablecidos para usarlos más adelante.

Para mostrar un informe:

1. Haga clic en **[!UICONTROL Actividades]** y luego en una actividad de la lista.

1. Haga clic en la ficha **[!UICONTROL Informes]**.

   ![Interfaz de usuario del informe](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Ajuste preestablecido de Target {#section_51F67341465045BEB4F1A2FB638A8EB1}

Después de configurar el informe de una actividad individual como desee (métricas, intervalos de fechas, audiencias, configuración avanzada, etc.), puede guardar hasta diez ajustes preestablecidos diferentes. Todos los usuarios de [!DNL Target] pueden mostrar, editar y eliminar los ajustes preestablecidos, independientemente de quién los haya creado.

También puede guardar la configuración como su ajuste preestablecido predeterminado (favorito). Esta es la vista que se muestra cada vez que se visualiza el informe de esa actividad.

### Crear y administrar ajustes preestablecidos

1. Configure el informe de la actividad como desee.

   Las configuraciones disponibles se describen en las secciones siguientes.

1. Junto a **[!UICONTROL Ajuste preestablecido de Target]**, haga clic en el icono **[!UICONTROL Más opciones]** ( ![Icono de más opciones](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Guardar como nuevo]**.

   Se muestra el cuadro de diálogo **[!UICONTROL Crear ajuste preestablecido]**.

   ![Cuadro de diálogo Nuevos ajustes preestablecidos](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. Agregue un **[!UICONTROL Nombre de ajuste preestablecido]** y revise la información en la sección **[!UICONTROL Filtros]** para asegurarse de que el informe esté configurado como desea.

1. (Condicional) Para que este ajuste preestablecido sea la vista de informe predeterminada, active la opción **[!UICONTROL Establecer como ajuste preestablecido predeterminado]**.

1. Haga clic en **[!UICONTROL Crear]**.

1. Para trabajar con un ajuste preestablecido existente, realice una de las siguientes acciones:

   * **Select usa un ajuste preestablecido:** Select usa el ajuste preestablecido deseado de la lista desplegable **[!UICONTROL Ajuste preestablecido de Target]**.
   * **Edite un ajuste preestablecido:** Select el ajuste preestablecido y, a continuación, edite la configuración del informe como desee. Después de editar la configuración y hacer clic en **[!UICONTROL Guardar]**, aparece un asterisco ( &#42;) después del nombre del ajuste preestablecido para indicar que este ha cambiado. Para crear un nuevo ajuste preestablecido a partir de los cambios, haga clic en el icono **[!UICONTROL Más opciones]** ( ![icono Más opciones](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Actualizar]**.

     ![Cuadro de diálogo Nuevos ajustes preestablecidos](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **Eliminar un ajuste preestablecido:** Select el ajuste preestablecido, haga clic en el icono **[!UICONTROL Más opciones]** ( ![Icono de más opciones](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Eliminar]** y, a continuación, haga clic en **[!UICONTROL Eliminar]** de nuevo para confirmar. Los ajustes preestablecidos eliminados no se pueden recuperar.

### Gestión de errores preestablecidos

Las alertas y los mensajes dentro de los informes indican cuándo un ajuste preestablecido deja de ser válido. El aviso o mensaje le indica que elija otra audiencia, métrica, grupo de hosts o experiencia para crear un ajuste preestablecido válido.

Un ajuste preestablecido puede no ser válido en las siguientes situaciones:

* Se elimina una audiencia de informes de la actividad, pero la definición del ajuste preestablecido sigue haciendo referencia a ella.
* Se eliminaron una o más métricas, pero la definición del ajuste preestablecido no hace referencia a ellas. Por ejemplo, podría eliminar una o más métricas de la actividad y, después, agregar nuevas métricas.
* Uno o más grupos de hosts (entornos) no existen, pero la definición del ajuste preestablecido hace referencia a ellos.
* Una o varias experiencias se eliminaron después de crear el ajuste preestablecido, pero la definición del ajuste preestablecido hace referencia a ellas.
* Las entidades a las que se hace referencia siguen existiendo, pero se han actualizado de forma que cambia el significado de la definición de ajuste preestablecido. Por ejemplo, suponga que crea un ajuste preestablecido denominado &quot;Ingresos en Chrome&quot; y posteriormente actualiza la actividad para medir la métrica **[!UICONTROL Conversión]** en lugar de **[!UICONTROL Ingresos]**. Esta actualización invalida semánticamente la definición del ajuste preestablecido.

## Barra de informes {#report-toolbar}

La barra de herramientas del informe permite elegir qué muestra el informe y cómo se guarda, actualiza o descarga.

![Barra de herramientas de informes](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| # | Campo | Detalles |
|--- |--- |--- |
| 1 | **[!UICONTROL Ajustes preestablecidos]** | Select muestra un ajuste preestablecido guardado en la lista desplegable. Consulte [Crear y administrar ajustes preestablecidos](#create-and-manage-presets). |
| 2 | **[!UICONTROL Más opciones]** ( ![icono Más opciones](/help/main/assets/icons/MoreSmallListVert.svg) ) | Acceda a las opciones **[!UICONTROL Guardar como nuevo]** y **[!UICONTROL Eliminar]**. |
| 3 | **[!UICONTROL Métrica de informes]** | Select tiene una [métrica de éxito](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) diferente o varias métricas que se mostrarán en el gráfico. De forma predeterminada, la métrica principal es la que se determina en la configuración de métricas de éxito al crear la actividad. Si cambia la configuración y vuelve a guardar la actividad, se actualiza la métrica principal para los informes. Para obtener más información acerca de cómo seleccionar varias métricas, vea [Ver varias métricas en un informe](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics). |
| 4 | **[!UICONTROL Público]** | Cambie la audiencia mostrada en el informe. Para obtener más información, consulte [Audiences](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522). |
| 5 | **[!UICONTROL Intervalo de fecha preestablecido]** | Elija un intervalo de fecha preestablecido. Consulte [Intervalo de fecha](#date-range). |
| 6 | **[!UICONTROL Fecha inicial]** | Muestra la fecha de inicio del intervalo de fechas actual del informe. |
| 7 | **[!UICONTROL Fecha de finalización]** | Muestra la fecha de finalización del intervalo de fechas actual del informe. Haga clic en el icono **[!UICONTROL Calendario]** (![Icono de calendario](/help/main/assets/icons/Calendar.svg) ) para seleccionar las nuevas fechas de **[!UICONTROL Inicio]** y **[!UICONTROL Finalización]**. |
| 8 | **[!UICONTROL Configuración de informe]** ( ![icono Configuración de informe](/help/main/assets/icons/Setting.svg) ) | Configure la metodología de contabilización, el control, el entorno, etc. Ver [Configuración de informes](#section_D99CE462107D45CABE0960F820E1E972). |
| 9 | **[!UICONTROL Descargar]** ( ![Icono de descarga](/help/main/assets/icons/Download.svg) ) | Descargue los datos del informe en formato [!DNL .csv] para poder importarlos rápidamente a Excel, Access o cualquier otro programa de análisis de datos. Para obtener más información, consulte [Descarga de datos en un archivo CSV](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md). |
| 10 | **[!UICONTROL Actualizar]** ( ![Icono de actualización](/help/main/assets/icons/Refresh.svg) ) | Actualice la vista de tabla y gráfico del informe sin actualizar toda la página, su configuración o su intervalo de fechas. |

### Intervalo de fechas {#section_A410A768403C4E01891F95CB357E63ED}

Puede seleccionar el intervalo de **[!UICONTROL últimos 7 días]**, **[!UICONTROL últimos 15 días]** o **[!UICONTROL últimos 30 días]**, o el intervalo de **[!UICONTROL Inicio de actividad]** y **[!UICONTROL Inicio de actividad - Fin de actividad]**. Estos intervalos son intervalos móviles: si la fecha de inicio de la actividad es menor que el número de días seleccionados, el calendario muestra el intervalo desde la fecha de inicio. A continuación, el intervalo se desplaza hacia adelante una vez que la fecha de inicio es anterior al número de días elegidos a medida que aumenta la duración de la actividad.

Los informes tienen las siguientes restricciones de fechas:

| Informe | Restricción |
|--- |--- |
| Todos los informes | La fecha de inicio debe ser de los últimos dos años. |
| Informes de grupos de ofertas | Limitado a 99 días a partir del día de hoy. |
| Informes por hora | Limitado a 15 días. |

### Configuración de informes {#section_D99CE462107D45CABE0960F820E1E972}

Las opciones disponibles varían según el tipo de actividad seleccionado. Para establecer la configuración del informe:

1. Haga clic en el icono **[!UICONTROL Configuración de informes]** (![icono Configuración de informes](/help/main/assets/icons/Setting.svg) ) (**8** en la ilustración).

1. Realice los cambios que desee, tal como se describe en las siguientes opciones:

   +++ Metodología de contabilización

   Select usa la metodología deseada: **[!UICONTROL Visitantes]**, **[!UICONTROL Visitas]** o **[!UICONTROL Impresiones de actividad]**.

   La metodología de contabilización también se puede elegir para el gráfico del informe, cuando se ve un informe en modo de gráfico. Para ello, haga clic en la lista desplegable **[!UICONTROL Mi objetivo principal]** y luego seleccione la metodología de contabilización. La metodología es la misma que la seleccionada en el cuadro de diálogo **[!UICONTROL Configuración de informe]**. La metodología de recuento de gráficos no es compatible con las actividades **[!UICONTROL Automated Personalization]** (AP).

   Tenga en cuenta las siguientes advertencias:

   * Para las [**[!UICONTROL actividades de segmentación automática &#x200B;]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md), no hay opción para seleccionar&#x200B;**[!UICONTROL &#x200B; Visitantes &#x200B;]**&#x200B;como metodología de conteo.**[!UICONTROL &#x200B; Segmentación automática &#x200B;]**&#x200B;es el único tipo de actividad que los visitantes no pueden trazar.
   * Para las actividades que usan [Analytics como fuente de informes (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md), no se pueden representar los visitantes, las visitas ni las impresiones de manera acumulativa.

   +++

   +++ Control

   Select la experiencia de control que se utiliza para calcular y comparar el alza.

   +++

   +++ Entorno

   Select el entorno (grupo de hosts) que se utilizará para el informe. Para obtener más información, consulte [Hosts](/help/main/administrating-target/hosts.md#hosts).

   Si su organización usa [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=es){target=_blank} (AEP) para enviar datos de métricas a [!DNL Target], el entorno de la secuencia de datos de AEP debe coincidir con el entorno en la configuración del informe [!DNL Target].

   +++

   +++ Excluir valores extremos

   La opción **[!UICONTROL Excluir valores extremos]** solo se aplica a las actividades con tipos de métrica **[!UICONTROL Ingresos]** y **[!UICONTROL Participación]**. Para obtener más información, consulte [Exclusión de pedidos extremos](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values).

   +++

   +++ Restablecer datos del informe

   Haga clic en **[!UICONTROL Restablecer datos del informe]** para eliminar los datos de informes antiguos. Los visitantes actuales permanecen en la actividad. Esta opción solo está disponible para usuarios con permisos de **[!UICONTROL Aprobador]**.

   >[!IMPORTANT]
   >
   >Esta es una acción permanente y no se puede deshacer.

   +++

   +++ Dimensión

   Select la dimensión: Ingresos por visitante (RPV), Tasa de pedido, Valor de pedido promedio (AOV) o Ventas totales.

   +++

1. Haga clic en **[!UICONTROL Guardar]** cuando termine.

## Ver opciones

Según el tipo de actividad, puede ver el informe en varios formatos. Select el icono deseado:

| Ver | Detalles |
|--- |--- |
| **[!UICONTROL Vista de tabla]** ( ![icono de Vista de tabla](/help/main/assets/icons/Table.svg) ) | Muestra el informe en forma de tabla. |
| **[!UICONTROL Visualización de gráfico]** ( ![Icono de Visualización de gráfico](/help/main/assets/icons/GraphTrend.svg) ) | Muestra el informe en forma de gráfico. |
| **[!UICONTROL Segmentos automatizados]** ( ![icono de Segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) | Muestra el [informe Segmentos automatizados](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). Disponible solo para las actividades **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Segmentación automática]** (AT). |
| **[!UICONTROL Atributos importantes]** ( ![icono de Atributos importantes](/help/main/assets/icons/ViewList.svg) ) | Muestra el [informe Atributos importantes](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Disponible solo para las actividades **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Segmentación automática]** (AT). |

## Opciones de vista de tabla

### Alza promedio, límites de alza e intervalo de confianza {#section_0D87615B1D3344B3858BA494EEBC16FB}

Los informes incluyen varios puntos de datos y visualizaciones que muestran los límites del alza y el nivel de confianza asociado a la actividad. Estos elementos le ayudan a determinar un ganador con mayor precisión. Para obtener más información, consulte [Cálculos estadísticos en Pruebas A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

Tenga en cuenta lo siguiente:

* Esta característica solo está disponible cuando se ven informes en **[!UICONTROL Vista de tabla]**.
* Esta característica no está disponible para actividades que utilicen [Analytics como fuente de informes (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

### Contribución de ubicación. {#section_5832F126AC114AE1ABFFF4D9B904393B}

Haga clic en el icono [**[!UICONTROL Contribución de ubicación]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) (![icono de Contribución de ubicación](/help/main/assets/icons/LocationContribution.svg) ) para que el informe muestre la contribución por ubicación para las actividades de Prueba multivariable (MVT).

## Opciones de vista de gráfico

Las siguientes opciones solo están disponibles cuando visualiza el informe en **[!UICONTROL Visualización de gráfico]**.

### Experiencias {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Select o anule la selección de experiencias en la parte izquierda del gráfico para mostrar u ocultar las experiencias correspondientes.

### Media móvil {#section_59066693158C4433B87D07402C2BC6CD}

El promedio actual refleja las conversiones acumuladas (desde el inicio de la ventana de creación de informes hasta la fecha representada en el gráfico) divididas por los visitantes acumulados.

Select muestra la vista de gráfico que desee en la lista desplegable. El nombre de esta lista desplegable varía según la vista seleccionada y es uno de los siguientes:

* **[!UICONTROL Media móvil]**
* **[!UICONTROL Alza media en curso]**
* **[!UICONTROL Diario]**
* **[!UICONTROL Alza diaria]**

De forma predeterminada, el gráfico se representa en modo **[!UICONTROL Diario]**. Para cambiar el modo, haga clic en la lista desplegable **[!UICONTROL Daily]** y luego seleccione una opción acumulativa. El nombre de esta lista desplegable varía según el modo seleccionado.

Hay cuatro modos para las actividades de **[!UICONTROL Segmentación automática]**: **[!UICONTROL Control diario]**, **[!UICONTROL Segmentación diaria]**, **[!UICONTROL Control acumulativo]** y **[!UICONTROL Segmentación acumulativa]**.

### Orden de trazado

El orden predeterminado en el que se traza el gráfico depende del tipo de actividad:

| Tipo de actividad | Pedido |
|--- |--- |
| **[!UICONTROL Prueba A/B]** (incluyendo **[!UICONTROL Asignación automática]** y **[!UICONTROL Automated Personalization]**) | Orden de creación de la experiencia, en orden descendente. |
| **[!UICONTROL Segmentación de experiencias]** (XT) | Orden de las experiencias en la actividad. |
| **[!UICONTROL Prueba multivariada]** (MVT) | Alfabético por nombre de experiencia. |
| **[!UICONTROL Recommendations]** | Orden de creación de la experiencia, en orden descendente. |

### Gráficos con más de 16 experiencias

Si una actividad tiene menos de 16 experiencias, cada una se representa en el gráfico con un color distinto.

Si una actividad tiene más de 16 experiencias, las líneas de color de las 16 primeras se muestran en el gráfico (algunas líneas se superponen, por lo que parece que hay menos de 16 líneas). No pueden mostrarse más de 16 experiencias al mismo tiempo. Un punto de color junto a cada nombre de experiencia en el panel **[!UICONTROL Experiencias]** del lado izquierdo indica que la línea de trazado de la experiencia se muestra en el color correspondiente.

Las experiencias restantes aparecen atenuadas en el panel **[!UICONTROL Experiencias]** y no se muestran las líneas de trazado correspondientes en el gráfico. Si se desplaza hacia abajo en el panel **[!UICONTROL Experiencias]**, los nombres de las experiencias 17 a 26 aparecen atenuados, como se muestra en la siguiente ilustración:

Si pasa el ratón por encima de una experiencia en gris, se mostrará temporalmente en el gráfico una nueva línea de trazado gris correspondiente a esa experiencia.

Para mostrar la línea de trazado de una experiencia en gris en color, anule la selección de una experiencia que se muestre en color haciendo clic en su nombre y, a continuación, seleccione la experiencia en gris que desee haciendo clic en su nombre. Por ejemplo, supongamos que desea mostrar la línea de trazado para la Experiencia R y no desea ver la línea para la Experiencia P. Haga clic en el nombre de la Experiencia P para anular la selección y, a continuación, haga clic en el nombre de la Experiencia R para seleccionarla, como se muestra a continuación:

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
