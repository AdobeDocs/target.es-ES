---
keywords: informe;informes;informes;solución de experience cloud;huso horario;zona horaria;moneda;excluir direcciones IP;alza estimada de ingresos;ingresos;alza de ingresos;prioridades específicas;específicas
description: Use [!DNL Target], [!DNL Adobe Analytics] o [!DNL Adobe Customer Journey Analytics] como fuente de informes, especifique el formato predeterminado de zona horaria y moneda, agregue direcciones IP para excluir de los informes, etc.
title: Configurar la creación de informes en [!DNL Target]
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# Configurar la creación de informes en [!DNL Target] {#reporting}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar los informes de toda la cuenta: la solución de informes, la zona horaria y la moneda, las direcciones IP que se excluirán, el alza estimada de ingresos y las prioridades específicas.

>[!ENDSHADEBOX]

Configure las opciones generales utilizadas en los informes de [!DNL Adobe Target]. Esta configuración se aplica a toda la cuenta de [!DNL Target].

{{permissions-update}}

Para obtener acceso a la página de configuración de **[!UICONTROL Informes]**, haga clic en **[!UICONTROL Administración]** > **[!UICONTROL Informes].**

>[!NOTE]
>
>La zona horaria, la moneda y las direcciones IP para excluir la configuración se aplican a las actividades que usan informes de [!DNL Target]. Esta configuración no se aplica a las actividades que usan [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) o [!DNL Customer Journey Analytics] como fuente de informes.

![Página de informes](/help/main/administrating-target/assets/reporting.png)

En esta página, además de la [solución de informes](#solution), están disponibles las siguientes opciones de configuración:

* **Zona horaria para los informes:** Especifique la zona horaria que se utilizará para los informes.
* **Moneda para informe:** Especifique la moneda que se usará para informe.
* **IP que se excluirán de los datos de informes de [!DNL Target]:** Especifique las direcciones IP que se excluirán de los datos de informes; para ello, introduzca cada dirección IP en una nueva línea. Por ejemplo, la exclusión de las direcciones internas de la empresa ayuda a garantizar que los datos de los informes reflejen las interacciones de los clientes en el sitio web.
* **Mostrar el alza estimada de ingresos:** El alza estimada de ingresos se puede mostrar cuando se introduce un valor monetario para la meta. [!DNL Target] puede estimar el aumento de ingresos que se lograría si todos los usuarios vieran la experiencia ganadora. La característica de alza estimada está deshabilitada de manera predeterminada.

  Solo los usuarios administradores de [!DNL Experience Cloud] pueden habilitar o deshabilitar esta característica. Cuando el alza estimada está desactivada, los campos correspondientes no aparecen en la interfaz. Si se deshabilita la función, no se perderán datos, incluidos los utilizados para las estimaciones, porque las estimaciones se basan en datos que se recopilan independientemente de si la función está habilitada o no. Para obtener más información, consulte [Aumento estimado de ingresos](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

* **Habilitar prioridades específicas:** Permite las entradas de prioridad numéricas de 0 a 999. Según la configuración, la interfaz de usuario y las opciones de **[!UICONTROL Prioridad]** varían: la configuración heredada de Baja, Medium o Alta está disponible o se pueden habilitar prioridades específicas de 0 a 999.

  La prioridad se utiliza si se asignan varias actividades a la misma ubicación con el mismo público. Si se asignan dos o más actividades a una ubicación, se mostrará la actividad con la prioridad más alta.

## Solución de informes {#solution}

Establezca las opciones que determinan qué datos se utilizan para los resultados y los informes.

Select usa el origen de informes para las actividades: [!DNL Target], [!DNL Adobe Analytics] o [!DNL Adobe Customer Journey Analytics]. También se puede seleccionar la fuente de informes por actividad en el flujo de trabajo guiado de tres partes al crear la actividad.

La configuración de nivel de cuenta determina qué actividades se pueden crear y activar:

| Configuración de nivel de cuenta | Actividades que se pueden crear y activar |
|---|---|
| **[!DNL Adobe Target]** | Actividades que usan informes de [!DNL Target] |
| **[!DNL Adobe Analytics]** | Actividades que usan informes de [!DNL Analytics] (A4T) |
| **[!DNL Adobe Customer Journey Analytics]** | Actividades que usan informes de [!DNL Customer Journey Analytics] |
| **[!UICONTROL Select por actividad]** | Cualquier actividad compatible con la fuente de informes seleccionada para ella |

Para usar una actividad con una fuente de informes diferente a la configuración de nivel de cuenta, cambia la configuración a **[!UICONTROL Select por actividad]**.

Algunos tipos de actividades tienen excepciones:

* **[!UICONTROL Automated Personalization]** (AP): la creación y la activación están permitidas independientemente de la fuente de informes seleccionada. No se admiten actividades AP cuando se elige [!DNL Analytics] ([Adobe Analytics como fuente de informes para Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)) o [!DNL Customer Journey Analytics] ([Adobe Customer Journey Analytics como fuente de informes](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)) para una actividad. Incluso cuando cualquiera de ellos se especifica como fuente de informes, [!DNL Target] se usa como fuente de informes para actividades AP.
* **[!UICONTROL Segmentación automática]**: la creación y la activación están permitidas independientemente de la fuente de informes seleccionada en el nivel de cuenta. Las actividades de segmentación automática no son compatibles cuando [!DNL Customer Journey Analytics] se elige como fuente de informes para una actividad. Cuando [!DNL Customer Journey Analytics] se especifica como el origen de informes para las actividades de segmentación automática, [!DNL Target] o [!DNL Analytics] se pueden usar como el origen de informes.
* **[!UICONTROL Asignación automática]**: estas actividades pueden usar [!DNL Customer Journey Analytics] como fuente de informes. Ver [Crear una actividad que use [!DNL Customer Journey Analytics] como fuente de informes](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source).

Para obtener una matriz de las actividades compatibles, consulte [Tipos de actividades compatibles](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA) para [!DNL Analytics] (A4T) y [Tipos de actividades compatibles](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities) para [!DNL Customer Journey Analytics].

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
