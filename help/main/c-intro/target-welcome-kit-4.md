---
keywords: kit de bienvenida;kit de bienvenida de target;intro;introducción;introducción a
description: Lea sugerencias de nuestro panel de expertos acerca del uso de Adobe [!DNL Target] en sus tareas de prueba y personalización.
title: 'Capítulo 4: Sugerencias sobre el uso de Target'
feature: Overview
role: User, Admin
level: Beginner, Intermediate
exl-id: 86437ad1-83ea-4670-b503-6c3c1fff0c16
TQID: 'https://experienceleague.adobe.com/c7wWYsy-0l8BCAlmPxtqthYjD1R6CiCsHEBrTYCjOR0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2881'
ht-degree: 11%
---

# Capítulo 4: Sugerencias sobre el uso de Target {#welcome-kit-4}

>[!BEGINSHADEBOX]

**En esta página:** Conozca 22 sugerencias para obtener más valor de [!DNL Target], desde el uso de datos y audiencias de visitantes hasta el diseño de pruebas y la optimización para móviles.

>[!ENDSHADEBOX]

En función del trabajo realizado con muchos usuarios de [!DNL Target], este capítulo resume las formas de obtener más valor de [!DNL Target]. No todas estas ideas se aplican de inmediato, así que tenga esta lista a mano: a medida que la experiencia crece y el programa madura, estas sugerencias ayudan a lograr más con [!DNL Target].

## Datos y audiencias

Las siguientes sugerencias explican cómo profundizar la personalización mediante el enriquecimiento de los datos del visitante y la creación de mejores audiencias.

+++ Intensifique la personalización aumentando el perfil del visitante con datos adicionales

Personalization con datos de [!DNL Target] funciona de forma predeterminada. Es posible realizar una personalización más profunda añadiendo otros datos. El perfil se puede ampliar con datos históricos de [!DNL Adobe Analytics] y datos en tiempo real de [!DNL Adobe Audience Manager]. Los atributos del cliente, una característica del servicio principal Personas de [!DNL Adobe Experience Cloud], también agrega datos de CRM, datos de socios de segundo nivel y datos comprados de terceros a [!DNL Target].

Por ejemplo, los datos de compra de un sistema de puntos de venta se pueden asociar a un perfil del visitante. Para ello, cree un archivo CSV con hasta 200 variables sin conexión y cárguelo directamente en [!DNL Adobe Experience Cloud] mediante una carga de archivo, o use FTP para hospedar el archivo y programar actualizaciones regulares. Una vez que los Atributos del cliente se encuentran en [!DNL Adobe Experience Cloud], se pueden asignar a [!DNL Experience Cloud] soluciones como [!DNL Adobe Analytics] y [!DNL Target], donde están disponibles para análisis, pruebas y personalización.

