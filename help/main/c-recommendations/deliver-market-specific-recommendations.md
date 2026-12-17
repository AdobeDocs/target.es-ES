---
keywords: recomendaciones;mercado;multimercado;región;regional;entorno;colección;atributo de artículo;atributo de perfil;copia de seguridad
description: Aprenda a mostrar a los visitantes recomendaciones que coincidan con su mercado en Adobe Target Recommendations.
title: Proporcionar recomendaciones específicas del mercado
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
hide: hide-from-toc
feature: Recommendations
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 9278d86974eaa7ae441b4a2f8da62d22f93f1e39
workflow-type: tm+mt
source-wordcount: '2425'
ht-degree: 0%
---
# Proporcionar recomendaciones específicas del mercado

Las empresas que venden en varios países o regiones a menudo necesitan que cada mercado vea sus propios productos, clasificados según lo que los compradores en ese mercado realmente ven y compran. Sin configuración adicional, [!DNL Adobe Target Recommendations] crea un grupo de candidatos para todo el catálogo, de modo que un visitante pueda recibir un producto que no se venda localmente o una ranura vacía cuando el catálogo local sea pequeño.

Puede resolver esto con las capacidades existentes de [!DNL Recommendations]. Esta página le ayuda a decidir qué enfoque se adapta a su catálogo y sitios, y luego explica cómo configurarlo y cómo gestionar mercados con pocos datos.

## Antes de comenzar

* Su cuenta incluye [!DNL Target Premium], que proporciona actividades de **[!UICONTROL Recommendations]**.
* Su implementación puede saber en qué mercado está comprando un visitante. Basa esto en la tienda o región de envío que el visitante seleccionó en lugar de en la ubicación física.
* El catálogo, los parámetros de solicitud, los atributos de perfil y la configuración de actividad utilizan los mismos valores de mercado. Los ejemplos de esta página utilizan `UK` y `FR`, y los nombres de atributo son ilustrativos.

Para ver los requisitos generales de implementación, consulte [Planificar e implementar Recommendations](/help/main/c-recommendations/plan-implement.md).

## Decida qué método utilizar

Una experiencia específica del mercado responde a dos preguntas diferentes:

* La idoneidad decide qué productos puede recibir un visitante.

* La clasificación decide cuál de esos productos aparece primero y qué comportamiento impulsa ese pedido.

Cada uno de los enfoques siguientes responde a uno de ellos o a ambos.

