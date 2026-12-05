---
keywords: resolución de problemas;discrepancias entre métricas;preguntas más frecuentes;informes;nuevo visitante;nuevos visitantes;visitante que regresa;visitantes que regresan;visita de retorno;nueva visita
description: Explore una lista de preguntas frecuentes y sus respuestas acerca de los informes de Adobe [!DNL Target].
title: ¿Dónde puedo encontrar respuestas a preguntas acerca de los informes de [!DNL Target]?
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1382'
ht-degree: 9%
---
# Preguntas más frecuentes sobre la creación de informes {#reporting-faq}

>[!BEGINSHADEBOX]

**En esta página:** Encuentre respuestas a las preguntas más frecuentes acerca de cómo [!DNL Adobe Target] cuenta los visitantes y las visitas, y acerca de los datos que muestran los informes.

>[!ENDSHADEBOX]

Esta página responde a las preguntas más frecuentes sobre los informes en [!DNL Adobe Target]. En la primera sección se explica cómo se cuentan las métricas de Nuevos visitantes y Visitantes que regresan, y las preguntas que siguen abarcan los datos de informes que faltan, son más bajos o son desiguales.

## Cómo se cuentan los nuevos visitantes y los visitantes que regresan {#methodology}

La primera visita de un visitante nuevo dura mientras el visitante esté activo en el sitio. Si el visitante está inactivo durante 30 minutos o más, la sesión se restablece. Tras el restablecimiento, el visitante se convierte en un visitante que regresa en la siguiente visita o cuando vuelve a estar activo después de 30 minutos de inactividad.

Si un visitante se desplaza por el sitio cada 29 minutos durante un día completo, se cuenta como un visitante nuevo durante todo el día. La sesión nunca se restablece, porque el visitante nunca sobrepasa el umbral de 30 minutos.

En las secciones siguientes se explica con más detalle cómo se cuentan los nuevos visitantes y los visitantes que regresan, con ejemplos que explican por qué la suma de estos dos segmentos no siempre suma el número total de visitantes.

### Visitantes nuevos

Los visitantes se incluyen en el segmento Nuevos visitantes si se cumple una de las siguientes condiciones:

* Es la primera vez que el visitante visita el sitio.
* Es la primera vez que el visitante visita el sitio desde que se borraron las cookies.
* Es la primera vez que el visitante visita el sitio desde que [expiró el perfil del visitante](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md).

### Visitantes habituales

Los visitantes se incluyen en el segmento Visitante que regresa si han visitado anteriormente el sitio, si lo han abandonado durante un mínimo de 30 minutos y si han regresado al sitio con las mismas cookies. Siempre que un visitante regrese antes de que finalice la vida útil del perfil, será un visitante que retorna.

Por ejemplo, supongamos que la duración del perfil está establecida en 14 días (valor predeterminado). Los visitantes se incluyen en el segmento Visitantes que regresan si se cumplen las siguientes condiciones:

* El visitante visita el sitio por primera vez y se registra como Nuevo visitante.
* El visitante abandona el sitio, pero regresa seis días después.

La duración del perfil se establece en 14 días, por lo que este visitante se incluye en el segmento Visitantes que regresan. Si el visitante ha eliminado las cookies en ese periodo de seis días, se incluye en el segmento Nuevos visitantes.

### Ejemplos de discrepancias entre recuentos de métricas

**Ejemplo 1**: Si estos dos segmentos se aplican a una actividad, los segmentos Nuevos visitantes y Visitantes que regresan no siempre suman el número total de visitantes. Consideremos el siguiente ejemplo, en función de las condiciones descritas anteriormente para Visitantes nuevos y Visitantes que regresan:

* Un visitante visita el sitio por primera vez y se cuenta como un visitante nuevo.
* El visitante regresa al sitio después de que se cumplan las condiciones para los visitantes que regresan y se cuenta como visitante que regresa.

Este visitante se cuenta como un visitante único en el recuento general de visitantes de la actividad, aunque el visitante se cuenta tanto en el segmento Nuevos visitantes como en el de Visitantes que regresan.

**Ejemplo 2**: las discrepancias entre los recuentos de Visitantes nuevos y Visitantes que regresan también dependen de cómo configure las [métricas de éxito](/help/main/c-activities/r-success-metrics/success-metrics.md) de la actividad. Por ejemplo:

Varios visitantes nuevos visitan el sitio y cumplen los requisitos para una actividad. Estos nuevos visitantes se cuentan en el segmento Nuevos visitantes y todos ellos registran también una visita en esa actividad.

Algunos visitantes alcanzan la métrica de conversión, que se configuró como **[!UICONTROL Aumentar recuento y mantener al usuario en la actividad]**. Si algunos de estos visitantes llegan a la métrica de conversión varias veces, la métrica de conversión no aumenta. Con esta configuración, sin embargo, algunos visitantes podrían alcanzar la métrica de conversión y luego volver a la página de inicio, lo que les cualifica para la actividad de nuevo y registra una nueva visita.

## Más preguntas

+++ Los informes de Segmentación de experiencias (XT) contienen métricas para las experiencias de control

Las actividades XT siempre deben tener una experiencia de control. Si usa una actividad XT de manera similar a una actividad **[!UICONTROL Prueba A/B]**, que es un escenario bastante común, los datos de experiencia de control serán útiles. Puede ignorar los datos de experiencia de control si no son útiles en los informes.

