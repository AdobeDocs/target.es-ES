---
keywords: Adobe Target;Compañero de trabajo;IA;habilidades;experimentación;Recommendations
title: Aptitudes de compañero para Adobe Target
description: Obtenga información acerca de las habilidades de Coworker disponibles para Adobe Target, como la detección de actividades, la creación de pruebas, el análisis, la composición de audiencias y la resolución de problemas de Recommendations.
feature: Overview
role: User
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
source-git-commit: becb999cbae913fa02a5dc3b72e7fc3a8306f049
workflow-type: tm+mt
source-wordcount: '848'
ht-degree: 2%
---

# Aptitudes de compañero para Adobe Target {#coworker-skills}

>[!BEGINSHADEBOX]

**En esta página:** Descubra las habilidades de Coworker disponibles para Adobe Target, incluidas las habilidades para explorar actividades y audiencias, crear y configurar pruebas, analizar el rendimiento, componer audiencias y administrar Recommendations.

>[!ENDSHADEBOX]

Las habilidades de los compañeros ayudan a los profesionales de Adobe Target a utilizar el lenguaje natural para explorar sus programas de pruebas y personalización, crear y configurar actividades, analizar resultados y resolver problemas de entrega. En Chat del compañero, describa la tarea y, a continuación, revise las recomendaciones, la configuración o el análisis devueltos antes de realizar una acción.

[!DNL Adobe Target] herramientas MCP y Coworker están documentadas por separado y proporcionan diferentes capacidades:

