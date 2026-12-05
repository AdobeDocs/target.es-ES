---
keywords: añadir usuario;proyecto;grupo de usuarios;espacio de trabajo;propiedades;propiedad;administrar propiedad;at_property;funciones;permisos
description: Obtenga información sobre cómo agregar usuarios a Adobe Target, crear espacios de trabajo, grupos de usuarios y propiedades, actualizar la implementación, y especificar funciones y permisos.
title: Configuración de permisos de Enterprise
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 21%
---
# Configuración de permisos de Enterprise {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo agregar usuarios, crear espacios de trabajo, grupos de usuarios y propiedades, actualizar la implementación con el parámetro `at_property` y especificar funciones y permisos para [!DNL Target Premium].

>[!ENDSHADEBOX]

La creación de propiedades y la asignación de funciones de usuario y permisos implican tareas en la interfaz de usuario de [!DNL Adobe Admin Console for Enterprise] y [!DNL Target]. En la tabla siguiente se enumeran estas tareas en el orden en que se realizan. Las secciones siguientes describen cada tarea.

>[!NOTE]
>
>La funcionalidad Propiedades y Permisos está disponible como parte de la solución [Target Premium](/help/main/c-intro/intro.md#premium). No están disponibles en [!DNL Target Standard] sin una licencia de [!DNL Target Premium].

| Tarea | Realizado en |
|---|---|
| [Paso 1: Agregar usuarios (opcional)](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [Paso 2: crear un espacio de trabajo (perfil de producto)](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [Paso 3: crear grupos de usuarios (opcional)](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [Paso 4: crear propiedades](#create-properties) | IU de [!DNL Target] |
| [Paso 5: Actualice la implementación para incluir el parámetro `at_property`](#update-implementation) | [!DNL Target] interfaz de usuario, funciones de at.js o etiquetas en [!DNL Adobe Experience Platform] |
| [Paso 6: Especifique funciones y permisos](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## Acceso a Admin Console {#access-console}

Las tareas realizadas en [!DNL Adobe Admin Console for Enterprise] requieren acceso a la consola:

1. Utilice uno de los métodos siguientes:
   * En [!DNL Adobe Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Propiedades]** > **[!UICONTROL Asignar propiedades a espacios de trabajo]**.
   * Vaya a [https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/) y, a continuación, inicie sesión con Adobe ID si aún no lo ha hecho.
1. Si existe acceso a [!DNL Admin Console for Enterprise] para más de una organización, haga clic en el avatar del usuario en la esquina derecha de la barra de navegación superior y, a continuación, seleccione la organización deseada.

## Paso 1: Agregar usuarios (opcional) {#add-users}

Cuando se usa la nueva funcionalidad **[!UICONTROL Properties]**, toda la administración de usuarios debe realizarse en [!DNL Adobe Admin Console for Enterprise]. Se migrarán todos los usuarios existentes en [!DNL Target] de [!DNL Target] a [!DNL Admin Console for Enterprise].

1. [En Admin Console](#access-console), haga clic en la ficha **[!UICONTROL Usuarios]** en la parte superior de la página > **[!UICONTROL Agregar usuarios]** para crear usuarios nuevos o para editar los existentes.
1. Siga las instrucciones de [Administrar usuarios y grupos en Experience Cloud](https://helpx.adobe.com/es/enterprise/using/users.html).

## Paso 2: Crear un espacio de trabajo (perfil de producto) {#create-workspace}

Un espacio de trabajo (perfil de producto) permite que una organización asigne un conjunto de usuarios específico a un conjunto de propiedades específicas. En muchos aspectos, un espacio de trabajo es parecido a un grupo de informes en [!DNL Analytics].

Las organizaciones pueden empezar a aprovechar la funcionalidad de permisos de Enterprise creando nuevos espacios de trabajo en [!DNL Admin Console], asignando propiedades de [!DNL Target] a dichos espacios y moviendo a los usuarios de la configuración &quot;Workspace predeterminado&quot; a los nuevos espacios de trabajo de acceso limitado. Los clientes pueden utilizar estos espacios de trabajo para separar el acceso de equipos diferentes por región, unidad de negocio, sección de sitio o cualquier otro método que elijan. Los usuarios pueden formar parte de varios espacios de trabajo y pueden incluso tener diferentes roles en cada uno de ellos.

1. En [!DNL Admin Console], haga clic en **[!UICONTROL Productos]** y, a continuación, seleccione el nombre del producto deseado.

   ![workspace](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Cree el espacio de trabajo (perfil de producto) deseado:

   * **Acceso predeterminado:** todas las actividades existentes se combinarán en un solo proyecto llamado “Acceso predeterminado”. Esto no tendrá ningún impacto en los clientes. Todas las funciones de usuario y las funcionalidades se mantendrán exactamente igual que se encontraban antes este cambio.

     Todas las actividades creadas mediante [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] y [!DNL Target Classic] también formarán parte del espacio de trabajo “Acceso predeterminado”. Actualmente, los proyectos no se pueden mover de &quot;Acceso predeterminado&quot; a otro proyecto.

   * **Nuevos espacios de trabajo (perfiles de producto):** Para empezar a aprovechar la nueva funcionalidad de permisos, cree nuevos espacios de trabajo en [!DNL Admin Console for Enterprise] y asigne las propiedades [!DNL Target] a los espacios de trabajo.

1. Siga las instrucciones de [Crear y administrar configuraciones de producto](https://helpx.adobe.com/es/enterprise/help/manage-products-and-configurations.html).

>[!NOTE]
>
>Consulte los vídeos de formación que aparecen al final de este artículo para obtener más información sobre la configuración de espacios de trabajo.

### Obtener el ID de Workspace {#workspace-id}

Se debe pasar el identificador de área de trabajo para aprovechar los permisos de Enterprise en [las API de Target](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=es){target=_blank}.

1. En [Adobe Admin Console](https://adminconsole.adobe.com), haga clic en la ficha **[!UICONTROL Productos]** y, a continuación, haga clic en el producto en el menú de la izquierda para mostrar la lista PLC (espacio de trabajo).
1. Haga clic en el PLC (espacio de trabajo) deseado y luego busque el ID de &quot;perfiles&quot; en la URL, como se muestra a continuación.

   ![ID de trabajo](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## Paso 3: Crear grupos de usuarios (opcional) {#create-user-groups}

Se pueden crear grupos de usuarios, como desarrolladores, analistas, especialistas en marketing, ejecutivos, etc., y luego se pueden asignar privilegios en varios productos y espacios de trabajo de Adobe. Asignar a un nuevo miembro del equipo todos los privilegios adecuados en diferentes productos de Adobe puede ser tan fácil como agregar al miembro del equipo a un grupo de usuarios específico.

1. En Admin Console, haga clic en la ficha **[!UICONTROL Usuarios]** en la parte superior de la página > **[!UICONTROL Grupos de usuarios]** para crear grupos de usuarios nuevos o para editar los existentes.
1. Siga las instrucciones de [Administrar usuarios y grupos de una configuración de producto](https://helpx.adobe.com/es/enterprise/help/manage-products-and-configurations.html).

## Paso 4: Crear propiedades {#create-properties}

Las propiedades se habilitan agregando un par nombre/valor específico como parámetro con cualquier llamada ([!DNL Target] llamada, llamada API, etc.) a [!DNL Target]. Las propiedades pertenecen a canales específicos (web, móvil, correo electrónico y API/otros).

1. En [!DNL Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Propiedades]** para mostrar la lista **[!UICONTROL Propiedades]**.
1. Haga clic en **Crear propiedad** y rellene los campos:

   * **Nombre de propiedad (obligatorio):** Especifique un nombre descriptivo para la propiedad.
   * **Descripción:** especifique una descripción opcional para la propiedad.
   * **Canal:** Seleccione el canal deseado para esta propiedad: web, aplicación móvil, correo electrónico o API/otro (por ejemplo, un cuadro en la parte superior o una consola PlayStation).

1. Haga clic en **[!UICONTROL Copiar]** para copiar el código en el portapapeles. El código se usa en [Paso 5: actualice la implementación para incluir el parámetro at_property](#update-implementation).
1. Haga clic en **[!UICONTROL Guardar]** cuando termine.

>[!NOTE]
>
>Consulte los vídeos de formación que aparecen al final de este artículo para obtener más información sobre la creación de propiedades.

## Paso 5: Actualizar la implementación para incluir el parámetro at_property {#update-implementation}

Para usar la funcionalidad de permisos de usuario [!DNL Target], se debe agregar el parámetro `at_property` a cualquier llamada que acceda a [!DNL Target] ([!DNL Target] llamada, llamada API, etc.).

Para obtener el código de parámetro `at_property`:

1. Utilice el código de implementación que se copió en el portapapeles en [Paso 4: Crear propiedades](#create-properties). Si ese código no está disponible, consígalo de nuevo:

   1. En [!DNL Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Propiedades]** para mostrar la lista **[!UICONTROL Propiedades]**.
   1. Pase el puntero del ratón sobre la columna **[!UICONTROL Última actualización]** para que se muestre la propiedad deseada y haga clic en el icono **[!UICONTROL Código]** ( ![Icono de código](/help/main/assets/icons/Code.svg) ).

      ![Código de pase de propiedad](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. Haga clic con el botón derecho en el código de implementación resaltado para copiarlo en el portapapeles.

1. Actualice la implementación [!DNL Target] con el código de implementación obtenido en el paso anterior. Existen varias formas de actualizar la implementación de [!DNL Target]. Por ejemplo, puede usar los siguientes métodos para páginas web:

   * **Mediante un &quot;Parámetro personalizado&quot; en etiquetas en [!DNL Adobe Experience Platform]:** Para obtener más información, consulte [Agregar parámetros de mbox](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=es#add-mbox-params).
   * **Mediante la función targetPageParamsAll():** Coloque el siguiente código en las etiquetas `<head>`, encima de la referencia at.js.

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     Para obtener más información sobre cómo hacerlo con at.js, consulte [targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=es){target=_blank}.

## Paso 6: Especificar funciones y permisos {#specify-roles}

1. En Admin Console, haga clic en **[!UICONTROL Productos]** y, a continuación, seleccione el nombre del producto deseado.

   ![Workspace](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Haga clic en el nombre del perfil deseado (por ejemplo, Workspace predeterminado).

   ![Espacio de trabajo predeterminado](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. Haga clic en **[!UICONTROL Usuarios]**. La ficha **[!UICONTROL Usuarios]** muestra todos los usuarios de ese espacio de trabajo.

   ![usuarios de configuración](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. Select asigna la función de permisos deseada (Aprobador, Editor, Observador o Publicador) utilizando la lista desplegable de cada usuario en la columna **[!UICONTROL Función del producto]**. Para obtener la descripción de cada función, vea [Términos y definiciones](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

Para obtener más información, consulte [Administrar permisos y funciones de productos en Admin Console](https://helpx.adobe.com/es/enterprise/help/manage-permissions-and-roles.html).

## Vídeos de formación {#training-videos}

Los siguientes vídeos contienen más información sobre los conceptos mencionados en este artículo.

>[!NOTE]
>
>La interfaz de usuario del menú [!DNL Target] **[!UICONTROL Administración]** (anteriormente **[!UICONTROL Configuración]**) se ha rediseñado para proporcionar un rendimiento mejorado, reducir el tiempo de mantenimiento necesario al lanzar nuevas características y mejorar la experiencia del usuario en todo el producto. La información de los siguientes vídeos es, en general, correcta, pero las opciones pueden estar en ubicaciones ligeramente diferentes. Los vídeos actualizados se publicarán próximamente.

+++ Configuración de espacios de trabajo de Adobe Target (6:55)

Este vídeo explica cómo se crean espacios de trabajo:

* Acceso a Adobe Admin Console desde la interfaz de Adobe Target (3 métodos)
* Configure un espacio de trabajo en Adobe Admin Console:
  * Agregación de usuarios a espacios de trabajo
  * Agregación de propiedades a espacios de trabajo
* Explicación de los espacios de trabajo predeterminados

>[!VIDEO](https://video.tv.adobe.com/v/3421730?captions=spa)

+++

+++ Creación de propiedades en Adobe Target (3:05)

Este vídeo abarca los siguientes temas:

* Cómo crear una propiedad en la interfaz de.[!DNL Adobe Target]
* Cómo generar un token de propiedad para incluirlo en la implementación de la propiedad
* Los tres métodos de implementación:
  * Web
  * Aplicación móvil
  * Correo electrónico, cuadro superior o llamadas de API

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
