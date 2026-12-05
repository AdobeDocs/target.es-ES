---
keywords: opciones del compositor de experiencias visuales;opciones del compositor de experiencias visuales;opciones de experiencia;editar texto;editar html;editar texto/html;editar color de fondo;insertar elemento;editar vínculo;vínculo del compositor de experiencias visuales;editar clase css;clase css;intercambiar oferta;intercambio de ofertas;intercambiar imagen;intercambio de imágenes;eliminar elemento;eliminar elemento;ocultar elemento;ocultar elemento;reorganizar;mover elemento;mover elemento;cambiar tamaño elemento;cambiar tamaño elemento;elemento;ampliar selección;expandir selección;navegar a este vínculo;navegar vínculo;navegar por vínculo;deshacer;rehacer;deshacer/rehacer;eventos personalizados;componentes web;decisión de oferta
description: Explore las opciones disponibles en el [!DNL Adobe Target] [!UICONTROL Compositor de experiencias visuales] (VEC).
title: Opciones del Compositor de experiencias visuales
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# Opciones de [!UICONTROL Compositor de experiencias visuales] {#vec-options}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información acerca de las opciones del [!DNL Adobe Target] **[!UICONTROL Compositor de experiencias visuales]** (VEC) actualizado: los carriles, el lienzo **[!UICONTROL Diseño]**, las opciones de edición para imágenes, texto y HTML, y la ruta DOM.

>[!ENDSHADEBOX]

El **[!UICONTROL Compositor de experiencias visuales]** (VEC) actualizado se introdujo en la versión [!DNL Adobe Target Standard/Premium] 25.2.1. Esta página describe su interfaz y las opciones que ofrece.

>[!TIP]
>
>Para conocer las diferencias entre el VEC actualizado y el VEC heredado, consulte [Cambios del Compositor de experiencias visuales](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md).

>[!IMPORTANT]
>
>El **[!UICONTROL Compositor de experiencias visuales]** actualizado requiere la extensión [!DNL Adobe Experience Cloud] [[!UICONTROL Ayuda de edición visual]](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md), que está disponible en [!DNL Chrome Web Store].

El VEC se abre cuando se crea o edita una actividad.

