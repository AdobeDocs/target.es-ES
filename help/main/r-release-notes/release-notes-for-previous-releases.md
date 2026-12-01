---
keywords: Notas de la versión;notas de la versión preliminar;mejoras futuras;correcciones futuras;funciones futuras;próxima versión
description: Vea una lista de funciones, mejoras y correcciones incluidas en versiones anteriores de Adobe Target.
title: ¿Qué funciones se incluyen en versiones anteriores?
feature: Release Notes
exl-id: e4d261a1-d3aa-46ea-b1ce-efa76a90dc71
TQID: 'https://experienceleague.adobe.com/cjheajZKokzwCNspfQckh6PHh5ecetdj7vZrrq9IqXw'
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
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '6542'
ht-degree: 4%
---
# Notas de la versión para versiones anteriores

Notas de la versión para versiones anteriores de [!DNL Adobe Target], incluidas las notas de la versión para [!DNL Target Standard/Premium], la plataforma [!DNL Target] y las bibliotecas Javascript de [!DNL Target] (at.js).

Las notas de la versión se enumeran en orden descendente por mes y año de publicación.

[!BADGE Nuevo]{type=Positive} marca una nueva funcionalidad o una mejora. Los números de problema, como TGT-12345, son para uso interno de [!DNL Adobe].

>[!NOTE]
>
>Consulte [Notas de la versión de Target (actual)](/help/main/r-release-notes/release-notes.md) para obtener información sobre las versiones de Target del mes actual (plataforma y Target Standard/Premium).

## Notas de la versión - 2026

## [!DNL Target Standard/Premium] 26.9.8 (30 de septiembre de 2026)

### Funciones

<table>
<thead>
<tr>
<th>[!BADGE Nuevo]{type=Positivo} <strong>Calculadora de tamaño de muestra</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La calculadora de tamaño de muestra le ayuda a planificar los experimentos antes del lanzamiento mediante la estimación del tráfico necesario, la duración de la prueba, el número de experiencias o el efecto mínimo que puede detectar de forma fiable. Disponible en el menú Actividades, utiliza las entradas para ayudarle a determinar los recursos y el tiempo de ejecución necesarios para la prueba.</p>
<p>La función Calculadora de tamaño de muestra está disponible actualmente como función beta.</p>
<p>Para obtener más información, consulte la <a href="../c-activities/sample-size-calculator.md">documentación detallada</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>[!BADGE Nuevo]{type=Positivo} <strong>Información de IA</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Perspectivas de IA proporciona aprendizajes sobre experimentos generados por IA y oportunidades de optimización para actividades de prueba A/B con asignación de tráfico manual. Una vez que un experimento alcanza la relevancia estadística, las perspectivas resaltan atributos de la experiencia ganadora que probablemente hayan contribuido a su rendimiento. Entre las oportunidades sugeridas se incluyen nuevas ideas de experiencias, hipótesis y directrices de implementación para ayudar a mejorar las tasas de conversión.</p>
<p>Actualmente, la función de perspectivas de IA está disponible como función beta.</p>
<p>Para obtener más información, consulte la <a href="../c-activities/ai-insights.md">documentación detallada</a>.</p>
</td>
</tr>
</tbody>
</table>

### Mejoras

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Administración] | **No se pueden conceder permisos de IA a los usuarios**<br> Los usuarios con acceso de Administrador de productos y Administrador de sistemas no pudieron conceder permisos de IA a otros usuarios. Al intentar habilitar el permiso de IA, se produjo un error de `Unauthorized`, incluso cuando la IA estaba habilitada para la organización. | TGT-56261 |

## [!DNL Target Standard/Premium] 26.9.7 (28 de septiembre de 2026)


| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Recommendations] | **Error de &quot;entrada de usuario no válida&quot; en el Compositor de experiencias visuales**<br> Al editar una actividad de Recommendations en el Compositor de experiencias visuales, apareció un error de &quot;entrada de usuario no válida&quot; al intentar guardar y cerrar la actividad. |  |


## [!DNL Target Standard/Premium] 26.9.6 (24 de septiembre de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Bucle de redirección sin fin al acceder a una página autenticada por SSO a través del Compositor de experiencias visuales**<br> Cuando la dirección URL de una página cargada en el Compositor de experiencias visuales atravesó un flujo de redirección de inicio de sesión/SSO, el Compositor de experiencias visuales entró en un bucle de redirección sin fin y nunca llegó a la página deseada. | TGT-56233 |

## [!DNL Target Standard/Premium] 26.9.5 (21 de septiembre de 2026)

### Función

<table>
<thead>
<tr>
<th>[!BADGE Nuevo]{type=Positivo} <strong>Ocultamiento previo del contenido</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La preocultación de contenido ayuda a reducir el parpadeo de la página al ocultar solo las secciones que la personalización de Adobe Target está a punto de cambiar, lo que proporciona una experiencia más fluida mientras se carga el contenido. Este método evita ocultar la página completa y ayuda a minimizar los esfuerzos de implementación cuando se inician nuevas actividades.</p>
<p>Esta capacidad, que se lanzó anteriormente con disponibilidad limitada, ya está disponible en todos los entornos (disponibilidad general).</p>
<p>Para obtener más información, consulte la <a href="../administrating-target/content-pre-hiding.md">documentación detallada</a>.</p>
</td>
</tr>
</tbody>
</table>

### Mejoras

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Analytics for Target] | El vínculo del informe **A4T no se generó en la interfaz de usuario [!DNL Target]**<br> Para las actividades [!DNL A4T], el vínculo del informe no se generó en la sección **[!UICONTROL Informes]**, aunque los datos del informe subyacente eran visibles tanto en la interfaz de usuario de [!DNL Target] como en la interfaz de usuario de [!DNL Adobe Analytics]. | TGT-56247 |

## [!DNL Target Standard/Premium] 26.9.4 (17 de septiembre de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Compositor de experiencias visuales] (VEC) | No se puede obtener acceso al control **[!UICONTROL Insertar antes] para [!DNL Experience Fragments] en el elemento de página superior**<br> En el Compositor de experiencias visuales, al seleccionar el elemento superior de una página, se desplazó la página hacia arriba, lo que hizo que el control **[!UICONTROL Insertar antes]** se representara por encima de la ventanilla visible donde no se pudo seleccionar. | TGT-55829 |

## [!DNL Target Standard/Premium] 26.9.3 (16 de septiembre de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Creación de informes] | **Faltan valores de [!UICONTROL Alza] y [!UICONTROL Confianza] en algunos informes de [!DNL A4T Auto-Target]**<br> Para actividades de [!DNL A4T Auto-Target] que usan el objetivo de optimización **[!UICONTROL Maximizar tasa de conversión de visitas]**, la métrica predeterminada de informe **[!UICONTROL Mi métrica principal]** no se resolvió correctamente, lo que dejó en blanco **[!UICONTROL Alza]** y **[!UICONTROL Confianza]**. | TGT-56137 |
| [!UICONTROL Analytics for Target] | El campo **[!UICONTROL Informe de Source] ahora es de solo lectura para actividades activas sin acceso de [!DNL Analytics]**<br> Anteriormente, cuando el propietario de una actividad activa no tenía acceso a [!DNL Adobe Analytics], el campo **[!UICONTROL Informe de Source]** y su campo relacionado permanecían editables. | TGT-56089 |

## [!DNL Target Standard/Premium] 26.9.2 (8 de septiembre de 2026)


| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Recommendations] | La interfaz de usuario **[!DNL New]codifica incorrectamente las direcciones URL de las fuentes**<br> Al crear una fuente de Recommendations a partir de una dirección URL en la nueva interfaz [!DNL Target], la dirección URL de la fuente se codificó incorrectamente, lo que provocó que se produjera un error desconocido al crear la fuente. | TGT-56084 |
| [!UICONTROL Creación de informes] | El informe **Segmentos automatizados no muestra de manera consistente los valores de atributo**<br> El informe Segmentos automatizados no muestra de manera consistente los valores de atributo y los rangos para las actividades [!DNL Automated Personalization] y [!DNL Auto-Target]. Algunos segmentos automatizados mostraban únicamente el nombre del atributo en lugar del valor o rango asociado. | TGT-55855 |

## [!DNL Target Standard/Premium] 26.9.1 (1 de septiembre de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Público] | **No se puede guardar una actividad con una audiencia solo de actividad**<br> Cuando una actividad A/B usa una regla de audiencia solo de actividad (con ámbito local) y una modificación de código personalizado, al copiarla y guardarla se produce el error &quot;ID de audiencia no válidos&quot;. | TGT-55785 |

<table>
<thead>
<tr>
<th>Servidor MCP de [!BADGE New]{type=Positive} <strong>[!DNL Adobe Target]: herramientas de Recommendations (Beta público)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>El servidor MCP de [!DNL Adobe Target] ahora expone las herramientas de Recommendations, lo que le permite enumerar, inspeccionar, crear y actualizar criterios, colecciones, diseños, promociones y exclusiones, así como buscar en el catálogo de productos directamente desde su asistente de IA.</p>
<p>Esta capacidad requiere un inquilino habilitado para Recommendations con <strong>Target Premium</strong>; no está disponible en cuentas que no sean Premium.</p>
<p>Para obtener más información, vea <a href="../c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md">Referencia de herramientas del servidor MCP</a>.</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.8.5 (18 de agosto de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Recommendations | **Filtro de valor nulo para exclusiones y colecciones**<br> Ahora puede usar los operadores **Value is present** y **Value is not present** al definir reglas de exclusión y filtros de colección en [!DNL Recommendations]. | TGT-55790 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Los elementos de las métricas de clic que no se muestran en el editor VEC después de guardar la actividad**<br> Se ha corregido un problema por el cual las métricas de clic configuradas anteriormente no se mostraban al editar los objetivos y las métricas de una actividad en el [!UICONTROL Compositor de experiencias visuales], aunque las métricas se siguieran rastreando correctamente en los informes de actividad. | TGT-55826 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Mensaje intermitente &quot;Sin modificaciones&quot; en el VEC**<br> Se ha corregido un problema por el que el panel **[!UICONTROL Modificaciones]** mostraba de forma intermitente &quot;Sin modificaciones&quot; para las modificaciones existentes en las actividades activas de Segmentación de experiencias. | TGT-55842 |

## [!DNL Target Standard/Premium] 26.8.3 (13 de agosto de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades, ofertas y audiencias | **Edición habilitada para actividades, ofertas y audiencias creadas por API/MCP**<br> Las actividades, ofertas y audiencias creadas mediante la API de administración de [!DNL Adobe Target] y [!DNL Target] MCP ahora se pueden editar en la interfaz de usuario de [!DNL Target]. Después de editar una actividad creada por API en la interfaz de usuario, se trata como modificada por la interfaz de usuario. Las acciones restringidas anteriormente, como [!UICONTROL Copiar] y [!UICONTROL Eliminar], pasan a estar disponibles, en función de sus permisos y del estado de la actividad. | TGT-55116 |

## [!DNL Target Standard/Premium] 26.8.2 (11 de agosto de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Audiencias | **No se pudo copiar y guardar una modificación de código personalizado en una actividad mediante una audiencia solo de actividad**<br> Se ha corregido un problema por el cual al copiar una actividad que usaba una audiencia solo de actividad no se podía guardar con el error &quot;ID de audiencia no válidos&quot; después de agregar una modificación de código personalizado. | TGT-55785 |
| Localización | **La dirección URL de la actividad contiene caracteres multibyte dañados**<br> Se ha corregido un problema por el que los caracteres multibyte de la dirección URL de la actividad aparecían dañados en el [!UICONTROL Compositor de experiencias visuales] y en la ficha **[!UICONTROL Conflictos]**. | TGT-55708 |
| Localización | **Mensaje de error no localizado al abrir un diseño eliminado**<br> Se ha corregido un problema por el que no se encontró el recurso **[!UICONTROL solicitado]**. El mensaje de error no se localizó al intentar abrir un diseño que había eliminado otro usuario. | TGT-50902 |

## [!DNL Target Standard/Premium] 26.8.1 (4 de agosto de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Iconos truncados en el panel [!UICONTROL Audiencias de experiencia]**<br> Se ha corregido un problema por el que los iconos **[!UICONTROL Agregar]** y expandir/contraer se ocultaban o truncaban en el panel **[!UICONTROL Audiencias de experiencia]** durante la creación de la actividad. | TGT-55372 |

## [!DNL Target Standard/Premium] 26.7.5 (30 de julio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Estadísticas bayesianas para [!DNL A/B Test (Manual)] actividades**<br>[!DNL A/B Test (Manual)] ahora admiten estadísticas bayesianas como alternativa a la prueba T de Welch. Elija la metodología estadística en [!UICONTROL Objetivos y configuración]: el informe de una actividad bayesiana muestra métricas de decisión basadas en la probabilidad, como [!UICONTROL Posibilidad de control de pulsaciones], e intervalos creíbles en lugar del intervalo de confianza de la frecuencia. |  |
| Actividades | Informes de **[!DNL Customer Journey Analytics]para [!DNL Auto-Allocate] actividades**<br>[!DNL Auto-Allocate] ahora pueden usar [!DNL Customer Journey Analytics] como fuente de informes, además de [!DNL Target] y [!DNL Adobe Analytics] (A4T). |  |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **No se pueden seleccionar ni modificar ofertas de HTML en la actividad**<br> Se ha corregido un problema por el cual, al agregar ciertas ofertas de HTML o de Fragmento de experiencia a una actividad, se bloqueaba [!UICONTROL Compositor de experiencias visuales], lo que impedía que se seleccionaran o modificaran ofertas. | TGT-55732 |

## [!DNL Target Standard/Premium] 26.7.4 (23 de julio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Creación de informes | **El gráfico de tasa de conversión no está disponible para una audiencia móvil específica**<br> Se ha corregido un problema por el que el gráfico de [!UICONTROL tasa de conversión] no se mostraba para ciertas audiencias móviles. | TGT-55611 |
| Creación de informes | **El objetivo de conversión &quot;Visualizó un mbox&quot; no funcionaba cuando se seleccionaba en el menú desplegable**<br> Se ha corregido un problema que causaba que, al seleccionar un mbox del menú desplegable en [!UICONTROL Objetivos y configuración] para un objetivo de conversión &quot;Visualizó un mbox&quot;, se guardara el nombre del mbox de forma incorrecta, lo que impedía que se registraran las conversiones. | TGT-55588 |
| Audiencias | **Problema de diseño en la página Biblioteca de audiencias**<br> Se ha corregido un problema de diseño que se producía cuando los filtros estaban habilitados en la página [!UICONTROL Biblioteca de audiencias] mientras la navegación lateral estaba contraída. | TGT-55502 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **La versión móvil no se carga correctamente**<br> Se ha corregido un problema por el que el [!UICONTROL Compositor de experiencias visuales] no ofrecía una forma de actualizar, lo que impedía que la vista móvil se cargara correctamente. | TGT-54408 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **No funcionan las acciones de modificación de edición o eliminación**<br> Se ha corregido un problema por el cual no funcionaba la edición o eliminación de una modificación de la vista [!UICONTROL Editar experiencia]. | TGT-55250 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **El modo Examinar no responde después de que se cargue la actividad**<br> Se ha corregido un problema por el que el modo [!UICONTROL Examinar] dejaba de responder a las experiencias que contenían una modificación, lo que impedía continuar la navegación y la creación. | TGT-55306 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **No se pudieron seleccionar elementos dentro de Salesforce LWC (DOM en la sombra)**<br> Se ha corregido un problema por el que [!UICONTROL Compositor de experiencias visuales] no podía seleccionar elementos anidados dentro de Salesforce Lightning Web Components mediante Shadow DOM, por lo que se produjo un error de tipo &quot;selector no encontrado&quot;. | TGT-54956 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Aparecieron ofertas duplicadas en el [!UICONTROL Compositor de experiencias visuales]**<br>Se ha corregido un problema por el cual las modificaciones y ofertas aparecían duplicadas de forma intermitente en la IU de creación de actividades. | TGT-55685 |
| Administración | **Se ha cambiado el nombre del asistente de generación de contenido a [!UICONTROL Generar contenido]**<br>Se ha cambiado el nombre de la capacidad de generación de contenido del &quot;Asistente de IA&quot; a [!UICONTROL Generar contenido] en [!DNL Target] superficies de interfaz de usuario. | TGT-55689 |
| Recommendations | **Las recomendaciones basadas en la popularidad que usan atributos de perfil**<br>[!DNL Target] ahora admiten la agrupación de recomendaciones de popularidad, más visitadas y más vendidas, dinámicamente por atributos de perfil de visitante como país, idioma preferido o nivel de pertenencia. (TAPER-7614) |  |
| Recommendations | **La colección de recomendaciones no coincide entre [!UICONTROL Colecciones] y la configuración de la actividad**<br> Se ha corregido un problema por el que una colección de [!UICONTROL Recommendations] devolvía entidades adicionales que no cumplían los requisitos al visualizarla desde la configuración de la actividad en comparación con la vista de [!UICONTROL Recommendations] > [!UICONTROL Colecciones]. | TGT-55554 |

## [!DNL Target Standard/Premium] 26.7.2 (16 de julio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Información de objetivo incorrecta en la página [!UICONTROL Información general de actividad]**<br> Se ha corregido un problema por el que la página [!UICONTROL Información general de actividad] para las actividades [!DNL Automated Personalization] mostraba objetivos adicionales en lugar del objetivo de optimización. | TGT-55553 |
| Actividades | **La pantalla no responde al navegar por páginas en el modo [!UICONTROL Examinar]**<br> Se ha corregido un problema por el que la pantalla deja de responder al navegar entre páginas en el modo [!UICONTROL Examinar]. | TGT-55565 |
| Página principal | **Cambio en la interfaz de usuario de [!UICONTROL Principales ejecutantes] y [!UICONTROL Guarda]**<br>Se ha actualizado la interfaz de usuario de los principales ejecutantes y se ha guardado la experiencia. | TGT-54975 |
| Audiencias | **Cadenas no localizadas en el cuadro de diálogo [!UICONTROL Crear script de perfil]**<br> Se ha corregido un problema por el que las cadenas del cuadro de diálogo [!UICONTROL Crear script de perfil] no se localizaban. | TGT-51527 |

## [!DNL Target Standard/Premium] 26.7.1 (9 de julio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Visualización incoherente del origen en [!UICONTROL Actividades], [!UICONTROL Audiencias] y [!UICONTROL Ofertas] páginas**<br> Se ha corregido un problema por el que el origen se mostraba de forma incoherente en las páginas de [!UICONTROL Actividades], [!UICONTROL Audiencias] y [!UICONTROL Ofertas]. | TGT-55247 |
| Actividades | **Cambios en la fuente de actividad al editar mediante la interfaz de usuario**<br> Se ha corregido un problema por el que al editar una actividad mediante la interfaz de usuario se cambiaba la fuente de actividad original. | TGT-55248 |
| Audiencias | **Espacio de trabajo predeterminado incorrecto al editar una audiencia**<br> Se ha corregido un problema por el que el espacio de trabajo predeterminado era incorrecto después de editar una audiencia. | TGT-55510 |
| Creación de informes | **Error de descarga de CSV para los informes de mayo**<br> Se ha corregido un problema por el que fallaba la descarga de un informe CSV para mayo. | TGT-55524 |

## [!DNL Target Standard/Premium] 26.6.8 (24 de junio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Filtro de Source para recursos creados por API y MCP**<br> Se ha corregido un problema por el cual el filtrado por [!UICONTROL API de Adobe Target] o [!UICONTROL Adobe Target MCP] no funcionaba en las páginas de listado de actividades, audiencias y ofertas. | TGT-55236 |
| Actividades | **Valores del filtro de origen de actividad**<br> Se ha corregido un problema por el que el filtro de origen de [!UICONTROL Adobe Target API] o [!UICONTROL Adobe Target MCP] no mostraba las audiencias recién creadas con API. | TGT-55237 |
| Localización | **Cadenas sin localizar en el modal [!UICONTROL Crear oferta JSON]**<br> Se ha corregido un problema por el que las cadenas en el modal [!UICONTROL Crear oferta JSON], incluidos [!UICONTROL Nombre] y [!UICONTROL Workspace], no se localizaban durante la creación de la actividad. | TGT-50084 |
| Localización | **Mensaje de mensaje toast no localizado en una actividad de [!UICONTROL Recommendations]**<br> Se ha corregido un problema por el que aparecía un mensaje toast no localizado al agregar recomendaciones en una actividad de [!UICONTROL Recommendations] basada en formularios. | TGT-50463 |
| Localización | **Cadena no localizada en los cuadros de diálogo [!UICONTROL Colecciones] y [!UICONTROL Exclusiones]**<br> Se ha corregido un problema por el que la cadena &quot;Carga útil del elemento&quot; no estaba localizada en los cuadros de diálogo [!UICONTROL Colecciones] y [!UICONTROL Exclusiones] de [!UICONTROL Recommendations]. | TGT-51542 |
| Localización | **La cadena &quot;Aprobador&quot; no localizada en la ficha [!UICONTROL Audiencias]**<br> Se ha corregido un problema por el que la cadena &quot;Aprobador&quot; no estaba localizada en la columna [!UICONTROL Workspace] de la página [!UICONTROL Biblioteca de audiencias]. | TGT-51751 |

## [!DNL Target Standard/Premium] 26.6.5 (17 de junio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Error cuando una actividad usa audiencias eliminadas en el origen**<br> Se ha corregido un problema por el que se podía ver un error que indicaba que una actividad usa una o más audiencias eliminadas en el origen. | TGT-55272 |
| [!UICONTROL Analytics for Target] (A4T) | **Los informes de A4T no están visibles**<br> Se ha corregido un problema por el que los informes de [!UICONTROL Analytics for Target] (A4T) no se mostraban. | TGT-55432 |

## [!DNL Target Standard/Premium] 26.6.4 (16 de junio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **[!UICONTROL Guardar y cerrar] en la interfaz de usuario [!DNL Target] actualizada**<br> Se ha restaurado la opción **[!UICONTROL Guardar y cerrar]** en la interfaz de usuario [!DNL Target] actualizada. | TGT-55152 |
| Actividades | **URL de control de calidad en la interfaz de usuario [!DNL Target] actualizada**<br> Se ha corregido un problema por el que las URL de control de calidad no funcionaban correctamente en la interfaz de usuario [!DNL Target] actualizada. ([TGT-55110](https://jira.corp.adobe.com/browse/TGT-55110)) |  |
| Localización | **Formato de porcentaje no localizado en los informes de gráficos de resumen de la actividad**<br> Se ha corregido un problema por el que el formato de porcentaje no estaba localizado en el gráfico de **[!UICONTROL Visualización de gráfico]** en la ficha **[!UICONTROL Informes]** de la página **[!UICONTROL Información general de la actividad]**. | TGT-50100 |
| Localización | **Caracteres japoneses en la dirección URL de la actividad**<br> Se ha corregido un problema por el que los caracteres japoneses de la dirección URL de la actividad aparecían dañados en la página **[!UICONTROL Información general de la actividad]** y en la lista de actividades después de guardar una actividad. | TGT-53459 |
| Localización | **Marca de tiempo no localizada en el nombre de actividad predeterminado**<br> Se ha corregido un problema por el que la marca de tiempo no estaba localizada en el título de la actividad cuando se conservaba el nombre de actividad predeterminado durante la creación de la actividad. | TGT-53273 |
| [!UICONTROL Recommendations] | **Caracteres de bytes múltiples en la dirección URL después de crear fuentes**<br> Se ha corregido un problema por el que los caracteres de bytes múltiples aparecían dañados en la dirección URL después de crear fuentes. | TGT-54793 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.6.3 (11 de junio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Localización | **El primer día de la semana no se localizó en los modelos de calendario de audiencias durante la creación de la actividad**<br> Se ha corregido un problema por el cual el primer día de la semana no se localizaba en el calendario en los modelos **[!UICONTROL Crear]**, **[!UICONTROL Editar]** y **[!UICONTROL Duplicar audiencia]** durante la creación de la actividad. | TGT-50510 |
| Localización | **Formato de porcentaje no localizado en los informes de resumen de la actividad**<br> Se ha corregido un problema por el que el formato de porcentaje no estaba localizado en una tabla de la ficha **[!UICONTROL Informes]** de la página **[!UICONTROL Información general de la actividad]**. | TGT-50094 |
| Localización | **Formato de número no localizado en el cuadro de diálogo [!UICONTROL Crear criterios]**<br> Se ha corregido un problema por el que el formato de número no estaba localizado en el cuadro de diálogo **[!UICONTROL Crear criterios]** en **[!UICONTROL Recommendations]**. | TGT-52250 |

## [!DNL Target Standard/Premium] 26.6.1 (4 de junio de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **URL de actividad incompleta en [!UICONTROL Información general de actividad]**<br>Se ha corregido un problema por el que [!UICONTROL Información general de actividad] no mostraba la dirección URL completa de una actividad. | TGT-54029 |
| Actividades | **Formato de fecha no localizado en los informes de actividad**<br> Se ha corregido un problema por el que el formato de fecha no estaba localizado en la ficha **[!UICONTROL Informes]** al elegir la opción **Últimos X días** de la lista desplegable **[!UICONTROL Intervalo de fecha preestablecido]**. | TGT-51637 |
| Actividades | **No se puede guardar la actividad basada en formularios con ciertos caracteres GB18030 en [!UICONTROL Ubicación]**<br>Se ha corregido un problema que impedía guardar una actividad basada en formularios cuando el campo&#x200B;**[!UICONTROL &#x200B; Ubicación &#x200B;]**&#x200B;contenía caracteres GB18030 específicos. | TGT-46980 |
| [!UICONTROL Públicos] | **Calendario no localizado en el flujo Crear audiencia para chino simplificado y tradicional**<br> Se ha corregido un problema por el cual el calendario de los campos **[!UICONTROL Inicio]** y **[!UICONTROL Fin]** de los atributos **[!UICONTROL Periodo de tiempo]** no se localizaba en las configuraciones regionales de chino simplificado (CHS) y chino tradicional (CHT) durante el flujo Crear audiencia. | TGT-50619 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Información sobre herramientas no localizada en el generador de actividades actualizado**<br> Se han corregido problemas de localización por los que la información sobre herramientas de **[!UICONTROL Refinamientos]** y **[!UICONTROL Contenido]** no se ha localizado en el generador de actividades actualizado de [!UICONTROL Compositor de experiencias visuales]. | TGT-53721 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Todos los visitantes[!UICONTROL no localizados] en [!UICONTROL Audiencias de experiencia]**<br>Se ha corregido un problema por el que la cadena de&#x200B;**[!UICONTROL &#x200B; Todos los visitantes &#x200B;]**&#x200B;en&#x200B;**[!UICONTROL &#x200B; Audiencias de experiencia &#x200B;]**&#x200B;en el carril izquierdo no estaba localizada en [!UICONTROL Compositor de experiencias visuales]. | TGT-50086 |
| [!UICONTROL Informes] | **Formato de fecha no localizado en la ventana [!UICONTROL Crear ajuste preestablecido]**<br> Se ha corregido un problema por el que el formato de fecha del campo **[!UICONTROL Intervalo de fecha]** de la ventana **[!UICONTROL Crear ajuste preestablecido]** no estaba localizado. | TGT-49239 |
| Localización | Visualización de caracteres de **GB18030 en varias áreas**<br> Se han corregido problemas por los que algunos caracteres del área de uso privado se mostraban incorrectamente como cartas en la interfaz de usuario de **[!UICONTROL Audiencia]**, **[!UICONTROL Administración]** > **[!UICONTROL Propiedades]**, la configuración de la ventanilla móvil y las notificaciones de mensajes emergentes. | TGT-49622, TGT-49623, TGT-49624 y TGT-49625 |

## [!DNL Target Standard/Premium] 26.5.2 (14 de mayo de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Administración | **Validación regex para direcciones URL permitidas**<br> Se ha corregido un problema por el cual se podían introducir expresiones regulares no válidas en el campo **[!UICONTROL Direcciones URL permitidas]** sin la validación adecuada. | TGT-55095 |
| Públicos | **Botones en el cuadro de diálogo [!UICONTROL Editar audiencia]**<br> Se ha corregido un problema por el que los botones del cuadro de diálogo **[!UICONTROL Editar audiencia]** ya no se mostraban correctamente. | TGT-54638 |

<table>
<thead>
<tr>
<th>[!BADGE Nuevo]{type=Positive} <strong>[!DNL Adobe Target] servidor MCP (Beta público)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] ahora proporciona un servidor MCP (Model Context Protocol) que muestra las operaciones de experimentación, personalización y generación de informes directamente dentro de cualquier aplicación compatible con MCP. Con esta integración, los perfiles técnicos y de marketing pueden inspeccionar las pruebas A/B, analizar los informes de rendimiento y explorar audiencias y ofertas, todo ello utilizando indicaciones en lenguaje natural en lugar de navegar por varias pantallas de la interfaz de usuario o escribir consultas en la API de REST [!DNL Adobe Target]. Esta funcionalidad está disponible actualmente en <strong>Claude Web</strong>, <strong>Claude Desktop</strong>, <strong>Claude Code</strong>, <strong>Cursor</strong> y <strong>ChatGPT</strong>.</p>
<p>Esta capacidad está disponible para todos los clientes en Public Beta.</p>
<p>Para obtener más información, consulte [[!DNL Adobe Target] servidor MCP](../c-integrating-target-with-mac/mcp/target-mcp.md).</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.5.3 (21 de mayo de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Novedades] página | **Nueva página [!UICONTROL Novedades]**<br> Se ha agregado una nueva página **[!UICONTROL Novedades]** en la interfaz de usuario de [!DNL Adobe Target] para que descubras las últimas funciones, mejoras y actualizaciones sin salir del producto. | TGT-55137 |
| Actividades | **Se seleccionó una experiencia incorrecta al editar Segmentación en [!UICONTROL actividades de Automated Personalization]**<br> Se corrigió un problema en el cual se podía seleccionar una experiencia incorrecta al editar el paso **[!UICONTROL Segmentación]** en una actividad de [!UICONTROL Automated Personalization] (AP). | TGT-55176 |
| Actividades | **Fecha anterior al cerrar una actividad programada**<br> Se ha corregido un problema que impedía seleccionar una fecha anterior para cerrar una actividad programada. | TGT-55163 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.5.1 (7 de mayo de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **[!UICONTROL La vista de gráfico] no está sincronizada con la tabla y la descarga**<br> Se ha corregido un problema por el que los informes de actividad podían mostrar métricas que faltaban o cero en **[!UICONTROL la vista de gráfico]** para algunos intervalos de fechas a pesar de que **[!UICONTROL la vista de tabla]** y el informe descargado seguían mostrando los valores correctos. | TGT-54998 |
| [!UICONTROL Públicos] | **La lista de uso de audiencia no se ha procesado por completo**<br> Se ha corregido un problema en el cual la sección **[!UICONTROL Uso]** de los detalles de audiencia podía mostrar solo un subconjunto de actividades asignadas incluso cuando se asociaban actividades adicionales con esa audiencia. | TGT-55094 |
| [!UICONTROL Administración] | **Confirmación más clara para la ofuscación de IP del último octeto**<br> Al cambiar **[!UICONTROL Direcciones IP de visitantes ofuscados]** a **[!UICONTROL Último octeto]** en **[!UICONTROL Administración]** > **[!UICONTROL Implementación]**, el cuadro de diálogo de confirmación ahora explica que [!DNL Target] oculta el último octeto de la dirección IP del visitante. | TGT-44821 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Página en blanco o incompleta con el Compositor de experiencias mejorado (EEC)**<br> Se ha corregido un problema por el que el [!UICONTROL Compositor de experiencias visuales] podía fallar al cargar el sitio en el editor cuando el **[!UICONTROL Compositor de experiencias mejorado]** estaba habilitado. | TGT-54576 |

## [!DNL Target Standard/Premium] 26.4.4 (28 de abril de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Error con el filtro de audiencia en los informes**<br> Se ha corregido un problema por el cual al cambiar el filtro de audiencia en **[!UICONTROL Objetivos y configuración]** se producía un error en la sección de informes de la interfaz de usuario de [!DNL Target]. | TGT-55006 |
| Actividades | **Ordenar actividades por prioridad**<br> Se agregó la ordenación por prioridad a la lista de actividades usando el encabezado de columna **[!UICONTROL Priority]**, con un orden ascendente y descendente coherente con otras columnas que se pueden ordenar. | TGT-54948 |
| Actividades | **No se conservan las propiedades de actividad adicionales después de guardar**<br> Se ha corregido un problema por el cual ciertas selecciones de **[!UICONTROL Propiedades]** no persistían después de guardar y volver a abrir una actividad. | TGT-53889 |
| Localización | **Etiquetas japonesas para [!UICONTROL Entrega de páginas] operadores de reglas**<br> Se corrigieron cadenas dañadas o ilegibles para las etiquetas de operadores de reglas de entrega de páginas en la interfaz de usuario de japonés. | TGT-53097 |
| API | **Se está informando de la compatibilidad con la API [!DNL GraphQL] para `segmentId`**<br>Se agregó `segmentId` a la API de informes [!DNL GraphQL]. | TGT-55021 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Modificaciones mostradas en la experiencia incorrecta en el editor**<br> Se ha corregido un problema por el que una eliminación u otra modificación podría aparecer en la experiencia incorrecta después de cambiar entre experiencias en [!UICONTROL Compositor de experiencias visuales]. | TGT-54955 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Modificaciones eliminadas al eliminar la inserción de HTML**<br> Se ha corregido un problema por el cual al eliminar el bloque extra de **[!UICONTROL HTML]** agregado con **[!UICONTROL Insertar antes]** o **[!UICONTROL Insertar después]** también se quitaba una modificación vinculada que no tenía selector de CSS. | TGT-54530 |

## [!DNL Target Standard/Premium] 26.4.3 (9 de abril de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Falta ubicación en algunas actividades**<br> Se ha corregido un problema por el que faltaba **[!UICONTROL Ubicación]** en algunas actividades. | TGT-54951 |
| Actividades | **Orden de columna de métricas de informes**<br> La interfaz actualizada de [!DNL Target] permite reordenar las métricas de informes sin borrar la selección completa y volver a agregar las métricas en secuencia. Anteriormente, los usuarios tenían que deseleccionar todas las métricas y seleccionarlas de nuevo en el orden deseado, lo que resultaba lento cuando se habilitaban muchas métricas y cuando se ajustaba la ubicación de las columnas para limitar el desplazamiento horizontal. | TGT-53044 |

<!--
|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.4.2 (7 de abril de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Código personalizado preservado al aplicarse a vistas adicionales**<br> Se ha corregido un problema por el cual el código personalizado aplicado a una **[!UICONTROL Vista]** se podía eliminar al agregar o guardar código personalizado para otra **[!UICONTROL Vista]** en la misma **[!UICONTROL Actividad]**. | TGT-53933 |

## [!DNL Target Standard/Premium] 26.4.1 (2 de abril de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Atributos de audiencia visibles en la vista Actividades**<br> Se ha corregido un problema por el cual los detalles de reglas de audiencia vistos desde una **[!UICONTROL Actividad]** no mostraban ciertos atributos que aparecían al abrir la misma audiencia desde la sección **[!UICONTROL Audiencias]**. | TGT-54742 |
| Actividades | **Exportar CSV en la página de lista de actividades**<br> Se ha agregado una acción **[!UICONTROL Exportar CSV]** para que pueda exportar listas de actividades desde la interfaz de usuario, incluso cuando se aplican filtros, sin depender únicamente de las API para las exportaciones de rutina. | TGT-51466 |
| Actividades | **Modificaciones de experiencia marcadas cuando no se encuentran selectores**<br> Las modificaciones de experiencia ahora ejecutan una comprobación de existencia de selectores; cuando no se encuentra un selector en la página, la modificación se marca como no válida. | TGT-54815 |
| Actividades | **[!UICONTROL Actividades de personalización automatizada]**<br> Se han corregido problemas de carga de actividades e interfaz que impedían a los usuarios crear, editar o administrar de forma fiable actividades de personalización automatizada, lo que bloqueaba la configuración de la campaña y retrasaba los casos de uso de personalización. | TGT-54421 |
| Audiencias | **Nombre y descripción de audiencia visibles al crear audiencias a partir de una actividad**<br> Se ha corregido un problema por el que los campos **[!UICONTROL Nombre]** y **[!UICONTROL Descripción]** de la audiencia no se destacaban claramente al crear o editar una audiencia a partir del flujo de actividad, en comparación con la creación de la audiencia directamente debajo de **[!UICONTROL Audiencias]**. | TGT-54837 |
| Datos | **[!UICONTROL Las actividades en directo] cuentan con Información**<br> Se ha corregido un problema por el que la métrica **[!UICONTROL Actividades en directo]** del panel Información podía notificar un total mayor que el número de actividades que aparecían como activas en **[!UICONTROL Todas las actividades]**. | TGT-54788 |
| Recommendations | **Listas de ID largas en [!UICONTROL Exclusiones globales]**<br>Se ha corregido un problema por el cual pegar o escribir una larga lista de ID en&#x200B;**[!UICONTROL &#x200B; Exclusiones globales &#x200B;]**&#x200B;se podía truncar en la interfaz actualizada en comparación con la heredada, lo que provocaba una lista de exclusión incompleta. | TGT-54422 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Indicador de estado del Compositor de experiencias mejorado (EEC) en [!UICONTROL Compositor de experiencias visuales]**<br>El indicador EEC indica si el Compositor de experiencias mejorado está habilitado. Su presentación se ha revisado para que ya no parezca una opción interactiva, ya que solo sirve como visualización de estado no interactiva. | TGT-54828 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Carril izquierdo contraíble en el [!UICONTROL Compositor de experiencias visuales]**<br>Ahora el carril izquierdo se puede contraer mientras se abre una actividad para su edición. Esto mejora el acceso a&#x200B;**[!UICONTROL &#x200B; Componentes &#x200B;]**&#x200B;y&#x200B;**[!UICONTROL &#x200B; Propiedades &#x200B;]**&#x200B;para actividades que incluyen varias audiencias y páginas, incluso en pantallas más pequeñas. | TGT-54269 |

## [!DNL Target Standard/Premium] 26.3.7 (26 de marzo de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Públicos | **Precisión de etiquetas de origen de audiencia en la interfaz de audiencias**<br> Se ha corregido un problema por el que las audiencias que venían del destino Adobe Target v2 en Adobe Experience Platform podían aparecer con **Adobe Experience Cloud** como origen en lugar de **Adobe Experience Platform**. Esta actualización mejora la coherencia de las etiquetas de origen al filtrar y revisar las audiencias. | TGT-54802 |

## [!DNL Target Standard/Premium] 26.3.6 (23 de marzo de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Pantalla gris intermitente después de la autenticación en la nueva interfaz de usuario del Compositor de experiencias visuales**<br> Se ha corregido un problema por el cual los usuarios podían ver de forma intermitente una pantalla gris después de iniciar sesión en el nuevo Compositor de experiencias visuales, lo que impedía realizar más modificaciones. Esta actualización mejora la fiabilidad de carga posterior a la autenticación. | TGT-54626 |

## [!DNL Target Standard/Premium] 26.3.4 (19 de marzo de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Selección del modo de diseño/exploración visible en el editor web del Compositor de experiencias visuales**<br> Esta corrección resuelve un problema en el cual el cambio entre los modos de diseño, exploración y vista previa funcionaba correctamente, pero el modo activo no se indicaba claramente en la interfaz. El modo seleccionado ahora está resaltado visiblemente para que pueda ver en qué modo se encuentra. | TGT-54790 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Las direcciones URL de red privada del Compositor de experiencias visuales (Chrome)**<br> Chrome pueden bloquear páginas de una red privada a menos que se permita el acceso a la red local. El **[!UICONTROL Compositor de experiencias visuales]** ahora solicita ese permiso en la creación de tramas que utiliza Experience Cloud, de modo que Chrome puede mostrar una solicitud de permiso en lugar de generar un error de forma silenciosa. Después de permitir el acceso, las direcciones URL internas pueden cargarse en el VEC cuando su entorno lo admite. | TGT-54346 |

## [!DNL Target Standard/Premium] 26.3.2 (10 de marzo de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Los cambios en las ofertas directas de la experiencia no se han guardado**<br> Esta corrección resuelve un problema por el que las modificaciones realizadas en las ofertas directas dentro de una experiencia de actividad no se guardaban. Anteriormente, cuando los usuarios abrían una oferta directa, realizaban cambios y la guardaban, estos aparecían reflejados inicialmente, pero se perdían al volver a abrir la oferta. La corrección garantiza que los cambios en las ofertas directas se guarden correctamente y se mantengan cuando se vuelva a abrir la oferta. | TGT-54653 |
| Implementación | **Agregar la opción de administración de parpadeo en la pantalla de implementación**<br> Se ha agregado una nueva opción a la pantalla [!UICONTROL Implementación] para controlar la activación de la configuración de administración de parpadeo. Esta opción permite a los administradores configurar la administración de parpadeo directamente desde la pantalla Implementación. | TGT-52247 |
| Información general | **Mostrar nombre completo de la audiencia y la experiencia en la página Información general**<br> Esta mejora actualiza la página de [!UICONTROL Información general] para que muestre el nombre completo de las audiencias y experiencias. Anteriormente, los nombres largos se truncaban y no eran totalmente visibles, lo que requería que los usuarios hicieran triple clic para seleccionar todo el texto y ver el nombre completo. La actualización garantiza que los nombres completos de audiencia y experiencia sean visibles, lo que facilita a los usuarios la identificación y revisión de las configuraciones de actividad. | TGT-53323 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Los cambios del VEC no se reflejan en los sitios que usan Shadow DOM (Salesforce Lightning Web Components)**<br> Esta corrección resuelve un problema en el que los cambios realizados en Adobe Target (como los cambios de color de CTA) no se guardaban ni se reflejaban en el sitio activo para sitios basados en Salesforce que usan Lightning Web Components (LWC). CMS no aceptaba actualizaciones de actividades de Target, un problema que se producía de forma coherente en todas las pruebas A/B y en otros tipos de actividades. | TGT-54059 |

### [!DNL Target Standard/Premium] 26.3.1 (3 de marzo de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **Se ha perdido el código personalizado al aplicarlo a vistas adicionales**<br> Esta corrección resuelve un problema por el que el código personalizado aplicado a una vista se perdía al agregar y aplicar código personalizado a una vista adicional. Anteriormente, cuando los usuarios aplicaban código personalizado a varias vistas en una actividad, el código personalizado aplicado anteriormente desaparecía. La corrección garantiza que el código personalizado se mantenga correctamente en todas las vistas al aplicar modificaciones a vistas adicionales. | TGT-54230 |
| Criterios | **La regla de parámetro de perfil &#39;En medio&#39; no se guarda en los criterios**<br> Esta corrección resuelve un problema por el que las reglas de criterios que usan el operador **En medio** para los parámetros de perfil no se guardaban correctamente. Anteriormente, cuando los usuarios configuraban una regla con el operador **In Between** e introducían valores de rango, los criterios parecían guardarse correctamente, pero la regla desaparecía al volver a abrir o editar los criterios. La corrección garantiza que las reglas **Entre** se guarden correctamente y se mantengan cuando se vuelvan a abrir los criterios. | TGT-54498 |
| Datos | **Cambiar la posición de la página de perspectivas después de todas las actividades**<br> La posición de la **página de perspectivas** se ha actualizado para que aparezca después de la página de **Todas las actividades** en la navegación. La página Todas las actividades es ahora la página predeterminada de la aplicación de Target. | TGT-54672 |
| Navegación | **Hacer que la navegación izquierda sea contraíble**<br> La navegación izquierda ahora es contraíble y expansible para todas las pestañas. Cuando están contraídos, los iconos se muestran con información sobre herramientas. Cuando se expande, se muestran los iconos y el texto. Esta mejora proporciona a los usuarios más espacio en la pantalla cuando lo necesitan, al tiempo que mantiene un acceso rápido a las opciones de navegación. | TGT-54608 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **ExperienceEditorType predeterminado en &quot;visual&quot; cuando el backend devuelve null**<br> Esta corrección corrige un problema en el que el valor `experienceEditorType` se devolvía como null en algunos casos, lo que provocaba un comportamiento no deseado en la interfaz de usuario en el que el tipo de editor no se inicializaba correctamente. | TGT-54690 |

### [!DNL Target Standard/Premium] 26.2.2 (16 de febrero de 2026)

| Área | Cambio | Problema |
|---|---|---|
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **No se pueden agregar imágenes a las actividades - Error desconocido**<br> Esta corrección resuelve un problema en el que los usuarios encontraron un &quot;Error desconocido&quot; al intentar agregar o reemplazar imágenes en las actividades. El problema estaba relacionado con la sincronización de URL de Scene7 y los errores de autenticación. La corrección garantiza que las imágenes se puedan agregar y reemplazar correctamente en el Compositor de experiencias visuales. | TGT-54137 |

### [!DNL Target Standard/Premium] 26.2.1 (8 de febrero de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Propiedades | **El token de propiedad no se volvió a agregar automáticamente después de la eliminación**<br> Esta corrección soluciona un problema por el cual los tokens de propiedad que los usuarios no habían seleccionado se volvían a agregar automáticamente al editar una actividad. Anteriormente, cuando los usuarios eliminaban una propiedad detectada automáticamente y navegaban entre pasos, el sistema volvía a introducir la propiedad eliminada sin ninguna alerta ni mensaje, lo que provocaba que las actividades se habilitaran en propiedades inesperadas. La actualización garantiza que, una vez que se elimine un token de propiedad, permanecerá eliminado durante todas las ediciones y exploraciones posteriores. | TGT-54040 |

### [!DNL Target Standard/Premium] 26.1.2 (30 de enero de 2026)

<table>
<thead>
<tr>
<th>[!BADGE Nuevo]{type=Positivo} <strong>Panel de información de Adobe Target</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Target ahora incluye un nuevo panel de perspectivas que proporciona una vista de alto nivel de cómo su organización utiliza Target para la experimentación y personalización. En el tablero aparecen métricas clave como actividades activas, actividades activas y modificadas, actividades completadas, actividades publicadas y actividades de prueba A/B. Utilice el selector de intervalo de tiempo para explorar las tendencias en diferentes periodos, incluida una vista de resumen para 2025. Este tablero permanece disponible como una forma continua de rastrear la adopción y la actividad a lo largo del tiempo.</p>
<p>Ver <a href="/help/main/c-activities/insights-dashboard.md">Panel de información de Adobe Target</a></p>
</td>
</tr>
</tbody>
</table>

| Área | Cambio | Problema |
|---|---|---|
| Administración | **Función de administración de direcciones URL Incluidas en la lista de permitidos**<br> Se ha agregado una nueva característica de administración de &quot;direcciones URL Incluidas en la lista de permitidos&quot; a la sección [!UICONTROL Administración] para administrar los patrones de direcciones URL de ofertas remotas permitidos. Esta función incluye la posibilidad de mostrar direcciones URL incluidas en la lista de permitidos en una tabla, buscar y filtrar direcciones URL, añadir nuevas direcciones URL mediante el cuadro de diálogo modal y eliminar direcciones URL con confirmación. La función ayuda a los clientes a controlar qué direcciones URL se pueden utilizar para ofertas remotas, lo que mejora la seguridad y el cumplimiento normativo. | TGT-54486 |
| Datos | **Se ha agregado compatibilidad con el filtrado por createdAt y modifiedAt en GraphQL**<br> La compatibilidad con el filtrado de actividades por los campos de fecha `createdAt` y `modifiedAt` de GraphQL. Esta mejora permite un filtrado preciso en la interfaz de usuario de Target, reduce el procesamiento de datos del lado del cliente y elimina la necesidad de varias llamadas a la API para recuperar datos de actividad filtrados. | TGT-54499 |


### [!DNL Target Standard/Premium] 26.1.1 (lunes, 18 de enero de 2026)

| Área | Cambio | Problema |
|---|---|---|
| Actividades | **No se puede copiar la actividad. Entrada de usuario no válida**<br> Se ha corregido el problema que hacía que los usuarios vieran un error de &quot;entrada de usuario no válida&quot; que no era útil al copiar una actividad. Anteriormente, cuando se duplicaba una actividad, no se conservaban las asignaciones de propiedades específicas del espacio de trabajo, lo que provocaba que el backend rechazara la solicitud de guardado porque ABActivity requiere al menos una propiedad que pertenece a un espacio de trabajo no predeterminado. Esta discrepancia activó un error genérico en la interfaz de usuario, lo que dejó a los usuarios sin orientación. La corrección garantiza que las asignaciones del espacio de trabajo se mantengan correctamente durante las operaciones de copia, lo que permite a los usuarios guardar la actividad copiada sin modificarla y evitar errores de validación engañosos. | TGT-54282 |
| Actividades | **Habilite la columna de espacio de trabajo en la oferta del editor web**<br> Esta actualización soluciona la confusión de los clientes causada por las ofertas de [!UICONTROL Workspace predeterminado] que aparecen en otros espacios de trabajo dentro del editor web. Aunque este comportamiento funciona según lo diseñado, las ofertas de [!UICONTROL Workspace predeterminado] son visibles intencionalmente en todos los espacios de trabajo, los clientes informaron de que la interfaz de usuario no aclaraba el origen del espacio de trabajo, especialmente al crear actividades en un espacio de trabajo no predeterminado como &quot;Aprobadores&quot;. Para mejorar la claridad, la columna [!UICONTROL Workspace] se ha habilitado en la lista de ofertas del Editor web, lo que permite a los usuarios distinguir fácilmente a qué espacio de trabajo pertenece cada oferta y evitar malinterpretaciones de las ofertas adicionales mostradas. | TGT-54138 |
| Actividades | Los **vínculos con target=&quot;_blank&quot; se abren en una nueva pestaña**<br> Esta corrección resuelve un problema en el cual los sitios web creados que contienen vínculos con ~target=&quot;_blank&quot;~ se abren en una nueva pestaña del explorador al hacer clic en el modo [!UICONTROL Examinar], lo que interrumpe la experiencia de vista previa en el editor. El comportamiento se producía porque los atributos de vínculo nativo de la página creada no estaban siendo interceptados por el JavaScript insertado de la extensión, a diferencia de la IU heredada, donde los elementos de anclaje se transformaban y sus destinos se anulaban para mantener la navegación dentro del editor. La actualización garantiza que los vínculos que usan ~target=&quot;_blank&quot;~ ahora se gestionen correctamente dentro del Editor web, de modo que ya no abran pestañas externas durante la creación. | TGT-54134 |
| Actividades | **Anule la selección de la advertencia de propiedad**<br> Esta actualización presenta una advertencia visual para informar claramente a los usuarios cuando anulen la selección de una propiedad detectada automáticamente en el Editor de actividades. Anteriormente, al eliminar una propiedad detectada automáticamente, no había ninguna indicación de que la propiedad se eliminara de forma permanente, lo que podría provocar la pérdida accidental de la configuración de segmentación. La corrección agrega un icono de advertencia, coherente con el comportamiento de la IU heredada, para notificar a los usuarios de que, al anular la selección de la propiedad, se elimina de la actividad. | TGT-54121 |
| Actividades | El menú desplegable de **[!UICONTROL Espacios de trabajo] está limitado a 20 en la sección de [!UICONTROL Usuarios]**<br> Esta corrección resuelve un problema en el que el menú desplegable de [!UICONTROL Espacios de trabajo] en la sección de [!UICONTROL Administración] > [!UICONTROL Usuarios] mostraba solo 20 espacios de trabajo, incluso cuando un usuario tenía acceso a muchos más. La llamada de GraphQL subyacente para `licenseGroups` también se limitó a 20 resultados, lo que provocó que la interfaz de usuario mostrara una lista incompleta a pesar de que el usuario tenía acceso a más espacios de trabajo en la organización. La actualización elimina este límite estricto, por lo que ahora se devuelve y se muestra correctamente el conjunto completo de espacios de trabajo disponibles. | TGT-53820 |
| Actividades | **Se corrigió un problema en el cual el modal de ofertas no mostraba la columna del área de trabajo**<br> Se corrigió un problema en el cual el modal de ofertas no mostraba la columna del área de trabajo en la interfaz de usuario actualizada. Esto confundió a los clientes porque las ofertas de [!UICONTROL Workspace predeterminado] aparecieron junto con las ofertas del espacio de trabajo seleccionado sin ninguna indicación de su origen. La columna del espacio de trabajo ahora está habilitada para que los clientes puedan identificar claramente a qué espacio de trabajo pertenece cada oferta. | TGT-52320 |
| Propiedades | **La edición de actividad no debería agregar la propiedad detectada automáticamente si ya se ha eliminado**<br> Esta corrección soluciona un problema en el cual la edición de una actividad reintroduciría automáticamente una propiedad detectada automáticamente que el usuario había eliminado anteriormente. Al volver a abrir una actividad para editarla, el sistema restauró incorrectamente la propiedad eliminada, lo que produjo un comportamiento incoherente y confusión en la [!UICONTROL Lista de propiedades]. La actualización garantiza que, una vez eliminada una propiedad detectada automáticamente, permanece eliminada durante todas las ediciones posteriores y no vuelve a aparecer a menos que el usuario la vuelva a añadir explícitamente. | TGT-54182 |
| Propiedades | **No agregue propiedades detectadas automáticamente si ya se ha eliminado**<br> Esta corrección garantiza que una vez que un usuario elimine manualmente una propiedad detectada automáticamente de una actividad, el sistema ya no la volverá a introducir durante la navegación posterior dentro del editor de actividades. Anteriormente, si un usuario anulaba la selección de una propiedad detectada automáticamente, se movía al paso [!UICONTROL Segmentación] y luego volvía a [!UICONTROL Experiencias], el editor rellenaba la propiedad eliminada en función de la lista detectada automáticamente almacenada en el segmento de estado del Editor de actividades. La lógica actualizada ahora compara las propiedades detectadas automáticamente con las propiedades actuales en el segmento ~ActivityState~ e impide volver a agregar cualquier propiedad detectada automáticamente que el usuario ya haya quitado. Esto da como resultado un comportamiento coherente en todos los pasos y respeta la intención del usuario. | TGT-54181 |
| Propiedades | **Agregar texto detectado automáticamente a la lista de propiedades**<br> Esta mejora actualiza la [!UICONTROL Lista de propiedades] para etiquetar claramente cualquier propiedad que el sistema haya detectado automáticamente. Cuando una propiedad detectada automáticamente también está presente en la [!UICONTROL Lista de propiedades] visible para el usuario, ahora muestra el texto &quot;(Detección automática)&quot; junto a su nombre, usando el valor almacenado en el estado ~ActivityEditorSlice~. Esto refleja el comportamiento de la interfaz de usuario heredada y ayuda a los usuarios a distinguir fácilmente entre las propiedades seleccionadas manualmente y las identificadas automáticamente. | TGT-54120 |
| Propiedades | **Agregar [!UICONTROL propiedades] detectadas automáticamente al estado**<br> Esta actualización garantiza que el estado ~ActivityEditorSlice.ExperienceEditor~ mantenga de forma coherente una lista actualizada de todos los identificadores de propiedad detectados automáticamente pasados desde el Editor web a la ficha de la actividad [!UICONTROL Experiencias]. Cada vez que el usuario navega a la pestaña [!UICONTROL Experiencias], el estado se actualiza con las propiedades recién detectadas, al tiempo que se evitan los duplicados, lo que garantiza un seguimiento preciso y un comportamiento descendente confiable. | TGT-54119 |
| Recommendations | La lista desplegable **[!UICONTROL Entorno] muestra solo 100 resultados**<br> Esta corrección corrige una limitación en la que los clientes con más de 100 entornos solo podían ver las primeras 100 entradas en la lista desplegable [!UICONTROL Entorno] dentro de [!UICONTROL Recommendations]. La consulta de GraphQL subyacente (~getEnvironmentsV2~) se paginó con un tamaño de página codificado de 100, lo que hizo que la interfaz de usuario mostrara solo una lista parcial incluso cuando había páginas adicionales disponibles. Para los clientes que tienen más de 100 entornos, este problema provocaba la falta de opciones y una experiencia de selección incompleta. La actualización aumenta el límite para que todos los entornos se devuelvan y se muestren, lo que garantiza una visibilidad completa independientemente del recuento de entornos. | TGT-53903 |
| Informes | **Se corrigió un problema en el cual la flecha de [!UICONTROL Informes] no indicaba claramente columnas expandibles**<br> Se corrigió un problema en el cual la tabla de informes no mostraba claramente que se pudieran expandir columnas adicionales en la interfaz de usuario actualizada. Se ha agregado información de objeto que desaparece a la flecha de [!UICONTROL Informes] cerca de los encabezados de columna para ayudar a los clientes a comprender que hay más columnas disponibles. | TGT-53479 |
| Vistas | **No se pueden eliminar las modificaciones aplicadas a las vistas**<br> Esta corrección resuelve un problema en el cual los usuarios no podían eliminar modificaciones dentro de una actividad a menos que la modificación se hubiera vuelto a aplicar primero a vistas adicionales. Al editar una actividad (por ejemplo, ID de actividad 302467), los intentos de eliminar cualquier modificación no tenían ningún efecto, lo que impedía a los usuarios eliminar cambios no deseados. Sin embargo, una vez que se volvió a aplicar una modificación usando &quot;Aplicar a más vistas&quot; y se asignó a un evento `Page Load`, la eliminación de repente funcionó según lo esperado. | TGT-54088 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | El nombre de **[!UICONTROL Fragmento de experiencia] se truncó en la nueva interfaz de usuario del VEC**<br> | TGT-54312 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **No se puede usar la configuración avanzada [!UICONTROL Advanced Settings] para la métrica de [!UICONTROL Ingresos]**<br> Esta corrección resuelve un problema en el cual los usuarios encontraron un error 403 &quot;Acceso denegado&quot; al configurar la configuración avanzada [!UICONTROL Advanced Settings] para la métrica de [!UICONTROL Ingresos] en [!UICONTROL Objetivos y configuración]. El problema se producía al agregar una condición de dependencia vinculada al objetivo principal; el backend requería incorrectamente el privilegio de editor incluso para usuarios que ya tenían permisos suficientes para crear y editar actividades. Como resultado, se ha producido un error al guardar la actividad a pesar de una configuración válida. La actualización corrige la comprobación de permisos para que los usuarios con acceso adecuado puedan agregar correctamente dependencias de métrica de ingresos sin activar un error de recurso prohibido. | TGT-54092 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Se ha corregido un problema que hacía que el botón Agregar no se aplicara a las imágenes seleccionadas**<br> Se ha corregido un problema que impedía que los clientes agregaran ciertas imágenes al seleccionar o actualizar una imagen en el proceso de creación de actividades. Cuando los clientes buscaron recursos específicos, por ejemplo, las imágenes devueltas al buscar &quot;ipp&quot;, al hacer clic en el botón [!UICONTROL Agregar], no se aplicó la imagen seleccionada y no se creó ninguna modificación. La selección de otras imágenes, como `Homepage-banner-1-moz.jpg`, continuó funcionando según lo esperado. Esta actualización garantiza que todas las imágenes válidas se puedan aplicar de forma coherente en la IU actualizada. | TGT-53610 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Se ha corregido un problema por el cual al eliminar una condición de URL se restablecía la configuración de la métrica de objetivos**<br> Se ha corregido un problema por el cual al eliminar una sola condición de URL en la métrica [!UICONTROL Objetivo] se restablecía toda la configuración en la interfaz de usuario actualizada. Cuando los clientes intentaron eliminar una condición de URL guardada en [!UICONTROL Conversión] > [!UICONTROL Visualizó una página], el tipo de objetivo cambió inesperadamente a [!UICONTROL Visualizó un mbox] y se eliminaron todas las opciones configuradas anteriormente. Esta actualización garantiza que solo se elimine la condición de URL seleccionada y que todos los ajustes de objetivo restantes permanezcan intactos. | TGT-53271 |
| [!UICONTROL Compositor de experiencias visuales] (VEC) | **Se ha corregido un problema por el cual la búsqueda no buscaba en las subcarpetas**<br> Se ha corregido un problema por el cual la búsqueda de ofertas no arrojaba resultados de subcarpetas en la interfaz de usuario actualizada. Los clientes solo podían encontrar una oferta si navegaban manualmente a la carpeta en la que se almacenaba, lo que provocaba que el comportamiento de búsqueda no fuera coherente con las funciones de la API. Buscar ahora admite la búsqueda recursiva en carpetas para que los clientes puedan localizar ofertas sin necesidad de abrir cada carpeta individualmente. | TGT-51954 |
