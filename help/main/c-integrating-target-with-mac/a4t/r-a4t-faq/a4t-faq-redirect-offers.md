---
keywords: faq;preguntas más frecuentes;analytics para target;a4T;redireccionamiento;oferta de redireccionamiento;adobe-mc-sdid;adobe_mc_ref
description: Encuentre respuestas a preguntas acerca del uso de ofertas de redireccionamiento al usar Analytics for [!DNL Target] (A4T). A4T habilita los informes de Analytics para [!DNL Target] actividades.
title: 'Ofertas de redireccionamiento: preguntas más frecuentes sobre A4T'
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 14%
---
# Ofertas de redireccionamiento: preguntas más frecuentes sobre A4T {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**En esta página:** Conozca las respuestas a las preguntas más frecuentes acerca del uso de ofertas de redireccionamiento en actividades que usan [!DNL Analytics] como fuente de informes (A4T), incluidos los requisitos, los parámetros de URL de redireccionamiento y las discrepancias de datos.

>[!ENDSHADEBOX]

Esta página responde a las preguntas más frecuentes sobre el uso de ofertas de redireccionamiento cuando [!DNL Adobe Analytics] se usa como origen de informes para [!DNL Adobe Target] (A4T).

## Compatibilidad y requisitos

+++ Compatibilidad con ofertas de redireccionamiento en A4T

[!DNL Analytics for Adobe Target] (A4T) admite [ofertas de redireccionamiento](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94) con las implementaciones siguientes.

| Implementación | Asistencia |
|---|---|
| [!DNL at.js] | Sí. La implementación debe cumplir los requisitos mínimos enumerados en &quot;Requisitos mínimos para ofertas de redireccionamiento con A4T&quot; para usar ofertas de redireccionamiento en actividades que usen [!DNL Analytics] como fuente de informes. |
| [!DNL Adobe Experience Platform Web SDK] | Sí. A4T a través de [!DNL Platform Web SDK] admite ofertas de redireccionamiento. |

+++

+++ Requisitos mínimos para redireccionar ofertas con A4T

La implementación debe cumplir los siguientes requisitos mínimos:

* [!DNL Experience Cloud Visitor ID Service]: [!DNL visitorAPI.js] versión 2.3.0 o posterior.
* [!DNL Adobe Analytics]: [!DNL appMeasurement.js] versión 2.1.
* [!DNL Adobe Target]: [!DNL at.js] versión 1.6.2 o posterior.

Las tres bibliotecas deben incluirse en la página con la oferta de redireccionamiento y en aquella a la que se redireccione al visitante.

+++

+++ Compatibilidad con el Compositor de experiencias visuales y el Compositor de experiencias basadas en formularios

Sí, tanto el [[!UICONTROL Compositor de experiencias visuales]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) como el [[!UICONTROL Compositor de experiencias basadas en formularios]](/help/main/c-experiences/form-experience-composer.md) son compatibles con [!DNL at.js] y con [!DNL Platform Web SDK], siempre y cuando se utilicen las ofertas de redireccionamiento integradas.

