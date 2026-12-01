---
keywords: depurar mbox;problemas de mbox;solucionar problemas de mbox;parpadeo;mboxDebug;mboxTrace;token;depurador;prioridad;prioridad de actividad;Adobe Experience Cloud Debugger;mbox orderConfirmPage;SiteCatalyst;mbox compra;más vendidos;más vendido
description: Busque sugerencias para solucionar problemas si la página no muestra el contenido esperado. Aprenda a depurar la entrega de contenido en Adobe Target.
title: ¿Cómo se pueden solucionar los problemas en la entrega de contenido?
feature: Activities
role: Developer, User
level: Intermediate, Experienced
exl-id: 887b7956-1d61-439a-8339-c150deb9a378
TQID: 'https://experienceleague.adobe.com/nkaoqcuoqMm67AnEjSg6dCnFDy-jvlwvD1a6YeXTkwk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1677'
ht-degree: 55%
---
# Resolución de problemas de la entrega de contenido {#content-trouble}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a depurar la entrega de contenido en [!DNL Adobe Target] cuando su página no muestre el contenido esperado.

>[!ENDSHADEBOX]

Cuando una página no muestra el contenido esperado, la causa puede ser un error en el código de la actividad, una solicitud [!DNL Target] que falta o que se ha extraviado, o un conflicto con otra actividad. Compruebe el código de su actividad o campaña cuidadosamente, ya que un error tipográfico o de otro tipo puede impedir que se muestre el contenido esperado. A continuación, utilice mboxTrace, mboxDebug o Adobe Experience Cloud Debugger para examinar la solicitud [!DNL Target].

**mboxDebug** resulta especialmente útil al configurar [!DNL Target] en la página, para asegurarse de que se activa la solicitud [!DNL Target] y de que se establece la cookie. Sin embargo, no entra en los detalles que son útiles al depurar la entrega de contenido. Si su actividad no se muestra en la página o se muestra contenido no deseado, utilice mboxTrace para examinar la página y depurarla en detalle.

## Herramientas de depuración {#debugging-tools}

### Recuperar el token de autorización {#section_BED130298E794D1FA229DB7C3358BA54}

mboxTrace y mboxDebug pueden exponer los datos de la campaña y los datos del perfil a terceros externos, por lo que se requiere un token de autorización. El token de autorización se puede recuperar desde la interfaz de usuario de [!DNL Target]. El token es válido durante seis horas.

Debe tener uno de los siguientes permisos de usuario para generar un token de autenticación:

* Al menos **[!UICONTROL Editor]** permiso (o **[!UICONTROL Aprobador]**)

  Para obtener más información para los clientes de [!DNL Target Standard], consulte [Especificar funciones y permisos](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions) en *Usuarios*. Para obtener más información para los clientes de [!DNL Target Premium], consulte [Configuración de permisos de Enterprise](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md).

* Función de administrador en el nivel de espacio de trabajo/perfil de producto

  Los espacios de trabajo solo están disponibles para los clientes de [!DNL Target Premium]. Para obtener más información, consulte [Permisos de usuario de Enterprise](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md).

* Derechos de administrador (permiso Sysadmin) en el nivel de producto [!DNL Adobe Target]

Para recuperar el token de autorización:

1. Acceder a **[!UICONTROL Administración]** > **[!UICONTROL Implementación]**.
1. En la sección Herramientas de depuración, haga clic en **[!UICONTROL Generar nuevo token de autenticación]**.

   ![Generar nuevo token de autenticación](/help/main/c-implementing-target/c-considerations-before-you-implement-target/c-methods-to-get-data-into-target/assets/debugger-auth-token.png)

1. Agregue el token generado como un parámetro a la URL para habilitar una de las herramientas de depuración avanzadas.

   ![Token de autorización](/help/main/c-implementing-target/c-considerations-before-you-implement-target/c-methods-to-get-data-into-target/assets/auth-token.png)

### mboxTrace {#section_256FCF7C14BB435BA2C68049EF0BA99E}

