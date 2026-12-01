---
keywords: vec spa;react;angular;react.js;compositor de experiencias visuales para spa;opciones de compositor de experiencias visuales para spa;aplicaciones de una sola página;aplicación de una sola página;spa;opciones de experiencias móviles;vista de target
description: Aprenda a utilizar el VEC de SPA en Adobe [!DNL Target] para crear pruebas y personalizar contenido en SPA de forma independiente sin tener que depender de un desarrollo continuo.
title: Introducción al Compositor de experiencias visuales de SPA
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1030'
ht-degree: 13%
---
# Introducción al Compositor de experiencias visuales de SPA {#spa-vec}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a usar el [!DNL Adobe Target] **[!UICONTROL Compositor de experiencias visuales]** (VEC) para crear pruebas A/B y actividades de segmentación de experiencias en aplicaciones de una sola página.

>[!ENDSHADEBOX]

El **[!UICONTROL Compositor de experiencias visuales]** (VEC) ofrece a los especialistas en marketing una forma independiente de crear actividades y personalizar experiencias en aplicaciones tradicionales de varias páginas, a través del mbox global de [!DNL Adobe Target]. Este método depende de la recuperación de ofertas al cargar la página o a través de llamadas al servidor subsiguientes, que introduce latencia, como se muestra en el diagrama siguiente. Para las aplicaciones de una sola página (SPA), esta latencia degrada la experiencia del usuario y el rendimiento de la aplicación.

![Ciclo de vida tradicional vs. ciclo vital de SPA](/help/main/c-experiences/assets/trad-vs-spa.png)

El VEC para SPA permite a los especialistas en marketing crear pruebas y personalizar el contenido de las SPA sin dependencias de desarrollo continuo. Se puede usar para crear actividades de [Prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md) y [Segmentación de experiencias](/help/main/c-activities/t-experience-target/experience-target.md) (XT) en marcos populares, como React y Angular.

## Vistas y aplicaciones de una sola página {#spa-views}

El VEC para las SPA se basa en un concepto llamado Vistas: un grupo lógico de elementos visuales que, juntos, constituyen una experiencia de SPA. Se considera que una SPA realiza la transición a través de vistas, en lugar de direcciones URL, según las interacciones del usuario. Una vista puede representar un sitio completo o un grupo de elementos visuales dentro de un sitio.

En la tabla siguiente se muestran algunas vistas de ejemplo de un sitio de comercio electrónico hipotético implementado en React. Los vínculos abren el sitio de demostración en una nueva pestaña del explorador.

<table>
<thead><tr><th>Página</th><th>Qué cubre la vista</th><th>Ver nombre</th><th>Ejemplo</th></tr></thead>
<tbody>
<tr><td>Sitio de inicio</td><td>Todo el sitio de inicio, que incluye una imagen a pantalla completa que promociona una venta de Pascua y los productos más nuevos.</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="Captura de pantalla del sitio principal" width="600"></td></tr>
<tr><td>Sitio del producto</td><td>La página completa de productos o los cuatro productos que se muestran en esa página cuando se agrupan como una vista.</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="Captura de pantalla del producto" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="Captura de pantalla del sitio del producto con los cuatro productos agrupados como una vista" width="600"></td></tr>
<tr><td>Se hace clic en el sitio del producto después de <strong>Cargar más</strong></td><td>Solo la segunda fila de productos. La dirección URL no cambia.</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="Captura de pantalla del sitio del producto con la segunda fila de productos" width="600"></td></tr>
<tr><td>cierre de compra</td><td>Las opciones de envío (envío normal o exprés).</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="Captura de pantalla de pago" width="600"></td></tr>
<tr><td>Cierre de compra con <strong>envío normal</strong> seleccionado</td><td>Una vista para cada preferencia de entrega con el fin de personalizar el contenido según la selección.</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="Captura de pantalla de cierre de compra con Entrega normal seleccionado" width="600"></td></tr>
<tr><td>Cierre de compra con <strong>Envío exprés</strong> seleccionado</td><td>Una vista para cada preferencia de entrega con el fin de personalizar el contenido según la selección.</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="Captura de pantalla de cierre de compra con envío exprés seleccionado" width="600"></td></tr>
</tbody>
</table>

Con estas vistas, los especialistas en marketing pueden ejecutar una prueba A/B para averiguar si al cambiar el color de un botón de azul a rojo cuando se selecciona **[!UICONTROL Envío exprés]** se aumentan las conversiones, en comparación con mantener el botón azul en ambas opciones de envío.

## Configuración y uso del VEC de SPA {#spa-vec-workflow}

El uso del VEC en una SPA implica una configuración de desarrollador único, seguida de la creación de actividades por parte de los especialistas en marketing. Las siguientes páginas describen la configuración del desarrollador y los escenarios avanzados, y la siguiente sección describe cómo crear actividades de:

* [Implementar vistas para el VEC de SPA](/help/main/c-experiences/spa-implement-views.md): instale at.js 2.x y llame a `triggerView()` para cada vista.
* [Temas avanzados para el VEC de SPA](/help/main/c-experiences/spa-advanced-topics.md): recupere vistas con datos de perfil actualizados, use Analytics for Target (A4T) y configure las opciones de Entrega de páginas.

## Crear actividades en el VEC {#create-spa-activities}

Cuando `adobe.target.triggerView()` se implementa en la SPA con los nombres de vista pasados como parámetros (consulte [Implementar vistas para el VEC de la SPA](/help/main/c-experiences/spa-implement-views.md)), el VEC detecta estas vistas y los usuarios pueden crear acciones y modificaciones para sus actividades A/B o XT.

>[!NOTE]
>
>El VEC para los SPA es el mismo VEC que se utiliza en las páginas web normales. Hay funcionalidades adicionales disponibles cuando se abre un SPA que implementa `triggerView()`.

Dos mejoras en el panel [Modificaciones](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) y en las acciones permiten que el VEC funcione con SPA.

* **Panel de modificaciones:** el panel **[!UICONTROL Modificaciones]** captura las acciones creadas para una vista y agrupa todas las acciones de una vista debajo de esa vista.
* **Acciones:** al hacer clic en una acción se resalta el elemento del sitio al que se aplica la acción. Cada acción creada en una vista tiene un menú, que se abre con **[!UICONTROL Más]** (**...**) con las opciones que se muestran en la siguiente captura de pantalla.

![Panel de modificaciones](/help/main/c-experiences/assets/modifications.png)

| Opción | Descripción |
| --- | --- |
| propiedad | Muestra los detalles de esta acción. |
| Editar | Edita las propiedades de la acción directamente. |
| Aplicar a más vistas | Aplica la acción a una o más vistas que existen en el panel **[!UICONTROL Modificaciones]**, o a una o más vistas que fueron exploradas y navegadas en el VEC. No es necesario que la acción exista en el panel **[!UICONTROL Modificaciones]**.<br>**Nota**: después de esta operación, vaya a la vista en el VEC con **[!UICONTROL Examinar]** para comprobar si la acción es válida. Se muestra un error cuando la acción no se puede aplicar a la vista. |
| Eliminar modificación | Elimina la acción. |

>[!NOTE]
>
>Se pueden realizar muchas acciones antes de que la página se cargue en el VEC, o incluso cuando la página no se puede cargar. Las acciones que no se pueden editar antes de que el sitio web cargue no aparecerán en la interfaz de.

Para ver escenarios más avanzados, consulte [Temas avanzados del VEC de SPA](/help/main/c-experiences/spa-advanced-topics.md).

## Actividades compatibles

| Tipo de actividad | Compatible? |
| --- | --- |
| [Prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Sí |
| [Recommendations como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md)<br>en pruebas A/B y actividades de segmentación de experiencias (XT) | Sí |
| [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sí |
| [Segmentación de experiencias](/help/main/c-activities/t-experience-target/experience-target.md) | Sí |
| [Prueba multivariable](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | No |
| [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | No |
| [Personalización automatizada](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | No |
| [Recommendations](/help/main/c-recommendations/recommendations.md) | No |

El VEC de SPA no admite la segmentación automática, pero las actividades A/B de segmentación automática se pueden ejecutar en un sitio donde at.js 2.x esté instalado y `triggerView()` esté implementado.

## Integraciones compatibles

| Integración | Compatible? |
| --- | --- |
| [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | Sí |
| [Audiencias de Experience Cloud](/help/main/c-integrating-target-with-mac/mmp.md) | Sí |
| [Atributos del cliente](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=es){target=_blank} | Sí |
| [Fragmentos de experiencia de AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | Sí |

## Funciones compatibles {#supported-features}

| Función | Compatible? |
| --- | --- |
| [Workspaces y propiedades](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | Sí |
| [Vínculos de control de calidad](/help/main/c-activities/c-activity-qa/activity-qa.md) | Sí |
| [Compositor de experiencias basadas en formularios](/help/main/c-experiences/form-experience-composer.md) | No |
| [Código personalizado](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | Sí |
| [Opciones de VEC](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | Todas |
| [Seguimiento de clics](/help/main/c-activities/r-success-metrics/click-tracking.md) | Sí |
| [Entrega de varias actividades](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | Sí |

## Vídeo de formación: Uso del VEC para SPA en Adobe Target

>[!VIDEO](https://video.tv.adobe.com/v/34794?captions=spa)

Para obtener más información, consulte [Uso del Compositor de experiencias visuales para aplicaciones de una sola página (SPA VEC) en Adobe Target](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
