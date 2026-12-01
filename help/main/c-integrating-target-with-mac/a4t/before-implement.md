---
keywords: Recommendations
description: Conozca los requisitos de implementación de Analytics para [!DNL Target] (A4T) y qué debe tener en cuenta antes de implementar esta integración.
title: Antes de implementar A4T con at.js
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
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
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '929'
ht-degree: 8%
---
# Antes de implementar Analytics for Target (A4T) con at.js {#before-implement-a4t}

>[!BEGINSHADEBOX]

**En esta página:** Conozca las versiones de la biblioteca, el paso de aprovisionamiento y los cambios de recopilación de datos que deben revisarse antes de implementar [!DNL Analytics for Target] (A4T) con at.js.

>[!ENDSHADEBOX]

Al habilitar [!DNL Adobe Analytics] como origen de informes para [!DNL Adobe Target] (A4T), se cambian varios aspectos del proceso de recopilación de datos. El examen de las secciones siguientes ayuda a decidir si utilizar la integración y a evaluar su impacto en los procesos de creación de informes.

>[!NOTE]
>
>Esta página solo se aplica a las implementaciones de at.js. Para obtener información sobre la implementación de [!UICONTROL Analytics for Target] (A4T) con [!DNL Adobe Experience Platform Web SDK], consulte el registro de [Adobe Analytics for Target (A4T) en Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html?lang=es){target=_blank}.

## Requisitos de implementación {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

La integración con A4T requiere las siguientes versiones de la biblioteca o versiones más recientes. Las versiones requeridas dependen de si las ofertas de redireccionamiento se utilizan con A4T y las filas siguen el orden de las operaciones.

| Biblioteca | Sin ofertas de redireccionamiento | Con ofertas de redireccionamiento |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] (visitorAPI.js) | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] (at.js) | 0.9.1 | 1.6.2 |
| Adobe Analytics (appMeasurement.js) | 1.7.0 | 2.1 |

Las versiones de at.js 1.8.0 y posteriores, así como at.js 2.x y posteriores, ya no funcionan con versiones de la API de visitante anteriores a la 2.5.0 para pasar parámetros de Adobe Audience Manager (AAM).

>[!NOTE]
>
>Las versiones enumeradas son las **versiones mínimas** de at.js necesarias para implementar A4T. El equipo [!DNL Target] mantiene solamente dos versiones de [!DNL at.js]: la actual y la penúltima. Actualice [!DNL at.js] según sea necesario para ejecutar una versión compatible. Para obtener más información sobre cada versión, consulte [Detalles de la versión de at.js](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=es){target=_blank}.