Cuando se usa código personalizado para el redireccionamiento, se deben rellenar los dos nuevos parámetros asociados con las direcciones URL de redireccionamiento (`adobe_mc_sdid` y `adobe_mc_ref`, explicados en [Parámetros de URL de redireccionamiento](#redirect-url-parameters)).

+++

+++ Ofertas de redireccionamiento personalizadas o de HTML

No, se debe usar una oferta de redireccionamiento integrada para las actividades que usan [!DNL Analytics] como fuente de informes (A4T). Esto se aplica a [!DNL at.js] y a [!DNL Platform Web SDK]. Desde la perspectiva de [!DNL Target], las ofertas de HTML son opacas: [!DNL Target] no puede saber que un fragmento particular de HTML contiene JavaScript que crea una instancia de redireccionamiento.

+++

## Parámetros de URL de redireccionamiento {#redirect-url-parameters}

+++ Nuevos parámetros de cadena de consulta añadidos a las direcciones URL de redireccionamiento

Los siguientes parámetros de cadena de consulta se asocian con las ofertas de redireccionamiento:

| Parámetro | Descripción |
|--- |--- |
| `adobe_mc_sdid` | El parámetro `adobe_mc_sdid` pasa los valores Supplemental Data Id (SDID) y Experience Cloud Org Id de la página predeterminada a la nueva página. Estos identificadores permiten a A4T &quot;unir&quot; la solicitud [!DNL Target] en la página predeterminada con la solicitud [!DNL Analytics] en la nueva página.<br>El formato esperado para pasar sdid en la URL (para aplicaciones híbridas o de una aplicación al sitio web o de un sitio web a otro) es `ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322` |
| `adobe_mc_ref` | El parámetro `adobe_mc_ref` pasa la dirección URL de referencia de la página predeterminada a la nueva página. Cuando se usa con AppMeasurement.js versión 2.1 (o posterior), [!DNL Analytics] usa este valor de parámetro como dirección URL de referencia en la nueva página. |

Estos parámetros se añaden automáticamente a las direcciones URL de redireccionamiento cuando se utilizan las ofertas de redireccionamiento integradas en el VEC y el Compositor de experiencias basadas en formularios y el servicio de ID de visitante se implementa en la página. Cuando se utiliza código de redireccionamiento personalizado en el VEC o en el Compositor basado en formularios, estos parámetros deben pasarse con el código personalizado.

+++

+++ Por qué se debe pasar la dirección URL de referencia a la nueva página

Supongamos que un visitante hace clic en un vínculo de [!DNL `www.google.com`] a la página principal de un sitio (`www.mysite.com/index.html`) en el que hay una actividad de redireccionamiento activa y, a continuación, se redirige a una nueva página (`www.mysite.com/index2.html`).

Anteriormente, la solicitud [!DNL Analytics] de la nueva página informaba de que la dirección URL de referencia era [!DNL `www.mysite.com/index.html`] en lugar de [!DNL `www.google.com`]. Este comportamiento provocaba informes imprecisos en [!DNL Analytics] en cuanto a las direcciones URL de referencia (por ejemplo, en los informes de canales de mercadotecnia). Los informes no reflejaban el hecho de que la visita provenía de [!DNL `www.google.com`].

Con [!DNL at.js] versión 0.9.6 (o posterior) y [!DNL AppMeasurement.js] 2.1 (o posterior), la solicitud [!DNL Analytics] de la nueva página informa de que la dirección URL de referencia es [!DNL `www.google.com`].

+++

+++ Servidores web que eliminan los parámetros de las direcciones URL

Trabaje con el equipo de TI para que los parámetros `adobe_mc_sdid` y `adobe_mc_ref` se vean incluidos en la lista de permitidos.

+++

+++ Redireccionar actividad sin A4T y sin parámetros adicionales

Utilice una redirección con código personalizado si se aplican todas las condiciones siguientes:

* A4T no se utiliza con la actividad de redireccionamiento.
* Se ha implementado el servicio de ID de visitante.
* Los parámetros no se deben añadir automáticamente a las direcciones URL.

Sin embargo, como práctica recomendada, el parámetro `adobe_mc_ref` se puede conservar en la dirección URL para informar correctamente a [!DNL Analytics] de la información del referente.

+++

+++ Codificación de URL doble de los parámetros adobe_mc_ref y adobe_mc_sdid

Cuando se usan A4T y ofertas de redireccionamiento, [!DNL Target] anexa los parámetros `adobe_mc_ref` y `adobe_mc_sdid` a la dirección URL. Estos valores ya están codificados en la dirección URL. La mayoría de las veces todo funciona según lo esperado. Sin embargo, algunos clientes pueden tener equilibradores de carga o servidores web que intenten codificar una vez más los parámetros de cadena de consulta.

Con esta doble codificación, la API de visitante no puede extraer el valor SDID cuando intenta descodificar el valor `adobe_mc_sdid` y genera un SDID nuevo. Este proceso lleva a que se envíen valores SDID incorrectos a [!DNL Target] y [!DNL Analytics], y a una división desigual para las redirecciones en los informes [!DNL Analytics].

[!DNL Adobe] recomienda hablar con el equipo de TI para asegurarse de que `adobe_mc_ref` y `adobe_mc_sdid` estén incluidos en la lista de permitidos de modo que estos valores no se transformen en modo alguno.

+++

## Discrepancias y recuentos de datos

+++ Discrepancias de datos entre A4T y Analytics

Se esperan algunas discrepancias en los datos. Para obtener más información, consulte [Variaciones de datos previstas entre Target y Analytics al utilizar y no utilizar A4T](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md).

+++

+++ Minimización de las discrepancias en la distribución del tráfico con ofertas de redireccionamiento en actividades de A4T

Un número limitado de clientes ha informado de grados de variación más altos en la distribución del tráfico al usar ofertas de redireccionamiento en actividades configuradas con **[!UICONTROL Analytics for Target]** (A4T).

Tenga en cuenta lo siguiente:

* Un orden incorrecto de llamadas de [!DNL Target] y [!DNL Analytics] puede ser responsable de grados de variación más altos.

  La llamada de [!DNL Target] debe preceder a la llamada de [!DNL Analytics] en la página de origen (donde se produce la redirección) y en la página de destino (donde termina la redirección).

* Asegúrese de que las ofertas de redireccionamiento se utilizan en las actividades de redireccionamiento de A4T.
* Si hay varias [!DNL Target] solicitudes de ubicación en la página de origen (donde se produce la redirección), [!DNL Adobe] recomienda ejecutar la actividad de redirección en la primera [!DNL Target] solicitud de ubicación.

  La ejecución de la actividad de redireccionamiento en la primera solicitud de ubicación de [!DNL Target] reduce las posibilidades de que se cuenten en el informe las cualificaciones de actividad que se produzcan en otras [!DNL Target] solicitudes de ubicación. Los visitantes que son redirigidos no tienen por qué contarse en los informes de otras actividades, ya que no ven las experiencias.

+++

+++ Las vistas de página se cuentan en la página original y en la página de redirección

Cuando se utiliza la versión 1.6.3 o posterior de at.js, el recuento de vistas de página en ambas páginas no supone un problema. Esta condición de carrera solo afecta a los clientes que utilizan versiones anteriores. El equipo [!DNL Target] mantiene dos versiones de at.js: la actual y la penúltima. Actualice at.js según sea necesario para garantizar que se esté ejecutando una [versión compatible](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=es){target=_blank}.

Con una versión anterior y no compatible de at.js, puede producirse una condición de carrera que haga que la llamada de [!DNL Analytics] se active antes de que se ejecute la redirección en la primera página. Esta situación puede provocar que se cuenten las vistas de página en la página original y en la página de redirección. Esto genera una vista de página adicional en la primera página, cuando en realidad el visitante nunca &quot;vio&quot; esa primera página.

Se recomiendan las siguientes prácticas:

* Use el Compositor de experiencias basadas en formularios para crear una actividad de redireccionamiento y aumentar la velocidad de redireccionamiento de páginas debido al lugar de la página donde se ejecuta el código.
* Cree una oferta de redireccionamiento para cada experiencia, incluso la predeterminada, donde el redireccionamiento devolverá la página original. La creación de una oferta de redireccionamiento para cada experiencia garantiza que, si se producen errores de recuento, estos se produzcan en todas las experiencias. Los informes y análisis siguen siendo válidos para la prueba.

Una razón para utilizar ofertas de redireccionamiento para todas las experiencias de la actividad, incluida la experiencia predeterminada (control), es poner las mismas condiciones en todas las experiencias. Por ejemplo, si la experiencia predeterminada no tiene una oferta de redireccionamiento y las demás experiencias sí, la velocidad de la experiencia sin la oferta de redireccionamiento tiene una ventaja inherente.

Solo se recomiendan las ofertas de redireccionamiento para situaciones temporales, como las pruebas. No se recomiendan ofertas de redireccionamiento para situaciones permanentes, como la personalización. Una vez determinado el &quot;ganador&quot;, elimine la redirección para mejorar el rendimiento de carga de página.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}
