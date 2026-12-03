---
keywords: notas de la versión;nuevas funciones;versiones;actualizaciones;actualización;versión;mejora;mejoras;correcciones;correcciones de errores;actualizaciones;actualizaciones actuales
description: Conozca las nuevas funciones, mejoras y correcciones incluidas en la versión actual de [!DNL Adobe Target], incluidos SDK, API y bibliotecas de JavaScript.
landing-page-description: Obtenga información acerca de las nuevas funciones, mejoras y correcciones incluidas en la versión actual de [!DNL Adobe Target].
short-description: Obtenga información acerca de las nuevas funciones, mejoras y correcciones incluidas en la versión actual de [!DNL Target].
title: ¿Qué se incluye en la versión actual?
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: af21c863c43314dab2c3c7f03e72b5c28d2f017d
workflow-type: tm+mt
source-wordcount: '835'
ht-degree: 20%
---
# [!DNL Target] Notas de la versión (actuales)

Explore las últimas funciones, mejoras y correcciones de [!DNL Adobe Target]. Estas notas de la versión también tratan sobre las actualizaciones de las API de [!DNL Target], los SDK, [!DNL Adobe Experience Platform Web SDK], at.js y otros componentes de la plataforma, cuando corresponda.

Los números de problema, como TGT-12345, son para uso interno de [!DNL Adobe].

## [!DNL Target Standard/Premium] 26.12.1 (10 de diciembre de 2026)

<table>
<thead>
<tr>
<th><strong>Menú Compañero añadido a las bibliotecas Audiencias y Ofertas</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Si su organización tiene acceso a [!DNL Coworker], cada audiencia de la biblioteca <strong>Audiencias</strong> y cada oferta de código de la biblioteca <strong>Ofertas</strong> tiene ahora un menú <strong>Preguntar al compañero</strong>. Elija una pregunta para abrir [!DNL Coworker] con un mensaje sobre la audiencia u oferta seleccionada, o elija el último elemento para iniciar una conversación con la audiencia u oferta como contexto.</p>
<ul>
<li>Para las audiencias creadas en [!DNL Target], el menú le ayuda a explicar las reglas de una audiencia, crear una copia mejorada, buscar audiencias duplicadas o superpuestas y comprobar dónde se utiliza una audiencia. Para obtener más información, consulte <a href="../c-target/c-audiences/audiences.md#coworker">Usar compañero de trabajo de la lista Audiencias</a>.</li>
<li>En el caso de las ofertas de código, el menú le ayuda a comprobar la existencia de errores en una oferta, escribir variantes de prueba A/B, personalizar una oferta para sus audiencias, copiar una oferta en otro espacio de trabajo y comprobar dónde se utiliza una oferta. Para obtener más información, consulte <a href="../c-experiences/c-manage-content/assets-working.md#coworker">Usar compañero de trabajo de la biblioteca de ofertas de código</a>.</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>Referencia de problema: TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1 (12 de noviembre de 2026)

<table>
<thead>
<tr>
<th><strong>Puntos de entrada de compañeros añadidos a la lista de actividades</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>Si su organización tiene acceso a [!DNL Coworker], la lista de <strong>Actividades</strong> incluye ahora un botón <strong>Revisar mis pruebas en directo</strong> y un menú <strong>Preguntar al compañero</strong> para cada actividad. Úselos para que [!DNL Coworker] revise sus actividades activas o responda preguntas sobre una actividad específica.</p>
<p>Para obtener más información, consulte la <a href="../c-activities/activities.md#coworker">lista de actividades</a>.</p>
<p>Referencia de problema: TGT-56536</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.10.2 (15 de octubre de 2026)

