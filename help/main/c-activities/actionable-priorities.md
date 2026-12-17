---
keywords: actividades;prioridades procesables;señales;Compañero de trabajo;en riesgo;listo para la decisión;tendencia a ganador;candidatos de prueba;limpieza
description: Aprenda a utilizar las prioridades procesables en Adobe Target para encontrar las pruebas A/B, las ubicaciones y las audiencias que necesitan una decisión o una acción, y a diagnosticarlas con su compañero de trabajo.
title: Prioridades procesables
feature: Activities
role: User
level: Beginner
source-git-commit: 1380dfccf4f09fe66e5ff00072d43a6cc24cf69f
workflow-type: tm+mt
source-wordcount: '1803'
ht-degree: 0%
---
# Prioridades procesables {#actionable-priorities}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a usar **[!UICONTROL Prioridades procesables]** para revisar las señales que [!DNL Adobe Target] genera acerca de sus pruebas, ubicaciones y audiencias en directo, y cómo diagnosticarlas con su Compañero de trabajo.

>[!ENDSHADEBOX]

La capacidad **[!UICONTROL Prioridades procesables]** centraliza las situaciones en su cuenta de [!DNL Target] que requieren una decisión o una acción, lo que elimina la necesidad de revisar cada actividad individualmente. A diario, [!DNL Target] analiza los datos de su cuenta y genera una señal para cada situación detectada. Cada señal se muestra como una tarjeta que describe la situación y recomienda el siguiente paso.

Para acceder a este menú, seleccione **[!UICONTROL Actividades]** > **[!UICONTROL Prioridades procesables]**.

![](assets/actionable-priorities-1.png)

## [!UICONTROL Necesita atención]

La pestaña **[!UICONTROL Necesita atención]** le ayuda a supervisar sus pruebas en directo sin revisar cada informe. Dos situaciones le cuestan conversiones o tráfico. Cuando una prueba ya tiene una experiencia ganadora pero sigue dividiendo el tráfico, parte de los visitantes sigue viendo las experiencias que generan menos conversión. Cuando una prueba recibe demasiado poco tráfico para su número de experiencias, es posible que nunca llegue a un resultado concluyente y el tráfico que recibe no aporta ningún aprendizaje. Esta pestaña identifica estas pruebas para que pueda desplegar la experiencia ganadora, ajustar la prueba o modificar su asignación de tráfico.

![](assets/actionable-priorities-2.png)

Cada prueba en directo se evalúa con las siguientes señales:

* [Decisión lista](#decision-ready) para una prueba que tenga una experiencia ganadora.
* [Tendencia al ganador](#trending-to-winner) de una prueba cuya experiencia principal se aproxime al umbral de confianza.
* [En riesgo](#at-risk) para una prueba que probablemente no produzca un resultado concluyente.

Cada prueba recibe como máximo una de estas señales.

Las señales de esta pestaña se aplican únicamente a las siguientes pruebas A/B:

* Las pruebas A/B manuales que están activas y que se activaron por primera vez hace al menos 14 días y que no tienen fecha de finalización ni fecha de finalización futura.
* Pruebas que utilizan el método estadístico estándar [!DNL Target]. Se excluyen las pruebas que utilizan informes bayesianos.
* Pruebas con una métrica de objetivo de conversión o ingresos.
* Las pruebas que usan [[!DNL Analytics for Target] (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) como fuente de informes se evalúan en los datos de [!DNL Analytics].
* Las pruebas que usan [[!DNL Customer Journey Analytics]](../c-integrating-target-with-mac/cja/target-reporting-in-cja.md) como origen de informes se evalúan en [!DNL Customer Journey Analytics] datos.

Una experiencia se compara con el control solo cuando ha recibido al menos 1000 visitantes.

### [!UICONTROL Decisión lista]

![](assets/actionable-priorities-3.png)

Esta señal indica que una prueba tiene una experiencia ganadora. Un aspirante se considera ganador cuando cumple las siguientes condiciones:

* Supera el control de la métrica de objetivo en al menos un 1 %.
* Alcanza una confianza de al menos el 95%. Este umbral aumenta con el número de experiencias comparado, por ejemplo, al 97,5 % para una prueba con tres experiencias.
* Su confianza se ha mantenido en el umbral o por encima de él durante los dos últimos controles semanales.
* La prueba ha alcanzado el tamaño de muestra de una prueba correctamente planificada.

Mientras la prueba siga dividiendo el tráfico, los visitantes que aportarían una mejor conversión en la experiencia ganadora se dirigen a otras experiencias. La acción recomendada es implementar la experiencia ganadora en todo el tráfico para garantizar la mejora. Si, en su lugar, finaliza la prueba, los visitantes ven el contenido predeterminado, que podría diferir de la experiencia de control.

Cada tarjeta muestra la confianza alcanzada por la experiencia ganadora y la acción recomendada. El valor **[!UICONTROL Lift]** indica cuánto mejor funciona la experiencia ganadora que el control, como porcentaje del valor de control.

Para preparar el despliegue de la experiencia ganadora con Coworker, selecciona **[!UICONTROL Planificar el despliegue con Coworker]** en la tarjeta.

La señal aún no se ha generado en los siguientes casos:

* La confianza supera el umbral, pero la prueba no ha alcanzado el tamaño de muestra planificado.
* La confianza ha superado el umbral solo durante la semana en curso y la prueba tiene datos de al menos dos semanas.
* La confianza ha vuelto a caer por debajo del umbral.

En estos casos, la señal se genera durante una ejecución diaria posterior, una vez cumplida la condición.

### [!UICONTROL En riesgo]

![](assets/actionable-priorities-4.png)

Esta señal indica que es poco probable que una prueba produzca un resultado concluyente con su configuración actual. Se considera que una prueba está en riesgo en los siguientes casos:

* El control tiene menos de 1000 visitantes.
* Ninguna experiencia ha alcanzado el 80 % de confianza y el control aún no tiene conversiones o tardaría más de 90 días en alcanzar la relevancia.

Solo se evalúan las pruebas con una métrica de objetivo de conversión para esta señal.

Las acciones recomendadas son aumentar la asignación de tráfico de la prueba, eliminar experiencias para que el tráfico se concentre en menos experiencias si la prueba tiene tres o más, o revisar el ámbito de la prueba con su propietario. Cuando la prueba no reciba visitantes, compruebe que su ubicación, audiencia y programación coincidan con el tráfico en directo.

Cada tarjeta muestra el nombre de la actividad, el tiempo transcurrido desde que se detectó la señal, el motivo por el que la prueba está en riesgo y la acción recomendada. Para analizar la prueba con [Coworker](/help/main/c-intro/coworker-skills.md), selecciona **[!UICONTROL Diagnosticar con Coworker]** en la tarjeta.

### [!UICONTROL Tendencia al ganador]

![](assets/actionable-priorities-5.png)

Esta señal indica que una prueba tiene una experiencia inicial prometedora, pero que su resultado aún no es concluyente. Una prueba es tendencia a ganadora cuando cumple las siguientes condiciones:

* La experiencia de liderazgo supera al control en al menos un 1 %.
* Su confianza es de al menos el 80 %, pero está por debajo del umbral necesario para identificar a un ganador. Este umbral es del 95 % para una prueba con dos experiencias y aumenta con el número de experiencias.
* Su confianza se ha mantenido en 5 puntos porcentuales en las últimas cuatro semanas.
* La prueba aún no ha alcanzado el número de visitantes que requiere, pero puede alcanzarla en un plazo de 90 días.

La acción recomendada es considerar cambiar la actividad a [[!UICONTROL Asignación automática]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), que dirige más tráfico a la experiencia principal mientras se completa la prueba. Este interruptor aumenta las conversiones durante el resto de la prueba, pero no produce un resultado más rápido. Realice la prueba A/B manual si su objetivo es clasificar todas las experiencias o obtener un resultado estadísticamente significativo.

Cada tarjeta muestra el nombre de la actividad, el tiempo transcurrido desde que se detectó la señal y la experiencia inicial, que aún no es concluyente. También puedes comprobar la **[!UICONTROL Confianza]** actual de la experiencia principal. Para revisar la prueba con el Compañero de trabajo, selecciona **[!UICONTROL Verificar con el Compañero de trabajo]** en la tarjeta.

## [!UICONTROL Candidatos de prueba]

La pestaña **[!UICONTROL Candidatos de prueba]** identifica las oportunidades para comenzar a probar o personalizar contenido. Las ubicaciones ocupadas que no utiliza ninguna actividad de, así como las capacidades de pago que no utiliza su cuenta, representan el tráfico y el valor que su programa de optimización aún no captura. En esta pestaña se enumeran estas oportunidades para que pueda decidir dónde crear la siguiente actividad.

La pestaña contiene las siguientes señales:

* [Prueba candidata](#test-candidate) para una ubicación que recibe tráfico significativo, pero que ninguna actividad usa.
* [Personalización sin usar](#unused-personalization) para una cuenta que tiene derecho a funcionalidades de personalización, pero no las usa.

![](assets/actionable-priorities-6.png)

### [!UICONTROL Candidato de prueba]

Esta señal indica que una ubicación recibe tráfico significativo, pero que ninguna actividad la utiliza, por lo que este tráfico nunca se ha probado. Las ubicaciones aparecen en la lista cuando cumplen las siguientes condiciones:

* Ha recibido un promedio de al menos 10,000 solicitudes por día en los últimos 90 días.
* Sigue recibiendo tráfico y ha recibido al menos una solicitud en los últimos 14 días.
* No se utiliza en ninguna actividad de que no sea una actividad finalizada o archivada.

Se excluyen el mbox global y los mboxes cuyo nombre contenga términos como indicador, función, configuración, seguimiento o parámetro, ya que no se utilizan para publicar contenido.

La acción recomendada es crear una prueba en esta ubicación. Una prueba en una ubicación que ya recibe tráfico es la forma más rentable de saber qué contenido se convierte mejor.

Cada tarjeta muestra el nombre de la ubicación, el tiempo transcurrido desde que se detectó la señal y el número de solicitudes que la ubicación recibió en los últimos 90 días. Puede comprobar el promedio de **[!UICONTROL tráfico]** de la ubicación, en solicitudes por día. Para diseñar una prueba con Coworker, selecciona **[!UICONTROL Diseñar prueba con Coworker]** en la tarjeta.

### [!UICONTROL Personalización sin usar]

Esta señal indica que su cuenta tiene derecho a [!DNL Automated Personalization] y a [!DNL Recommendations], pero no tiene actividades de ningún tipo, aparte de las eliminadas. Las actividades inactivas, finalizadas y archivadas se tienen en cuenta, por lo que una sola actividad [!DNL Recommendations] o [!DNL Automated Personalization] que no se haya eliminado evita esta señal. Su cuenta recibe como máximo una señal de este tipo.

La acción recomendada es crear una actividad de cualquier tipo, de modo que las capacidades incluidas en su asignación de derechos produzcan resultados.

La tarjeta muestra el tiempo transcurrido desde que se detectó la señal e indica que su cuenta no utiliza las funciones de personalización a las que está autorizada. Para explorar las opciones de personalización con Coworker, selecciona **[!UICONTROL Explorar con Coworker]** en la tarjeta.

## [!UICONTROL Limpieza]

La ficha **[!UICONTROL Limpieza]** identifica los elementos que se pueden quitar o reutilizar. Estos elementos no requieren una acción inmediata. El titular **[!UICONTROL Qué vale la pena limpiar]** de la parte superior de la pestaña resume los elementos detectados y el mosaico debajo del titular indica la cantidad de audiencias que no se utilizan.

![](assets/actionable-priorities-7.png)

Esta tabla de audiencias No utilizadas enumera las audiencias de [!DNL Target] que cumplen las siguientes condiciones:

* La audiencia se creó y modificó por última vez hace más de 60 días.
* Ninguna actividad utiliza la audiencia, directamente o dentro de una audiencia combinada, que no sean actividades finalizadas o archivadas.

Se excluyen las audiencias que no se pueden eliminar de la interfaz [!DNL Target], como las audiencias de [!DNL Adobe Experience Platform] o [!DNL Audience Manager]. La lista muestra las 20 audiencias que más tiempo han permanecido sin modificar, por lo que es posible que existan audiencias adicionales sin utilizar.

Para cada audiencia, la lista muestra la siguiente información:

* **[!UICONTROL Fecha de creación]**
* **[!UICONTROL Fecha de última modificación]**
* **[!UICONTROL Días transcurridos desde que se modificó]**: El número de días transcurridos desde el último cambio en la audiencia. Este valor no indica la última vez que una actividad utilizó la audiencia.

La eliminación de audiencias no utilizadas facilita la navegación por la biblioteca de audiencias. También puede reutilizar una audiencia en una nueva prueba. Select especificó el nombre de una audiencia para abrirla y luego reutilizar la [audiencia](/help/main/c-target/c-audiences/audiences.md) en una actividad o eliminarla. Revise cada audiencia individualmente antes de eliminarla y evite eliminar audiencias de forma masiva. Para revisar la lista con el compañero, seleccione **[!UICONTROL Revisar con el compañero]**.

## Recuerde

* Las señales se actualizan una vez al día. Cada ejecución reemplaza las señales del día anterior.

* Las señales se aplican a toda la cuenta.

* Cada tipo de señal muestra un máximo de 20 elementos. Cuando se detectan más señales, se conservan los siguientes elementos:

  * **[!UICONTROL Decisión lista]**: Las pruebas con el alza más alta.
  * **[!UICONTROL Tendencia al ganador]** y **[!UICONTROL En riesgo]**: Las pruebas con el tráfico diario más alto por experiencia.
  * **[!UICONTROL Candidato de prueba]**: Las ubicaciones con la mayor cantidad de solicitudes diarias.
  * **[!UICONTROL Audiencias sin usar]**: Las audiencias que más tiempo han permanecido sin modificar.

* Si el acceso está restringido a espacios de trabajo específicos, solo se muestran las señales de dichos espacios de trabajo, además de las señales de ubicación y cuenta.
