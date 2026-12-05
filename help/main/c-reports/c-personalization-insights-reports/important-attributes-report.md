---
keywords: Segmentación;informes de AP;informes de personalización automatizada;segmentación automática;segmentación;automática;informe de segmentación automática;informe;personalización;perspectivas;faq;preguntas frecuentes;atributos importantes
description: Aprenda a utilizar el informe [!UICONTROL Atributos importantes] que muestra los atributos principales que influyeron en el modelo de personalización y su importancia relativa.
title: ¿Qué es el informe Atributos importantes?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 7%
---
# Informe de [!UICONTROL Atributos importantes] {#important-attributes-report}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a acceder e interpretar el informe de **[!UICONTROL Atributos importantes]**, que muestra los atributos que más influyeron en el modelo de personalización de una actividad AP o AT.

>[!ENDSHADEBOX]

El informe de **[!UICONTROL Atributos importantes]** es uno de los dos informes de **[!UICONTROL Personalization Insights]** disponibles para los usuarios de las actividades **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Segmentación automática]** (AT). En las distintas actividades, distintos atributos son más o menos importantes para el modo en que el modelo decide realizar la personalización y este informe muestra los principales atributos que influyeron en el modelo y su importancia relativa.

Para conocer los requisitos que debe cumplir una actividad para mostrar el informe, consulte [Consideraciones](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Acceso al informe {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Para obtener acceso al informe, siga los pasos indicados en [Acceso a los informes](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) y haga clic en el icono **[!UICONTROL Atributos importantes]** ( ![Icono de Atributos importantes](/help/main/assets/icons/ViewList.svg) ). El informe no estará disponible hasta al menos 15 días después de que haya activado la actividad.

![Icono Atributos importantes](../assets/attributes_report.png)

Los intervalos de fechas disponibles son 15 días, 30 días y 60 días. Cuando se descarga el informe en formato CSV, la descarga incluye la lista completa de los 100 atributos principales, mientras que el informe de la interfaz de usuario solo incluye los 10 principales. Si un atributo que está buscando no está en el informe, eso no significa que el atributo no haya influido en la actividad. Solo significa que el atributo no aparece en la lista de los 100 principales atributos.

## Interpretación del informe

La tabla siguiente explica cómo se interpreta el informe y describe sus elementos:

| Elemento | Detalles |
|--- |--- |
| Gráfico de barras | El gráfico de barras multicolor en la parte superior de la pantalla le permite visualizar las puntuaciones de importancia relativa. Cada color se asigna al punto situado junto al atributo respectivo de la tabla. También puede situarse sobre un color específico en el gráfico de barras para ver el atributo que representa. Las puntuaciones de importancia de los 100 principales atributos suman el 100 %. Para obtener más información sobre cómo agregar atributos que los modelos de personalización de [!DNL Target] pueden usar, consulte [Carga de datos para los algoritmos de Personalization de Target](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md). |
| Gráfico de Clasificación de atributos de modelo | El gráfico **Clasificación de atributos de modelo** incluye los 10 atributos que fueron más importantes para que el modelo de personalización [!DNL Target] decidiera qué contenido mostrar a cada visitante. La puntuación de importancia muestra la importancia que un atributo específico tuvo para los modelos de personalización de esta actividad, en relación con los 100 atributos principales. |

## Preguntas más frecuentes {#section_740910A52FA646B4AC9452F98C2F5719}

Las siguientes preguntas se aplican al informe **[!UICONTROL Atributos importantes]**. Para ver las preguntas que se aplican a ambos informes de **[!UICONTROL Personalization Insights]**, consulte [Preguntas más frecuentes](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ ¿Qué representa la puntuación de importancia de atributo en el informe Atributos importantes?

La puntuación de importancia en la parte **Clasificación de importancia de atributo** del informe muestra qué variables el algoritmo consideró más importantes al determinar cómo dividir todos los visitantes en los segmentos que identificó. Se asigna una puntuación porcentual a cada uno de los 100 atributos principales utilizados por el modelo.

+++

+++ ¿Se puede quitar un atributo que no se desea que utilice el modelo para la formación?

Sí. La API de modelos **[!UICONTROL Model]**, también denominada API de Lista de bloqueados, permite a los usuarios ver y administrar la lista de atributos (también denominados características) utilizados en los modelos de aprendizaje automático para las actividades **[!UICONTROL Automated Personalization]** (AP) y **[!UICONTROL Segmentación automática]** (AT). Para excluir uno o más atributos de su uso en los modelos, utilice la API de modelos para agregar esos atributos a la lista de bloqueados.

Para obtener información detallada, consulte [Resumen de API de modelos](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=es){target=_blank}. Para usar la API para bloquear atributos, consulte [API de modelos](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=es){target=_blank}.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