<table>
<thead>
<tr>
<th><strong>Se agregó compatibilidad con Safari a Adobe Target</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] ahora se admite en el explorador [!DNL Safari]. Tenga en cuenta que el Compositor de experiencias visuales y [!DNL Enhanced Experience Composer] no se admiten en [!DNL Safari]. Como resultado, ahora aparece una superposición en [!DNL VEC] para notificar a los usuarios que deben cambiar a [!DNL Chrome] para utilizar el editor.</p>
<p>Para obtener más información, consulte <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">requisitos del explorador</a>.</p>
<p>Referencia de problema: TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Actividades] | **Se muestra una configuración de metas incorrecta en la Información general de la actividad**<br> Se ha corregido un problema por el que la configuración de metas mostrada en la página **[!UICONTROL Información general]** de una actividad era incorrecta. Por ejemplo, `https://` se agregó a la dirección URL de la página, y no se mostró la condición **[!UICONTROL URL contiene]**, aunque la configuración real del objetivo era correcta. | TGT-56326 |
| [!UICONTROL Recommendations] | **Se muestran recomendaciones de copia de seguridad después de actualizar una promoción en una actividad activa**<br> Se ha corregido un problema por el cual al editar una promoción en una actividad de [!DNL Recommendations] activa, [!DNL Target] creaba nuevas promociones y unidades de recomendación aunque no hubiera cambiado nada en su definición. | TGT-56369 |
| [!UICONTROL Informes] | **Los ajustes preestablecidos de informes se eliminaron después de dos semanas**<br> Se corrigió un problema por el que los ajustes preestablecidos de informes que los usuarios guardaban para una actividad se eliminaban automáticamente después de aproximadamente dos semanas. | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 (13 de octubre de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Analytics for Target] | **El informe de A4T falla con un error de tipo &quot;Algo salió mal&quot;**<br> Se ha corregido un problema por el que las actividades de [!DNL A4T] que usaban un grupo de informes recientemente agregado mostraban un error de tipo &quot;Algo salió mal&quot; en el informe de [!DNL Target] en lugar de en los resultados. Al hacer clic en **[!UICONTROL Ver en Analytics]**, también se mostró un mensaje &quot;Grupo de informes incompatible&quot; en el que faltaba información de clasificación [!DNL Analytics for Target]. | TGT-56389 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | Se muestra **HTML sin procesar en lugar del nombre de oferta de [!DNL Experience Fragments] entregado a través de un mbox**<br> Se ha corregido un problema por el que el panel **[!UICONTROL Modificaciones]** mostraba HTML/código sin procesar en lugar del nombre de oferta cuando se entregaba un [!DNL Experience Fragment] a través de un mbox. | TGT-56241 |

## Actualizaciones con distinción de tiempo que debe conocer {#time-sensitive}

>[!IMPORTANT]
>
>Para actualizaciones con distinción de tiempo relacionadas con [!DNL Adobe Target] y su implementación, [!DNL Adobe] proporciona notas de la versión detalladas y documentación a través de [!UICONTROL Experience League]. Revise los siguientes aspectos destacados, que son relevantes para su implementación.

### [!DNL Target] versión de interfaz de usuario conmutar obsolescencia

Para obtener más información, consulte [[!DNL Target] Preguntas frecuentes sobre la actualización de la IU](/help/main/c-intro/updated-ui-faq.md).

## Recursos adicionales

| Recurso | Detalles |
|---|---|
| [Notas de la versión: SDK web de Adobe Target Platform Experience](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=es) | Detalles acerca de los cambios realizados en cada versión del SDK web de Platform. |
| [Detalles de las versiones de at.js](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=es){target=_blank} | Detalles sobre los cambios realizados en cada versión de la biblioteca JavaScript de at.js. [!DNL Adobe Target]. |
| [Cambios de la documentación](/help/main/r-release-notes/doc-change.md) | Información detallada sobre las actualizaciones realizadas en esta guía que no se incluyen en estas notas de la versión. |
| [Notas de la versión para versiones anteriores](/help/main/r-release-notes/release-notes-for-previous-releases.md) | Información sobre nuevas funciones y mejoras en versiones anteriores de Target Standard y Target Premium. |
| [Notas de la versión de Adobe Experience Cloud](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=es){target=_blank} | Últimas notas de la versión de las soluciones de Adobe Experience Cloud. |

## Información de versión preliminar {#section_5D588F0415A2435B851A4D0113ACA3A0}

Los siguientes recursos le permiten ver qué novedades hay en la próxima versión de [!DNL Target].

| Recurso | Detalles |
|---|---|
| [Adobe Priority Product Update](https://www.adobe.com/es/subscription/priority-product-update.html){target=_blank} | Reciba notificaciones avanzadas acerca de próximas mejoras de productos para [!DNL Target] y otras soluciones de [!DNL Adobe Experience Cloud]. |
| [Notas de la versión de Target: versión preliminar](/help/main/r-release-notes/target-release-notes.md){target=_blank} | Información sobre las versiones de [!DNL Target] del mes actual, incluida la información de la versión preliminar. |
