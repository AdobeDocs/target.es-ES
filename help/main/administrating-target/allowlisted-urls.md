---
keywords: lista de permitidos;oferta remota;administración;patrones de URL;validación;actividades;ofertas;comodín;regex
description: Obtenga información sobre cómo ver, buscar, agregar y eliminar direcciones URL incluidas en la lista de permitidos para ofertas remotas en la sección Administración de Adobe Target, incluido el comportamiento de validación y el ámbito de toda la cuenta.
title: URL INCLUIDAS EN LA LISTA DE PERMITIDOS
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# URL INCLUIDAS EN LA LISTA DE PERMITIDOS {#allowlisted-urls}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a ver, buscar, agregar y eliminar los patrones de URL incluidos en la lista de permitidos para ofertas remotas.

>[!ENDSHADEBOX]

Las direcciones URL incluidas en la lista de permitidos definen los patrones de direcciones URL de confianza en los que una organización puede crear y ejecutar experiencias de [!DNL Adobe Target], incluso cuando se utilizan ofertas remotas o de redireccionamiento. La lista funciona junto con [administración de hosts](/help/main/administrating-target/hosts.md) y [entornos](/help/main/administrating-target/environments.md), pero se aplica específicamente a los patrones de URL de ofertas remotas permitidos y a las validaciones relacionadas.

Para administrar las direcciones URL incluidas en la lista de permitidos, haga clic en **[!UICONTROL Administración]** > **[!UICONTROL URL Incluidas en la lista de permitidos]**.

![Página de direcciones URL Incluidas en la lista de permitidos que muestra la lista de direcciones URL, el campo de búsqueda y Agregar control de URL](../administrating-target/assets/allowlist-1.png)

## Administración de direcciones URL incluidas en la lista de permitidos {#add-url}

La tabla principal enumera cada patrón incluido en la lista de permitidos en una sola columna. Las entradas compatibles pueden incluir direcciones URL exactas, rutas comodín u otros formatos de patrón que la organización acepte para experiencias remotas.

Para agregar una dirección URL:

1. Haga clic en **[!UICONTROL Agregar URL]**.

   ![](../administrating-target/assets/allowlist-2.png)

1. En el cuadro de diálogo, introduzca la dirección URL o el patrón que debe permitir la organización.

   ![](../administrating-target/assets/allowlist-3.png)

1. Guarde los cambios.

   Una vez incluido en la lista de permitidos el patrón, los usuarios pueden crear o ejecutar actividades y ofertas que dependan de esa dirección URL, según las otras reglas de [!DNL Target].

Para buscar en la lista, use el campo **[!UICONTROL Buscar direcciones URL]** para filtrar la tabla.

Para eliminar una dirección URL, busca la fila del patrón que ya no se necesita y haz clic en el icono ![Eliminar](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg).

![](../administrating-target/assets/allowlist-4.png)