+++

+++ El número de visitas es menor en Target que en otras soluciones de Adobe Experience Cloud

Los números de métricas notificados por [!DNL Target], por ejemplo las visitas, siempre son inferiores a los números notificados en otras soluciones de [!DNL Experience Cloud], por los siguientes motivos:

* [!DNL Target] solo cuenta las visitas de las personas que cumplen los requisitos de la actividad. Otras soluciones cuentan las visitas de las personas que muestran la página sea cual sea la actividad que los trajo a la página.
* Diferentes actividades podrían competir por la misma ubicación (mutuamente exclusivas). Como resultado, los visitantes ven contenido distinto en una página web, lo cual afecta a los números de las métricas que [!DNL Target] recaba.

+++

+++ No hay datos disponibles para el informe de una actividad

Si el contenido de una actividad se entregó correctamente a los visitantes, pero el informe no contiene datos, podría ver el siguiente mensaje de error: &quot;No hay datos disponibles para la configuración de informe seleccionada&quot;.

Es posible que falten los datos en el informe de una actividad por los siguientes motivos:

| Causa | Qué comprobar |
|--- |--- |
| No se ha seleccionado el entorno correcto en la configuración del informe | Asegúrese de que el entorno correcto ([grupo de hosts](/help/main/administrating-target/hosts.md)) esté seleccionado en la configuración del informe. Es posible que los datos del informe no estén disponibles si se selecciona un entorno de desarrollo. Para obtener más información sobre los entornos, consulte [Hosts](/help/main/administrating-target/hosts.md#hosts). |
| No se ha asignado tráfico a la experiencia de control | Asegúrese de utilizar una experiencia con tráfico como experiencia de control. Para obtener más información sobre cómo actualizar una actividad de **[!UICONTROL Automated Personalization]** (AP) y cambiar la experiencia de control a una experiencia que recibe tráfico, consulte [Select la experiencia de control](/help/main/c-activities/t-automated-personalization/experience-as-control.md). |

Para corregir cualquier causa en la configuración del informe:

1. Haga clic en **[!UICONTROL Actividades]**, en la actividad que quiera de la lista y luego en la ficha **[!UICONTROL Informes]**.
1. Haga clic en el icono del engranaje para configurar los ajustes del informe.

   ![Cuadro de diálogo Configuración A/B](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. Actualice la configuración que se aplica:

   * En la lista desplegable **[!UICONTROL Control]**, selecciona una experiencia que reciba tráfico.
   * En la lista desplegable **[!UICONTROL Entornos]**, seleccione **[!UICONTROL Producción]**.

1. Haga clic en **[!UICONTROL Guardar]**.

+++

+++ La división del tráfico entre experiencias es desigual en una actividad A/B o MVT

Por ejemplo, la división del tráfico se establece en 50/50 o 25/25/25/25, pero la distribución entre experiencias en los informes es considerablemente diferente. Hay varias razones explicables para recuentos de visitantes desiguales en los informes de [!DNL Target]:

* Cuando se inicia por primera vez una actividad [!DNL Target], la distribución del tráfico puede ser desigual debido a la arquitectura de nodos perimetrales que [!DNL Target] utiliza para optimizar la entrega de experiencias. La práctica recomendada es dar a la actividad un poco de tiempo para recopilar más datos y la distribución se normaliza. Para obtener más información sobre la arquitectura de [!DNL Adobe Target] y los nodos perimetrales, consulte [Funcionamiento de Adobe Target](/help/main/c-intro/how-target-works.md).
* [!DNL Target] es un sistema basado en visitantes, y la distribución del tráfico para una prueba A/B o MVT se asigna en el nivel de visitante. Si se encuentra en [!DNL Target] o [!DNL Analytics] y usa la métrica **[!UICONTROL Visitas]**, la distribución del tráfico podría parecer desigual, ya que algunos visitantes podrían tener varias visitas. Visitantes es la métrica de normalización estándar que se utiliza para evaluar el rendimiento de una actividad.
* La práctica recomendada para las pruebas A/B y MVT es mantener las divisiones de tráfico igualadas. Cambiar la distribución del tráfico entre experiencias durante una prueba (por ejemplo, de 90/10 a 50/50) puede generar visitantes desiguales entre experiencias. Es posible que la experiencia con menos tráfico nunca &quot;se ponga al día&quot;.

Si sigue estas prácticas recomendadas y la división del tráfico no se normaliza con el tiempo, consulte lo siguiente:

* ¿Está utilizando la biblioteca at.js más reciente? Para obtener más información sobre la versión actual y las notas de la versión asociadas, consulte [Detalles de la versión de at.js](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=es){target=_blank}.
* ¿Es una prueba de redirección? La sincronización incorrecta de las etiquetas que se activan en la página puede provocar divisiones de tráfico desiguales, especialmente cuando [!DNL Analytics] es la fuente de datos de una actividad [!DNL Target]. Para obtener más información sobre cómo solucionar la distribución desigual del tráfico en una actividad de redireccionamiento con Analytics for Target (A4T), consulte [Ofertas de redireccionamiento: preguntas más frecuentes sobre A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}
