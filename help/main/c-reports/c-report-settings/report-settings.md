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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '1937'
ht-degree: 44%
---
# Introducción a la configuración de informes

Información para configurar los elementos que desea que aparezcan en el informe en [!DNL Adobe Target]. Las opciones de configuración de los informes se pueden guardar para usarlas posteriormente.

Para mostrar un informe:

1. Haga clic en **[!UICONTROL Actividades]** y luego en una actividad de la lista.
1. Haga clic en la ficha **[!UICONTROL Informes]**.

   ![Interfaz de usuario del informe](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Ajuste preestablecido de Target {#section_51F67341465045BEB4F1A2FB638A8EB1}

Puede guardar hasta diez ajustes preestablecidos de un informe de actividad después de configurarlo a su gusto (métricas, intervalos de fechas, públicos, configuración avanzada, etcétera). Todos los usuarios de [!DNL Target] pueden mostrar, editar y eliminar los distintos ajustes preestablecidos, independientemente de quién los haya creado.

También puede configurar un informe de actividad a su gusto y después guardar dicha configuración como su ajuste preestablecido predeterminado/favorito. Esta es la vista que se muestra cuando ve avanzar el informe de la actividad.

### Crear un ajuste preestablecido o un ajuste preestablecido predeterminado

1. Configure el informe de actividad como desee.

   A continuación se explica la configuración disponible, incluidas las métricas, los intervalos de fechas, las audiencias, la configuración avanzada, etc.

1. Junto a **[!UICONTROL Ajuste preestablecido de Target]**, haga clic en el icono **[!UICONTROL Más opciones]** ( ![Icono de más opciones](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Guardar como nuevo]**.

   Se muestra el cuadro de diálogo [!UICONTROL Crear ajuste preestablecido].

   ![Cuadro de diálogo Nuevos ajustes preestablecidos](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. Revise la información de las secciones **[!UICONTROL Filtros]** para asegurarse de que el informe está configurado como desea y, a continuación, especifique el **[!UICONTROL Nombre de ajuste preestablecido]** (hasta 50 caracteres).
1. (Condicional) Si desea que esta sea su vista de informe predeterminada/favorito, active la opción **[!UICONTROL Establecer como ajuste preestablecido predeterminado]**.
1. Haga clic en **[!UICONTROL Crear]**.

### Seleccionar un ajuste preestablecido diferente

Seleccione el ajuste preestablecido que desee en la lista desplegable **[!UICONTROL Ajuste preestablecido de Target]**.

### Editar un ajuste preestablecido

1. Seleccione el ajuste preestablecido que desee editar.
1. Edite la configuración del informe a su gusto (métricas, intervalos de fechas, audiencias, configuración avanzada, etc.).

   Después de hacer clic en [!UICONTROL Guardar] después de editar la configuración del informe, aparece un asterisco ( &#42;) después del nombre del ajuste preestablecido para indicar que ha cambiado.

1. Haga clic en el icono **[!UICONTROL Más opciones]** (![Icono de más opciones](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Guardar como nuevo]** para crear un ajuste preestablecido nuevo.

### Eliminar un ajuste preestablecido

1. Seleccione el ajuste preestablecido que desee eliminar.
1. Haga clic en el icono **[!UICONTROL Más opciones]** (![Icono de más opciones](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Eliminar]**.

1. Vuelva a hacer clic en **[!UICONTROL Eliminar]** para confirmar la eliminación (los ajustes preestablecidos eliminados no se pueden recuperar).

### Gestión de errores preestablecidos

Si un ajuste preestablecido deja de ser válido, se indica mediante avisos y mensajes dentro de los informes. El aviso o mensaje le indica que elija otra audiencia, métrica, grupo de hosts o experiencia para crear un ajuste preestablecido válido.

La lista siguiente describe algunas de las situaciones que pueden provocar que un ajuste preestablecido deje de ser válido:

* Se elimina una audiencia de informes de la actividad, pero la definición del ajuste preestablecido sigue haciendo referencia a ella.
* Se eliminan una o más métricas, pero la definición del ajuste preestablecido sigue haciendo referencia a ellas. Por ejemplo, podría eliminar una o más métricas de la actividad y, después, agregar nuevas métricas.
* Uno o más grupos de hosts (entorno) no existen, pero la definición del ajuste preestablecido hace referencia a ellos.
* Se eliminan una o más experiencias tras la creación del ajuste preestablecido, pero la definición del ajuste sigue haciendo referencia a ellas.
* Un ajuste preestablecido no es semánticamente válido porque algunas entidades referidas siguen existiendo, pero se han actualizado de un modo que la definición del ajuste preestablecido ha cambiado semánticamente. Por ejemplo, suponga que creó un ajuste preestablecido denominado “Ingresos en Chrome”. Posteriormente actualizó la actividad para medir la métrica Conversión en vez de Ingresos. Esta actualización de la definición de actividad invalida semánticamente la definición del ajuste preestablecido.

## [!UICONTROL Métrica de informes] {#section_894ABD7148244806B7CE556EBBA2AD62}

Haga clic en la lista desplegable **[!UICONTROL Métrica del informe]** para seleccionar una [métrica de éxito](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) diferente o varias métricas que se mostrarán en el gráfico.

De manera predeterminada, la métrica principal se determina al configurar las métricas de éxito al crear la actividad. Si cambia la configuración y vuelve a guardar la actividad, se actualizará la métrica principal para informes.

Para obtener más información sobre cómo seleccionar varias métricas para verlas en los informes, consulte [Ver varias métricas en un informe](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#concept_9E3C3F6F3EC1412FAF252975AC0720B7).

## [!UICONTROL Público] {#section_70926EB4618945D9AFF2B0564FF3717B}

Haga clic en la lista desplegable **[!UICONTROL Audiencia]** para cambiar la audiencia mostrada en el informe.

Para obtener más información, consulte [Audiences](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522).

## [!UICONTROL Intervalo de fecha preestablecido]

Haga clic en la lista desplegable **[!UICONTROL Intervalo de fecha preestablecido]** para elegir entre intervalos de fecha preestablecidos.

Seleccione las nuevas fechas **[!UICONTROL inicial]** y **[!UICONTROL final]** del informe. También puede usar los intervalos **[!UICONTROL Inicio de actividad]** y **[!UICONTROL Inicio de actividad - Fin de actividad]**.

Los intervalos de fechas predefinidos incluyen: últimos 7 días, últimos 15 días o últimos 30 días. Estos intervalos de fechas predefinidos se pueden extender. Si la fecha de inicio es anterior al número de días seleccionado, el calendario muestra el intervalo desde la fecha de inicio, pero se desplaza una vez que la fecha de inicio es anterior al número de días seleccionados a medida que aumenta la duración de la actividad.

Los informes tienen las siguientes restricciones de fechas:

* La fecha de inicio del informe debe estar entre los dos últimos años.
* Los informes de grupos de ofertas están limitados a 99 días a partir del día actual.
* Los informes por horas tienen un límite de 15 días.

## Intervalo de fechas {#section_A410A768403C4E01891F95CB357E63ED}

El cuadro [!UICONTROL Intervalo de fechas] muestra el intervalo de fechas actual del informe. Haga clic en el icono **[!UICONTROL Calendario]** ( ![Icono del calendario](/help/main/assets/icons/Calendar.svg) ) para mostrar un calendario que le permita cambiar el intervalo de fechas del informe.

## Configuración {#section_D99CE462107D45CABE0960F820E1E972}

Para configurar los ajustes del informe:

1. Haga clic en el icono **[!UICONTROL Configuración de informes]** ( ![icono Configuración de informes](/help/main/assets/icons/Setting.svg) ) y realice los cambios que desee (como se explica más abajo).
1. Haga clic en **[!UICONTROL Guardar]** cuando termine.

Las opciones dependen del tipo de actividad que se seleccione:

### Metodología de contabilización

Seleccione la metodología que desee:

* Visitantes
* Visitas
* Impresiones de actividad

### Control

Seleccione la experiencia de control que se utilizará para calcular y comparar el alza.

### Entorno {#environment}

Seleccione el entorno (grupo de hosts) que se utilizará para el informe. Para obtener más información, consulte [Hosts](/help/main/administrating-target/hosts.md#concept_516BB01EBFBD4449AB03940D31AEB66E).

>[!NOTE]
>
>Si su organización utiliza [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=es){target=_blank} (AEP) para enviar datos de métricas a [!DNL Target], el entorno de la secuencia de datos de AEP debe coincidir con el entorno en la configuración del informe [!DNL Target].

### Restablecer datos del informe

Haga clic en [!UICONTROL Restablecer datos del informe]. Restablezca los datos de informes para eliminar los datos antiguos. Los visitantes actuales permanecen en la actividad.  Esta opción solo está disponible para los que tengan permisos de [!UICONTROL Aprobador].

>[!IMPORTANT]
>
>Esta es una acción permanente y no se puede deshacer.

Excluir valores extremos

La opción [!UICONTROL Excluir valores extremos] solo se aplica a las actividades con tipos de métrica de ingresos y participación. Para obtener más información, consulte [Exclusión de pedidos extremos](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#task_2AE7743FFCDD466DAEEB720BE5F33DAA).

## Descargar {#section_77E65C50BAAF4AB79242DB3A8778ADEF}

Haga clic en el icono **[!UICONTROL Descargar]** ( ![Icono de descarga](/help/main/assets/icons/Download.svg) ) para descargar los datos del informe en formato [!DNL .csv] y poder importarlos rápidamente a Excel, Access o cualquier otro programa de análisis de datos.

Para obtener más información, consulte [Descarga de datos en un archivo CSV](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md).

## Actualizar {#section_E203729F2F314DF3856D2EE67C60B370}

Haga clic en el icono **[!UICONTROL Actualizar]** ( ![Icono de actualización](/help/main/assets/icons/Refresh.svg) ) para actualizar la tabla y la vista de gráfico de un informe sin actualizar toda la página, su configuración o su intervalo de fechas.

## Más opciones {#section_AB1B5C695D7045A0A0AC0E2698D2E7DE}

Haga clic en el icono **[!UICONTROL Más opciones]** ( ![Icono de más opciones](/help/main/assets/icons/MoreSmallListVert.svg) ) para acceder a las opciones [!UICONTROL Guardar como nuevo] y [!UICONTROL Eliminar].

## Ver opciones

Puede ver el informe en varios formatos, según el tipo de actividad. Seleccione la opción que desee.

* **Vista de tabla**: haga clic en el icono **[!UICONTROL Vista de tabla]** ( ![icono de Vista de tabla](/help/main/assets/icons/Table.svg) ) para ver el informe como una tabla.
* **Vista de gráfico**: haga clic en el icono **[!UICONTROL Vista de gráfico]** (![Icono de vista de gráfico](/help/main/assets/icons/GraphTrend.svg) ) para ver el informe como un gráfico.
* **Segmentos automatizados**:(Disponible solo para las actividades [!UICONTROL Automated Personalization] (AP) y [!UICONTROL Segmentación automática] (AT).) Haga clic en el icono **[!UICONTROL Segmentos automatizados] (![icono de Segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) para ver el [informe de segmentos automatizados](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md).
* **Atributos importantes**: (Disponible solo para las actividades [!DNL Automated Personalization] (AP) y [!UICONTROL Segmentación automática] (AT).) Haga clic en el icono **[!UICONTROL Atributos importantes]** ( ![icono de Atributos importantes](/help/main/assets/icons/ViewList.svg) ) para ver el [informe de Atributos importantes](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).

## Alza promedio, límites de alza e intervalo de confianza {#section_0D87615B1D3344B3858BA494EEBC16FB}

Los informes incluyen varios puntos de datos y representaciones de visualización que comprenden los límites de la elevación y el nivel de confianza asociado a su actividad. Esto le ayuda a determinar un ganador con mayor precisión.

Para obtener más información, consulte [Cálculos estadísticos en Pruebas A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

Tenga en cuenta lo siguiente:

* Solo está disponible cuando se visualizan informes en [!UICONTROL Vista de tabla].
* Esta característica no está disponible para actividades que utilicen [Analytics como fuente de informes (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

## Contribución de ubicación. {#section_5832F126AC114AE1ABFFF4D9B904393B}

Haga clic en el icono [[!UICONTROL Contribución de ubicación]](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) (![icono de Contribución de ubicación](/help/main/assets/icons/LocationContribution.svg) ) para que el informe muestre la contribución por ubicación para las actividades de Prueba multivariable (MVT).

## Experiencias {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Solo está disponible cuando se visualiza el informe en [!UICONTROL Visualización de gráfico].

Seleccione o anule la selección de las experiencias en la parte izquierda de la tabla para mostrar u ocultar las experiencias correspondientes.

## Media móvil {#section_59066693158C4433B87D07402C2BC6CD}

Solo está disponible cuando se visualiza el informe en [!UICONTROL Visualización de gráfico].

&quot;Promedio en curso&quot; refleja las conversiones acumuladas (desde el inicio de la ventana de creación de informes hasta la fecha representada en el gráfico) divididas por los visitantes acumulados.

Seleccione la visualización de gráfico que desee:

* Media móvil
* Alza media móvil
* Diario
* Alza diaria

El nombre de esta lista desplegable varía según la vista seleccionada, pero siempre será uno de los indicados arriba.

## Metodología de contabilización {#section_01B0ED5665C74AE1AE97259800190C3E}

Solo está disponible cuando se visualiza el informe en [!UICONTROL Visualización de gráfico].

Puede elegir la metodología de contabilización para los gráficos de los informes. Tenga en cuenta que esto no es compatible con las actividades [!UICONTROL Automated Personalization] (AP).

Para acceder a la opción [!UICONTROL Metodología de contabilización], mientras ve un informe en modo de gráfico, haga clic en la lista desplegable **[!UICONTROL Mi objetivo principal]** y, a continuación, seleccione la metodología de contabilización.

La metodología de contabilización será la misma que se seleccionó en el cuadro de diálogo [!UICONTROL Ajustes] descrito anteriormente.

De forma predeterminada, el gráfico se representa en modo [!UICONTROL Diario].

Puede cambiar el modo haciendo clic en la lista desplegable [!UICONTROL Diario] y luego seleccionando una opción acumulativa.

>[!NOTE]
>
>El nombre de esta lista desplegable varía según el modo seleccionado.

Hay cuatro modos para las actividades de [!UICONTROL Segmentación automática]: [!UICONTROL Control diario], [!UICONTROL Segmentación diaria], [!UICONTROL Control acumulativo] y [!UICONTROL Segmentación acumulativa].

El orden predeterminado de representación del gráfico es el siguiente:

* **[!UICONTROL Prueba A/B] (incluidas [!UICONTROL Asignación automática] y [!UICONTROL Automated Personalization])**: orden descendente de creación de la experiencia.
* **[!UICONTROL Segmentación de experiencias] (XT)**: orden de las experiencias en la actividad.
* **[!UICONTROL Prueba multivariable] (MVT)**: Alfabético por nombre de experiencia.
* **[!UICONTROL Recommendations]**: orden descendente de creación de la experiencia.

Cuando trabaje con las opciones de [!UICONTROL Metodología de contabilización], tenga en cuenta las siguientes advertencias:

* Para las [[!UICONTROL actividades de segmentación automática]](/help/main/c-activities/auto-target/auto-target-to-optimize.md), no hay opción para seleccionar &quot;Visitantes&quot; como metodología de conteo. [!UICONTROL Segmentación automática] es el único tipo de actividad que los visitantes no pueden trazar.
* Para las actividades que usan [Analytics como fuente de informes (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md), no se puede trazar el visitante, la visita o la impresión de forma acumulativa.

## Trabajar con gráficos que tengan más de 16 experiencias en la actividad

Si una actividad tiene menos de 16 experiencias, cada una se representa en el gráfico con un color distinto.

Si una actividad tiene más de 16 experiencias, en el gráfico se muestran las líneas coloreadas para las 16 primeras. Las demás aparecen atenuadas en el panel Experiencias del lado izquierdo y sus líneas correspondientes no se representan en el gráfico. No pueden mostrarse más de 16 experiencias al mismo tiempo.

Si pasa el cursor sobre cualquiera de las experiencias en gris, en el gráfico se muestra temporalmente su correspondiente nueva línea de diagrama gris. Para representar en color la línea de diagrama de una experiencia en gris, puede anular la selección de una de las experiencias que se muestran en color haciendo clic en su nombre y, a continuación, haciendo clic en el nombre de la experiencia en gris deseada.

En el gráfico se representan las líneas de las 16 primeras experiencias (algunas se solapan, por lo que parece que hay menos de 16 líneas). El punto de color del panel Experiencias, situado la izquierda junto a cada nombre de experiencia, indica que la línea de diagrama de la experiencia se muestra en su color correspondiente.

Si se desplaza hacia abajo por el panel Experiencias, verá que los nombres de las experiencias 17 a 26 aparecen atenuados, como se muestra en la siguiente ilustración:

Si pasa el cursor sobre una de las experiencias en gris, en el gráfico se muestra temporalmente su correspondiente nueva línea de diagrama gris.

Supongamos que desea mostrar la línea de trazado para la Experiencia R y que no desea ver la línea para la Experiencia P. Puede hacer clic en el nombre de Experience P para anular la selección y, a continuación, hacer clic en el nombre de Experience R para seleccionarlo, como se muestra a continuación:

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
