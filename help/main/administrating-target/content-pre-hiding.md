---
keywords: parpadeo, ocultar previamente, preocultación, personalización, implementación, antiparpadeo, VEC, compositor de experiencias visuales
description: Descubra cómo la preocultación de contenido reduce el parpadeo al ocultar solo las regiones que cambiará la personalización activa de Adobe Target, mediante una configuración de nivel de cuenta, una biblioteca de páginas ligera y controles por actividad.
title: Ocultamiento previo del contenido para experiencias personalizadas
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 97bd22453250c6025600854059d3d948781c4c63
workflow-type: tm+mt
source-wordcount: '594'
ht-degree: 1%
---
# Ocultamiento previo del contenido para experiencias personalizadas

Cuando un visitante carga una página, el contenido predeterminado puede aparecer brevemente y luego reemplazarse por contenido personalizado de [!DNL Adobe Target]. Ese interruptor visible se llama a menudo **parpadeo** y es un problema común de experiencia para los programas de personalización.

Con la preocultación de contenido puede administrar el parpadeo ocultando solo las partes de la página que personalizan sus actividades durante la carga de la página, de modo que los clientes vean menos parpadeo y menos tiempo de pantalla vacío.

Así es como funciona la preocultación de contenido, desde la cuenta predeterminada hasta la implementación de su página y las opciones por actividad.

1. Habilite la ocultación previa de contenido para su cuenta a fin de establecer el valor predeterminado global. Está desactivado de forma predeterminada. [Más información](#content-pre-hiding-enable-account)

1. Agregue la biblioteca de ocultamiento previo del contenido a `<head>` de todas las páginas donde ejecute actividades de personalización.

1. [!DNL Target] crea un conjunto de reglas a partir de las actividades activas de [!UICONTROL Compositor de experiencias visuales] y [!UICONTROL Compositor de experiencias mejorado]. El conjunto de reglas enumera selectores y regiones que la entrega puede cambiar.

   No se admiten las actividades de [!UICONTROL Compositor basado en formularios], el código personalizado y las experiencias de redireccionamiento.

1. La biblioteca recupera ese conjunto de reglas de la CDN de Adobe y oculta previamente los elementos coincidentes solo mientras el contenido personalizado aún se está cargando.

1. En **[!UICONTROL Objetivos y configuración]**, puede deshabilitar **[!UICONTROL ocultamiento previo de contenido]** para actividades individuales, pero solo si está habilitado en el nivel de cuenta. [Más información](#content-pre-hiding-activity)

## Habilite la ocultación previa de contenido para su instancia {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Para habilitar la ocultación previa de contenido para la instancia, debe ser **administrador**.

La preocultación de contenido está desactivada en la instancia hasta que se activa. Use **[!UICONTROL Administración]** > **[!UICONTROL Implementación]** para activar la función, establecer valores predeterminados y acceder a la descarga para su equipo de implementación.

1. En [!DNL Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Implementación]**.

1. En el menú **[!UICONTROL Ocultamiento previo del contenido]**, habilite la opción Ocultamiento previo del contenido.

   ![](assets/content-pre-hiding-1.png)

1. Si es necesario, actualice el **[!UICONTROL tiempo de espera de ocultamiento previo]** en segundos.

1. Haga clic en **[!UICONTROL Guardar]**. Esto aplicará la configuración de administración de parpadeo a la instancia.

1. Una vez habilitado, haga clic en **[!UICONTROL Descargar]** y luego agregue el archivo a la página `<head>` para que se cargue antes de [!DNL at.js] o de [!DNL Web SDK]. Para obtener instrucciones de implementación completas, consulte [Contenido preocultado de SDK](https://experienceleague.adobe.com/es/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

La instancia ahora utiliza la configuración de tiempo de espera y ocultamiento previo del contenido guardado como predeterminada para las actividades de inclusión.

## Habilite la ocultación previa de contenido para su actividad {#content-pre-hiding-activity}

Con la preocultación habilitada para tu instancia, elige si cada actividad la usa en **[!UICONTROL Objetivos y configuración]**. Las actividades para las que habilita la preocultación se incluyen en el comportamiento de destino cuando están activas.

A continuación, [!DNL Target] crea un conjunto de reglas ligeras a partir de actividades activas creadas en el [!UICONTROL Compositor de experiencias visuales] (VEC), en las que se describen los selectores y las áreas que la entrega puede cambiar.

Cuando crea o edita una actividad:

1. Acceda a la actividad para la que desea activar la opción de ocultamiento previo.

1. Acceda a la lista desplegable **[!UICONTROL Editar actividad]** y seleccione **[!UICONTROL Editar objetivos y configuración]**.

   ![](assets/content-pre-hiding-3.png)

1. En el menú **[!UICONTROL Ocultamiento previo del contenido]**, active la opción **[!UICONTROL Habilitar ocultamiento previo del contenido]** para activar o desactivar esta actividad de ocultamiento previo.

   ![](assets/content-pre-hiding-4.png)

1. Una vez finalizado, haga clic en **[!UICONTROL Guardar y cerrar]**.

Después de guardar y como las actividades se activan o desactivan, el conjunto de reglas se actualiza para que la ocultación previa permanezca alineada con lo que realmente se entrega, sin ediciones en el código de página para cada lanzamiento.

En el lado del visitante, la biblioteca recupera ese conjunto de reglas de la CDN de Adobe en cada carga de página y preoculta los elementos coincidentes solo cuando es necesario hasta que el contenido personalizado está listo.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
