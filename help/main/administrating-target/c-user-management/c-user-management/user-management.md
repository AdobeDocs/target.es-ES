---
keywords: agregar usuario;administrar usuario;permisos de usuario
description: Obtenga información sobre cómo usar [!DNL Adobe Admin Console] para administrar usuarios y sus permisos y derechos en [!DNL Adobe Target Standard].
title: Administrar usuarios
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 19%
---
# Administrar usuarios {#manage-users}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a saber qué instrucciones de administración de usuarios se aplican a la organización y cómo agregar usuarios, crear grupos de usuarios y asignar funciones y permisos para [!DNL Target Standard] en [!DNL Adobe Admin Console].

>[!ENDSHADEBOX]

Los usuarios se agregan y sus permisos se administran en [!DNL Adobe Admin Console]. Las instrucciones dependen de la licencia de la organización: [!DNL Target Standard] administra usuarios, mientras que [!DNL Target Premium] administra **[!UICONTROL Propiedades]** y **[!UICONTROL Permisos]** de la empresa.

{{permissions-update}}

>[!NOTE]
>
>La funcionalidad **[!UICONTROL Propiedades]** y **[!UICONTROL Permisos]** está disponible como parte de la solución [!DNL Target Premium]. No están disponibles en [!DNL Target Standard] sin una licencia de [!DNL Target Premium]. Para obtener más información sobre las características avanzadas de [!DNL Target] Premium, consulte [Target Premium](/help/main/c-intro/intro.md#premium).

## Qué instrucciones se aplican {#license}

Para saber si la organización dispone de una licencia Standard o Premium, haga clic en el vínculo **[!UICONTROL Administración]** en la parte superior de la interfaz de usuario de [!DNL Target]:

| Licencia | Fichas de la interfaz de usuario de [!DNL Target] | Instrucciones |
|---|---|---|
| [!DNL Target Standard] | Aparecerá la ficha **[!UICONTROL Usuarios]** (**[!UICONTROL Administración]** > **[!UICONTROL Usuarios]**). La ficha **[!UICONTROL Propiedades]** no aparece (**[!UICONTROL Administración]** > **[!UICONTROL Propiedades]**). | Siga las instrucciones de las secciones siguientes de esta página para agregar usuarios y asignar permisos en [!DNL Adobe Admin Console]. |
| [!DNL Target Premium] | Aparecerá la ficha **[!UICONTROL Propiedades]** (**[!UICONTROL Administración]** > **[!UICONTROL Propiedades]**). La ficha **[!UICONTROL Usuarios]** no aparece (**[!UICONTROL Administración]** > **[!UICONTROL Usuarios]**). | Siga las instrucciones de [Permisos de usuario de empresa](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) y [Configurar permisos de empresa](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md) para agregar usuarios y asignar permisos en [!DNL Adobe Admin Console]. |

La siguiente ilustración muestra la página **[!UICONTROL Administración]** para una cuenta [!DNL Target Premium]:

![Pestaña Administración](/help/main/administrating-target/assets/premium.png)

## Usuarios en [!DNL Target Standard] {#standard-users}

Los usuarios y permisos de una cuenta de [!DNL Target Standard] se administran en [!DNL Adobe Admin Console]. La interfaz de usuario [!DNL Target] enumera los usuarios actuales, pero estos se agregan y administran en Admin Console.

Para obtener información detallada sobre la administración de usuarios y permisos, consulte [Administrar productos y perfiles](https://helpx.adobe.com/es/enterprise/using/manage-products-and-profiles.html).

Al comenzar con [!DNL Adobe Target], los identificadores (que terminan en Adobe.com) se rellenan previamente en la cuenta [!DNL Adobe Experience Cloud]. Estos identificadores son para miembros de equipos de [!DNL Adobe], para que puedan ayudar con la nueva cuenta y con el uso de [!DNL Adobe Target]. Para obtener ayuda, póngase en contacto con los equipos de Adobe de la forma habitual.

De manera predeterminada, todos los usuarios de [!DNL Target] comienzan con los permisos de **[!UICONTROL Observer]**.

Los usuarios administradores se han identificado en la lista **[!UICONTROL Usuarios]**. Para cambiar un nivel de acceso, póngase en contacto con uno de los usuarios administradores del sistema.

## Ver información de usuario en [!DNL Target] {#view-users}

La interfaz de usuario [!DNL Target] enumera los usuarios actuales, incluidos sus roles por área de trabajo y direcciones de correo electrónico. Para ver la página **[!UICONTROL Usuarios]**, haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Usuarios]**.

>[!NOTE]
>
>Para administrar usuarios existentes o agregar nuevos usuarios, usa **[!UICONTROL Adobe Admin Console]**, tal como se explica en las secciones siguientes.

## Acceda a la [!DNL Adobe Admin Console] {#access}

Las tareas que administran los usuarios se realizan en [!DNL Adobe Admin Console]. Para acceder a la consola:

1. Utilice uno de los métodos siguientes:
   * En [!DNL Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Usuarios]** > **[!UICONTROL Administración de usuarios]**.
   * Vaya a [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/) y, a continuación, inicie sesión con Adobe ID si aún no lo ha hecho.
1. Si existe acceso a [!DNL Admin Console for Enterprise] para más de una organización, haga clic en el avatar del usuario en la esquina derecha de la barra de navegación superior y, a continuación, seleccione la organización deseada.

## Agregar usuarios {#add-users}

Toda la administración de usuarios debe realizarse en [!DNL Adobe Admin Console for Enterprise]. Se migrarán todos los usuarios existentes en [!DNL Target] de [!DNL Target] a [!DNL Admin Console for Enterprise].

1. [En Admin Console](#access), haga clic en **[!UICONTROL Usuarios]** > **[!UICONTROL Usuarios]** para crear usuarios nuevos o para editar los existentes.
1. Siga las instrucciones de [Administrar usuarios y grupos en Experience Cloud](https://helpx.adobe.com/es/enterprise/using/users.html).

## Crear grupos de usuarios {#user-groups}

Se pueden crear grupos de usuarios, como desarrolladores, analistas, especialistas en marketing, ejecutivos, etc., y luego se pueden asignar privilegios en varios productos y espacios de trabajo de [!DNL Adobe]. Asignar a un nuevo miembro del equipo todos los privilegios adecuados en los distintos productos de [!DNL Adobe] puede ser tan fácil como agregar al miembro del equipo a un grupo de usuarios específico.

1. [En Admin Console](#access), haga clic en **[!UICONTROL Usuarios]** > **[!UICONTROL Grupos de usuarios]** para crear grupos de usuarios nuevos o para editar los existentes.
1. Siga las instrucciones de [Administrar usuarios y grupos en Experience Cloud](https://helpx.adobe.com/es/enterprise/using/users.html).

## Especificar funciones y permisos {#roles-permissions}

Solo los administradores del sistema pueden establecer roles de usuario en [!DNL Target]. Por ejemplo, un usuario aprobador de **[!UICONTROL Standard]** no puede cambiar un observador a un aprobador sin tener también [!DNL Experience Cloud] derechos de administrador.

Los usuarios administradores del sistema deben agregar usuarios al sistema. Los usuarios no se agregan automáticamente. Reciben una invitación por correo electrónico desde [!DNL Experience Cloud] y deben confirmar su dirección de correo electrónico para que se registre su cuenta.

>[!NOTE]
>
>Para ver actividades en [!DNL Target], los usuarios deben estar asignados directamente a un área de trabajo con al menos la función **[!UICONTROL Observer]**. La asignación a través de grupos de usuarios por sí sola es insuficiente. En general, se recomienda otorgar a los usuarios acceso al espacio de trabajo predeterminado.

1. [En Admin Console](#access), haga clic en **[!UICONTROL Productos]** y, a continuación, seleccione el nombre del producto deseado.
1. Haga clic en el espacio de trabajo deseado (por ejemplo, Espacio de trabajo predeterminado).

   La ficha **[!UICONTROL Usuarios]** muestra todos los usuarios de ese espacio de trabajo.

1. Select ha agregado la función de permisos deseada (**[!UICONTROL Aprobador]**, **[!UICONTROL Editor]**, **[!UICONTROL Observador]** o **[!UICONTROL Publicador]**) mediante la lista desplegable de cada usuario en la columna **[!UICONTROL Función del producto]**.

   | Función | Descripción |
   |---|---|
   | **[!UICONTROL Aprobador]** | Puede crear, editar y activar o detener actividades. |
   | **[!UICONTROL Editor]** | puede crear y editar actividades antes de que estén activas, pero no puede aprobar el lanzamiento de una actividad. |
   | **[!UICONTROL Observador]** | Puede ver actividades, pero no puede crearlas o editarlas. |
   | **[!UICONTROL Editor]** | Similar a la función **[!UICONTROL Observer]** (puede ver actividades, pero no puede crearlas o editarlas). Sin embargo, el rol **[!UICONTROL Publicador]** tiene el permiso adicional de activar actividades. |

Para obtener más información, consulte [Administrar permisos y funciones de productos en Admin Console](https://helpx.adobe.com/es/enterprise/help/manage-permissions-and-roles.html).

## Resolución de problemas de la administración de usuarios {#troubleshoot-user-management}

En esta sección se describe un problema que se puede producir al administrar usuarios en [!DNL Target] y por qué ocurre.

* **Un usuario invitado no aparece en la lista Usuarios.**

  Un usuario invitado a [!DNL Target] no aparecerá en la lista de **[!UICONTROL Usuarios]** (**[!UICONTROL Administración]** > **[!UICONTROL Usuarios]**) hasta que el usuario inicie sesión con su cuenta de [!DNL Adobe Experience Cloud] y luego inicie sesión en [!DNL Target Standard] o [!DNL Target Premium].

## Vídeo de formación {#training-video}

+++ Configuración de espacios de trabajo de Adobe Target

Se tratan los siguientes temas:

* Acceso a Adobe Admin Console desde la interfaz de Adobe Target (tres métodos)
* Configure un espacio de trabajo en Adobe Admin Console:
  * Agregación de usuarios a espacios de trabajo
  * Agregación de propiedades a espacios de trabajo
* Explicación de los espacios de trabajo predeterminados

La interfaz de usuario del menú [!DNL Target] **[!UICONTROL Administración]** (anteriormente **[!UICONTROL Configuración]**) se ha rediseñado para proporcionar un rendimiento mejorado, reducir el tiempo de mantenimiento necesario al lanzar nuevas características y mejorar la experiencia del usuario en todo el producto. La información que aparece en el siguiente vídeo es, en general, correcta, pero las opciones pueden estar en ubicaciones ligeramente diferentes. Los vídeos actualizados se publicarán próximamente.

>[!VIDEO](https://video.tv.adobe.com/v/3421730?captions=spa)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
