---
keywords: Target;informes;configuración de informes;pedidos extremos;valores extremos
description: Aprenda a excluir los valores extremos de los informes que se ven afectados en Adobe [!DNL Target], de modo que algunos pedidos inusuales no afecten a los resultados de la actividad.
title: ¿Cómo se excluyen los valores extremos en los informes?
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# Excluir valores extremos {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**En esta página:** Descubra cómo se marcan los valores de pedidos extremos en los informes [!DNL Adobe Target] y cómo excluirlos de los datos del informe.

>[!ENDSHADEBOX]

Excluir valores extremos evita que algunos pedidos inusuales afecten a los resultados de una actividad en [!DNL Adobe Target] informes. Un ejemplo de pedido inusual es un entrenador que compra uniformes para todo un equipo, a diferencia de los compradores individuales que compran uniformes individuales.

>[!NOTE]
>
>El indicador **[!UICONTROL Excluir valores extremos]** solo está disponible para actividades con los tipos de métrica **[!UICONTROL Ingresos]** y **[!UICONTROL Participación]**.

## Cómo se marcan los valores extremos

[!DNL Target] marca automáticamente los valores extremos, según las siguientes reglas. Puede alternar entre mostrar y excluir los valores marcados en los informes.

* Los valores extremos de una actividad se excluyen una vez que la actividad se ha ejecutado durante una hora o ha recibido 15 pedidos, lo que suceda primero.
* Un valor es extremo cuando hay más de 3 desviaciones estándar por encima o por debajo del valor de pedido promedio. El cálculo utiliza el último mes de datos, hasta el momento en que se realiza.
* El valor de pedido de un pedido marcado se reemplaza por el valor de pedido promedio de la experiencia del último mes, excluyendo los extremos. El pedido también se marca como extremo en el informe **[!UICONTROL Detalles del pedido]** y en la descarga de CSV para obtener resultados diarios.

## Cuándo utilizar el filtro

El filtro es especialmente útil con RPV. RPV combina tasa de conversión y valor de pedido promedio, lo que a menudo expone la volatilidad de ambas métricas. Si utiliza RPV y los pedidos no parecen estar distribuidos de forma normal, la aplicación del filtro de pedidos extremos puede producir resultados más normales.

## Exclusión de valores extremos de los informes

Active la opción **[!UICONTROL Excluir valores extremos]** en la configuración del informe de la actividad.

1. Abra una actividad con el tipo de métrica **[!UICONTROL Ingresos]** o **[!UICONTROL Participación]** y haga clic en la ficha **[!UICONTROL Informes]**.
1. Haga clic en el icono **[!UICONTROL Configuración de informes]** ( ![icono Configuración de informes](/help/main/assets/icons/Setting.svg) ) para abrir el cuadro de diálogo **[!UICONTROL Configuración]**.

   ![Cuadro de diálogo Configuración con la opción Excluir valores extremos](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. Active o desactive la opción **[!UICONTROL Excluir valores extremos]** según sus preferencias.
1. Haga clic en **[!UICONTROL Guardar]**.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
