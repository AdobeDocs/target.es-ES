---
keywords: vec spa;triggerView;views;at.js 2.x;react;aplicaciones de una sola página
description: Obtenga información sobre cómo instalar at.js 2.x y llamar a triggerView() en las vistas de una aplicación de una sola página para que los especialistas en marketing puedan utilizarlas en el VEC de Adobe [!DNL Target].
title: Implementar vistas para el VEC de SPA
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
source-wordcount: '604'
ht-degree: 4%
---
# Implementar vistas para el VEC de SPA {#implement-views}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a instalar at.js 2.x y a llamar a `triggerView()` en las vistas de una aplicación de una sola página para que los especialistas en marketing puedan usarlas en el [!DNL Adobe Target] **[!UICONTROL Compositor de experiencias visuales]** (VEC).

>[!ENDSHADEBOX]

El VEC detecta solo las vistas definidas en el código de la SPA. Esta configuración de desarrollador único pone las vistas a disposición de los especialistas en marketing, que luego las utilizan para ejecutar pruebas A/B y XT en el VEC.

## Instalación de at.js 2.x

at.js 2.x se ha desarrollado teniendo en cuenta las SPA. Las versiones anteriores de at.js no son compatibles con las vistas y el VEC para SPA.

Descargue at.js 2.x desde la interfaz [!DNL Target], en **[!UICONTROL Administración]** > **[!UICONTROL Implementación]**.

![Cuadro de diálogo de detalles de implementación](/help/main/c-experiences/assets/imp-200.png)

at.js 2.x también se puede implementar mediante etiquetas en [Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html?lang=es){target=_blank}. Sin embargo, la extensión [!DNL Adobe Target] para etiquetas no está actualizada actualmente ni es compatible.

## Llame a triggerView() en cada vista {#trigger-view}

Una vez definidas las vistas de la SPA que ejecutan una prueba A/B o XT, llame a la función [triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html?lang=es){target=_blank} de at.js 2.x para cada vista, con el nombre de vista pasado como parámetro. Esta llamada permite a los especialistas en marketing diseñar y ejecutar pruebas para esas vistas en el VEC.

Cuando `triggerView()` no se llama para una vista, el VEC no detecta esa vista, por lo que los especialistas en marketing no pueden utilizarla en una prueba A/B o XT.

**`adobe.target.triggerView(viewName, options)`**

La función toma dos parámetros:

* `viewName` (cadena, obligatorio): cualquier cadena que represente la vista. Este nombre se muestra en el panel **[!UICONTROL Modificaciones]** del VEC, donde los especialistas en marketing crean acciones y ejecutan sus actividades A/B y XT. El nombre debe cumplir las siguientes reglas:

  * No tiene espacios finales y no está vacío.
  * Es único para todas las páginas.
  * No comienza ni finaliza con `/` (consulte la advertencia siguiente).
  * La misma vista no se activa consecutivamente varias veces con la opción `{page: true}`.

* `options` (objeto, opcional): contiene la siguiente opción:

  * `page` (booleano, opcional): controla si la llamada se cuenta como una impresión. En la tabla siguiente se enumeran los valores de.

>[!WARNING]
>
>El nombre de la vista generalmente se extrae de la ruta de acceso de la dirección URL, y &quot;home&quot; y &quot;`/home`&quot; son nombres de vista diferentes.

| Valor `page` | Efecto |
|---|---|
| **VERDADERO** (predeterminado) | Las notificaciones se envían a los servidores de Edge para aumentar el recuento de impresiones. |
| **FALSE** | Las notificaciones no se envían para aumentar el recuento de impresiones. Utilice este valor para volver a procesar solo un componente de una página con una oferta. |

Los siguientes ejemplos llaman a `triggerView()` en React para el SPA de comercio electrónico hipotético.

+++ Sitio de inicio

Para ejecutar pruebas A/B en todo el sitio principal, la vista puede llamarse &quot;home&quot;, que se extrae de la dirección URL.

![Sitio de inicio en React](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ Sitio del producto

Para personalizar la segunda fila del sitio del producto, por ejemplo, cambiando el color de la etiqueta de precio a rojo después de que un visitante haga clic en **[!UICONTROL Cargar más]**, la vista se activa cuando se hace clic en ese botón.

![Sitio de productos en React](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ cierre de compra

Para personalizar el contenido según las preferencias de envío seleccionadas, se crea una vista para cada preferencia: &quot;Envío normal&quot; cuando se selecciona **[!UICONTROL Envío normal]** y &quot;Envío exprés&quot; cuando se selecciona **[!UICONTROL Envío exprés]**.

![Cierre de compra en React](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

Una vez implementadas las vistas, los especialistas en marketing pueden crear actividades para ellos. Para obtener más información, consulte [Crear actividades en el VEC](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
