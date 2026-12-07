---
keywords: periodo de tiempo;fecha de inicio;fecha de finalización;fechas de inicio/finalización;intervalo de tiempo;programación de Target;partición por semana;partición por día;partición
description: Aprenda a utilizar las fechas y horas de inicio y finalización para aproximarse a los usuarios que visitan el sitio durante un lapso de tiempo específico.
title: ¿Puedo segmentar visitantes que visitan mi sitio en momentos específicos?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL Lapso de tiempo] {#time-frame}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a segmentar visitantes que acceden a un sitio durante un lapso de tiempo específico y a establecer patrones recurrentes mediante Partición por semana y día.

>[!ENDSHADEBOX]

La categoría [!UICONTROL Periodo de tiempo] del generador de audiencias agrega fechas y horas de inicio y finalización en [!DNL Adobe Target] a los usuarios de destino que visitan un sitio durante un lapso de tiempo específico. Las opciones de Partición por semana y día crean patrones recurrentes para la segmentación de audiencia.

## Creación de una audiencia para un intervalo de tiempo {#create}

Cree la audiencia para mostrar contenido solo durante un periodo específico o en días específicos de la semana y horas del día.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.

1. Asigne un nombre a la audiencia y añada una descripción opcional.

1. Arrastre y suelte **[!UICONTROL Lapso de tiempo]** en el panel del generador de audiencias.

   ![imagen target_timeframe_dialog](assets/target_timeframe_dialog.png)

1. Especifique las fechas y horas de **[!UICONTROL Inicio]** y **[!UICONTROL Finalización]** para la audiencia.

   Deje la fecha de inicio vacía para comenzar el direccionamiento según la programación de la actividad. Deje la fecha de finalización vacía para continuar con la segmentación hasta la fecha y hora de finalización de la actividad.

   Las fechas de inicio y finalización también se pueden dejar vacías. Esta funcionalidad permite utilizar la misma audiencia en varias actividades (sin realizar una copia de la audiencia) mientras se controlan las fechas de inicio y finalización en el nivel de actividad.

   >[!NOTE]
   >
   >Tenga en cuenta lo siguiente:
   >
   >* La zona horaria de las fechas de inicio y finalización aparece como GMT +/- NN:NN, donde NN:NN es la diferencia con respecto a la zona GMT. Refleja la zona horaria de la cuenta, no la del visitante. Por ejemplo, la zona horaria de California es GMT -08:00.
   >
   >* Las audiencias de hora [!DNL Target] no tienen en cuenta los cambios del horario de verano (DST). Las audiencias deben volver a guardarse manualmente para tener en cuenta los cambios del DST.

1. (Condicional) Haga clic en **[!UICONTROL Establecer frecuencia]** para establecer patrones recurrentes, incluidos los días de la semana y las horas.

   ![División por semana y día](assets/week_and_day_parting.png)

   Las opciones de **[!UICONTROL Frecuencia]** se pueden usar, por ejemplo, para mostrar una opción &quot;Chatear ahora&quot; a los visitantes solo durante los días y las horas laborables de un centro de llamadas.

   Seleccione uno o varios días de la semana y luego defina las horas de inicio y fin. Haga clic en **[!UICONTROL Agregar frecuencia]** para especificar patrones adicionales.

   >[!NOTE]
   >
   >La zona horaria de **[!UICONTROL División por semana y día]** aparece como GMT +/- NN:NN, donde NN:NN es la diferencia con respecto a la zona GMT. Refleja la zona horaria de la cuenta, no la del visitante. Por ejemplo, la zona horaria de California para el horario de verano del Pacífico aparece como GMT -07:00.

1. (Opcional) Configure reglas adicionales para la audiencia.

   El paso 5 se puede repetir para cada regla.

1. Haga clic en **[!UICONTROL Finalizado]**.

## Ejemplo {#example}

Con la [función de audiencias combinadas ad hoc](/help/main/c-target/combining-multiple-audiences.md#combine-audiences), los que gastan poco se pueden dirigir con contenido específico durante los tres días previos al Black Friday y con otro contenido después del Black Friday.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
