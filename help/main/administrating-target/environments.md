---
keywords: entorno;solución de problemas;prácticas recomendadas;ubox;redirecciones;redireccionamiento;lista blanca;lista negra;lista de bloqueados;lista de permitidos
description: Aprenda a utilizar entornos en Adobe [!DNL Target] para organizar sus sitios y entornos de preproducción con el fin de facilitar la administración y la creación de informes separados.
title: ¿Qué son los entornos y cómo se utilizan?
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '711'
ht-degree: 43%
---
# Entornos

Organice sus sitios y entornos de preproducción para facilitar la administración y la creación de informes individuales.

Los hosts se agrupan en entornos para facilitar la administración. Así, se pueden tener decenas de hosts agrupados en dos o tres entornos. Los entornos preestablecidos incluyen [!UICONTROL Production], [!UICONTROL Staging] y [!UICONTROL Development]. Puede añadir entornos nuevos y cambiarles el nombre, si lo desea.

Un entorno, el entorno predeterminado, se denomina previamente [!UICONTROL Producción]. El entorno predeterminado no se puede eliminar aunque se le cambie el nombre. [!DNL Target] da por hecho que es desde este entorno desde donde se van a suministrar las actividades y pruebas finales y aprobadas.

Cuando se recibe una solicitud [!DNL Target] de nuevos sitios web o dominios, estos nuevos dominios siempre aparecen en el entorno [!UICONTROL Production]. No se puede cambiar la configuración del entorno [!UICONTROL Production], por lo que se garantiza que los sitios nuevos o desconocidos solo verán el contenido que esté activo y listo. La administración de hosts también permite garantizar la calidad de las nuevas actividades y el contenido en los entornos de prueba, ensayo y desarrollo antes de activar las actividades.

{{permissions-update}}

Para administrar entornos, haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Entornos]**.

## Añadir un entorno {#section_32097D0993724DF3A202D164D3F18674}

1. En la lista [!UICONTROL Entornos], haga clic en **[!UICONTROL Agregar entorno]**.
1. Elija un nombre descriptivo para el entorno.
1. Indique el modo activo del entorno: [!UICONTROL Actividades activas] o [!UICONTROL Actividades activas e inactivas].

   Si especifica [!UICONTROL Actividades activas e inactivas], los hosts de este entorno también mostrarán actividades inactivas.

1. Haga clic en **[!UICONTROL Guardar]**.

## Establecer el entorno predeterminado para los informes {#section_4F8539B07C0C45E886E8525C344D5FB0}

Puede seleccionar el entorno que quiere usar como predeterminado para todos los informes de actividad.

Si usa [!UICONTROL Producción] como valor predeterminado, todos los hosts desconocidos se agregarán automáticamente aquí y los datos del informe de allí se incluirán en la vista de informe predeterminada. Al crear un entorno “limpio”, se asegura de que se incluyan solo los sitios o dominios principales.

Para establecer el entorno predeterminado en la creación de informes:

1. En la lista [!UICONTROL Entornos], haga clic en el icono Inicio

>[!NOTE]
>
>Los usuarios de [!DNL Recommendations] deben volver a generar la base de datos de comportamiento y la base de datos de producto si los hosts se cambian de grupo de hosts.
>
>Si especifica un entorno [predeterminado en un [!DNL Adobe Experience Platform] conjunto de datos](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=en#target){target=_blank}, esta configuración anula la configuración de [!DNL Target].

## Cambiar el nombre de un entorno {#section_9F5F94285F8E495E9CE69810CE94CA08}

1. En la lista [!UICONTROL Entorno], haga clic en el icono **[!UICONTROL Editar]**.
1. Cambie el nombre del entorno.
1. Haga clic en **[!UICONTROL Guardar]**.

## Eliminar un entorno {#section_737F8869612047868D03FC755B1223D3}

Puede eliminar un entorno que ya no vaya a necesitar.

1. En la lista [!UICONTROL Entorno], haga clic en el icono **[!UICONTROL Eliminar]**.
1. Haga clic en **[!UICONTROL Eliminar]** para confirmar la acción.

>[!NOTE]
>
>No puede eliminar el entorno [!UICONTROL Production], pero puede cambiarle el nombre.

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."} Recommendations: filtrar colecciones y exclusiones por entorno (grupo de hosts)

Puede obtener una vista previa del contenido de las colecciones y exclusiones de Recommendations para un entorno seleccionado (grupo de hosts).

{{premium-note}}

Se puede utilizar un entorno para separar los elementos disponibles en el catálogo para usos diferentes. Por ejemplo, puede usar grupos de hosts para los entornos [!UICONTROL Development] y [!UICONTROL Production], marcas diferentes o regiones geográficas diferentes. De forma predeterminada, la vista previa de los resultados en Búsqueda de catálogo, Colecciones y Exclusiones se basa en el grupo de hosts predeterminado. (También puede seleccionar otro grupo de hosts para obtener una vista previa de los resultados mediante el filtro Entorno). De forma predeterminada, los elementos recién añadidos están disponibles en todos los grupos de hosts a menos que se especifique un ID de entorno al crear o actualizar el elemento.

>[!NOTE]
>
>Las recomendaciones enviadas dependen del grupo de hosts o el ID de entorno especificado en la solicitud.


Si no ve sus productos, asegúrese de que esté utilizando el grupo de hosts correcto. Por ejemplo, si configura que la recomendación use un entorno de ensayo y establece el grupo de hosts en Ensayo, puede que tenga que volver a crear las colecciones en el entorno de ensayo para que se puedan mostrar los productos. Para ver qué productos están disponibles en cada entorno, use Búsqueda en catálogo con cada entorno. También puede obtener una vista previa del contenido de las colecciones y exclusiones de Recommendations para un entorno seleccionado (grupo de hosts).

>[!NOTE]
>Después de cambiar el entorno seleccionado, debe hacer clic en Buscar para actualizar los resultados devueltos.

El filtro [!UICONTROL Entorno] está disponible en los siguientes lugares de la interfaz de usuario de Target:

* Buscar en el catálogo ([!UICONTROL Recommendations > Buscar en el catálogo])
* Cuadro de diálogo Crear colección ([!UICONTROL Recommendations > Colecciones > Crear nuevo])
* Cuadro de diálogo Actualizar colección ([!UICONTROL Recommendations > Colecciones > Editar])
* Cuadro de diálogo Crear exclusión ([!UICONTROL Recommendations > Exclusiones > Crear nuevo])
* Cuadro de diálogo Actualizar exclusión ([!UICONTROL Recommendations > Exclusiones > Editar])

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
