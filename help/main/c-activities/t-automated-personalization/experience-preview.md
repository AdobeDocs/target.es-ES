---
keywords: vista previa de experiencias;direcciones URL de experiencia;generar direcciones URL;ver direcciones URL de experiencia
description: Aprenda a utilizar las URL de vista previa de experiencias para las actividades de Adobe [!DNL Target] Automated Personalization para ver el contenido de las experiencias directamente en el sitio antes de que la actividad esté activa.
title: ¿Cómo puedo usar las direcciones URL de vista previa de experiencias en actividades de Automated Personalization?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 9f329b8a-5f86-4cae-a3be-eed24fa0a9cd
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 39%
---
# Vista previa de actividades de Automated Personalization con URL de vista previa de experiencias {#experience-preview}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a generar URL de vista previa de experiencias para las actividades de **[!UICONTROL Automated Personalization]** para ver las experiencias en su sitio antes de que la actividad esté activa.

>[!ENDSHADEBOX]

Se pueden generar URL de vista previa de experiencias para actividades de [!DNL Target] **[!UICONTROL Automated Personalization]** a fin de ver el contenido de las experiencias directamente en el sitio antes de que la actividad esté activa para fines de vista previa y control de calidad. Las URL de vista previa de experiencias omiten la segmentación para forzar la visualización de una experiencia concreta.

>[!NOTE]
>
>Puede crear direcciones URL de vista previa de experiencias para otros tipos de actividades [!DNL Target]. Sin embargo, el proceso es ligeramente diferente. Para obtener más información, consulte [Control de calidad de las actividades.](/help/main/c-activities/c-activity-qa/activity-qa.md#section_1C59BAA247B247BDB125D1BE8EAD4547)

Utilice las URL de vista previa de experiencias para compartir experiencias con los integrantes del equipo y realizar controles de calidad de experiencias en exploradores y entornos, sin crear una actividad de control de calidad independiente. Esta característica resulta especialmente útil en sitios complejos o si las políticas de seguridad no permiten que el sitio se vea en un simulador.

1. Cree una [actividad de Personalización automatizada](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) o haga clic en la actividad para abrirla.

   No es necesario que la actividad esté activa para poder consultar la vista previa de una experiencia.

1. En la página Información general de la actividad, haga clic en los tres puntos verticales y luego haga clic en **[!UICONTROL Ver direcciones URL de experiencia]**.

1. Revise y/o especifique sus URL.

   * Si usa el **[!UICONTROL Compositor de experiencias visuales]** (VEC), la URL predeterminada que especificó para la actividad se ingresa automáticamente y se genera un vínculo para cada experiencia de su actividad. Puede cambiar esta URL y añadir otras si lo desea.
   * Si usa el **[!UICONTROL Compositor de experiencias basadas en formularios]**, no se ingresará automáticamente ninguna dirección URL predeterminada. Si no ha creado las URL de vista previa de la experiencia, haga clic en **Agregar nueva URL**. Debe especificar todas las URL que desea visualizar previamente, así como un nombre para cada una.

   Puede añadir varias direcciones URL, lo cual es útil cuando ejecuta una prueba de varias páginas o una prueba de plantilla y quiere previsualizar la actividad en más de una página.

   Una ventana modal muestra vínculos a sus experiencias en su sitio para obtener una &quot;auténtica vista previa&quot; de las experiencias fuera del VEC [!DNL Target]. Debe compartir los vínculos del mensaje para compartir la vista previa. Hacer clic en un vínculo y copiar la URL resultante de la página no funcionará porque la URL contiene un parámetro que solo muestra la página correctamente cuando se accede a la página desde el vínculo en el mensaje. Copie el texto de la ventana modal y envíelo por correo electrónico en su totalidad a su equipo.

1. Haga clic en **[!UICONTROL Generar todos]** y luego haga clic en cada experiencia para previsualizarla.

   Si después realiza cambios en la experiencia, asegúrese de generar nuevos vínculos de vista previa para su equipo. Para ello, vuelva a la ventana modal y haga clic en **Renovar vínculos** para obtener nuevos vínculos.

   >[!NOTE]
   >
   >Los vínculos de vista previa se abren en pestañas nuevas y requieren que el bloqueador de ventanas emergentes del explorador esté deshabilitado.

1. Haga clic en cada nombre de experiencia para visualizar previamente la actividad.

   Se abrirá la página de la actividad.

1. Haga clic en **[!UICONTROL Listo]** para regresar al resumen de la actividad.

## Consideraciones {#example_9F2B333BC63143FF99AE331F57E8BA4C}

**Generando URL de vista previa de experiencia**

* La URL de vista previa de la experiencia no se ve afectada por la división de tráfico entre experiencias.
* La segmentación en el nivel de audiencia no afecta a la vista previa.
* Puede generar automáticamente un máximo de 300 direcciones URL de experiencia por actividad. A partir de esa cantidad, debe generar las direcciones URL de forma manual.
* En función del número de experiencias, la generación de las direcciones URL puede tardar hasta cinco minutos. No cierre el cuadro de diálogo o se perderán las direcciones URL generadas.
* Los vínculos de vista previa generados son válidos durante dos meses. Pasado ese tiempo, debe volver a generar las direcciones URL de vista previa.
* Tiene que volver a generarlas siempre que se modifique una experiencia.

**URL de vista previa de experiencias compartidas**

* Puede obtener la vista previa de una experiencia aunque no forme parte de la audiencia de destino.
* Puede compartir direcciones URL de vista previa de experiencias con compañeros que no tienen acceso a [!DNL Adobe Target].

**Visualización de experiencias con URL de vista previa de experiencias**

* Las funciones de previsualización para cualquier actividad guardada, siempre y cuando la página no haya cambiado.
* La URL de vista previa de la experiencia está disponible tanto si la actividad está activa como si está inactiva.
* No puede obtener una vista previa de una experiencia que se encuentra en **[!UICONTROL Borrador]**.
* Los informes no se ven afectados por la visualización de URL de vista previa de experiencias.

**Solución de problemas de URL de vista previa de experiencia**

* Si no ve la vista previa en la pestaña nueva (debido a la memoria caché del navegador), pruebe a actualizar dos o tres veces, o copie el vínculo y ábralo en un navegador nuevo, en una nueva sesión o en el modo de navegación privada.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-preview.md}}