![Compositor de experiencias visuales (VEC)](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## Información general de VEC UI

Las secciones siguientes describen las opciones del VEC actualizado para una actividad **[!UICONTROL Prueba A/B]**. Las opciones disponibles varían según el tipo de actividad.

### [!UICONTROL Experiencias] carril

El carril **[!UICONTROL Experiencias]**, en el lado izquierdo del VEC, administra las experiencias de la actividad: las ve, las crea, las cambia de nombre y las elimina.

![Carril de experiencias](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

Las siguientes opciones están disponibles en el carril **[!UICONTROL Experiencias]**:

* **Ver una experiencia**: haga clic en la experiencia para mostrarla en el lienzo **[!UICONTROL Diseño]**.
* **Agregar una experiencia**: Haga clic en el icono **[!UICONTROL Agregar]** ( ![Agregar icono](/help/main/assets/icons/Add.svg) ) para crear una experiencia y, a continuación, configúrela según sea necesario.
* **Cambiar el nombre de una experiencia**: haga clic en el icono **[!UICONTROL Cambiar el nombre]** ( ![Cambiar el nombre del icono](/help/main/assets/icons/Rename.svg) ) para mostrar el cuadro de diálogo **[!UICONTROL Cambiar el nombre de la experiencia]**. Especifique el nuevo nombre y haga clic en **[!UICONTROL Guardar]**.
* **Duplicar, eliminar o redirigir una experiencia**: haz clic en el icono **[!UICONTROL Más acciones]** ( ![Icono de más acciones](/help/main/assets/icons/MoreSmall.svg) ) y, a continuación, elige **[!UICONTROL Duplicar]**, **[!UICONTROL Eliminar]** o **[!UICONTROL Redirigir a la dirección URL]**.

### Configuración de actividades {#settings}

Haga clic en el icono **[!UICONTROL Configurar]** (![Configurar icono](/help/main/assets/icons/Setting.svg) ) en la parte superior del lienzo **[!UICONTROL Diseño]** para mostrar el menú de propiedades de la actividad.

![Opciones de configuración de actividades](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

Las opciones disponibles son las siguientes:

* **[!UICONTROL Propiedades]**: asigne propiedades a la actividad o quite propiedades de ella. **[!UICONTROL Propiedades]** es una característica de [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium). Para obtener más información, consulte [Permisos de usuario de Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).
* **[!UICONTROL Entrega de páginas]**: proporcione la misma experiencia en páginas similares del sitio. Esta opción se adapta a las páginas que comparten una plantilla o elementos similares, para probar variaciones en elementos de página de estructura similar o en un dominio completo. Para obtener más información, vea [Incluir la misma experiencia en páginas similares](/help/main/c-experiences/c-visual-experience-composer/temtest.md).
* **[!UICONTROL Preferencias del sitio]**: configure las preferencias del sitio para especificar cómo [!DNL Target] genera los selectores CSS. Para obtener más información, consulte _Selectores CSS_ en [Configurar el [!UICONTROL Compositor de experiencias visuales]](/help/main/administrating-target/visual-experience-composer-set-up.md).
* **Agregar páginas adicionales**: agregue páginas a la actividad para crear una actividad de varias páginas, una historia contada en varias páginas, con un diseño específico para cada página. Para obtener más información, consulte [Actividad multipágina](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).
* **Audiencia única**: use una sola audiencia para la actividad.
* **Varias audiencias**: asigne varias audiencias a la actividad. Haga clic en el icono Agregar audiencias ( ![Agregar icono](/help/main/assets/icons/Add.svg) ) y, a continuación, seleccione una o varias audiencias de la lista. Las audiencias también se pueden [combinar](/help/main/c-target/combining-multiple-audiences.md) o [crear](/help/main/c-target/c-audiences/create-audience.md) desde el cuadro de diálogo **[!UICONTROL Agregar audiencias]**.

### Modos [!UICONTROL Diseño]/[!UICONTROL Examinar]

Use el conmutador **[!UICONTROL Diseño]**/**[!UICONTROL Examinar]** en la parte superior del lienzo **[!UICONTROL Diseño]** para cambiar entre el modo de diseño y el modo de exploración.

![Alternadores de diseño y exploración](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

El modo **[!UICONTROL Examinar]** navega por el sitio para elegir la vista o la página que desea actualizar. El modo **[!UICONTROL Diseño]** agrega o edita los cambios.

### [!UICONTROL Deshacer]/[!UICONTROL Rehacer]

Haga clic en el icono **[!UICONTROL Deshacer]** ( ![Deshacer icono](/help/main/assets/icons/Undo.svg) ) para deshacer los cambios.

![Icono Deshacer en VEC](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

Para rehacer una acción, expande el grupo de botones **[!UICONTROL Deshacer]**/**[!UICONTROL Rehacer]** y elige **[!UICONTROL Rehacer]**.

### [!UICONTROL Componentes] carril {#components}

El carril **[!UICONTROL Componentes]** inserta componentes en la página web. Los componentes insertados se pueden editar según sea necesario.

![Carril de componentes](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>Cuando el carril **[!UICONTROL Modificaciones]** se muestre en esta área en lugar del carril **[!UICONTROL Componentes]**, haga clic en el icono **[!UICONTROL Mostrar componentes]** ( ![Mostrar componentes](/help/main/assets/icons/Add.svg) ). El icono **[!UICONTROL Mostrar componentes]** y el icono **[!UICONTROL Mostrar modificaciones]** ( ![Mostrar modificaciones carril](/help/main/assets/icons/History.svg) ) actúan como alternadores para mostrar las opciones adecuadas.
>
>Para contraer el carril **[!UICONTROL Componentes]** y ampliar el lienzo **[!UICONTROL Diseño]**, haga clic en el icono **[!UICONTROL Mostrar componentes]** ( ![Mostrar componentes](/help/main/assets/icons/Add.svg) ) mientras el carril está abierto.

Para añadir un componente nuevo a una experiencia:

1. Haga clic en el componente para añadirlo y resaltarlo.

   Los componentes disponibles se agrupan en contenedores lógicos:

   * **[!UICONTROL Básico]**
     * **[!UICONTROL Divisor]**
     * **[!UICONTROL HTML]**
     * **[!UICONTROL Imagen]**
   * **[!UICONTROL Texto]**
     * **[!UICONTROL Encabezado]**
     * **[!UICONTROL Párrafo]**
     * **[!UICONTROL Vínculo]**
   * **[!UICONTROL Dinámico]**
     * [[!UICONTROL Recomendación]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL Fragmento de experiencia]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL Oferta de HTML]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. Arrastre el componente sobre un elemento de página existente en el lienzo **[!UICONTROL Diseño]**.
1. Seleccione reemplazar el elemento seleccionado o insertar el componente antes o después de él.

### [!UICONTROL Modificaciones] carril

Para abrir el carril **[!UICONTROL Modificaciones]**, haga clic en el icono **[!UICONTROL Mostrar modificaciones]** ( ![Mostrar modificaciones](/help/main/assets/icons/History.svg) ) en el carril **[!UICONTROL Componentes]**.

![Carril de modificaciones](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>El icono **[!UICONTROL Mostrar componentes]** ( ![Mostrar componentes](/help/main/assets/icons/Add.svg) ) y el icono **[!UICONTROL Mostrar modificaciones]** ( ![Mostrar modificaciones carril](/help/main/assets/icons/History.svg) ) actúan como indicadores para mostrar las opciones adecuadas.
>
>Para contraer el carril **[!UICONTROL Modificaciones]** y ampliar el lienzo **[!UICONTROL Diseño]**, haga clic en el icono **[!UICONTROL Mostrar modificaciones]** mientras el carril está abierto.

El carril **[!UICONTROL Modificaciones]** muestra todos los cambios realizados en la página en el **[!UICONTROL Compositor de experiencias visuales]** (VEC) y permite realizar cambios adicionales, como Selector de CSS, Mbox y Código personalizado.

Haga clic en el icono **[!UICONTROL Más opciones]** ( ![Icono de más acciones](/help/main/assets/icons/MoreSmall.svg) ) en el encabezado del carril para agregar una modificación, eliminar todas las modificaciones o eliminar todas las modificaciones no válidas. Haga clic en **[!UICONTROL Select]** para realizar operaciones masivas: **[!UICONTROL Aplicar a todas las páginas]** o **[!UICONTROL Eliminar]**.

Haga clic en el icono **[!UICONTROL Más opciones]** ( ![Icono de más acciones](/help/main/assets/icons/MoreSmall.svg) ) que está junto a una modificación para ver su información, eliminarla o aplicarla a más vistas.

### [!UICONTROL Diseñar] lienzo

El lienzo **[!UICONTROL Design]** permite seleccionar las ventanillas móviles, entre las que se incluyen las de ajuste a pantalla, **[!UICONTROL Escritorio]**, **[!UICONTROL Tableta]**, **[!UICONTROL Horizontal móvil]** y **[!UICONTROL Vertical móvil]**. De manera predeterminada, el lienzo ajusta la página a la pantalla, junto con las ventanillas definidas en la sección [Administración](/help/main/administrating-target/visual-experience-composer-set-up.md).

![Opciones de ventanilla](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

Haga clic en los iconos de zoom para acercar (![Icono de acercar](/help/main/assets/icons/ZoomIn.svg) ) o alejar ( ![Icono de alejar](/help/main/assets/icons/ZoomOut.svg) ).

Al hacer clic en un elemento de página en el lienzo **[!UICONTROL Design]**, se abre un menú con las opciones disponibles para ese tipo de elemento y se muestra una ruta DOM en la parte inferior de la página para navegar por la estructura de la página.

El VEC agrupa sus acciones en opciones de menú para acelerar el trabajo:

![Menú Opciones de VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>Las opciones disponibles dependen del tipo de actividad y del elemento que se cree o edite. Para obtener más información sobre la edición de imágenes y ofertas en una actividad de **[!UICONTROL prueba A/B]**, consulte [Editar elementos usando el lienzo [!UICONTROL Diseño]](#design).

### [!UICONTROL Propiedades] carril

El carril **[!UICONTROL Propiedades]** edita las propiedades del elemento seleccionado, ya sea un elemento HTML o un objeto específico de [!DNL Target], como una recomendación o una oferta.

![Carril de propiedades](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

Los iconos de la parte superior del carril editan el código HTML o eliminan, duplican u ocultan el elemento. Los cambios resultantes aparecerán en el carril **[!UICONTROL Modificaciones]**.

Para ampliar el lienzo de **[!UICONTROL Design]**, contraiga el carril de **[!UICONTROL Properties]** con el icono **[!UICONTROL Show/Hide Properties]** ( ![Icono de Properties](/help/main/assets/icons/Propertie.svg)) a la derecha del carril. Vuelva a hacer clic en el icono para mostrar el carril.

## Editar elementos utilizando el lienzo [!UICONTROL Design] {#design}

Junto con los carriles **[!UICONTROL Components]**, **[!UICONTROL Modifications]** y **[!UICONTROL Properties]**, el lienzo **[!UICONTROL Design]** proporciona las herramientas para crear las experiencias de una actividad. Las secciones siguientes describen cómo editar imágenes y texto.

Las imágenes y el texto comparten las siguientes partes del VEC en una actividad **[!UICONTROL Prueba A/B]**:

* **[!UICONTROL Componentes] frame**: inserte los elementos enumerados en la sección [[!UICONTROL Componentes] rail](#components) seleccionando componentes en el marco del lado izquierdo.
* **Iconos en la parte superior del marco**: edite el HTML ( ![Insertar HTML](/help/main/assets/icons/Code.svg) ), duplique el elemento ( ![Icono duplicado](/help/main/assets/icons/Duplicate.svg) ), elimínelo ( ![Eliminar icono](/help/main/assets/icons/Delete.svg) ) u ocúltelo ( ![Ocultar icono](/help/main/assets/icons/VisibilityOff.svg) ). Para obtener más información sobre cómo editar HTML, consulte [Editar HTML](#html).
* **[!UICONTROL Propiedades] panel**: el panel de la derecha configura otras propiedades del elemento.

### Opciones de imagen

Cuando se selecciona una imagen en una actividad **[!UICONTROL Prueba A/B]**, el VEC tiene un aspecto similar al de la siguiente ilustración:

![VEC con imagen seleccionada](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

El menú de la parte superior de la imagen hace lo siguiente:

* Insertar un vínculo ( ![Icono Insertar vínculo](/help/main/assets/icons/Link.svg) ).
* Cambiar la imagen ( ![Elija el icono Imagen](/help/main/assets/icons/Images.svg) ).
* Agregar personalización ( ![Agregar icono de Personalization](/help/main/assets/icons/PersonalizationField.svg) ).
* Eliminar la imagen ( ![Icono Eliminar](/help/main/assets/icons/Delete.svg) ).

Las opciones del cuadro derecho hacen lo siguiente:

* Edite la clase CSS.
* Configure las propiedades de la imagen (origen, título, texto alternativo).
* Edite la dirección URL del vínculo.
* Configure el tamaño de la imagen (altura y anchura). Haga clic en **[!UICONTROL Mostrar opciones avanzadas]** para configurar el tamaño mínimo y máximo, la anchura, la altura, el desbordamiento y el ajuste del objeto.
* Configure la posición de la imagen en la página (absoluta, fija, relativa, estática o fija).
* Configure el espaciado del elemento, incluidos el margen y el relleno.
* Configure los efectos del elemento (opacidad). Haga clic en **[!UICONTROL Mostrar opciones avanzadas]** para configurar los valores de sepia, escala de grises, contraste, brillo y desenfoque de la imagen. La imagen también se puede invertir o rotar.
* Configure los estilos en línea de la imagen.

### Opciones de texto

Cuando se selecciona texto en una actividad **[!UICONTROL Prueba A/B]**, el VEC tiene un aspecto similar al de la siguiente ilustración:

![VEC con texto seleccionado](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

Haga clic en el icono **[!UICONTROL Mostrar modificaciones]** ( ![icono Mostrar modificaciones](/help/main/assets/icons/History.svg) ) para mostrar las modificaciones a la experiencia.

El menú situado en la parte superior del elemento de texto hace lo siguiente:

* Configure las propiedades del texto (nivel de encabezado, párrafo, comilla de bloque o monoespacio).
* Select muestra el color del texto (![Icono Color del texto](/help/main/assets/icons/TextColor.svg) ).
* Configure los atributos del texto (negrita, cursiva, subrayado o tachado) ( ![Elija el icono Atributos de texto](/help/main/assets/icons/Text.svg) ).
* Configure la alineación del texto (izquierda, centro, derecha o justificación) ( ![Icono Alineación de texto](/help/main/assets/icons/TextAlignCenter.svg) ).
* Insertar un vínculo ( ![Icono Insertar vínculo](/help/main/assets/icons/Link.svg) ).
* Reemplace el contenido con una oferta de HTML, [Fragmento de experiencia](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) o [Recomendación](/help/main/c-recommendations/recommendations-as-an-offer.md).
* Edite el HTML ( ![Insertar icono de HTML](/help/main/assets/icons/Code.svg) ).
* Agregar personalización ( ![Agregar icono de Personalization](/help/main/assets/icons/PersonalizationField.svg) ).
* Eliminar el texto ( ![Icono Eliminar](/help/main/assets/icons/Delete.svg) ).

Las opciones del cuadro derecho hacen lo siguiente:

* Edite la clase CSS.
* Configure el color de fondo y la imagen del texto.
* Configure la tipografía del texto (estilo de encabezado, tamaño de fuente, grosor de fuente, altura de línea, alineación, color de texto y estilo de texto: negrita, cursiva, subrayado o tachado).
* Configure listas, incluidas las listas con viñetas, numeradas o A, B y C.
* Elija el color del borde.
* Configure el tamaño del cuadro de texto (alto y ancho). Haga clic en **[!UICONTROL Mostrar opciones avanzadas]** para configurar el tamaño mínimo y máximo, la anchura, la altura, el desbordamiento y el ajuste del objeto.
* Configure la posición del cuadro de texto en la página (absoluta, fija, relativa, estática o fija) y establezca el número de píxeles desde arriba, derecha, abajo e izquierda.
* Configure el espaciado del elemento, incluidos el margen y el relleno.
* Configure los efectos del elemento (opacidad). Haga clic en **[!UICONTROL Mostrar opciones avanzadas]** para configurar los valores de sepia, escala de grises, contraste, brillo y desenfoque. El texto también se puede invertir o rotar.
* Configure los estilos en línea.

## Editar HTML {#html}

El editor de HTML administra el código de HTML y el JavaScript personalizado, que se pueden editar e insertar.

Las actividades **[!UICONTROL A/B]** y **[!UICONTROL Segmentación de experiencias]** ofrecen formato de texto enriquecido para texto y HTML, como la fuente, el estilo de fuente, la alineación del texto y otras opciones estándar. Cuando se modifica HTML, están disponibles tanto la vista de código como la vista de edición enriquecida.

Se pueden anidar las siguientes etiquetas HTML5:

| Etiqueta | Etiquetas anidadas permitidas |
| --- | --- |
| `<a>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>` |
| `<ins>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>` |
| `<del>` | `<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>` |
| `<label>` | `<p>` |

## Desplazamiento por elementos utilizando la ruta DOM {#dom-path}

Al hacer clic en un elemento de la página, se abre el menú de opciones de VEC y se muestra la ruta DOM correspondiente en la parte inferior de la página.

![Ruta DOM](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

Cuando la ruta DOM no se muestre, haga clic en el icono **[!UICONTROL Mostrar DOM]** ( ![Mostrar icono DOM](/help/main/assets/icons/LayersBringToFront.svg) ).

La ruta DOM muestra el tipo, el ID y la clase del elemento seleccionado. Al subir o bajar por la ruta, se selecciona el elemento principal, del mismo nivel o secundario que se necesita.

La función de ruta DOM también está disponible al configurar el [rastreo de clics](/help/main/c-activities/r-success-metrics/click-tracking.md).

## Más información sobre la IU actualizada

* [[!DNL Target Standard/Premium] 25.2.1 (17 de febrero de 2025) notas de la versión](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): Un resumen de los cambios clave de la interfaz de usuario en [!DNL Target] para **[!UICONTROL Actividades]**, **[!UICONTROL Recommendations]** y el **[!UICONTROL Compositor de experiencias visuales]** (VEC).
* [[!DNL Target Standard/Premium] 25.1.1 (9 de enero de 2025) notas de la versión](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): Un resumen de los cambios clave de la interfaz de usuario en [!DNL Target] para **[!UICONTROL Biblioteca de ofertas]**.
* [Comprenda la [!DNL Target] IU](/help/main/c-intro/understand-the-target-ui.md): Una breve descripción general para familiarizarse con [!DNL Target], con vínculos a información más detallada e instrucciones paso a paso.
* [[!UICONTROL Cambios del Compositor de experiencias visuales]](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): Las diferencias entre las versiones heredadas y actualizadas del VEC.
* [[!DNL Target] Preguntas más frecuentes sobre la actualización de la interfaz de usuario](/help/main/c-intro/updated-ui-faq.md): respuestas a preguntas comunes sobre la nueva interfaz de usuario de [!DNL Target] y el **[!UICONTROL Compositor de experiencias visuales]** (VEC), incluidos cambios de navegación, ubicaciones de características y la desaprobación de la opción de versión de la interfaz de usuario temporal.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
