---
keywords: Analytics como fuente de informes;a4t;A4T;requisitos
description: Obtenga información sobre cómo configurar los requisitos de cuenta de usuario necesarios para crear una actividad basada en Adobe Analytics en Adobe [!DNL Target] mediante Analytics for [!DNL Target] (A4T).
title: Requisitos de permisos de usuario
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 6%
---
# Requisitos de permisos de usuario {#a4t-permissions}

>[!BEGINSHADEBOX]

**En esta página:** Conozca los requisitos de cuenta de usuario para crear una actividad basada en [!DNL Adobe Analytics] en [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

La creación de una actividad basada en [!DNL Analytics] en [!DNL Target] requiere una cuenta de usuario de [!DNL Analytics] y una cuenta de usuario de [!DNL Target]. Ambas cuentas deben configurarse antes de poder seleccionar un grupo de informes al definir una actividad [!DNL Analytics]. En la tabla siguiente se resumen los requisitos, y las secciones posteriores describen cómo cumplirlos.

| Producto | Requisito |
|---|---|
| [!DNL Adobe Experience Cloud] | Las cuentas de usuario [!DNL Analytics] y [!DNL Target] están vinculadas a Adobe ID, y el usuario es miembro de uno o más grupos [!DNL Experience Cloud] que tienen acceso a [!DNL Analytics] y [!DNL Target]. |
| [!DNL Adobe Analytics] | El usuario tiene acceso al grupo de informes y se concede acceso al grupo [!DNL Web Services Access]. |
| [!DNL Adobe Target] | No se necesitan privilegios adicionales. |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

Las siguientes tareas vinculan las cuentas de usuario y configuran la pertenencia a grupos. Complételos en [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com).

### Vinculación de cuentas de soluciones a Adobe ID

Las cuentas de usuario [!DNL Analytics] y [!DNL Target] deben estar vinculadas a Adobe ID.

Para obtener más información, consulte [Organizaciones y vinculación de cuentas](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=es).

### Configuración del abono a grupos de Experience Cloud

El usuario debe ser miembro de uno o más [!DNL Experience Cloud] grupos que tengan acceso a [!DNL Analytics] y [!DNL Target].

Para obtener más información, consulte [Administrar usuarios y productos de Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=es).

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

Para utilizar A4T en un grupo de informes determinado, el usuario debe tener acceso a ese grupo de informes y se debe conceder acceso al grupo [!DNL Web Services Access]. Los siguientes pasos verifican el acceso al grupo de informes y configuran el acceso de grupo.

1. En **[!UICONTROL Admin Console]**, haga clic en un perfil de producto de **[!DNL Analytics]** y luego haga clic en la ficha **[!UICONTROL Permisos]**. La pestaña enumera los grupos de informes a los que el perfil tiene acceso.

1. Asegúrese de que el grupo de informes que se va a usar en [!DNL Target] sea uno de los grupos de informes enumerados en el perfil de producto del usuario.

   La siguiente ilustración muestra un perfil de producto que tiene acceso a todos los grupos de informes:

   ![Ficha Permiso de Admin Console](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. Configure el acceso al grupo **[!UICONTROL Acceso a servicios web]**. Se requiere este acceso para usar [!DNL Analytics] como el origen de informes para [!DNL Target].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