Para obtener instrucciones paso a paso, vea [Atributos personalizados](https://experienceleague.adobe.com/docs/target/using/audiences/visitor-profiles/working-with-customer-attributes.html?lang=es).

**Datos útiles:** [!DNL Target] es una plataforma abierta y agnóstica que funciona bien con diferentes tecnologías, por lo que los datos comprados o de CRM se pueden agregar de muchas maneras diferentes. Esto permite elegir el método que mejor funcione para la organización.

Para obtener más información, vea [Métodos para obtener datos en Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=es){target=_blank}.

+++

+++ Personalice más profundamente combinando audiencias de Target con otras audiencias de Adobe Experience Cloud

La fusión de audiencias que residen en diferentes soluciones de [!DNL Adobe Experience Cloud] proporciona una comprensión mucho más amplia de los clientes y la capacidad de realizar personalizaciones más profundas. Por ejemplo, aunque [!DNL Target] proporciona datos de público en tiempo real, [!DNL Adobe Analytics] ofrece datos de público históricos. La combinación de ambos datos puede ayudar a identificar cuándo el comportamiento de un cliente es coherente y cuándo puede haber una oportunidad para actuar ante un nuevo comportamiento. Para ello, haga clic en el menú desplegable situado junto a **[!UICONTROL Todos los visitantes]** al crear una actividad, seleccione las casillas de verificación de hasta veinte audiencias, haga clic en **[!UICONTROL Combinar varias audiencias]** y haga clic en **[!UICONTROL Guardar]**.

Para obtener instrucciones paso a paso, vea [Combinar varias audiencias](/help/main/c-target/combining-multiple-audiences.md).

**Datos útiles:** Las audiencias de [!DNL Adobe Audience Manager] están disponibles automáticamente en [!DNL Target]. El uso compartido de audiencias de [!DNL Adobe Analytics] requiere cierta configuración manual: selecciona la casilla de verificación **[!UICONTROL Convertir en audiencia de Experience Cloud]** durante el proceso de creación de audiencias en [!DNL Analytics]. A continuación, desde [!DNL Target], haga clic en **[!UICONTROL Importar audiencias de Experience Cloud]**.

+++

+++ Exportación de datos de Target para utilizarlos con herramientas de terceros

Con los tokens de respuesta, los administradores pueden obtener datos de [!DNL Target] y usarlos en herramientas de terceros. Esto puede resultar útil para agregar datos de [!DNL Target] a los datos recopilados en una herramienta de encuesta. Por ejemplo, si una encuesta muestra que una muestra de población obtuvo una puntuación de experiencia de &quot;9&quot; y otra obtuvo una puntuación de experiencia de &quot;4&quot;, los datos de [!DNL Target] muestran quién vio la experiencia A y quién la experiencia B. Los tokens de respuesta también pueden exportar datos de [!DNL Target] a un almacén de datos interno. Para ello, haga clic en **[!UICONTROL Administración]** y coloque el conmutador situado junto al token de respuesta deseado en la posición ON. A continuación, cree una actividad. Los datos están listos para transferirlos al proveedor de terceros. Las herramientas de depuración comprueban que [!DNL Target] está exportando los datos.

Para obtener instrucciones paso a paso, consulte [Tokens de respuesta](/help/main/administrating-target/response-tokens.md).

**Sugerencia útil:** Para que un administrador pueda activar un token de respuesta asociado a un tercero, un desarrollador debe configurar una asociación con esa compañía de terceros.

**Haga esto primero:** Asegúrese de que se utiliza la versión 1.1 o posterior de at.js. Con una versión anterior, los tokens de respuesta son visibles, pero at.js no puede utilizarlos.

+++

+++ Cree audiencias a partir de estas variables clave para aumentar el valor de una actividad

Cuando cree públicos para dirigir o probar promociones y ofertas, tenga primero en cuenta las variables siguientes:

* **Comportamiento:** patrones de visita al sitio y patrones de compra
* **Referente:** sitios y campañas de referencia
* **Temporal:** veces al día, días de la semana y factores de temporada
* **Sin conexión:** patrones de visitas y compras en tiendas físicas
* **Entorno:** país de origen, sistema operativo y tipo de explorador

+++

## Configuración de administración y actividad

Las siguientes sugerencias abarcan el acceso de los usuarios, las opciones de configuración de actividades y el control de calidad.

+++ Proporcione a los usuarios el nivel de acceso necesario para realizar su trabajo

[!DNL Target Premium] permite a los administradores controlar el nivel de acceso que se concede a los distintos equipos internos y externos, lo que permite trabajar con los datos de la organización a la vez que se mantiene segura.

Para obtener más información, consulte [Permisos de usuario de Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

**Sugerencia útil:** Al agregar usuarios, si el nombre de un miembro del equipo no se ha agregado previamente a la organización (como puede ser el caso de un empleado de una agencia de terceros), al escribir su dirección de correo electrónico y contraseña se envía una invitación por correo electrónico para unirse al área de trabajo de un equipo.

En [!DNL Target Standard], [aún se pueden asignar tres niveles de acceso](/help/main/administrating-target/c-user-management/c-user-management/user-management.md), con funciones de solo lectura, editor y aprobador.

+++

+++ Descubra el rendimiento de una oferta en un recorrido de clientes probándola en todas las páginas del recorrido

Al probar una oferta, como el envío gratuito, en todas las páginas del recorrido de un cliente, se muestra el rendimiento de la oferta durante un recorrido que se produce en varias páginas de un sitio web.

Para obtener instrucciones paso a paso, consulte [Actividad multipágina](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).

**Sugerencia útil:** Si cambia la dirección URL después de especificar un intervalo de páginas, se restablecerá la experiencia, de modo que las variaciones especificadas dejarán de aparecer. Cuando sea necesario cambiar la dirección URL, redefina la experiencia.

+++

+++ Prueba de una oferta con distintas audiencias para descubrir si las audiencias tienen preferencias diferentes

Con las versiones de Experience, una prueba se puede ejecutar con variaciones para tantas audiencias como sea necesario. Por ejemplo, un anuncio publicitario que ofrezca envío gratuito puede utilizar variaciones de imágenes y divisas para clientes de EE. UU., Reino Unido y EE. UU. sin ejecutar pruebas para tres audiencias diferentes.

Para obtener instrucciones paso a paso, consulte [Audiencias de experiencias múltiples en una prueba A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md).

+++

+++ Ahorre tiempo con la replicación de experiencias de actividad en páginas similares

Una variación creada en una página web, como, por ejemplo, un nuevo color de botón, se puede aplicar automáticamente a todas las páginas que compartan la misma plantilla. Se pueden especificar páginas o las variaciones se pueden aplicar a todas las páginas similares del sitio web.

Para obtener instrucciones paso a paso, consulte [Incluir la misma experiencia en páginas similares](/help/main/c-experiences/c-visual-experience-composer/temtest.md).

+++

+++ Reduzca el desorden en la biblioteca de audiencias creando audiencias únicas

Al segmentar un segmento que se sabe que no va a volver a ser objetivo, por ejemplo clientes afectados por un evento meteorológico inesperado, una audiencia de un solo uso ayuda a realizar el trabajo sin añadir desorden a la Biblioteca de audiencias. Esto facilita la búsqueda de audiencias que se utilizan una y otra vez.

Para obtener instrucciones paso a paso, consulte [Crear una audiencia solo de actividad](/help/main/c-target/creating-activity-only-audience.md).

**Capacidad muy solicitada:** Los clientes pidieron la capacidad de evitar que las audiencias de un solo uso se guardaran automáticamente en la Biblioteca de audiencias. Ya no es necesario eliminar audiencias manualmente para mantener las bibliotecas organizadas.

+++

+++ Ejecute pruebas sencillas más rápido al no someterlas al proceso de control de calidad estándar

Esperar semanas a que una actividad esté lista para completarse durante el proceso de control de calidad estándar ralentiza las pruebas. La mayoría de las actividades se pueden probar con un control de calidad pasando algunos vínculos de control de calidad a compañeros para probarlos en varios navegadores. Es muy probable que los esfuerzos que cambian drásticamente la función del sitio necesiten más pruebas de control de calidad, pero debería haber menos de esas actividades y actividades mucho más básicas. Añadir mejores controles de derechos para que menos personas puedan publicar cosas también agrega límites significativos y permite lograr lo que se necesita sin sacrificar velocidad y eficacia. Otra opción es designar un recurso de TI para supervisar a tiempo el proceso de control de calidad.

Para obtener instrucciones paso a paso, consulte [Control de calidad de la actividad](/help/main/c-activities/c-activity-qa/activity-qa.md).

+++

## Diseño y tráfico de prueba

Las siguientes sugerencias indican dónde realizar pruebas, cuán complejas deben ser las pruebas y en qué parte de funnel realizar pruebas.

+++ Ejecute pruebas en páginas de tráfico intenso para que alcancen la relevancia estadística con mayor rapidez

Muchos especialistas en marketing inician programas de optimización de segmentación de audiencia y direccionamiento sin comprobar si los niveles de tráfico y las audiencias representadas proporcionan resultados significativos dentro del marco temporal de prueba para sus objetivos de optimización y conversión. Para evitar este error común, determine lo siguiente por adelantado:

* El número de visitantes únicos diarios de la página
* La tasa de conversión de la página
* El tiempo que se espera que se ejecute la prueba antes de que se pueda invocar como completada con seguridad

**Sugerencia útil:** Use la [!DNL Adobe Target] [Calculadora de tamaño de muestra](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) para determinar el tamaño de muestra necesario para que la prueba se realice correctamente.

+++

+++ Diseñar pruebas más sencillas para asegurarse de que se pueden crear e implementar

Después de considerar todos los aspectos del diseño de la prueba, un plan puede volverse muy complejo. Determine si la prueba es demasiado ambiciosa en función de dónde se encuentre el negocio con las pruebas y de la capacidad del grupo para diseñar, codificar, ejecutar y analizar los resultados. Si es así, reduzca su ámbito y complejidad. Es mejor comenzar con una prueba pequeña que no realizar ninguna prueba, ya que el alza impactante no se puede entregar si la prueba nunca se inicia. Es importante equilibrar las aspiraciones del equipo con la realidad de los recursos y las capacidades.

+++

+++ Divida las pruebas complejas en actividades de prueba más pequeñas para que sean alcanzables

En lugar de desarrollar una prueba de gran tamaño con múltiples variables y desarrollo complejo, desarrolle una serie de pruebas más pequeñas y menos complejas con mínimas variables. Esto permite comprender mejor el rendimiento de las pruebas en función de variables específicas. También reduce los problemas técnicos que conlleva el desarrollo de proyectos más grandes.

![Ilustración de la división de pruebas complejas](/help/main/c-intro/assets/break-complex-tasks.png)

+++

+++ Maximice el impacto de las pruebas realizando pruebas más cerca del final del funnel de conversión

Realizar las pruebas lo más cerca posible de la página en la que los visitantes hagan clic para completar su compra, enviar su solicitud o completar la conversión tiende a ofrecer los resultados más impactantes. Los visitantes que llegan al final de funnel están más cualificados, han invertido más tiempo y están listos para realizar compras, por lo que la prueba de perspectivas sobre sus preferencias y sus acciones puede ayudarle a realizar cambios rentables. Las páginas en la ruta de compra son críticas para las tasas de conversión, por lo que las pruebas realizadas en esas páginas deben socializarse con las partes interesadas clave antes de su implementación.

![Ilustración sobre el embudo de conversión](/help/main/c-intro/assets/conversion-funnel.png)

+++

## Resultados, iteración y comunicación

Las siguientes sugerencias explican cómo actuar sobre los resultados de las pruebas y cómo compartirlos.

+++ Actualizar constantemente las pruebas para realizar mejoras iterativas

Si la hipótesis resultó no ser cierta, piense en formas de mejorar la prueba. Aunque ninguna de las experiencias que se probaron funcionara mejor, el experimento no fue una pérdida de tiempo. El hecho de que una prueba se realice correctamente no siempre significa un aumento de ingresos o conversiones. Si la prueba apoyaba la hipótesis, el trabajo está en camino de desarrollar una teoría general. Incluso cuando hay un claro resultado ganador, no se detenga allí. Con demasiada frecuencia, los especialistas en marketing realizan pruebas una vez y luego se basan en esos resultados sin comprender qué factor fue el que llevó al éxito. En cambio, planee repetir esos resultados para determinar las razones por las que la opción favorita destacaba entre las demás. Esto ofrece perspectivas más detalladas para futuras campañas.

+++

+++ Compare pruebas y actividades de personalización para obtener ideas y mejorar la segmentación

La comparación del rendimiento de conversión de distintas audiencias de diferentes pruebas en diferentes ubicaciones puede ayudar a enfocar y refinar la estrategia de optimización de una empresa. Las comparaciones de pruebas identifican qué audiencias merecen más la pena probar, cuáles deben recibir experiencias segmentadas y qué tipos de experiencias tienen más probabilidades de generar respuestas.

Por ejemplo, un cliente de servicios financieros dirigió una campaña promocional para una tarjeta de crédito que incluía incentivos de eventos deportivos profesionales. Mediante pruebas multivariadas factoriales parciales de sus páginas objetivo, el cliente pudo encontrar el equilibrio óptimo en el envío de mensajes sobre los beneficios de las tarjetas de crédito con incentivos deportivos para dirigirse a distintos públicos de su base de clientes. Este método permitió a la compañía aprovechar y maximizar la conversión en un periodo clave durante un importante evento deportivo.

+++

+++ Hacer que las pruebas sean útiles al iniciarlas solo si se pueden llevar a cabo acciones con los datos

No tiene sentido realizar una prueba sin tener claro cómo actuar sobre los datos. Esto incluye saber la métrica de éxito clave, qué debe suceder para impulsar a un ganador, cómo seguir los resultados de las pruebas y qué hacer con la información de la audiencia. Para que la prueba se realice de forma rápida y con éxito, todos los grupos involucrados en la prueba (desarrolladores, creativos, especialistas en pruebas y otros) deben conocer su papel antes de que se inicie la prueba.

+++

+++ Antes de iniciar una prueba, asegúrese de que la empresa impulse al ganador

Las organizaciones de optimización de éxito creen en el concepto de las pruebas y saben que las opiniones de los profesionales sobre qué experiencia ganará una prueba no siempre son ciertas. Estas organizaciones determinan la experiencia ganadora en función de los datos y suelen publicar la experiencia tras la obtención de los resultados, aunque no esté alineada con las expectativas o parezca ilógica.

Por ejemplo, un cliente de servicios de atención médica de Adobe demostró recientemente el valor de las pruebas mostrando que un banner que el equipo había considerado seguro que tendría éxito afectaba negativamente a la conversión. Si una organización aún no ha adoptado completamente las pruebas, es mejor realizar primero pruebas de ámbito más simple y más pequeñas para que los cambios de los resultados de las pruebas se puedan realizar de forma gradual.

+++

+++ Anunciar el inicio de una prueba para evitar problemas cuando cambie el sitio

Una de las ventajas de configurar actividades para que utilicen parámetros de control de calidad es que los vínculos se pueden compartir con todos los miembros del equipo. Esto concienciará a más personas sobre la actividad y les garantizará que no supondrán que el sitio no funciona correctamente cuando se encuentren con una variante de prueba.

Una vez finalizadas las pruebas, la comunicación de los lanzamientos de las campañas, los resultados de las pruebas y, en especial, las lecciones aprendidas, aumenta la concienciación y el interés por los resultados de las pruebas. Compartir los resultados con todos los miembros de la organización también evita volver a probar hipótesis, enseña a los demás qué es lo que funciona y les ayuda a cuestionar sus propias ideas sobre lo que funciona basándose en los resultados. Es aconsejable preparar una plantilla para utilizarla cada vez que desee compartir conclusiones y aprendizajes clave. A continuación, considere la posibilidad de crear un libro que se pueda compartir o una presentación de Microsoft PowerPoint que capture todo este conocimiento de manera incremental.

+++

## Móvil

Las siguientes sugerencias abarcan actividades móviles, búsquedas y campañas.

+++ Aproveche la funcionalidad móvil para crear actividades móviles más innovadoras

Las experiencias de los usuarios de dispositivos de tableta y smartphones deben centrarse en los controles táctiles como elemento de interacción principal del visitante en lugar de los clics de ratón o los controles de teclado. Aproveche los controles de las pantallas de dispositivos móviles, como, por ejemplo, deslizamientos de dedo, toques, arrastres, pellizcos de pantalla y zoom. Utilice botones grandes y sencillos para designar las interacciones y la navegación, como un carrito de la compra o un botón de reproducción de vídeo de gran tamaño. Al diseñar para la venta minorista móvil, incorpore una visualización de producto enriquecida que esté optimizada para el tipo de dispositivo. Busque siempre oportunidades para cambiar el enfoque de la experiencia del usuario a visores integrados, de gran tamaño, con características interactivas de zoom y vista panorámica o de 360 grados, así como a funciones de vídeo mejoradas.

+++

+++ Ayude a los visitantes móviles a encontrar lo que desean optimizando la búsqueda móvil

Los usuarios de móviles tienen una intención alta. La mayoría de ellos utiliza la búsqueda antes de hacer cualquier otra cosa en los sitios de comercio electrónico, lo que hace que la optimización de la búsqueda en sitios móviles sea crucial. Para mejorar la optimización de los motores de búsqueda (SEO) para móviles, utilice indicaciones de navegación explícitas que faciliten la exploración del contenido. Además, implemente funciones de sugerencias y correcciones automáticas en los cuadros de búsqueda para resolver la dificultad que plantea la escritura en dispositivos móviles. Ofrezca resultados de búsqueda relevantes y convincentes optimizados según el tamaño y la ubicación de la pantalla.

+++

+++ Llegue mejor a las audiencias móviles gracias al direccionamiento según la hora del día para las campañas móviles de marketing en buscadores

La partición por día de las campañas móviles en diferentes segmentos a lo largo del día ayuda a comprender cómo y cuándo llegar a la audiencia, y cómo administrar mejor el gasto en publicidad diaria.

Muchos especialistas en marketing cometen el error de no asignar suficiente presupuesto para capturar esa cuota de voz en las horas en que el uso de dispositivos particulares es más pesado, lo que renuncia a una gran cantidad de ingresos y posibles clientes.

Por ejemplo, el uso de dispositivos de tableta suele aumentar en el horario nocturno y hay muchos usuarios que navegan mientras ven la televisión. Por el contrario, los usuarios de smartphones suelen acceder al contenido en sus desplazamientos. Los tiempos de picos de conversión también varían según el sector, por lo que es importante comprender cuándo es más probable que actúen los clientes específicos de una empresa.

+++

## Recuerde

Vale la pena considerar las siguientes ideas antes de pasar al [Capítulo 5: Inspiración para pruebas y actividades de personalización](/help/main/c-intro/target-welcome-kit-5.md).

### Sea intencional al crear pruebas

* Controle el flujo con rutas oculares intencionadas centradas en los puntos de conversión.
* Use bienes raíces para aprovechar.
* Utilice el enfoque de la imagen para que las imágenes funcionen para la prueba y no sean decorativas.
* Reduzca el desorden, la fricción y la confusión con una copia simplificada.
* Incluya llamadas a la acción efectivas cuando el usuario necesite realizar alguna acción.
* Agregue credibilidad utilizando contenido generado por el usuario siempre que sea posible.

### Simplificar el sitio web

* No &quot;obligue&quot; a los clientes a leer. No lo harán.
* Facilite el análisis del contenido.
* Utilice bloques de contenido con viñetas.
* Asegúrese de que la copia siga un proceso lógico claro y secuencial.

### Uso de llamadas a la acción (CTA) efectivas.

* Considere la perspectiva del cliente.
* Utilice un lenguaje orientado a la acción.
* Tenga en cuenta la motivación de la conversión.
* Aborde el resultado de la conversión.
* Asegúrese de que las CTA estén visibles.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-4.md}}
