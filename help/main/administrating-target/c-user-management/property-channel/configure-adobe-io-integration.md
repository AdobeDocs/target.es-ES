---
keywords: integración; funciones; permisos de usuario; admin console
description: Obtenga información sobre cómo conceder acceso a integraciones de Adobe I/O existentes a todos los espacios de trabajo con la función deseada en Adobe Target.
title: Conceder acceso a las integraciones de Adobe I/O a espacios de trabajo y asignar funciones
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 16%
---
# Conceder acceso a las integraciones de Adobe I/O a espacios de trabajo y asignar funciones {#grant-io-access}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a conceder acceso a las integraciones de Adobe I/O existentes a los espacios de trabajo de una organización y a asignarles un rol en [!DNL Target Premium].

>[!ENDSHADEBOX]

**[!UICONTROL Permisos de empresa]** permite que los clientes de [!DNL Target] usen una sola organización, pero dividirla en espacios de trabajo para diferentes equipos o flujos de trabajo. La función facilita la escala efectiva de los programas de optimización entre los equipos.

>[!NOTE]
>
>La funcionalidad Propiedades y Permisos está disponible como parte de la solución [Target Premium](/help/main/c-intro/intro.md#premium). No están disponibles en [!DNL Target Standard] sin una licencia de [!DNL Target Premium].

## Acción necesaria {#action-needed}

Los clientes que actualmente utilizan API para operaciones de CRUD en recursos (actividades, audiencias, ofertas e informes) en todos los espacios de trabajo deben conceder su acceso de integración de Adobe I/O existente a todos los espacios de trabajo con la función deseada, según el caso de uso. Para ello, seleccione cada [!DNL Target] **[!UICONTROL Perfil de producto]** en [!DNL Adobe Admin Console] y agregue las integraciones en la pestaña **[!UICONTROL Integración]**. Antes de la versión de septiembre, todas las integraciones operaban con acceso de **[!UICONTROL Aprobador]**, independientemente de la opción que se realice en la lista desplegable **[!UICONTROL Función del producto]**. Ahora se puede elegir la función deseada.

>[!NOTE]
>
>Si no se realiza esta acción, después de la versión de [!DNL Target] de septiembre de 2019 de, los controles de acceso se activan y el acceso se limita al espacio de trabajo predeterminado, si es así como está configurada actualmente la organización. No hay ninguna reacción adversa a la configuración de integraciones por adelantado, por lo que cuanto antes se realice este cambio, mejor. En función del número de espacios de trabajo de la organización, este proceso tarda solo unos clics en añadir una integración existente en espacios de trabajo con la función deseada.

## Conceder acceso y asignar funciones {#grant-access}

1. Abra **[Adobe Admin Console](https://adminconsole.adobe.com)**.

1. Haga clic en la ficha **[!UICONTROL Productos]** y, a continuación, seleccione el nombre del producto deseado.

   ![Elija el producto en Adobe Admin Console](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. Seleccione el espacio de trabajo (Perfil de producto) deseado.

   ![Seleccione el perfil de producto](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. Haga clic en la ficha **[!UICONTROL Integraciones]**.

1. (Condicional) Para agregar una nueva integración, haga clic en **[!UICONTROL Agregar integración]**, seleccione la integración que desee y haga clic en **[!UICONTROL Guardar]**.

1. En la lista desplegable **[!UICONTROL Función del producto]**, seleccione la función que desee para ese área de trabajo. Para obtener la descripción de cada función, vea [Términos y definiciones](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
