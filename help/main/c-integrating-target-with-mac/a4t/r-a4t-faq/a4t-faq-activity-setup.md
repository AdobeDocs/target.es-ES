---
keywords: preguntas más frecuentes;faq;analytics para target;a4T;configuración de actividades
description: Encuentre respuestas a preguntas acerca de la configuración de actividades al usar Analytics for [!DNL Target] (A4T). A4T habilita los informes de Analytics para [!DNL Target] actividades.
title: 'Configuración de actividades: preguntas más frecuentes sobre A4T'
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 9%
---
# Configuración de actividades: preguntas más frecuentes sobre A4T {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**En esta página:** Conozca las respuestas a las preguntas más frecuentes acerca de la configuración de la actividad, el origen de informes y las métricas de objetivo cuando [!DNL Analytics] se usa como origen de informes para [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Esta página responde a las preguntas más frecuentes sobre la configuración de actividades y sobre el uso de [!DNL Adobe Analytics] como origen de informes para [!DNL Adobe Target] (A4T).

## Tipos de actividades, nombres y objetivos

+++ Tipos de actividades que admiten Analytics como fuente de informes (A4T)

Para obtener una lista completa, consulte “Tipos de actividades compatibles” en [Adobe Analytics como Fuente de informes para Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t).

+++

+++ El mismo nombre de actividad para dos actividades de espacios de trabajo independientes

No use el mismo nombre de actividad para dos actividades de [espacios de trabajo](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) separados que usen informes de A4T.

Aunque esto se admite cuando [!DNL Target] es la fuente de informes, no se admite el uso del mismo nombre de actividad para dos actividades cuando **[!UICONTROL Analytics para Target]** es la fuente de informes.

+++

+++ No se puede acceder a la configuración avanzada para métricas de objetivo

Para las actividades que usan [!DNL Analytics] como fuente de informes (A4T), la métrica de objetivo usa la configuración **[!UICONTROL Aumentar recuento y mantener al usuario en la actividad]** y **[!UICONTROL En cada impresión]**. Estas configuraciones *no* se pueden configurar.

Para obtener más información, consulte &quot;No se puede acceder a la configuración avanzada para métricas de objetivo&quot; en [Definiciones de métricas: preguntas más frecuentes sobre A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Fuente de informes y datos

+++ No se puede seleccionar Analytics como fuente de informes cuando se crea una actividad

Las opciones de **[!UICONTROL Configuración de informes]** se pueden cambiar en **[!UICONTROL Administración]**.

1. En [!DNL Target], haga clic en **[!UICONTROL Administración]**.

1. En la lista desplegable **[!UICONTROL Solución de Experience Cloud utilizada para la creación de informes]**, haga clic en **[!UICONTROL Seleccionar por actividad]**.

   ![imagen de selección por actividad](assets/select-per-activity.png)

La lista desplegable **[!UICONTROL Reporting Source]** se habilita en la pantalla **[!UICONTROL Objetivo y configuración]** para crear y editar actividades.

Para usar siempre [!DNL Analytics] como fuente de informes, selecciona **[!UICONTROL Adobe Analytics]** en la lista desplegable de **[!UICONTROL Administración]**.

+++

+++ No hay datos que entren en una actividad que se acaba de crear

Cuando se crea una actividad, [!DNL Target] envía un archivo de clasificación a [!DNL Analytics]. Aunque [!DNL Analytics] captura y procesa los datos, no muestra eso en los informes hasta que se actualiza el archivo de clasificación. Este proceso puede tardar entre 24 y 72 horas en completarse. Si los datos siguen sin aparecer después de 72 horas, [comuníquese con Atención al cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Cuando se conoce la fecha de inicio de una actividad, esta se puede crear con unos días de antelación y las clasificaciones se envían cuando se guarda la actividad. De este modo, aparecerán datos en el informe en cuanto se inicie la actividad. Observe que los datos de [!DNL Analytics] tardan entre 45 y 90 minutos en procesarse.

+++

## Segmentación automática y asignación automática

+++ Visitantes que cambian entre experiencias de segmentación automática y de control en una actividad de segmentación automática que utiliza A4T

Lo siguiente es verdadero suponiendo que visitorId no cambie para un visitante entre visitas.

Si el porcentaje de asignación de tráfico se ajusta a mitad de la actividad, es posible que un visitante se mueva entre las experiencias de segmentación y de control.

Si los porcentajes no se ajustan a mitad de la actividad, siempre se envía al control un visitante que ve inicialmente el control. Un visitante que se envía a experiencias segmentadas siempre se envía a experiencias segmentadas.

* Después de estar en el &quot;bloque&quot; de tráfico objetivo, el visitante puede ser enviado a una experiencia diferente de visita en visita si los modelos de aprendizaje automático determinan que una experiencia diferente es relevante para la nueva visita.
* Después de asignarse al &quot;bloque&quot; de control de tráfico, un visitante siempre ve la misma experiencia, ya que la asignación de experiencias se basa en un hash seudoaleatorio determinístico del visitorId.

+++

+++ Métrica de análisis binomial con un segmento como objetivo de optimización en una actividad de asignación automática

Una métrica [!DNL Analytics] con un segmento aplicado no se puede usar como objetivo de optimización en una actividad **[!UICONTROL Asignación automática]**. Como solución alternativa, defina un Evento personalizado que logre el mismo objetivo y utilícelo como métrica de objetivo de optimización.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
