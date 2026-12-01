---
keywords: kit de bienvenida;kit de bienvenida de target;intro;introducción;introducción a
description: Empecemos con su primera actividad en Adobe [!DNL Target] para que pueda obtener el retorno de su inversión.
title: Necesito crear mi primera actividad en Target. ¿Por dónde empiezo?
feature: Overview
role: User
level: Beginner
exl-id: 4d07b088-a577-4c82-b35f-18d0be8428d8
TQID: 'https://experienceleague.adobe.com/q9wWzcT6SV-CjcPBnxGmf4Nqwh8hIFBclxBo5O8nQ-M'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1754'
ht-degree: 69%
---
# Capítulo 7: Creación y ejecución de la primera actividad de [!DNL Target]

¿Está listo para comenzar con su primera actividad en [!DNL Target]? Excelente. Vamos a diseñar una actividad para su sitio web, sitio móvil o aplicación móvil que no sea excesivamente compleja, pero que pueda proporcionar un retorno de la inversión rápido y que le entusiasme con el potencial de usar [!DNL Target] para probar y personalizar. En función de su organización y de su enfoque, puede considerar la posibilidad de seguir una de las tres rutas diferentes con esta primera actividad.

La clave de su primera actividad, sin embargo, es establecer una línea de base de la métrica empresarial que está intentando mejorar: ingresos, clics, envíos de formularios, registros completados, etc. En una prueba A/B, a menudo puede utilizar la experiencia u oferta actual como un control y medir el impacto de una variante de esa experiencia u oferta frente a ella. Sin embargo, con la mayoría de las actividades de personalización, lo ideal sería determinar el rendimiento de la experiencia actual antes de lanzar una versión personalizada de ella. Esto le permitirá medir el impacto de la personalización.

## Ruta 1: Pruebas A/B en todo el tráfico de visitantes

Puede configurar una [actividad de Prueba A/B](/help/main/c-activities/t-test-ab/test-ab.md) básica en la que probar una variación de una oferta o experiencia frente a una o más variaciones para ver cuáles prefieren los visitantes. Si solo está buscando la variante ganadora, puede optar por aprovechar la IA para obtener resultados más rápidos seleccionando [Asignación automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) en el segundo paso del flujo de trabajo de configuración de la prueba A/B.

Ejemplo: Una compañía de medios prueba su texto actual sobre una oferta de suscripción de regalo en la página principal de su sitio web o móvil para observar qué variación induce a que más visitantes compren una suscripción de regalo. Si selecciona Asignación automática, la actividad desplazará más tráfico hacia la variante ganadora mientras se ejecuta la prueba. Si no es así, esperará a que implemente manualmente la experiencia ganadora una vez finalizada la prueba.

## Ruta 2: Personalización a un público específico

Puede configurar una actividad [Direccionamiento de experiencias](/help/main/c-activities/t-experience-target/experience-target.md) (XT) de modo que se dirija a un público específico que usted sepa que es valiosa con una oferta o experiencia que sepa que interesará.

Ejemplo: Una aerolínea se dirige a sus miembros de nivel platino con una oferta especial que duplica sus puntos en la compra de su próximo vuelo, como forma de recompensarlos y consolidar la lealtad del cliente.

## Ruta 3: Aplicación de IA y automatización para personalizar a escala a visitantes individuales

Puede configurar una actividad controlada por IA para ofrecer la mejor experiencia de varios visitantes simplemente seleccionando [Segmentación automática](/help/main/c-activities/auto-target/auto-target-to-optimize.md) en el segundo paso del flujo de trabajo de configuración de la prueba A/B. El uso de la segmentación automática con su primera actividad puede resultar extremadamente útil cuando no sabe qué experiencia va a interesar a distintos visitantes. Con la segmentación automática, el aprendizaje automático evalúa y puntúa atributos predictivos en tiempo real y determina qué atributos de los visitantes son los más importantes a la hora de determinar qué experiencia se ofrece.

