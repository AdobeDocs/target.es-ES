---
keywords: entorno;solución de problemas;prácticas recomendadas;ubox;redirecciones;redireccionamiento;lista blanca;lista negra;lista de bloqueados;lista de permitidos
description: Aprenda a utilizar los entornos de Adobe [!DNL Target] para organizar los sitios y los entornos de preproducción con el fin de facilitar la administración y la creación de informes separados.
title: Entornos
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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 9%
---
# Entornos {#environments}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar, cambiar el nombre y eliminar entornos, establecer el entorno predeterminado para los informes y filtrar las colecciones y exclusiones de Recommendations por entorno.

>[!ENDSHADEBOX]

Organice los sitios y entornos de preproducción para facilitar la administración y la creación de informes separados.

Los hosts se agrupan en entornos para facilitar la administración. Por ejemplo, decenas de hosts se pueden agrupar en dos o tres entornos. Los entornos preestablecidos son **[!UICONTROL Production]**, **[!UICONTROL Staging]** y **[!UICONTROL Development]**. Se pueden añadir nuevos entornos y cambiar el nombre de los existentes.

Un entorno, el entorno predeterminado, se denomina previamente **[!UICONTROL Producción]**. Este entorno predeterminado no se puede eliminar aunque se le cambie el nombre. [!DNL Target] supone que aquí es donde se sirven las actividades y pruebas finales y aprobadas.

Cuando se recibe una solicitud [!DNL Target] de un nuevo sitio web o dominio, el dominio siempre aparece en el entorno **[!UICONTROL Production]**. No se puede cambiar la configuración del entorno **[!UICONTROL Production]**, por lo que se garantiza que los sitios nuevos o desconocidos solo verán el contenido que esté activo y listo. La administración de hosts también garantiza la calidad de las nuevas actividades y contenidos en los entornos de prueba, ensayo y desarrollo antes de que se activen las actividades.

{{permissions-update}}

Para administrar entornos, haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Entornos]**.

## Administración de entornos {#manage-environments}

>[!NOTE]
>
>No se puede eliminar el entorno **[!UICONTROL Production]**, pero se le puede cambiar el nombre.

Los nuevos hosts del grupo de entornos van más allá de los entornos preestablecidos **[!UICONTROL Production]**, **[!UICONTROL Staging]** y **[!UICONTROL Development]**, para facilitar la administración y la creación de informes separados. También se puede cambiar el nombre de los entornos o eliminarlos cuando ya no sean necesarios.

Para agregar un entorno:

1. En la lista **[!UICONTROL Entornos]**, haga clic en **[!UICONTROL Agregar entorno]**.

   ![](assets/env_create_1.png)

1. Elija un nombre descriptivo para el entorno.

1. Indique el modo activo del entorno: **[!UICONTROL Actividades activas]** o **[!UICONTROL Actividades activas e inactivas]**.

   Cuando se especifican **[!UICONTROL Actividades activas e inactivas]**, los hosts de este entorno también muestran actividades inactivas.

   ![](assets/env_create_2.png)

1. Haga clic en **[!UICONTROL Guardar]**.

1. Para administrar el **[!UICONTROL entorno]** que creó, haga clic en el icono **[!UICONTROL Editar]**.

   ![](assets/env_create_3.png)

1. Para eliminar un entorno que ya no se necesita, haga clic en el icono **[!UICONTROL Eliminar]**.

1. Haga clic en **[!UICONTROL Eliminar]** para confirmar la acción.

## Establecer el entorno predeterminado para los informes {#default-environment}

Se puede seleccionar un entorno como predeterminado para todos los informes de actividad. Cuando **[!UICONTROL Production]** es la opción predeterminada, todos los hosts desconocidos se agregan automáticamente y los datos del informe de esos hosts se incluyen en la vista de informe predeterminada. La creación de un entorno &quot;limpio&quot; garantiza que solo se incluyan los sitios y dominios principales.

Para establecer el entorno predeterminado para los informes, en la lista **[!UICONTROL Entornos]**, haga clic en el icono Inicio.

![](assets/env_create_4.png)

>[!NOTE]
>
>Los usuarios de [!DNL Recommendations] deben volver a generar la base de datos de comportamiento y la base de datos de producto si los hosts se cambian de grupo de hosts.
>
>Cuando se especifica un entorno [predeterminado en un [!DNL Adobe Experience Platform] conjunto de datos](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=es#target){target=_blank}, esta configuración anula la configuración de [!DNL Target].

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."} Recommendations: filtrar colecciones y exclusiones por entorno (grupo de hosts) {#recs-environment}

{{premium-note}}

El contenido de las colecciones y exclusiones de Recommendations se puede previsualizar para un entorno seleccionado (grupo de hosts). Se puede usar un entorno para separar los elementos disponibles en el catálogo para usos diferentes, por ejemplo los entornos **[!UICONTROL Development]** y **[!UICONTROL Production]**, marcas diferentes o regiones geográficas diferentes.

De forma predeterminada, los resultados de la vista previa en Búsqueda de catálogo, Colecciones y Exclusiones se basan en el grupo de hosts predeterminado. Se puede seleccionar otro grupo de hosts para obtener una vista previa de los resultados mediante el filtro **[!UICONTROL Entorno]**. Después de cambiar el entorno seleccionado, haga clic en **[!UICONTROL Buscar]** para actualizar los resultados devueltos.

De forma predeterminada, los elementos recién añadidos están disponibles en todos los grupos de hosts a menos que se especifique un ID de entorno al crear o actualizar el elemento.

>[!NOTE]
>
>Las recomendaciones enviadas dependen del grupo de hosts o el ID de entorno especificado en la solicitud.

Cuando los productos no están visibles, asegúrese de que se utiliza el grupo de hosts correcto. Por ejemplo, cuando se configura una recomendación para que utilice un entorno de ensayo y el grupo de hosts se establece en Ensayo, es posible que haya que volver a crear las colecciones en el entorno de ensayo para que se muestren los productos. Para ver qué productos están disponibles en cada entorno, use Búsqueda en catálogo con cada entorno.

El filtro **[!UICONTROL Entorno]** está disponible en los siguientes lugares de la interfaz de usuario de [!DNL Target]:

* Buscar en el catálogo (**[!UICONTROL Recommendations]** > **[!UICONTROL Buscar en el catálogo]**)
* Cuadro de diálogo Crear colección (**[!UICONTROL Recommendations]** > **[!UICONTROL Colecciones]** > **[!UICONTROL Crear nuevo]**)
* Cuadro de diálogo Actualizar colección (**[!UICONTROL Recommendations]** > **[!UICONTROL Colecciones]** > **[!UICONTROL Editar]**)
* Cuadro de diálogo Crear exclusión (**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusiones]** > **[!UICONTROL Crear nuevo]**)
* Cuadro de diálogo Actualizar exclusión (**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusiones]** > **[!UICONTROL Editar]**)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