Las instrucciones de descarga e implementación para las bibliotecas están disponibles en [Implementación de Analytics para Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Para obtener información sobre la implementación de A4T con [!DNL Platform Web SDK], consulte [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=es){target=_blank}.

## Aprovisionamiento {#provisioning}

La integración se habilita en las nuevas actividades cuando [!DNL Analytics] se selecciona como fuente de informes. Las actividades existentes no se ven afectadas después de realizar los cambios de implementación descritos en esta página.

Configurar [!DNL Analytics] como el origen de informes de [!DNL Target] incluye varios pasos de implementación, seguidos de un paso de aprovisionamiento. Es aconsejable leer todo el proceso antes de implementar. Una vez completados los pasos, [!DNL Analytics] se puede usar como origen de informes una vez que la integración esté habilitada para la cuenta.

>[!IMPORTANT]
>
>La cuenta debe aprovisionarse para la integración antes de poder utilizar A4T. Para solicitar el aprovisionamiento, use [Formulario de aprovisionamiento de integraciones de Marketing Cloud](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}. El proceso de aprovisionamiento puede tardar hasta cinco días hábiles.

### Audiencias compartidas {#shared-audiences}

El formulario de aprovisionamiento incluye la opción **[!UICONTROL Audiencias compartidas]** en &quot;[!UICONTROL Para qué capacidades solicita el aprovisionamiento]?&quot;. Tenga en cuenta la siguiente información antes de rellenar el formulario.

![Formulario de solicitud](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

Al solicitar **[!UICONTROL audiencias compartidas]**, [!UICONTROL Target] y [!UICONTROL Adobe Audience Manager] (AAM) pueden compartir información, en este caso audiencias.

>[!IMPORTANT]
>
>Esta integración entre [!UICONTROL Target] y AAM conlleva costos adicionales. Se factura cada llamada de [!UICONTROL Target] en AAM.

## Cambios en la recopilación de datos {#data-collection-changes}

En las secciones siguientes se describe cómo afecta la integración a la identificación del visitante, la latencia de los datos de [!DNL Analytics] y el ID suplementario en el que se basa A4T.

### servicio de ID de visitante {#visitor-id-service}

El [!DNL Visitor ID service] crea un(a) [!DNL Visitor ID] compartido(a) en el(la) [!DNL Adobe Experience Cloud]. No reemplaza el id de mboxPC [!DNL Target] ni el UUID [!DNL Audience Manager], pero sí la forma en que [!DNL Analytics] identifica a los nuevos visitantes. Cuando el servicio se configura correctamente, los visitantes que regresan [!DNL Analytics] también se identifican con su ID [!DNL Analytics] anterior. Además, el mboxPCid [!DNL Target] permanece intacto, por lo que no se pierden datos del perfil del visitante [!DNL Target] al actualizar a [!DNL Visitor ID service].

[!DNL Visitor ID service] debe ejecutarse antes del código de página [!DNL Analytics] y [!DNL Target]. Asegúrese de que `VisitorAPI.js` aparece encima de las etiquetas del resto de las soluciones de [!DNL Experience Cloud].

### Latencia {#section_9489BE6FD21641A4844E591711E3F813}

Una vez habilitada la integración, la latencia de [!DNL Analytics] aumenta en 5-10 minutos más. El aumento permite almacenar los datos de [!DNL Analytics] y [!DNL Target] en la misma visita, lo que permite desglosar las actividades por página y sección de sitio.

El aumento se refleja en todos los servicios y herramientas de [!DNL Analytics], incluido el flujo en vivo y los informes en tiempo real, y se aplica a los siguientes escenarios:

* Para el flujo en directo, los informes en tiempo real, las solicitudes de API y los datos actuales para las variables de tráfico, solo se retrasan las visitas con un ID de datos suplementario.
* Para los datos actuales en las métricas de conversión, los datos finalizados y las fuentes de datos, todas las visitas se retrasan de 5 a 7 minutos más.

El aumento de la latencia se inicia después de que se implemente el servicio de ID de visitante [!DNL Experience Cloud], aunque la integración no se haya implementado completamente.

### ID suplementario. {#section_2C1F745A2B7D41FE9E30915539226E3A}

Para que A4T funcione correctamente, cada [!DNL Target] llamada que utilice una actividad de A4T para enviar contenido o registrar la métrica de objetivo debe tener una visita de [!DNL Analytics] correspondiente que comparta el ID suplementario.

Las visitas que contienen datos de [!DNL Analytics] y [!DNL Target] llevan un ID de datos suplementario. Este identificador está visible en [Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html?lang=es) como parámetro `sdid`, por ejemplo `sdid=2F3C18E511F618CC-45F83E994AEE93A0`. El ID se genera siempre que se cumplen los siguientes criterios:

* Se ha implementado el servicio de ID de visitante.

Cuando [solucione problemas](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md), confirme que el ID suplementario esté presente en [!DNL Analytics] visitas.

## Registro de Analytics en el cliente {#client-side}

Cuando at.js, [!DNL Experience Cloud Visitor ID Service] y appMeasurement.js están en la página, [!DNL Analytics] y [!DNL Target] unen correctamente los eventos en el backend para fines de informes y análisis, siempre y cuando se incluya el ID suplementario correcto desde la página. No se necesitan operaciones adicionales para que A4T funcione correctamente.

En algunos casos, es posible que desee tener más control sobre cuándo y cómo se envían los datos de análisis relacionados con [!DNL Target] a [!DNL Analytics]. Por ejemplo, se puede usar una herramienta de análisis interna con fines internos, mientras que los datos también se deben enviar a [!DNL Analytics] a través de esa herramienta para que otros miembros de la organización puedan seguir usando [!DNL Analytics] como fuente de informes visual. Para obtener más información, consulte el paso que hace referencia a at.js en todas las páginas del sitio en [Pasos de implementación para at.js](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277) en *Implementación de Analytics para Target*.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}