Con mboxTrace puede recibir información de seguimiento adjunta a las respuestas de [!DNL Target]. La información de seguimiento refleja el resultado de una llamada de [!DNL Target] (por ejemplo, una conversión o una impresión) y cualquier dato adicional que pueda ayudar a determinar por qué se produjo este resultado concreto, como un conjunto de ramas disponibles entre las que se realizó la selección en una campaña. Utilice esta información para depurar la publicación de contenido.

Están disponibles los siguientes parámetros:

| Opciones de mboxTrace | Resultado |
|--- |--- |
| `?mboxTrace=console` | Imprime en el registro de la consola como objetos.<br>Para at.js, en lugar de que aparezca una nueva ventana del explorador o que se emita una salida a la consola en mbox.js (ahora obsoleta), deberá inspeccionar la solicitud de Red y mirar en Previsualizar (Chrome) o Respuesta (Firefox). |
| `?mboxTrace=json` | Imprime en el registro de la consola como una cadena JSON literal |
| `?mboxTrace=window` | Imprime en una ventana emergente como una cadena JSON |
| `?mboxTrace=disable` | Desactiva el modo de sesión de seguimiento. |

**Ejemplo de llamada de mboxTrace**

`https://www.mysite.com/page.html?mboxTrace=window&authorization=f543abf-0111-4061-9619-d41d665c59a6`

El resultado muestra información detallada acerca de su contenido. mboxTrace muestra detalles sobre su campaña o actividad y perfil. También proporciona una instantánea del perfil antes de la ejecución y una instantánea de lo que ha cambiado después de la ejecución. También muestra qué campañas o actividades se evaluaron para cada ubicación.

Entre esta información se incluyen los ID de objetivo y los segmentos con coincidencia y sin coincidencia.

* **SegmentId**: los ID de segmentos, procedentes de la biblioteca de segmentos reutilizables o segmentos anónimos creados para esa campaña en particular.
* **TargetId**: los ID de objetivos, procedentes de la biblioteca de expresiones de objetivos u objetivos anónimos para cualquier segmento de una campaña.
* **Unmatched**: la solicitud no cumplió los requisitos en esta llamada para aquellos segmentos u objetivos.
* **Matched**: la solicitud cumplió los requisitos para los segmentos u objetivos especificados.

**Uso de mboxTrace en las páginas de recomendaciones**: Al agregar mboxTrace como un parámetro de consulta en páginas con recomendaciones, se sustituye el diseño de Recommendations de la página por una ventana de detalles de mboxTrace que muestra información exhaustiva sobre sus recomendaciones, incluido lo siguiente:

* Recomendaciones devueltas frente a recomendaciones solicitadas
* La clave utilizada y si está generando recomendaciones
* Recomendaciones generadas a partir de criterios frente a recomendaciones de copia de seguridad
* Configuración de los criterios
* Exclusiones e inclusiones aplicadas
* Reglas de recopilación

No es necesario incluir `=console`, `=json` o `=window` en el parámetro de consulta. Cuando termine con los detalles de mboxTrace, agregue `=disable` y presione **[!UICONTROL Intro]** para volver al modo de visualización normal.

mboxTrace no afecta a la apariencia ni al funcionamiento normal de su sitio. Los visitantes ven su diseño habitual de Recommendations.

### mboxDebug {#mboxdebug}

Para usar mboxDebug, añada un parámetro de mboxDebug al final de la dirección URL. La tabla siguiente contiene información sobre los parámetros de URL relacionados con la respuesta [!DNL Target].

Tenga en cuenta que algunos parámetros de mboxDebug están disponibles con o sin autenticación.

| Parámetros de URL | Finalidad |
|--- |--- |
| `mboxDebug=1` | Debugger<br>Si se añade este parámetro a cualquier dirección URL con peticiones de Target definidas, se abrirá una ventana emergente con detalles importantes sobre la depuración. Se detalla la información de cookies y los valores PCid y Session ID. Además, todas las direcciones URL de están visibles. Haga clic en una URL de petición de Target si desea mostrar la respuesta para dicha petición de [!DNL Target]. En [mbox_debug.pdf](/help/main/assets/mbox_debug.pdf) encontrará más información. |
| `mboxDisable=1` | Deshabilitar los mboxes de la página |
| `mboxOverride.browserIp=<Insert IP address>` | Pruebe la segmentación geográfica<br>Pruebe la segmentación geográfica con este parámetro de URL. Escriba una dirección IP como valor para este atributo. El targeting geográfico de [!DNL Target] evalúa esa dirección IP para compararla con cualquier targeting geográfico o conjunto de segmentación definido en una campaña. |

