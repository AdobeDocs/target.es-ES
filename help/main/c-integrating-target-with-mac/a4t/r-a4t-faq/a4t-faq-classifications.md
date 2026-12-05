---
keywords: preguntas frecuentes;faq;analytics para target;a4T;clasificaciones;clasificación;importador de clasificaciones;post-tnt-action;códigos de evento
description: Encuentre respuestas a preguntas sobre clasificaciones y uso de [!UICONTROL Analytics for Target] (A4T).
title: 'Clasificaciones: Preguntas más frecuentes sobre A4T'
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# Clasificaciones: Preguntas más frecuentes sobre A4T {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a hacer coincidir el valor `post_tnt_action` con un nombre de actividad mediante las clasificaciones de [!DNL Analytics] para [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Después de usar el **[!UICONTROL Importador de clasificaciones]** para descargar clasificaciones, el valor `post_tnt_action` puede coincidir con un nombre de actividad. Esta página explica cómo y describe el formato de la cadena TNT.

## Descargar las clasificaciones

Las clasificaciones de la cadena A4T/TNT se pueden descargar desde Herramientas de administración [Importador de clasificaciones](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=es). La variable se denomina &quot;TNT&quot; en la lista de exportación. Los datos descargados incluyen nombres descriptivos para actividades, experiencias, etc.

Este archivo de búsqueda es útil para los clientes que reciben la fuente de datos del flujo de navegación de [!DNL Adobe]. El archivo proporciona nombres descriptivos para las columnas `post_tnt` y `post_tnt_action`.

## Formato de cadena TNT {#tnt-string-format}

El formato de la cadena TNT depende del tipo de actividad.

| Tipo de actividad | Formato |
|---|---|
| Prueba **[!UICONTROL A/B estándar]** y **[!UICONTROL Segmentación de experiencias]** (XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]** | `activityId:experienceId:targettype:algorithmId\|event` |

Los valores `targettype` y `algorithmId` son identificadores internos utilizados por las actividades **[!UICONTROL Asignación automática]** y **[!UICONTROL Segmentación automática]**.

El valor `event` es uno de los siguientes:

| Evento | Significado |
|---|---|
| 0 | Una entrada de experiencia. |
| 1 | Una visita de experiencia. |
| 2 | Una impresión de actividad. |
| 3-32766 | Un ID de métrica de éxito [!DNL Analytics]. |
| 32767 | Una conversión de actividad. |
| -1 o 65535 | El usuario se elimina de la actividad o experiencia. Esta situación suele ocurrir cuando el visitante se convierte. El visitante se libera de la experiencia y ahora está disponible para clasificarse para cualquier otra experiencia. |

## Importar el archivo de clasificación

El archivo de clasificación se puede importar con frecuencia desde la interfaz de usuario mediante una [importación del explorador](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=es) o una [importación de FTP](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=es). Los servicios de ingeniería también pueden participar para obtener el archivo como una tabla de búsqueda junto con una fuente de datos de secuencias de clic.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
