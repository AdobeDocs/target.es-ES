---
keywords: espacios de trabajo;administrar propiedad;permisos;configuración de producto;perfil de producto;roles;proyecto;observador;editor;aprobador;publicador
description: Obtenga información sobre cómo crear espacios de trabajo (perfiles de producto) independientes y, a continuación, asignar a los usuarios diferentes funciones y permisos para páginas, propiedades o sitios web individuales.
title: Permisos de usuario de Enterprise
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 838abe87-dba7-4274-97b4-31a7905846dc
TQID: https://experienceleague.adobe.com/-BGfedOu33CmhLMoKT543SebVtnp-H3DiWhmwO9OkCw
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: e22d67ea-317b-44f8-abd1-52e07f636ca8
    internal-label: Reporting
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '2994'
ht-degree: 21%
---
# Permisos de usuario de Enterprise {#enterprise-permissions}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cómo funcionan los permisos de usuario de Enterprise en [!DNL Target Premium]: los términos, el modelo de permisos, escenarios de ejemplo, advertencias y respuestas a preguntas comunes.

>[!ENDSHADEBOX]

>[!NOTE]
>
>La funcionalidad **[!UICONTROL Propiedades y Permisos]** está disponible como parte de la solución [!DNL Target] Premium. No están disponibles en [!DNL Target] Estándar sin una licencia de [!DNL Target] Premium.
>
>La implementación de [!DNL Target] puede utilizar cualquier versión de at.js o [!DNL Adobe Experience Platform Web SDK].

Los permisos de usuario de Enterprise son un medio para administrar formalmente el acceso de usuarios de nivel Enterprise a [!DNL Adobe Target]. Agregue usuarios a [!DNL Target], asigne permisos según sus funciones y cree espacios de trabajo para equipos en función de diferentes departamentos, ubicaciones globales, canales y otras agrupaciones lógicas. A los usuarios se les pueden asignar las funciones de **[!UICONTROL Observador]**, **[!UICONTROL Editor]**, **[!UICONTROL Aprobador]** o **[!UICONTROL Publicador]**.

{{permissions-update}}