>[!NOTE]
>
>Asegúrese de que el fragmento de URL está después de los parámetros de cadena de consulta. Todo lo que haya después del primer `#` es un identificador de fragmento y hace que los parámetros de depuración no funcionen correctamente.

### Adobe Experience Cloud Debugger. {#section_A2798ED3A431409690A4BE08A1BFCF17}

Adobe Experience Cloud Debugger le ayuda a comprender su implementación de [!DNL Target]. Puede ver la configuración de la biblioteca, comprobar que los parámetros personalizados se han pasado correctamente, activar el registro de consola y desactivar todas las [!DNL Target] solicitudes. Después de autenticarse en Experience Cloud, puede usar mboxTrace para inspeccionar su actividad, las cualificaciones de audiencia y el perfil del visitante.

Para obtener más información, consulte los [vídeos de formación](#training-videos) al final de esta página y [Depurar at.js con Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/target-debugging-atjs.html?lang=es){target=_blank}.

## Problemas comunes {#common-problems}

+++ Los principales vendedores no aparecen en Recommendations.

No se puede usar la llamada *`SiteCatalyst: purchase`* para los datos del tráfico del algoritmo Compra. Utilice la llamada *`orderConfirmPage`* en su lugar.

+++

</br>

+++ Las actividades basadas en formularios entran en conflicto con las actividades de Target Classic

Las actividades basadas en formularios y creadas con [!DNL Target Standard/Premium] pueden chocar con las actividades creadas en la interfaz de usuario de [!DNL Target Classic] que tienen la misma prioridad y usan la misma petición de [!DNL Target]. Para obtener más información, consulte [Prioridad de actividades](/help/main/c-activities/priority.md).

+++

</br>

+++ La cookie [!DNL Target] no se puede establecer

Si su sitio tiene un subdominio, como [!DNL us.domain.com], pero necesita la cookie [!DNL Target] establecida en [!DNL domain.com] (en lugar de [!DNL us.domain.com]), debe anular la configuración `cookieDomain`. Para obtener más información, consulte [targetGlobalSettings()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetglobalsettings.html?lang=es){target=_blank}.

+++

</br>

+++ El contenido parpadea o no se muestra cuando un elemento también es parte de una personalización de Adobe Experience Manager

Si un elemento DOM es parte de una segmentación de personalización de Adobe Experience Manager (AEM) y una actividad [!DNL Target], el contenido de [!DNL Target] puede parpadear o no mostrarse.

Para solucionar esta situación, puede deshabilitar la personalización de AEM en las páginas en las que se está ejecutando [!DNL Target].

+++

</br>

+++ Las ofertas de redirección y remotas no se pueden entregar debido a una dirección URL no válida

Si la oferta de redirección o remota utiliza una dirección URL no válida, es posible que no se pueda entregar.

* Para ofertas de redireccionamiento, la respuesta [!DNL Target] puede contener `/* invalid redirect offer URL */`.
* Para ofertas remotas, la respuesta [!DNL Target] puede contener `/* invalid remote offer URL */`.

Puede comprobar la respuesta [!DNL Target] en el explorador o utilizando mboxTrace. Consulte [https://tools.ietf.org/html/std66](https://tools.ietf.org/html/std66) para obtener más información sobre las direcciones URL válidas.

+++

</br>

+++ [!DNL Target] solicitudes no se activan en mi sitio

at.js no activa [!DNL Target] solicitudes si utiliza un doctype no válido. at.js requiere el tipo de documento HTML 5.

+++

## Actividades con parámetros de cadena de consulta en la dirección URL {#query-strings}

La **[!UICONTROL URL de actividad]** determina la página que califica a los visitantes para la actividad y presenta las experiencias de actividad a los usuarios. Cuando se le solicita durante la creación de la actividad escribir la dirección URL completa no siempre garantiza que el contenido se envíe en esa página del sitio, especialmente con las direcciones URL que contienen parámetros de cadena de consulta.

De manera predeterminada, [!UICONTROL Compositor de experiencias visuales] (VEC) abre la página que se ha especificado en [Configuración del Compositor de experiencias visuales](/help/main/administrating-target/visual-experience-composer-set-up.md). También puede especificar una página diferente durante la creación de la actividad.

Para mostrar una página diferente después de que se abra el VEC, haga clic en **[!UICONTROL Configurar icono de engranaje]** > seleccione **[!UICONTROL Entrega de página]** > y luego especifique la URL deseada en el campo **[!UICONTROL URL de actividad]**.

![Configuración de la IU de entrega de páginas](assets/configure-page-delivery.png)

Cuando la dirección URL contiene parámetros de cadena de consulta, es posible que la página no cumpla los requisitos para la actividad o muestre el contenido personalizado. Independientemente de la audiencia de destino, puede incluir reglas de plantilla además de la dirección URL base para definir los parámetros de consulta.

Se pueden utilizar las siguientes opciones para incluir reglas de plantilla adicionales:

* **Opción 1:** Repita la dirección URL y manténgala en la regla de plantilla con la opción &quot;contiene&quot;

  +++ Ver la configuración de regla de plantilla

  Esta opción garantiza que esta dirección URL cumpla los requisitos de la actividad, pero tenga en cuenta que hay casos límite que pueden influir en los datos de informes con registros adicionales a las direcciones URL que contienen la dirección URL base.

  En este caso, la dirección URL es `https://shopping.mycart.com?type=Summers%20Offers` y las reglas de plantilla adicionales “contienen” la misma dirección URL, separadas por un operador OR:

  ![Replicación de URL en reglas de plantilla](assets/option1.png)

  +++

* **Opción 2:** Restrinja la condición &quot;contiene&quot; de la dirección URL con solo la cadena de consulta

  +++ Ver la configuración de regla de plantilla

  El caso límite que se discute en la opción anterior se aplica en esta opción, pero aquí la configuración condicional está limitada únicamente a la cadena de consulta.

  En este caso, la dirección URL es `https://shopping.mycart.com?type=Summers%20Offers` y las reglas de plantilla adicionales “contienen” solo la cadena de consulta, separadas por un operador OR:

  ![La regla de plantilla solo contiene la cadena de consulta](assets/option2.png)

  +++

* **Opción 3:** En lugar de segmentar la dirección URL completa, aproveche una parte específica de la dirección URL

  +++ Ver la configuración de regla de plantilla

  En este escenario, la dirección URL es `https://shopping.mycart.com?type=Summers%20Offers` y las reglas de plantilla adicionales especifican una **[!UICONTROL Consulta]** con **[!UICONTROL tipo]** > **[!UICONTROL es (distingue mayúsculas de minúsculas)]** > tipo=Summers%20Offers, separadas por un operador OR:

  ![Regla de plantilla que aprovecha una parte específica de la URL](assets/option3.png)

  +++

## Escape de comillas dobles en valores de atributo de perfil {#escape}

Cuando envía valores que contienen comillas dobles en un atributo de perfil [!DNL Target], debe especificarlos con doble escape como se muestra a continuación.

```
adobe.target.trackEvent({
    "mbox": "data-collection",
    "params":    {
        "profile.tagLine": "Escape \\\"Double Quotes\\\" like this."
    }
});
```

## Vídeos de formación {#training-videos}

Los siguientes vídeos contienen más información sobre los conceptos mencionados en este artículo.

### Agregar la extensión ![distintivo de tutorial](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/33688?captions=spa)

### ![Insignia](/help/main/assets/tutorial.png) del tutorial de depuración básica de Adobe Target

>[!VIDEO](https://video.tv.adobe.com/v/33706?captions=spa)

### Mbox Trace ![Distintivo del tutorial](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/33707?captions=spa)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-troubleshooting-activities-content-trouble.md}}