* [Target MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md) documenta las herramientas individuales expuestas por el servidor MCP directo, incluidos los tipos de actividades, parámetros, permisos y ámbito de lectura y escritura admitidos.
* [Coworker](https://experienceleague.adobe.com/es/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences) proporciona una capa de orquestación en lenguaje natural independiente que puede combinar capacidades y aplicar flujos de trabajo adicionales.

La siguiente tabla es una comparación de alto nivel de las capacidades relacionadas.

| Función | MCP de Target | Coworker |
|---|---|---|
| Enumerar la ejecución de experimentos, audiencias, ofertas o elementos modificados recientemente | Sí | Sí |
| Crear una actividad de Automated Personalization | No | No |
| Crear una audiencia de Target | Sí | Sí |
| Crear una actividad de VEC de Target, una actividad de segmentación de experiencias o una prueba A/B | Sí | Sí |
| Crear una actividad de Recommendations de Target | Sí | Sí |
| Creación de una oferta HTML o JSON en Target | Sí | Sí |
| Busque un elemento de página descrito en lenguaje sencillo y previsualice un cambio antes de guardar | No | Sí |
| Uso de un fragmento de contenido de AEM en una actividad de Target | No | Sí |
| Recomendar qué funciona y qué probar a continuación | Sin consejos o consejos genéricos | Sí |

## Complemento de Target {#target-plugin}

Las siguientes habilidades están disponibles en el complemento **Target**.

| Habilidad | Qué hace | Ejemplos de peticiones |
|---|---|---|
| **Examinar entidades de destino** | Proporciona detección, inspección y recuento de solo lectura de entidades de Target, incluidas actividades, audiencias, ofertas y configuración relacionada. | &quot;Enumerar mis actividades activas.&quot;<br>&quot;¿Cuántas actividades se están ejecutando actualmente?&quot;<br>&quot;Mostrarme las audiencias y ofertas utilizadas por esta actividad.&quot; |
| **Veredicto de actividad de destino** | Determina si una actividad está lista para enviarse, si debe esperar más datos, si debe detenerse o si necesita una corrección, mediante cálculos de relevancia y comprobaciones de configuración. | &quot;¿Debo enviar esta prueba?&quot;<br>&quot;¿Está lista esta actividad para detenerse?&quot;<br>&quot;¿Tiene problemas la configuración de actividad actual?&quot; |
| **Administrar entidades de destino** | Crea y configura actividades y ofertas, genera direcciones URL de control de calidad y crea u optimiza el contenido de las ofertas. | &quot;Crear una prueba A/B para la página principal.&quot;<br>&quot;Cree una oferta para la experiencia del visitante que regresa.&quot;<br>&quot;Genere una dirección URL de control de calidad para esta actividad.&quot; |
| **Compositor de experiencias visuales de Target** | Crea y edita actividades del Compositor de experiencias visuales y sus audiencias de entrega de páginas, con vistas previas y posteriores. | &quot;Crear una prueba A/B de VEC para la página principal.&quot;<br>&quot;Edite el titular a pantalla completa en mi actividad de VEC.&quot;<br>&quot;Crear una audiencia de entrega de página para esta actividad de VEC.&quot; |
| **Página de destino** | Lee una página web, busca los elementos que describe y planifica los cambios con una vista previa antes y después de y su aprobación antes de guardarlos. | &quot;¿Qué hay en `<URL>`?&quot;<br>&quot;Busque la página principal de CTA.&quot;<br>&quot;Cambie el texto de CTA a Tienda de verano.&quot; |
| **Configurar actividad de Target** | Las guías completan la creación de actividades A/B, de segmentación de experiencias o del Compositor de experiencias visuales, incluidos los requisitos previos, la programación, el control de calidad y la activación. | &quot;Ayúdame a crear mi primera prueba.&quot;<br>&quot;¿Qué necesito antes de crear una actividad de segmentación de experiencias?&quot;<br>&quot;Guíame en la programación, el control de calidad y la activación de esta actividad.&quot; |
| **Inteligencia de destino** | Auditorías Programa Target para detectar riesgos, colisiones, configuraciones erróneas, problemas de higiene y ventajas rápidas. | &quot;Auditar mis actividades de Target.&quot;<br>&quot;Buscar conflictos o riesgos de configuración en mis actividades.&quot;<br>&quot;¿Qué ventajas rápidas pueden mejorar la higiene de mi programa Target?&quot; |
| **Estrategia de Target** | Analiza los datos históricos de Target para detectar patrones ganadores y recomienda pruebas futuras. | &quot;¿Qué debería probar a continuación en función de los resultados anteriores?&quot;<br>&quot;¿Qué patrones aparecen en mis pruebas de mayor rendimiento?&quot;<br>&quot;Recomiende una prueba de seguimiento basada en los resultados de esta actividad.&quot; |
| **Calcular tamaño de prueba de destino** | Planea el tamaño de muestra A/B/n, la duración y el alza detectable para las métricas de conversión e ingresos, con corrección de Bonferroni para comparaciones múltiples. | &quot;¿Qué tamaño de muestra necesito?&quot;<br>&quot;¿Durante cuánto tiempo debo ejecutar esta prueba A/B para detectar un alza del 5%?&quot;<br>&quot;¿Qué alza detectable puedo medir con este tráfico?&quot; |
| **Informe de Portfolio de destino** | Proporciona resúmenes de rendimiento de solo lectura para todo el programa y análisis de tendencias e impulso de la actividad. | &quot;¿Cuáles son mis pruebas principales y peores?&quot;<br>&quot;Mostrarme las tendencias de rendimiento en todas mis actividades.&quot;<br>&quot;¿Qué actividades han ganado o perdido impulso recientemente?&quot; |
| **Componer audiencia de destino** | Crea o edita audiencias nativas de Target a partir de descripciones en lenguaje natural o reglas explícitas. | &quot;Crear una audiencia para los visitantes móviles que regresan.&quot;<br>&quot;Edite esta audiencia para incluir visitantes de la búsqueda orgánica.&quot;<br>&quot;Cree una audiencia de Target para los visitantes que vieron la página de precios.&quot; |
| **Administrar recomendaciones de Target** | Administra y trabaja con actividades y configuraciones de Recommendations de Target. | &quot;Crear una actividad de Recommendations.&quot;<br>&quot;Mostrarme las actividades y configuraciones de Recommendations.&quot;<br>&quot;Actualizar la configuración de esta actividad de Recommendations.&quot; |
| **Diagnosticar recomendaciones de Target** | Diagnostica problemas de entrega, configuración, catálogo y fuente de Recommendations. | &quot;¿Por qué no aparecen mis recomendaciones?&quot;<br>&quot;Diagnostique la configuración de fuentes y catálogos para esta actividad de Recommendations.&quot;<br>&quot;¿Están afectando los problemas de entrega o configuración a mis recomendaciones?&quot; |

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
