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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 0%
---
# Ocultamiento previo del contenido para experiencias personalizadas {#content-pre-hiding}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cómo la ocultación previa de contenido reduce el parpadeo y cómo habilitarlo para una cuenta y actividades individuales.

>[!ENDSHADEBOX]

Cuando un visitante carga una página, el contenido predeterminado puede aparecer brevemente y luego reemplazarse por contenido personalizado de [!DNL Adobe Target]. Este conmutador visible se denomina con frecuencia **parpadeo** y es un problema común de experiencia para los programas de personalización.

La preocultación de contenido administra el parpadeo ocultando únicamente las partes de la página que las actividades personalizan durante la carga de la página, de modo que los clientes ven menos parpadeo y menos tiempo de pantalla vacío.

## Funcionamiento de la preocultación de contenido

La preocultación de contenido funciona desde la cuenta predeterminada a través de la implementación de página y las opciones por actividad:

1. La preocultación de contenido está habilitada para que la cuenta establezca el valor predeterminado global. Está desactivado de forma predeterminada. Para obtener más información, consulte [Habilitar la ocultación previa de contenido en la cuenta](#content-pre-hiding-enable-account).
1. La biblioteca de ocultamiento previo del contenido se agrega a `<head>` de todas las páginas donde se ejecutan las actividades de personalización.
1. [!DNL Target] crea un conjunto de reglas a partir de las actividades activas de **[!UICONTROL Compositor de experiencias visuales]** y **[!UICONTROL Compositor de experiencias mejorado]**. El conjunto de reglas enumera los selectores y las regiones que puede cambiar la entrega. No se admiten las actividades de **[!UICONTROL Compositor basado en formularios]**, código personalizado ni experiencias de redireccionamiento.
1. La biblioteca recupera ese conjunto de reglas de la CDN de Adobe y preoculta los elementos coincidentes solo mientras se sigue cargando el contenido personalizado.
1. En **[!UICONTROL Objetivos y configuración]**, la ocultación previa de **[!UICONTROL contenido]** se puede deshabilitar para actividades individuales, pero solo si está habilitada en el nivel de cuenta. Para obtener más información, consulte [Habilitar la ocultación previa de contenido para una actividad](#content-pre-hiding-activity).

## Habilitar la ocultación previa de contenido para la cuenta {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Solo un **administrador** puede habilitar la ocultación previa de contenido para la instancia.

La preocultación de contenido está desactivada para la instancia hasta que está habilitada. Use **[!UICONTROL Administración]** > **[!UICONTROL Implementación]** para activar la característica, establecer los valores predeterminados y acceder a la descarga para el equipo de implementación.

1. En [!DNL Target], haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Implementación]**.
1. En el menú **[!UICONTROL Ocultamiento previo del contenido]**, habilite la opción Ocultamiento previo del contenido.

   ![](assets/content-pre-hiding-1.png)

1. Si es necesario, actualice el **[!UICONTROL tiempo de espera de ocultamiento previo]** en segundos.
1. Haga clic en **[!UICONTROL Guardar]** para aplicar la configuración de administración de parpadeo a la instancia.
1. Haga clic en **[!UICONTROL Descargar]** y, a continuación, agregue el archivo a la página `<head>` para que se cargue antes de [!DNL at.js] o de [!DNL Web SDK]. Para obtener instrucciones de implementación completas, consulte [Contenido preocultado de SDK](https://experienceleague.adobe.com/es/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

La instancia ahora utiliza la configuración de tiempo de espera y preocultación del contenido guardado como predeterminada para las actividades de inclusión.

## Habilitar la ocultación previa del contenido para una actividad {#content-pre-hiding-activity}

Con la preocultación habilitada para la instancia, cada actividad puede incluirse o excluirse en **[!UICONTROL Objetivos y configuración]**. Las actividades que tienen habilitada la preocultación se incluyen en el comportamiento de destino cuando están activas. A continuación, [!DNL Target] crea un conjunto de reglas ligeras a partir de las actividades activas creadas en el **[!UICONTROL Compositor de experiencias visuales]** (VEC), que describe los selectores y las áreas que la entrega puede cambiar.

Al crear o editar una actividad:

1. Abra la actividad para habilitar la opción de ocultamiento previo para.
1. Haga clic en el menú desplegable **[!UICONTROL Editar actividad]** y seleccione **[!UICONTROL Editar objetivos y configuración]**.

   ![](assets/content-pre-hiding-3.png)

1. En el menú **[!UICONTROL Ocultamiento previo del contenido]**, active la opción **[!UICONTROL Habilitar ocultamiento previo del contenido]** para activar o desactivar la ocultación previa de la actividad.

   ![](assets/content-pre-hiding-4.png)

1. Haga clic en **[!UICONTROL Guardar y cerrar]**.

Una vez guardada la actividad y a medida que las actividades se activan o desactivan, el conjunto de reglas se actualiza para que la preocultación permanezca alineada con lo que realmente se entrega, sin ediciones en el código de página para cada lanzamiento. En el lado del visitante, la biblioteca recupera el conjunto de reglas de la CDN de Adobe en cada carga de página y preoculta los elementos coincidentes solo cuando es necesario hasta que el contenido personalizado está listo.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