| Si tu situación es... | Utilice | Controla |
|---|---|---|
| Los productos llevan un atributo que da nombre a su mercado y usted quiere productos populares de ese mercado | [Popularidad por atributo de elemento](#item-attribute) | Clasificación dentro de un grupo de productos |
| Cada mercado tiene sus propios dominios, como `example.co.uk` y `example.fr` | [Entornos separados](#environments) | Idoneidad y clasificación, ya que cada entorno calcula sus propios resultados |
| Solo algunos productos se venden en un mercado determinado y puede dirigirse a los visitantes de ese mercado | [Colecciones con audiencias](#collections) | Solo elegibilidad |
| Desea productos que sean populares entre los compradores de un mercado, independientemente de la procedencia de los productos | [Popularidad por atributo de perfil](#profile-attribute) | Clasificación por mercado de compradores |

Los dos enfoques de popularidad difieren en lo que agrupan. Supongamos que un producto se vende tanto en el Reino Unido como en Francia, y que los compradores franceses lo compran con mucha más frecuencia. **[!UICONTROL La popularidad por atributo de artículo]** pregunta qué productos en el grupo de productos del Reino Unido son populares en general, y el comportamiento francés sigue contando. **[!UICONTROL La popularidad por atributo de perfil]** pregunta qué productos son populares entre los compradores del Reino Unido, así que solo cuenta el comportamiento del Reino Unido. Una colección nunca cambia la clasificación. Solo elimina productos que el mercado no debe ver.

Puede combinar métodos. Por ejemplo, usa **[!UICONTROL Popularidad por atributo de perfil]** para la clasificación y una colección para los requisitos, de modo que los compradores vean los productos que son populares en su mercado y están disponibles allí.

Los enfoques basados en atributos solo se aplican a los criterios de **[!UICONTROL Más visitados]** y **[!UICONTROL Principales vendedores]**. No hacen que otros algoritmos sean conscientes del mercado.

## Opción 1: usar popularidad por atributo de elemento {#item-attribute}

Elija este método cuando cada producto lleve un atributo que indique su mercado o región y desee los productos más vistos o más vendidos del mercado del visitante.

Este enfoque utiliza:

Un atributo de artículo de catálogo que representa el mercado del artículo.
Un atributo de perfil del visitante que representa el mercado seleccionado del visitante.

1. Rellene el atributo de mercado en los artículos del catálogo.

1. Rellene un atributo de perfil del visitante con el mercado, utilizando los mismos valores que el catálogo.

1. Acceda al menú **[!UICONTROL Recommendations]** > **[!UICONTROL Criterios]** y seleccione **[!UICONTROL Crear criterios]**.

   ![](assets/uc-reco-3.png)

1. Elija **[!UICONTROL Popularidad basada]** como su **[!UICONTROL tipo de algoritmo]**.

1. En el menú desplegable **[!UICONTROL Algoritmo]**, selecciona **[!UICONTROL Más visitados por atributo de artículo]** o **[!UICONTROL Principales vendedores por atributo de artículo]**.

   ![](assets/uc-reco-4.png)

1. Select cambió el **[!UICONTROL atributo de artículo]** del mercado y el **[!UICONTROL atributo de perfil que debe coincidir]**, y después finalizó el resto de la configuración.

   Consulte [Crear criterios](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md).

1. Utilice los criterios en una actividad y pruebe los visitantes con valores de mercado diferentes.

Por ejemplo, un elemento cuyo atributo de mercado es `UK` se evalúa frente al valor de perfil del visitante `UK`. Valide las recomendaciones resultantes en lugar de depender solo de los nombres de atributo.

Tenga en cuenta lo siguiente:

* La configuración solo se aplica a los criterios basados en la popularidad enumerados anteriormente. Otros algoritmos siguen siendo globales.

* Los dos atributos juegan partes diferentes: el atributo de artículo etiqueta el producto y el atributo de perfil proporciona el valor que la etiqueta debe coincidir.

* La agrupación sigue el mercado del producto, no el mercado del comprador que lo vio o lo compró. Para clasificarse según el comportamiento de los compradores en un mercado, usa [popularidad por atributo de perfil](#profile-attribute) en su lugar.

* Confirme con su equipo de implementación cómo se almacenan y comparan los productos que pertenecen a varios mercados.

* Pruebe visitantes y artículos cuyo valor de mercado falte o sea inesperado y decida lo que deben recibir.

* La clasificación cubre la ventana retrospectiva que establezca y la fuente de datos determina la frecuencia con la que se actualiza. Por lo tanto, el nuevo comportamiento tarda un poco en cambiar la lista.

Para obtener más información acerca de este tipo de criterio, vea [Basar la recomendación en una clave de recomendación](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md).

## Opción 2: usar entornos independientes {#environments}

Un [entorno](/help/main/administrating-target/environments.md) es un grupo con nombre de hosts de su cuenta de [!DNL Target]. No es una cuenta independiente y no copia sus actividades ni audiencias. Cada algoritmo calcula sus recomendaciones por separado para cada entorno, lo que lo convierte en la forma más sólida de separación. También añade la mayor cantidad de mantenimiento, ya que cada mercado necesita su propia asignación de hosts, actualizaciones de catálogo y validación.

Este método no encaja bien cuando los mercados comparten un host y solo difieren según la ruta de la URL o la opción del visitante.

Para configurarlo:

1. Asigne cada host de mercado a un entorno, incluidos los hosts de desarrollo y ensayo.

1. Acceda al menú **[!UICONTROL Administración]** > **[!UICONTROL Entornos]** y seleccione **[!UICONTROL Agregar entorno]**.

   Para los hosts del cliente, seleccione **[!UICONTROL Actividades activas]** como **[!UICONTROL Modo de actividad]**.

   ![](assets/uc-reco-1.png)

1. A continuación, asigne los hosts de **[!UICONTROL Administración]** > **[!UICONTROL Hosts]**. Ver [Hosts](/help/main/administrating-target/hosts.md).

1. Decida cómo llegan los elementos a cada entorno. Los nuevos elementos están disponibles en todos los grupos de hosts a menos que especifique un ID de entorno al crearlos o actualizarlos, por lo que debe trabajar con el equipo de implementación para configurar la ingesta específica del mercado.

1. Acceda a **[!UICONTROL Recommendations]** > **[!UICONTROL Búsqueda en el catálogo]**, seleccione un entorno y confirme que contiene los elementos esperados. Consulte [Búsqueda en el catálogo](/help/main/c-recommendations/c-products/catalog-search.md).

   ![](assets/uc-reco-2.png)

1. Configure los criterios, las colecciones y la segmentación de actividades para cada mercado. La pertenencia a un entorno no reemplaza las reglas de calificación de actividades.

1. Solicite recomendaciones al host real de cada mercado y confirme que la solicitud se resuelve en el entorno deseado.

Tenga en cuenta lo siguiente:

* La asignación de host no es una asignación de elementos. Los elementos existentes permanecen donde están y ningún elemento se convierte en exclusivo de un entorno debido a los hosts que asigna.

* El grupo de hosts predeterminado establece solamente el entorno que **[!UICONTROL Búsqueda en el catálogo]** previsualiza. Una solicitud de envío sigue utilizando el entorno del host que lo envió, por lo que la vista previa no confirma lo que reciben los visitantes.

* Al mover un host existente a un grupo de hosts diferente, se fuerza una regeneración de las bases de datos de recomendaciones y productos. Programe ese cambio con su equipo de implementación antes de hacerlo.

* Si el sitio selecciona el entorno con un ID en la llamada de API de envío en lugar del host, valide ese enrutamiento por su cuenta.

Para ver el comportamiento del catálogo y la vista previa, consulte [Configurar opciones para Recommendations](https://experienceleague.adobe.com/es/docs/target-dev/developer/recommendations#configure-recommendations-settings).

## Opción 3: Usar colecciones con audiencias {#collections}

Elija este enfoque cuando el catálogo ya identifique el mercado de cada producto y pueda reconocer los visitantes de cada mercado. La audiencia selecciona quién recibe la experiencia. La [colección](/help/main/c-recommendations/c-products/collections.md) selecciona qué productos son aptos.

1. Identifique el atributo del catálogo que marca un producto como disponible en un mercado y compare la regla con los artículos del catálogo real.

1. Acceda al menú **[!UICONTROL Recommendations]** > **[!UICONTROL Colecciones]** y haga clic en **[!UICONTROL Crear colección]**.

1. A continuación, cree una colección cuyas condiciones seleccionen los productos del mercado.

1. Previsualícelo en el entorno adecuado y confirme que faltan productos de otros mercados.

1. En la actividad **[!UICONTROL Recommendations]**, configure la audiencia en visitantes del mercado y seleccione la colección en las opciones de actividad. Consulte [Crear una actividad de Recommendations](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md).

1. Añada las reglas de inclusión y la configuración de copia de seguridad que requieren las reglas de disponibilidad.

1. Realice pruebas con un visitante que pertenece a la audiencia y con otro que no.

Tenga en cuenta lo siguiente:

* Una colección actúa sobre los elementos que devuelven los criterios. La clasificación en sí misma sigue siendo global, por lo que una colección puede ocultar productos de otros mercados, pero no puede hacer que la clasificación refleje únicamente el comportamiento local.

* El filtrado puede dejar menos elementos de los que necesita el diseño. Planifique la copia de seguridad y el comportamiento del contenido predeterminado para ese caso.

* La clave **[!UICONTROL Artículos vistos recientemente]** también respeta la colección que seleccione, por lo que se le aplica la misma colección de mercado. Incluya esta clave en las pruebas.

* Una colección se actualiza cada vez que se ejecutan sus criterios, por lo que un producto que cambia la disponibilidad permanece visible u oculto hasta la siguiente ejecución. Compare ese retraso con la frecuencia con la que cambia la disponibilidad del mercado.

* Revise las reglas de recopilación cada vez que cambie el catálogo o la cobertura de mercado. Para los productos que se venden en varios mercados, compruebe cómo el atributo almacena más de un valor antes de depender de una regla que espera un solo valor.

## Opción 4: usar popularidad por atributo de perfil {#profile-attribute}

Elija este método cuando quiera listas de popularidad agrupadas por una característica del visitante, como el mercado en el que compra.

Se basa en los criterios **[!UICONTROL Más visitados por atributo de perfil]** y **[!UICONTROL Principales vendedores por atributo de perfil]**. [!DNL Target] clasifica los productos por separado para cada valor del atributo de perfil. A la hora de envío, devuelve la lista que coincide con el valor almacenado para el visitante.

1. Cree y active un script de perfil que capture el mercado. El nombre del script debe comenzar con `recsAttribute`, por ejemplo `recsAttributeRegion`, y [!DNL Target] almacena el resultado como `user.recsAttributeRegion`. El valor puede provenir de un parámetro de solicitud, una cookie o cualquier otra fuente que la secuencia de comandos pueda leer. Devolver valores coherentes.

1. Si el valor proviene de un parámetro de solicitud, adapte el ejemplo del script en [Algoritmos de atributos de perfil](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md#profile-attribute-algorithms).

1. Acceda al menú **[!UICONTROL Recommendations]** > **[!UICONTROL Criterios]** y seleccione **[!UICONTROL Crear criterios]**.

   ![](assets/uc-reco-3.png)

1. Elija **[!UICONTROL Popularidad basada]** como su **[!UICONTROL tipo de algoritmo]**.

1. En el menú desplegable **[!UICONTROL Algoritmo]**, seleccione **[!UICONTROL Más visitados por atributo de perfil]** o **[!UICONTROL Principales vendedores por atributo de perfil]**.

   ![](assets/uc-reco-4.png)

1. Select elimina el atributo de la lista. Su etiqueta no muestra el prefijo `recsAttribute`.

1. Establezca la fuente de datos y la ventana de vista al pasado, agregue una colección o reglas de inclusión para la idoneidad del producto y configure el comportamiento de la copia de seguridad.

1. Pruebe cada valor de mercado admitido, los visitantes que cambian de mercado y los visitantes sin valor de mercado.

Tenga en cuenta lo siguiente:

* Una lista que refleje los compradores de un mercado no prueba que cada producto se venda allí, por lo que debe emparejarse con reglas de elegibilidad como una colección.

* Los criterios solo aceptan los atributos que proporciona un script de perfil en la regla de nomenclatura `recsAttribute`. Un atributo de perfil existente, incluido uno de Adobe Experience Platform, no estará disponible hasta que cree ese script.

* Antes de cambiar el nombre o copiar un script de perfil de producción, compruebe qué actividades y datos de perfil almacenados dependen de él.

* Un mercado con poco tráfico o poco comportamiento relevante puede devolver menos artículos de los que necesita el diseño. Configure el comportamiento de reserva y pruébelo, en lugar de esperar una lista completa desde el principio.

## Gestión de los valores de mercado que faltan en las reglas de elegibilidad

Si utiliza reglas de inclusión dinámica para aplicar la disponibilidad del mercado, configure explícitamente el comportamiento para los valores vacíos. **[!UICONTROL Coincidencia de atributos de perfil]** y **[!UICONTROL Coincidencia de parámetros]** de manera predeterminada **[!UICONTROL Omitir esta regla de filtrado]** cuando el valor de coincidencia esté vacío.

Para una restricción de mercado requerida, elija una alternativa intencional, como **[!UICONTROL No mostrar ningún resultado para estos criterios]** o **[!UICONTROL Usar un valor estático]** que represente un mercado de reserva aprobado. Pruebe también el comportamiento de copia de seguridad y contenido predeterminado. Un valor de mercado que falte no debe eliminar silenciosamente una restricción de elegibilidad.

Consulte [Usar reglas de inclusión dinámicas y estáticas](/help/main/c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md).

## Configuración del comportamiento de reserva para mercados dispersos

Un mercado puede tener muy pocos datos de contenido o comportamiento elegibles para llenar el diseño. Decida qué deben ver los visitantes en esta situación.

### Recomendaciones de copia de seguridad

La función de copia de seguridad integrada utiliza los productos más vistos de todo el sitio. Por lo tanto, las recomendaciones de copia de seguridad no se agrupan por mercado de la forma en que se puede utilizar el algoritmo principal.

Para mantener las copias de seguridad adecuadas para un mercado, siga las siguientes prácticas:

* Utilice la colección de mercado donde se admita. Las recomendaciones de copia de seguridad utilizan la colección seleccionada para la actividad.
* Select **[!UICONTROL Aplicar reglas de inclusión a recomendaciones de copia de seguridad]** cuando esas reglas apliquen la idoneidad del mercado.
* Mantenga las exclusiones globales relevantes en su lugar.
* Pruebe qué productos aparecen realmente como copias de seguridad para cada mercado. Las copias de seguridad no deben relajar una restricción de mercado requerida solo para llenar más espacios.

Si las reglas de idoneidad dejan demasiado pocos elementos de copia de seguridad, el diseño aún se puede rellenar por debajo o volver al contenido predeterminado. El contenido de la copia de seguridad no garantiza un conjunto de resultados completo.

### Representación parcial y contenido predeterminado

La tabla siguiente muestra el resultado de cada combinación de las opciones **[!UICONTROL Procesamiento parcial del diseño]** y **[!UICONTROL Mostrar contenido de copia de seguridad]**.

| [!UICONTROL Procesamiento de diseño parcial] | [!UICONTROL Mostrar contenido de copia de seguridad] | Resultado |
|---|---|---|
| Deshabilitado | Deshabilitado | Si las recomendaciones principales no pueden rellenar el diseño, se muestra el contenido predeterminado en su lugar. |
| Habilitado | Deshabilitado | El diseño se procesa con las recomendaciones disponibles y puede contener espacios en blanco. |
| Habilitado | Habilitado | Las copias de seguridad llenan las ranuras restantes siempre que sea posible. Si las reglas de inclusión dejan demasiado pocas copias de seguridad, el diseño se procesa parcialmente. Si no hay recomendaciones principales y las reglas de inclusión no contienen copias de seguridad, se muestra el contenido predeterminado. |
| Deshabilitado | Habilitado | Las copias de seguridad llenan las ranuras restantes siempre que sea posible. Si las reglas de inclusión dejan demasiado pocas copias de seguridad para rellenar el diseño, se muestra el contenido predeterminado en su lugar. |

Elija un diseño que tolere los resultados parciales o proporcione contenido predeterminado para el mercado. Ver [Crear criterios](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#content) y [Usar una recomendación de copia de seguridad](/help/main/c-recommendations/c-algorithms/backup-recs.md).

## Realizar pruebas antes del inicio

Pruebe la experiencia completa en lugar de solo la audiencia o la regla de catálogo.

Para cada mercado, confirme lo siguiente:

* Un visitante recibe la experiencia esperada y solo los productos aptos.
* Un visitante que cambia de mercado recibe los resultados del nuevo mercado.
* Un visitante con un mercado perdido o no reconocido recibe una reserva prevista y ningún producto del mercado equivocado.
* Un producto que pertenece a varios mercados coincide según lo esperado.
* Un mercado con pocos datos o un catálogo pequeño se comporta como configurado para copias de seguridad, procesamiento parcial y contenido predeterminado.
* Los backups siguen siendo aptos para el mercado cuando los criterios principales devuelven muy pocos artículos.
* Un cambio en la disponibilidad del producto llega a las recomendaciones según la programación que necesite.
* En el caso de los entornos, el grupo de hosts de la solicitud y el entorno seleccionado para la vista previa son correctos.

Si un conjunto de resultados está vacío o es más pequeño de lo esperado, revise el valor de mercado en la solicitud o el perfil, los atributos de catálogo, el entorno seleccionado, la pertenencia a la colección, las reglas de inclusión, los datos de comportamiento y la configuración de copia de seguridad. Si ninguno de estos enfoques se ajusta a su situación, póngase en contacto con el equipo de la cuenta de Adobe o del equipo de implementación.