[!DNL Target Premium] clientes siguen las instrucciones de este artículo y de [Configurar permisos de empresa](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md). Para saber qué licencia se aplica a la organización, consulte [Administrar usuarios](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

>[!IMPORTANT]
>
>Lea la sección [Advertencias](#caveats) antes de continuar con los permisos de empresa.

## Términos y definiciones {#terms}

En todo este artículo se usan los siguientes términos, que pueden ser nuevos para los usuarios que desean usar la funcionalidad Propiedades y Permisos en [!DNL Target] Premium.

| Término | Definición |
|---|---|
| Propiedad | Las propiedades son similares a las propiedades de [!DNL Adobe Experience Platform], ya que utilizan un único fragmento de código para diferenciarlas. Una propiedad web es una biblioteca de reglas y un código incrustado, y puede ser cualquier agrupación de uno o más dominios y subdominios.<br><br>Las propiedades se habilitan agregando un par nombre/valor específico como parámetro con cualquier llamada (llamada de Target, llamada de API, etc.) a [!DNL Target]. Las propiedades pertenecen a canales específicos (web, móvil, correo electrónico o API/otros). |
| Espacio de trabajo (perfil de producto) | Un espacio de trabajo permite que una organización asigne un conjunto de usuarios específico a un conjunto de propiedades concretas. En muchos aspectos, un espacio de trabajo es parecido a un grupo de informes en [!DNL Adobe Analytics]. Los espacios de trabajo se conocen como **[!UICONTROL Perfiles de producto]** en [!DNL Adobe Admin Console for Enterprise].<br><br>Los usuarios pueden formar parte de varios espacios de trabajo e incluso pueden tener diferentes roles en cada uno de ellos. Los usuarios pueden tener diferentes vistas de [!DNL Adobe Target] si se mueven entre espacios de trabajo, de manera similar a como los usuarios de [!DNL Analytics] tienen diferentes vistas de [!DNL Analytics] si se mueven entre grupos de informes. Los espacios de trabajo pueden incluir audiencias, ofertas de código y actividades completamente diferentes.<br><br>Todas las audiencias y actividades creadas antes de la migración al nuevo modelo de permisos de Enterprise se agrupan en la &quot;Workspace predeterminada&quot;. Todas las actividades creadas a través de [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] y [!DNL Adobe Target Classic] también forman parte de la &quot;Workspace predeterminada&quot;. |
| Workspace predeterminado | Todos los espacios de trabajo existentes (perfiles de producto) dentro de [!DNL Admin Console] se combinan en uno solo denominado &quot;Workspace predeterminado&quot; durante la migración de una organización al nuevo modelo de permisos de Enterprise. Todos los roles de usuario y el acceso a todas las funcionalidades de [!DNL Target] siguen siendo los mismos que antes de la migración. |
| Grupos de usuarios | Se pueden crear grupos de usuarios, como desarrolladores, analistas, especialistas en marketing y ejecutivos, y luego se pueden asignar privilegios en varios productos y espacios de trabajo de Adobe. Asignar a un nuevo miembro del equipo todos los privilegios adecuados en diferentes productos de Adobe puede ser tan fácil como agregar al miembro del equipo a un grupo de usuarios específico. |
| Funciones y permisos | Las funciones y los permisos determinan los niveles de acceso que tienen los usuarios para crear y administrar actividades en la implementación de [!DNL Target]. Las funciones se describen en la tabla siguiente. |
| Canal | El canal se refiere al tipo de contenido desde donde se entregan las actividades de [!DNL Target]: páginas web, aplicaciones móviles, mensajes de correo electrónico, etc. Se crea una actividad en el espacio de trabajo seleccionado actualmente y el primer cuadro de diálogo ofrece opciones de selección de canales para elegir el canal deseado para la actividad: web, aplicación móvil, correo electrónico o API/otro. |

>[!IMPORTANT]
>
>No elimine el espacio de trabajo predeterminado.

En [!DNL Target], los roles incluyen lo siguiente:

| Función | Descripción |
|---|---|
| **[!UICONTROL Aprobador]** | Puede crear, editar y activar o detener actividades. |
| **[!UICONTROL Editor]** | puede crear y editar actividades antes de que estén activas, pero no puede aprobar el lanzamiento de una actividad. |
| **[!UICONTROL Observador]** | Puede ver actividades, pero no puede crearlas o editarlas. |
| **[!UICONTROL Editor]** | Similar a la función **[!UICONTROL Observer]** (puede ver actividades, pero no puede crearlas o editarlas). Sin embargo, el rol **[!UICONTROL Publicador]** tiene el permiso adicional de activar actividades. |

## Resumen de permisos {#permissions-overview}

La siguiente información explica cómo se aplicaban los permisos anteriormente en [!DNL Target] y cómo se aplican con la funcionalidad **[!UICONTROL Propiedades]** y **[!UICONTROL Permisos]**.

El modelo [!DNL Target] **[!UICONTROL Permisos]** tiene las siguientes funciones de permiso: Observador, Editor y Aprobador. La función de observador no se muestra en las ilustraciones de este artículo.

![permisos_1 imagen](assets/permissions_1.png)

Cada función tiene diferentes niveles de permisos, tal como se describe en [Términos y definiciones](#terms).

### Anteriormente {#permissions-previous}

La función de cada usuario se aplicó a cada página, propiedad o sitio de la cuenta que incluye [!DNL Target] etiquetas, como se muestra a continuación:

![imagen permissions_2](assets/permissions_2.png)

### Ahora {#permissions-now}

La nueva funcionalidad **[!UICONTROL Permisos]** permite crear diferentes proyectos (llamados &quot;perfiles de producto&quot; en [!DNL Adobe Admin Console for Enterprise]). Los proyectos permiten asignar a un único usuario diferentes permisos que dictan los derechos de acceso de ese usuario para cada proyecto. Estos proyectos independientes pueden compararse con el modo en el que funcionan los grupos de informes en [!DNL Adobe Analytics]. Cada proyecto tiene usuarios específicos con funciones específicas que se aplican a un conjunto de propiedades. El resultado es que los clientes pueden restringir el acceso de visualización, edición y aprobación de sus usuarios en función de la región, el entorno (dev/stage/prod), el canal u otros criterios personalizados, como se muestra a continuación:

![imagen de permisos](assets/permissions.png)

Por ejemplo, un usuario determinado puede tener el acceso de aprobación en los sitios web de América, pero solo el acceso de visualización en la aplicación móvil europea. Ese mismo usuario puede no tener acceso ni siquiera a la visualización de las actividades ofrecidas en propiedades web y móviles en la región Asia-Pacífico.

El nuevo modelo [!DNL Target] **[!UICONTROL Permisos]** tiene las mismas funciones de permiso (Observador, Editor y Aprobador). Sin embargo, las funciones de permiso de un usuario se pueden asignar por separado para páginas, propiedades o sitios individuales, como se muestra a continuación:

![imagen permissions_3](assets/permissions_3.png)

En este ejemplo, Jan tiene permisos de aprobador en la página principal y el sitio de EE. UU. y permisos de observador en el sitio de Francia.

Además, Jan no puede ver páginas, propiedades ni sitios en [!DNL Target] para los que no tiene permiso, como se muestra a continuación:

![imagen permissions_4](assets/permissions_4.png)

En este ejemplo, Jan no ve las páginas de producto, el sitio de Rusia ni el sitio de ofertas de empleo.

## Casos de uso {#use-cases}

Los siguientes casos de uso pueden resultar útiles para comprender de qué manera las propiedades, los proyectos, las funciones y los permisos pueden ayudar a lograr los objetivos de marketing con [!DNL Target]:

### Organización multinacional

Una organización multinacional puede tener un espacio de trabajo para sus páginas web, propiedades o sitios europeos y otro para sus páginas web, propiedades o sitios estadounidenses. Después de una reorganización, con los personajes de las ilustraciones anteriores, los espacios de trabajo y los permisos pueden configurarse de forma similar a la siguiente:

* **Jan:** Jan es la jefa de optimización del Centro de excelencia para las páginas web, las propiedades y los sitios estadounidenses de su organización. Es muy probable que tenga derechos de administración del sistema en [!DNL Adobe Experience Cloud].

  Con su función, tiene permisos de aprobación en la página principal y el sitio de EE. UU. Con el permiso de Aprobador, puede crear, editar y activar o detener actividades.

  Jan también consulta con el equipo de optimización en Francia y, por lo tanto, tiene permisos de observación para el sitio de Francia, que le proporcionan acceso de solo lectura a las actividades. Jan puede ver actividades, pero no puede crearlas o editarlas.

  Como no tiene ninguna función que le exija ver las páginas de productos, el sitio de Rusia ni el sitio de ofertas de empleo, no ve las actividades relacionadas con estos sitios.

* **Ernie:** Ernie trabaja como administrador de marketing en la organización que se encarga del marketing de EE. UU.

  Como Ernie lleva poco tiempo en la organización y no tiene experiencia con [!DNL Target], tiene permisos de edición en la página principal y el sitio de EE. UU. y en las páginas de productos. Con permisos de editor, Ernie puede crear y editar actividades antes de que estén activas. No puede aprobar el lanzamiento de una actividad. Alguien con permiso de aprobación, como Jan, debe aprobar la actividad para que se pueda producir.

  Como no tiene ninguna función que le exija ver el sitio de Rusia, el sitio de Francia ni el sitio de ofertas de empleo, no ve las actividades relacionadas con estos sitios.

* **Diana:** Diana trabaja como analista en la organización y se le han concedido permisos de observación en la página principal y el sitio de EE. UU., las páginas de productos, el sitio de Rusia y el sitio de Francia. Con estos permisos tiene acceso de solo lectura a las actividades. Diana puede ver actividades, pero no puede crearlas o editarlas.

  Como Diana no tiene ninguna función que requiera ver el Sitio de ofertas de empleo, no puede ver las actividades de ese sitio.

### Organización de varias marcas

Una organización de varias marcas puede tener un espacio de trabajo independiente para las páginas web, las propiedades o los sitios de cada marca. Después de una reorganización, utilizando los personajes de las ilustraciones anteriores, los proyectos y permisos pueden configurarse de forma similar a la siguiente:

* **Jan:** Jan es la jefa de optimización del Centro de excelencia de una organización de atención médica que trabaja en los espacios de productos para hospitales y consumidores. Es muy probable que tenga derechos de administración del sistema en [!DNL Adobe Experience Cloud].

  Con su función, tiene permisos de aprobación en el sitio del hospital. Con el permiso de Aprobador, puede crear, editar y activar o detener actividades.

  Jan también consulta con el equipo de optimización en el espacio de productos para consumidores y, por lo tanto, tiene permisos de observación para ese sitio, que le proporcionan acceso de solo lectura a las actividades. Jan puede ver actividades, pero no puede crearlas o editarlas.

* **Ernie:** Ernie trabaja como administrador de marketing en la organización que se encarga del marketing en el ámbito de productos para consumidores.

  Como Ernie lleva poco tiempo en la organización y no tiene experiencia con [!DNL Target], tiene permiso de edición en el sitio para consumidores. Con permisos de editor, Ernie puede crear y editar actividades antes de que estén activas. No puede aprobar el lanzamiento de una actividad. Alguien con permisos de aprobación para el sitio del consumidor, pero no Jan en este escenario, debe aprobar la actividad para que se pueda poner en producción.

  Como no tiene ninguna función que le exija ver el sitio del hospital, no ve las actividades relacionadas con estos sitios.

* **Diana:** Diana trabaja como analista en la organización y se le han concedido permisos de observación en el sitio del hospital y el sitio para consumidores. Con estos permisos tiene acceso de solo lectura a las actividades. Diana puede ver actividades, pero no puede crearlas o editarlas.

## [!DNL Target] puntos de contacto de interfaz de usuario para propiedades y permisos {#touch-points}

La nueva funcionalidad Permisos puede verse en varios lugares de la interfaz de usuario de [!DNL Target]:

* **Lista desplegable Espacio de trabajo (Perfil de producto):** la lista desplegable Espacio de trabajo se muestra en la parte superior de las páginas **[!UICONTROL Actividades]**, **[!UICONTROL Audiencias]** y **[!UICONTROL Ofertas]**. Select el espacio de trabajo deseado para filtrar la lista y mostrar solo los elementos de dicho espacio de trabajo.
* **Creación de actividad:** Se crea una actividad en el área de trabajo seleccionada actualmente. El primer cuadro de diálogo ofrece opciones de selección de canales para elegir el canal deseado para la actividad: web, aplicación móvil, correo electrónico o API/otro.
* **Creación de audiencias:** Se crea una audiencia en el área de trabajo seleccionada actualmente.
* **Lista de audiencias:** Las audiencias se pueden mover entre espacios de trabajo mediante la opción **[!UICONTROL Más acciones]** > [!DNL Move] en la página **[!UICONTROL Audiencias]**.
* **Creación de oferta:** Se crea una oferta en el área de trabajo seleccionada actualmente.
* **Página Propiedades (Administración > Propiedades):** Utilice el cuadro **[!UICONTROL Buscar]** para buscar en la lista **[!UICONTROL Propiedad]**.

## Advertencias {#caveats}

Tenga en cuenta lo siguiente al utilizar o configurar propiedades y permisos en [!DNL Target] Premium.

**Espacios de trabajo**

* **Importante:** No elimine espacios de trabajo con actividades. Si se elimina un espacio de trabajo con actividades, trabaje con ClientCare para recuperar esas actividades.
* Los usuarios no pueden mover recursos de un espacio de trabajo (perfil de producto) a otro. Sin embargo, sí se permite la copia.
* Al utilizar la vista Todos mis espacios de trabajo:

  * Las actividades, audiencias y ofertas son visibles para todos los espacios de trabajo a los que el usuario tiene las funciones y los permisos adecuados para acceder.
  * Al seleccionar la vista **[!UICONTROL Todos mis espacios de trabajo]**, se agrega una columna a las páginas Actividades, Audiencias y Ofertas. Esta columna muestra el espacio de trabajo del elemento y los permisos de usuario asociados a dicho elemento (Observador, Editor o Aprobador).
  * Al crear una actividad, audiencia u oferta en la vista Todos mis espacios de trabajo, se debe seleccionar el espacio de trabajo donde se va a crear el elemento. Solo se pueden seleccionar espacios de trabajo para los que el usuario tenga el permiso de Editor o Aprobador.
  * Al copiar una actividad, audiencia u oferta en la vista Todos mis espacios de trabajo, se debe seleccionar el espacio de trabajo donde se copiará el elemento. Solo se pueden seleccionar espacios de trabajo para los que el usuario tenga el permiso de Editor o Aprobador.

**Configuración de administración**

* Cualquier configuración en las siguientes páginas de **[!UICONTROL Administración]** puede ser controlada por cualquier **[!UICONTROL Aprobador]** en cualquier espacio de trabajo: **[!UICONTROL Compositor de experiencias visuales]**, **[!UICONTROL Informes]**, **[!UICONTROL Configuración de Scene7]**, **[!UICONTROL Implementación]**, **[!UICONTROL Propiedades]**, **[!UICONTROL Hosts]**, **[!UICONTROL Entornos]**, **[!UICONTROL Tokens de respuesta]** y **[!UICONTROL Usuarios]**.

**Recursos en el modelo de permisos de Enterprise**

* Las actividades, audiencias y ofertas de código creadas en [!DNL Target Standard] o [!DNL Target Premium] están disponibles para su uso una vez que el cliente haya habilitado los permisos. Los clientes deben tener derecho a [!DNL Target Premium].
* Las propiedades se pueden añadir a las actividades existentes en la Workspace predeterminada. Sin embargo, este enfoque está sujeto a cambios.
* Los permisos solo pueden restringir los nuevos recursos (como actividades, ofertas de código y audiencias) creados en [!DNL Target Premium] después de habilitar los permisos de Enterprise.
* Los recursos externos solo están disponibles para los usuarios en el espacio de trabajo predeterminado. La función de un usuario en la Workspace predeterminada se aplica globalmente (a todas las [!DNL Target] solicitudes y todos los [!DNL Target] recursos).

**Recursos fuera del modelo de permisos de Enterprise**

* Ofertas de imágenes. Assets almacenado bajo `https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library` no se puede controlar actualmente mediante el modelo de permisos de Enterprise.
* Todos los recursos de Recommendations, incluidos la Biblioteca de criterios, Biblioteca de diseños, Catálogo y Configuración de Recommendations.
* Los recursos existentes (como actividades, ofertas de código y audiencias) creados en [!DNL Target Premium] antes de habilitar los permisos de Enterprise se pueden copiar, pero no se pueden mover a otros espacios de trabajo.
* Las actividades, audiencias, ofertas de código, ofertas de imágenes o cualquier otro recurso creado con las siguientes soluciones o métodos no se pueden controlar mediante el modelo de permisos de Enterprise, pero forman parte de la Workspace predeterminada: [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] y los recursos creados mediante API. Los recursos creados mediante API incluyen actividades, audiencias, ofertas de código y ofertas de imagen.
* La funcionalidad Permisos de usuario de Enterprise no se admite en las llamadas a la API de Adobe Developer.

**Rastreo de clics y redirecciones**

* Las redirecciones `clickTracking` y funcionan cuando el vínculo de destino o la página de destino son parte de una propiedad incluida en la actividad. Además, es posible que `clickTracking` no funcione al usar la función `targetPageParams()`. Se recomienda la función `targetPageParamsAll()`.
* [!DNL Target] requiere actualmente un token `at_property` en cualquier página donde se realice un seguimiento. Si el token (1) no está presente, (2) no se detecta a la hora de configurar la actividad (en el VEC) o (3) no se pasa a la llamada `clickTracking` [!DNL Target] a través de la función `targetPageParamsAll()`, la métrica no se incrementa y aparece como &quot;0&quot;.
* Lo mismo se aplica a las actividades que utilizan redirecciones. La página de destino debe tener un token `at_property` y se debe reconocer cuando se configura en el VEC.
* En una versión futura, [!DNL Target] funcionará en páginas donde no haya presente ningún token `at_property` o donde exista un token `at_property` diferente.

**Problema conocido**

* Si visualiza las audiencias desde la página **[!UICONTROL Audiencias]**, la página carga más lentamente de lo esperado. La interacción con la barra de búsqueda de cualquier manera hace que las audiencias se muestren más rápido. Este problema se conoce y se solucionará en una actualización próxima. No afecta a la selección de audiencias durante el flujo de trabajo de creación de actividades.

## Preguntas más frecuentes {#faqs}

+++ ¿Qué sucede si un usuario tiene varios roles y permisos? {#multiple-roles}

Si un usuario tiene varios roles y permisos, se aplica el rol con el permiso superior. Por ejemplo, si un usuario tiene los roles **[!UICONTROL Observador]** y **[!UICONTROL Aprobador]**, se aplica el rol **[!UICONTROL Aprobador]**.

+++

+++ ¿Puedo trasladar una actividad de un espacio de trabajo a otro?

Las actividades no se pueden mover de un espacio de trabajo a otro. Sin embargo, una actividad se puede copiar en cualquier espacio de trabajo, pero los datos de los informes no se transfieren. Para obtener más información, vea [Copiar o editar una actividad al usar espacios de trabajo](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6).

Las actividades creadas antes de la migración se siguen ejecutando del mismo modo en el espacio de trabajo predeterminado, a menos que se editen y se les asignen propiedades. Las actividades de un espacio de trabajo específico respetan la propiedad asignada a dicho espacio de trabajo y, por lo tanto, el comportamiento podría no ser el mismo que antes de la migración.

+++

+++ ¿Puedo trasladar una audiencia de un espacio de trabajo a otro? {#move-audience}

Sí, las audiencias se pueden mover entre espacios de trabajo mediante la opción **[!UICONTROL Más acciones]** en la página **[!UICONTROL Audiencias]**.

1. Haga clic en el botón **[!UICONTROL Más acciones]** (los tres puntos suspensivos) y, a continuación, haga clic en **[!UICONTROL Mover]**.

   ![Más acciones > Mover](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. Select el espacio de trabajo deseado de la lista desplegable **[!UICONTROL Workspace]** y, a continuación, haz clic en **[!UICONTROL Mover]**.

   ![Select desea que la audiencia se mueva a un nuevo espacio de trabajo](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>El usuario debe tener los derechos adecuados para editar una audiencia. Además, la audiencia no debe utilizarse en otras actividades. Si la audiencia se utiliza en otras actividades y debe moverse a otro espacio de trabajo, elimínela de las demás actividades en las que se utilice.

+++

+++ ¿Por qué aparece un mensaje de error que indica que no hay ninguna propiedad asociada con esta actividad, aunque haya una propiedad asignada?

Si [!DNL Target] se implementó con etiquetas en [!DNL Adobe Experience Platform] y un mensaje de error indica que no hay ninguna propiedad asociada con la actividad, pase el parámetro `at_property` con la función `targetPageParams`.

+++

+++ ¿Se registran conversiones de rastreo de clics si una página redirigida y la dirección URL de actividad pertenecen a propiedades diferentes?

El rastreo de clics no se registra en páginas donde la página y la dirección URL de la actividad pertenecen a propiedades diferentes.

Imagine la siguiente situación:

* Página1 pertenece a Propiedad1.
* Página2 pertenece a Propiedad2.
* En la actividad, Página1 redirige a Página2, que contiene los rastreos de clics.

Cuando un visitante abre Página1 en un explorador, se redirige al visitante a Página2. Debido a que Página2 no cumple los requisitos para entregar la actividad, su llamada a [!DNL Target] no contiene rastreos de clics en su respuesta.

Si la página de redirección y la dirección URL de la actividad pertenecen a la misma propiedad, los rastreos de clics funcionan según lo esperado. Para obtener más información, consulte [Rastreo de clics](/help/main/c-activities/r-success-metrics/click-tracking.md).

+++

## Vídeos de formación {#training-videos}

Los siguientes vídeos contienen más información sobre los conceptos mencionados en este artículo.

+++ Vídeo de formación sobre permisos de Enterprise

Objetivos de aprendizaje:

* Los tres niveles de rol que pueden mantener los usuarios de [!DNL Adobe Target]
* Los conceptos de Propiedades y Espacios de trabajo, y cómo funcionan estos límites y agrupaciones para permitir el control sobre los niveles de acceso de los usuarios
* Diferentes ejemplos de propiedades que debe tener en cuenta una organización

>[!VIDEO](https://video.tv.adobe.com/v/3421736?captions=spa)

+++

+++ Horario de oficina: espacios de trabajo de Target Premium

Este vídeo es una grabación de “Horario de oficina”, una iniciativa dirigida por el equipo de atención al cliente de Adobe. Abarca los siguientes temas:

* Creación de un espacio de trabajo (perfil de producto)
* Creación de propiedades
* Adición de usuarios
* Actualización de la implementación

La interfaz de usuario del menú [!DNL Target] **[!UICONTROL Administración]** (anteriormente **[!UICONTROL Configuración]**) se ha rediseñado para proporcionar un rendimiento mejorado, reducir el tiempo de mantenimiento necesario al lanzar nuevas características y mejorar la experiencia del usuario en todo el producto. La información que aparece en el siguiente vídeo es correcta, pero las opciones pueden estar en ubicaciones ligeramente diferentes.

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}