Ejemplo: Una compañía de telecomunicaciones que vende varias marcas y modelos de teléfono activa la segmentación automática para utilizar la automatización y el aprendizaje automático a fin de determinar cuál de las cuatro experiencias u ofertas diferentes de su página de inicio o de la pantalla de apertura de la aplicación móvil interesará más a su amplia variedad de visitantes.

## Generación de una idea de actividad

Podría hacer esa prueba básica de cambio de color de botón o de copia, pero ¿qué tal si prueba o personaliza algo que tenga el potencial de demostrar las capacidades más sólidas de [!DNL Target] para mover la aguja de las métricas de empresa que importan? Algo que sorprende a los ejecutivos del grupo C y a los líderes de las unidades empresariales.

Estas son solo algunas formas de concebir esas ideas de actividades que son fáciles de implementar, pero que pueden tener un gran impacto empresarial:

* **Use lo que sabe.** Tal vez ya conoce bien a sus clientes y tiene una idea precisa de lo que les interesa. Utilícelo para desarrollar experiencias personalizadas.
* **Use su solución de análisis.** Busque los lugares en el sitio donde los clientes abandonaron un flujo de compra o salieron de una página. Revise las páginas y formule una hipótesis sobre lo que podría estar causando la salida antes de realizar la acción deseada.
* **Use sus poderes de observación.** Examine algunas páginas clave de su sitio web y siga su instinto para identificar los aspectos que deben mejorarse. Tal vez una página de detalles del producto que está demasiado abarrotada y llena de palabras, por lo que debe simplificarla. Tal vez el botón de compra es difícil de encontrar, así que muévalo a un lugar más visible.
* **Mira a tus competidores.** Una rápida revisión de los sitios web de sus competidores puede revelar diseños, ofertas, textos y otros elementos que usted cree que son muy efectivos para obtener resultados comerciales. Considere la posibilidad de probar esos enfoques en su sitio.
* **Aproveche los comentarios de los clientes.** Es posible que sus clientes le hayan aportado ideas para mejorar su experiencia a través de una encuesta en línea o en las llamadas del servicio de atención al cliente. Identifique los puntos problemáticos que hayan sido mencionados por varios clientes e idee una experiencia que pueda eliminarlos.

Cuando se le ocurra una idea que probar, tenga en cuenta que debería poder explicar, idealmente con datos, por qué cree que la idea de prueba que propone puede mejorar la experiencia del cliente y las métricas que importan a la empresa.

## Planificación de la actividad con el planificador de actividades

Hemos incluido [Adobe Target Activity Planner](/help/main/assets/activity-planner.pdf) como un PDF independiente que puedes guardar y usar una y otra vez. Haga clic en el vínculo para ver el archivo PDF. Haga clic con el botón derecho para descargar el archivo PDF.

Para ejecutar una actividad efectiva, debe rellenar cada área del planificador. Utilice esta herramienta para que usted y otros piensen en ideas para las actividades de prueba y personalización.

![Adobe Target Activity Planner](/help/main/c-intro/assets/activity-planner.png)

Este es el tipo de reflexión que corresponde a cada área del planificador:

### ¿Qué se puede mejorar?

Seleccione el canal o el punto de contacto que desee mejorar. Añada la dirección URL del elemento o descríbalo. En este caso, agregará la dirección URL de la página web para la que planea crear una variación de prueba o una experiencia personalizada.

### ¿Cuál es su hipótesis?

Explique claramente cuál es el problema con la experiencia actual de la página web, incluidos los datos o la fuente que utilizó para identificar el problema. Explique lo que planea cambiar y por qué cree que mejoraría la experiencia del cliente. Por último, explique el resultado que espera y describa el valor comercial de las métricas de éxito empresarial que cree que ofrecerá esta nueva experiencia.

### ¿Qué tipo de actividad se necesita?

Marque la casilla del tipo de actividad que desea ejecutar. Puede revisar el tema [Tipos de actividades de Target](/help/main/c-activities/target-activities-guide.md) o el capítulo [Generalidades de Adobe Target](/help/main/c-intro/target-welcome-kit-2.md) para comprender los diferentes tipos de actividades disponibles.

