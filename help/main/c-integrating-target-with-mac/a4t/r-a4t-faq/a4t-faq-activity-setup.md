---
keywords: preguntas más frecuentes;faq;analytics para target;a4T;configuración de actividades
description: Encuentre respuestas a preguntas acerca de la configuración de actividades al usar Analytics for [!DNL Target] (A4T). A4T le permite utilizar los informes de Analytics para [!DNL Target] actividades.
title: ¿Dónde puedo encontrar preguntas frecuentes acerca de la configuración de actividades de con A4T?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '646'
ht-degree: 13%
---
# Configuración de actividades: preguntas más frecuentes sobre A4T

En este tema encontrará respuestas a preguntas que se plantean a menudo sobre la configuración de actividades y el uso de [!DNL Analytics] como fuente de informes para [!DNL Target] (A4T).

## ¿Qué tipos de actividades son compatibles con [!DNL Analytics] como fuente de informes (A4T)? {#section_5E4F58CD25A5424E869E6FE0803968EF}

+++Respuesta
Para obtener una lista completa, consulte “Tipos de actividades compatibles” en [Adobe Analytics como Fuente de informes para Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#concept_7540C8C04259434AB6EE33B09F47A1DE).

+++

## ¿Puedo utilizar el mismo nombre de actividad para dos actividades de espacios de trabajo independientes al utilizar la creación de informes de A4T?

+++Respuesta

No use el mismo nombre de actividad para dos actividades de [espacios de trabajo](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) separados que usen informes de A4T.

Aunque esto se admite cuando se usa [!DNL Target] como origen de informes, no se admite el uso del mismo nombre de actividad para dos actividades al usar [!UICONTROL Analytics for Target] como origen de informes.

+++

## Al configurar mis Métricas de objetivo, ¿por qué no puedo acceder a Configuración avanzada?

+++Respuesta
Para las actividades que usan [!DNL Analytics] como fuente de informes (A4T), la métrica de objetivo usa la configuración &quot;[!UICONTROL Aumentar recuento y mantener al usuario en la actividad]&quot; y &quot;[!UICONTROL En cada impresión]&quot;. Estas configuraciones *no* se pueden configurar.

Para obtener más información, consulte &quot;Al configurar las métricas de objetivo, ¿por qué no puedo acceder a las opciones de configuración avanzada?&quot; en [Definiciones de métricas: preguntas más frecuentes sobre A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Acabo de crear una actividad. ¿Por qué no veo ningún dato que entre? {#section_9F8092BE4225442896F926540292F221}


+++Respuesta
Cuando se crea una actividad, [!DNL Target] envía un archivo de clasificación a [!DNL Analytics]. Aunque [!DNL Analytics] captura y procesa los datos, no muestra eso en los informes hasta que se actualiza el archivo de clasificación. Este proceso puede tardar entre 24 y 72 horas en completarse. Si después de 72 horas no ve sus datos, [comuníquese con Atención al cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C). Como alternativa, si sabe que inicia una actividad, puede crearla con unos días de antelación y las clasificaciones se envían cuando se guarda la actividad. De este modo, aparecerán datos en el informe en cuanto se inicie la actividad. Tenga en cuenta que los datos de [!DNL Analytics] tardan entre 45 y 90 minutos en procesarse.

+++

## ¿Por qué no puedo seleccionar Analytics como fuente de informes al crear una actividad? {#section_9F4F69C3085F4C2480AF439127EB27CD}

+++Respuesta
Puede cambiar las opciones de [!UICONTROL Configuración de informes] en [!UICONTROL Administración].

1. En [!DNL Target], haga clic en **[!UICONTROL Administración]**.
1. En la lista desplegable **[!UICONTROL Solución de Experience Cloud utilizada para la creación de informes]**, haga clic en **[!UICONTROL Seleccionar por actividad]**.

![imagen de selección por actividad](assets/select-per-activity.png)

La lista desplegable **[!UICONTROL Fuente de informes]** está habilitada en la pantalla **[!UICONTROL Objetivo y configuración]** para crear y editar actividades.

Para usar siempre [!DNL Analytics] como fuente de informes, selecciona **[!UICONTROL Adobe Analytics]** en la lista desplegable de [!UICONTROL Administración].

+++

## ¿Puede un visitante cambiar entre experiencias segmentadas y controladas en diferentes visitas en una actividad de segmentación automática que utiliza A4T?

+++Respuesta
Lo siguiente es verdadero suponiendo que visitorId no cambie para un visitante entre visitas.

Si el porcentaje de asignación de tráfico se ajusta a mitad de la actividad, es posible que un visitante pueda moverse entre las experiencias de segmentación y de control.

Si los porcentajes no se ajustan a mitad de la actividad, siempre se envía a un visitante que ve inicialmente el control. Un visitante que se envía a experiencias segmentadas siempre se envía a experiencias segmentadas.

* Después de estar en el &quot;bloque&quot; de tráfico objetivo, el visitante puede ser enviado a una experiencia diferente de visita en visita si los modelos de aprendizaje automático determinan que una experiencia diferente es relevante para la nueva visita.
* Después de asignarse al &quot;bloque&quot; de control de tráfico, un visitante siempre verá la misma experiencia porque la asignación de experiencias se basa en un hash seudoaleatorio determinístico del visitorId.

+++

## ¿Puedo usar una métrica binomial [!DNL Analytics] con un segmento aplicado como objetivo de optimización en una actividad de [!UICONTROL Asignación automática]? {#binomial}

+++Respuesta
No puede usar una métrica [!DNL Analytics] con un segmento aplicado como objetivo de optimización en una actividad [!UICONTROL Asignación automática]. Como solución alternativa, puede definir un Evento personalizado que logre el mismo objetivo y utilizarlo como métrica de objetivo de optimización.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
