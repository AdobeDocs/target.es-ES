---
keywords: Segmentación;filtro de audiencia;audiencias;filtro
description: Aprenda a utilizar los filtros de audiencia en [!DNL Adobe Target] para ver los datos de los visitantes que comparten características.
title: Filtros de audiencia para la creación de informes
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 15%
---
# Filtros de audiencia para la creación de informes {#audience-filters}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a usar filtros de audiencia para comparar el rendimiento de experiencias para grupos específicos de visitantes y qué directrices seguir al configurarlos.

>[!ENDSHADEBOX]

Los filtros de audiencia (o audiencias) de [!DNL Adobe Target] son grupos de visitantes que comparten una característica o un conjunto de características específicos. Estos especifican las audiencias que se usan en los informes, de modo que el rendimiento de una audiencia pueda compararse con el tráfico general. Por ejemplo, muestran si los ganadores fueron diferentes para las distintas fuentes de tráfico en comparación con el tráfico general. Los filtros de audiencia ayudan a descubrir audiencias a las que potencialmente se debería dirigir con contenido diferente, ya que en muchos casos un ganador no se ajusta a todo el tráfico.

Por ejemplo, los visitantes que llegan a una página desde un motor de búsqueda determinado pueden ser una audiencia. Otras audiencias pueden basarse en el sexo, la edad, la ubicación, el estado de registro, el historial de compras o cualquier otro detalle que se pueda recopilar sobre los visitantes. Los filtros de audiencia dividen el tráfico de visitantes y comparan el rendimiento de las experiencias de cada segmento de tráfico.

## Directrices {#guidelines}

Cuando vaya a utilizar filtros de audiencia en una actividad, tenga en cuenta las pautas siguientes:

* **Los visitantes pueden estar en varias audiencias.** Si hay dos audiencias configuradas (por ejemplo, &quot;nuevos visitantes&quot; y &quot;visitantes de Google&quot;) y una persona cumple ambos criterios, este visitante se cuenta y se rastrea en ambas audiencias. Por lo tanto, la suma de los visitantes de las audiencias no coincide con el número de visitantes de una actividad.
* **Configurar audiencias antes de iniciar la actividad.** Los datos de audiencia no se pueden recuperar de forma retroactiva. Cuando los filtros de audiencia no están configurados antes de que se inicie la actividad y luego se utilizan después de que la actividad se haya ejecutado durante un tiempo, no se recopilan los datos del tiempo que ya ha pasado.
* **Empiece con dos o cuatro audiencias.** Céntrese en la información básica, como la fuente del tráfico.
* **Cambie el nombre de las audiencias según sea necesario.** Se puede cambiar el nombre de una audiencia sin que ello afecte a los datos, con el fin de que el nombre de la audiencia represente mejor los resultados que se están recopilando aunque la actividad esté activa.
* **Introduzca valores precisos.** Los valores de los filtros de audiencia distinguen entre mayúsculas y minúsculas. Por ejemplo, para una audiencia que filtra por ciudad, utilice una condición &quot;O&quot; para incluir posibles variaciones de ortografía y mayúsculas, como &quot;Vienna&quot;, &quot;Viena&quot;, &quot;Viena&quot;, &quot;wien&quot; y &quot;Wien&quot;.
* **Las audiencias creadas a partir de la lista [!UICONTROL Audiencias] se pueden reutilizar.** Las audiencias creadas dentro de una actividad no se pueden reutilizar.

## Configuración e informes de audiencias {#set-up-audiences}

En la tabla siguiente se enumeran las tareas para configurar audiencias e informar sobre ellas, con las páginas que las describen:

| Tarea | Tema |
|--- |--- |
| Crear la actividad o prueba apropiadas. | [Actividades y pruebas](/help/main/c-intro/target-key-concepts.md) |
| Crear audiencias en caso necesario. | [Crear un público](/help/main/c-target/c-audiences/create-audience.md) |
| Combinar varios públicos en caso necesario. | [Combinación de varios públicos](/help/main/c-target/combining-multiple-audiences.md) |
| Aplique audiencias en la página Objetivos y configuración de la actividad. | Prueba A/B, Segmentación de experiencias y Prueba multivariable: [Objetivos y configuración](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization: [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>Recommendations: [Configuración de actividades de Recommendations](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>Configuración de actividades: [Configuración de actividades](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| Ver informes con información sobre los filtros de audiencia. | [Configuración de informes](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}