### ¿Quién es el público destinatario?

En una prueba A/B con una experiencia de control y una variante, por ejemplo, puede incluir toda la población de visitantes. De forma predeterminada, [!DNL Target] envía el 50 % al control y el 50 % a la variante. Pero si está personalizando, podría describir el público o públicos que está personalizando. Al utilizar IA, es posible que tenga en cuenta que está utilizando IA para personalizar al individuo. Tenga en cuenta que la hipótesis debe explicar por qué elige un público específico para una actividad, si elige alguna.

### ¿Cuáles son las métricas principales para medir el impacto de la actividad?

Describa las métricas comerciales que utilizará como indicador del éxito de su actividad. Por ejemplo, aumento de ingresos por visitante (RPV), tasa de conversión o valor de pedido promedio (AOV). Cuanto más pueda vincular el impacto a los resultados empresariales, mejor, por lo que si puede vincular el impacto a los ingresos, es ideal.

### ¿Cuáles son las métricas secundarias para medir el impacto de la actividad?

Es igual que la métrica principal. Seleccione una métrica que le ayude a medir el impacto de la actividad en la empresa.

### ¿Qué recursos o equipos deben implicarse?

Si su actividad requiere el asistente de un diseñador, un desarrollador web o un analista de datos, documente esto aquí, explicando lo que deberán hacer como parte de la actividad.

### Si se ejecuta una prueba, ¿durante cuánto tiempo debe ejecutarse esta prueba para alcanzar la relevancia?

Se necesita añadir un determinado número de visitantes a la población de prueba para extraer una conclusión estadísticamente relevante de la prueba. Piense en ello: si solo dos personas participan en su prueba, ¿va a confiar en los resultados?

[!DNL Target] se basa en principios estadísticos para determinar que los resultados de una prueba son estadísticamente válidos. La [!DNL Adobe Target] [calculadora de tamaño de muestra](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) le ayuda a determinar el tiempo necesario para ejecutar una prueba en función de la confianza que necesite en sus resultados. Haga clic en el vínculo [!UICONTROL Más información] de este cuadro para abrir y utilizar la calculadora.

### ¿Qué importancia tiene esta actividad?

Ninguna organización tiene recursos ilimitados para ejecutar todas las actividades de prueba y personalización que desee. Utilice esta área para asignar un número, por ejemplo, de 1 a 5 o una etiqueta con baja, media o alta para reflejar la importancia relativa de esta actividad para la empresa. En muchos casos, la priorización de una actividad se realiza teniendo en cuenta el nivel de esfuerzo, tiempo y coste para configurarla en comparación con el nivel de beneficio que podría proporcionar.

### ¿Cuáles son los resultados?

Una vez finalizada la actividad, documente los resultados asegurándose de enlazarlos con la hipótesis original, con los públicos importantes que utilizó en la actividad, y con las métricas de éxito principales y secundarias indicadas anteriormente con las que pretendía evaluar los resultados de la actividad. El capítulo siguiente trata acerca de la comunicación de los resultados de la actividad.

### ¿Qué se debe refinar en la actividad/cuáles son los pasos siguientes?

Los resultados de la actividad a menudo proporcionan información sobre las acciones que debe realizar a continuación. Si una variación de experiencia se ha realizado correctamente, es posible que desee codificarla en el sitio web. Es posible que vea oportunidades para aplicar ese éxito en otras páginas similares. Los resultados pueden indicar que queda mucho por hacer para mejorar la experiencia del cliente en esta página. Utilice esta área para documentar las lecciones clave de la actividad y lo que hará en función de esas lecciones.

## Abra [!DNL Target], y cree e inicie su actividad

Ha rellenado su planificador de actividades. Ahora es el momento de entrar en la solución y crear su actividad. [!DNL Target] facilita la modificación de la página web en [!UICONTROL Compositor de experiencias visuales].

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-7.md}}
