---
keywords: AB;A/B;AB...n;errores;inconvenientes;error;inconvenientes;relevancia;ganador;diferencia estadística;potencia estadística;asignación de tráfico;asignación;asignación
description: Aprenda a evitar los inconvenientes y errores más comunes que las empresas cometen al realizar pruebas A/B en [!DNL Adobe Target] y otras soluciones de pruebas.
title: ¿Cómo evito errores comunes de pruebas A/B?
feature: A/B Tests
role: User
level: Intermediate, Experienced
exl-id: db085819-1a85-4936-bdc9-7501cf9b26ce
TQID: 'https://experienceleague.adobe.com/w5ICZthuuhm1Czd2-xKv6Ud4CZR9rhSKNPCBgchB-QQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '4341'
ht-degree: 75%
---
# Diez dificultades comunes de las pruebas A/B y cómo evitarlas {#common-ab-testing-pitfalls}

>[!BEGINSHADEBOX]

**En esta página:** Conozca los diez escollos más significativos de las pruebas A/B, como ignorar el nivel de relevancia, monitorizar las pruebas o detenerlas antes de tiempo, y cómo evitar cada uno de ellos.

>[!ENDSHADEBOX]

Las pruebas A/B en [!DNL Adobe Target] constituyen el pilar de la mayoría de los programas de optimización de marketing digital. Los especialistas en marketing las utilizan para ofrecer experiencias optimizadas y segmentadas a los visitantes y clientes. En este artículo se describen diez de los inconvenientes más importantes a los que se enfrentan las empresas al realizar pruebas A/B. También se explican las formas de evitarlos para que las empresas puedan obtener un ROI más elevado a través de los procesos de prueba y confiar más en los resultados que arrojan las pruebas A/B.

Los inconvenientes son:

* [Escollo 1: Ignorar los efectos del nivel de relevancia](#section_55F5577A13C6470BA1417C2B735C6B1D)
* [Escollo 2: Declarar ganadores en pruebas de varias ofertas sin una diferencia con relevancia estadística](#section_FA83977C71DB4F69B3D438AF850EF3B6)
* [Inconveniente 3: Ignorar los efectos de la potencia estadística](#section_0D517079B7D547CCAA75F80981CBE12A)
* [Inconveniente 4: uso de pruebas unilaterales](#section_8BB136D1DD6341FA9772F4C31E9AA37C)
* [Escollo 5: Monitorizar las pruebas](#section_EA42F8D5967B439284D863C46706A1BA)
* [Escollo 6: Detener las pruebas de forma prematura](#section_DF01A97275E44CA5859D825E0DE2F49F)
* [Escollo 7: Modificar la asignación de tráfico durante el periodo de prueba](#allocation)
* [Escollo 8: No tener en cuenta los efectos de la novedad](#section_90F0D24C40294A8F801B1A6D6DEF9003)
* [Escollo 9: No tener en cuenta las diferencias en el periodo de consideración](#section_B166731B5BEE4E578816E351ECDEA992)
* [Escollo 10: Usar métricas que no reflejan los objetivos comerciales](#section_F0CD6DC7993B4A6F9BEEBB31CD1D9BEE)

## Escollo 1: Ignorar los efectos del nivel de relevancia {#section_55F5577A13C6470BA1417C2B735C6B1D}

### Nivel de relevancia y nivel de confianza

¿Cuánta probabilidad hay de que una prueba arroje una diferencia relevante en la tasa de conversión entre dos ofertas cuando, en realidad, no existe ninguna diferencia? Esto es lo que ayuda a determinar el *nivel de relevancia* de una prueba. A menudo, estos resultados erróneos se denominan falsos positivos y, en el mundo de la estadística, se denominan errores de Tipo I (cuando se rechaza incorrectamente la hipótesis null que es verdadera).

Al especificar el nivel de relevancia de una prueba A/B, está buscando un término medio entre su tolerancia para aceptar que una experiencia es mejor que la otra cuando en realidad no es así (error de Tipo I o &quot;falso positivo&quot;) frente a no ver ninguna diferencia estadística entre las experiencias cuando en realidad sí la hay (error de Tipo II o &quot;falso negativo&quot;). El *nivel de confianza* se determina antes de ejecutar una prueba.

El *intervalo de confianza*, que se determina una vez finalizada una prueba, se ve afectado por tres factores clave:

* Tamaño de la muestra de la prueba
* Nivel de relevancia
* Desviación estándar de la población

El experto en marketing selecciona el nivel de relevancia antes de que se diseñe la prueba y el estándar de población no puede verse afectado, por lo que el único factor &quot;controlable&quot; es el tamaño de la muestra. El tamaño de la muestra requerido para un intervalo de confianza con el que se sienta cómodo y el tiempo resultante que se necesita para conseguir ese tamaño de la muestra son decisiones clave que un experto en marketing debe tomar durante el diseño de la prueba.

Otro término directamente relacionado, *nivel de confianza*, se encarga de ver el vaso medio lleno. En lugar de expresar la probabilidad de obtener un falso positivo, como hace el nivel de relevancia, el nivel de confianza representa la probabilidad de que en la prueba no se produzca este error.

El nivel de confianza y el de relevancia están directamente relacionados porque:

100 % - nivel de confianza = nivel de relevancia

En las pruebas A/B, los especialistas en marketing usan niveles de confianza del 95 %. A partir de la ecuación anterior, esto supone un nivel de relevancia del 5 %. Realizar pruebas con un nivel de confianza del 95 % significa que tiene una probabilidad del 5 % de detectar un alza estadísticamente significativa, incluso cuando, en realidad, no hay diferencia entre las ofertas.

Como se ve en el gráfico siguiente, cuantas más pruebas se efectúen, más probabilidades existen de que al menos una de ellas arroje un falso positivo. Por ejemplo, si ejecuta 10 pruebas usando un nivel de confianza del 95 %, habrá aproximadamente un 40 % de probabilidad de que se detecten uno o varios falsos positivos [siempre que no haya un alza real: Pr(al menos un falso positivo) = 1 - Pr(ningún falso positivo) = 1 - 0,95^10 = 40 %].

![Gráfico de barras de la probabilidad de al menos un falso positivo: 5% para 1 prueba, aproximadamente 40% para 10 pruebas y aproximadamente 64% para 20 pruebas, con un nivel de confianza del 95%](assets/pitfalls1.png)

En una organización de marketing, normalmente, el 95 % constituye un término medio razonable entre el riesgo de un falso positivo y un falso negativo.

### Cuándo prestar mucha atención

Sin embargo, existen dos situaciones en las que hay que prestar especial atención al nivel de relevancia y sus implicaciones en los resultados de las pruebas: la segmentación posterior a las pruebas y la realización de pruebas con varias ofertas.

#### Segmentación posterior a la prueba

Los especialistas en marketing suelen cortar y fragmentar los resultados de una prueba en función de los segmentos del visitante una vez finalizada la prueba A/B. Entre los segmentos más comunes encontramos los de tipo de navegador, tipo de dispositivo, zona geográfica, hora del día y visitantes nuevos frente a visitantes que regresan. Esta práctica, conocida como “segmentación posterior a las pruebas”, ofrece información muy valiosa sobre los segmentos del visitantes. A su vez, los especialistas en marketing pueden usar esta información para crear contenido diferenciado, más relevante y mejor segmentado.

Si no hay una diferencia real en la tasa de conversión, cada vez que se pruebe un segmento, la probabilidad de un falso positivo es igual al nivel de relevancia. Y, como ya hemos señalado, cuantas más pruebas se ejecuten, más probabilidad habrá de obtener, al menos, un falso positivo en alguna de ellas. En definitiva, cada segmento posterior a una prueba representa una prueba independiente. Con un nivel de relevancia del 5 %, en 20 segmentos posteriores a una prueba existe, de media, un falso positivo. El gráfico anterior muestra cómo aumenta esa probabilidad.

Cuantas más pruebas se ejecuten, más probabilidad habrá de obtener, al menos, un falso positivo en alguna de ellas. En esencia, cada segmento posterior a la prueba representa una prueba separada, que aumenta la probabilidad de un falso positivo. Este aumento puede ser incluso más significativo si los segmentos están correlacionados.

¿Entonces hay que prescindir de la segmentación posterior a las pruebas? No, los segmentos posteriores a las pruebas son útiles. En su lugar, para evitar este problema acumulado de falsos positivos con la segmentación posterior a la prueba, después de haber identificado un segmento posterior a la prueba, considere la posibilidad de probarlo en una nueva prueba. Otra opción es aplicar la corrección de Bonferroni, que explicamos más adelante.

#### Prueba de varias ofertas

Los especialistas en marketing suelen probar más de dos ofertas (o experiencias) entre sí. Por este motivo, a veces las soluciones de prueba A/B se llaman pruebas A/B/n, donde n es el número de ofertas que se prueban simultáneamente.

Es importante tener en cuenta que *cada* oferta probada tiene una tasa de falsos positivos igual al nivel de relevancia, tal como se ha descrito anteriormente. Al cotejar varias ofertas en un mismo entorno de pruebas, estará ejecutando varias pruebas de una forma eficaz. Por ejemplo, si compara cinco ofertas en una prueba A/B/C/D/E, se establecen cuatro comparaciones: control con B, control con C, control con D y control con E. Con un nivel de confianza del 95 %, la probabilidad de un falso positivo es del 18,5 % en lugar del 5 %.

Para mantener el nivel de confianza general en el 95 % y evitar este problema, se debe aplicar lo que se conoce como “corrección de Bonferroni”. Con esta corrección, se divide el nivel de relevancia entre el número de comparaciones para llegar al nivel de relevancia que debe alcanzar un nivel de confianza del 95 %.

Aplicando la corrección de Bonferroni en el ejemplo anterior, se usaría un nivel de relevancia de 5 %/4 = 1,25 %, que es lo mismo que un nivel de confianza del 98,75 % en una prueba individual (100 % - 1,25 % = 98,75 %). Este ajuste mantiene el nivel de confianza real en el 95 % cuando se realizan cuatro pruebas, como en el ejemplo descrito.

## Escollo 2: Declarar ganadores en pruebas de varias ofertas sin una diferencia con relevancia estadística {#section_FA83977C71DB4F69B3D438AF850EF3B6}

Al realizar pruebas con varias ofertas, los especialistas en marketing suelen declarar como ganadora de la prueba la oferta con la mayor alza aunque no exista una diferencia estadísticamente relevante entre el ganador y el segundo finalista. Esta situación se da cuando la diferencia entre las alternativas es inferior a la diferencia entre las alternativas y el control. La imagen siguiente ilustra este concepto. Las barras negras de error representan los intervalos de confianza del alza del 95 %. El alza verdadera de cada oferta en relación con la oferta de control tiene un 95 % de probabilidad de incluirse en el intervalo de confianza (el rango señalado por las barras de error).

![Gráfico de barras del alza de ofertas A, B y C con intervalos de confianza: los intervalos de A y B se superponen, el intervalo de C no](assets/pitfalls2.png)

Las ofertas A y B tienen la mayor alza observada durante la prueba y es poco probable que la oferta C supere en rendimiento a estas ofertas en una próxima prueba, ya que el intervalo de confianza de C ni siquiera se superpone con los intervalos de confianza de A y B. Sin embargo, aunque la oferta A tiene la mayor alza observada durante la prueba, hay muchas posibilidades de que la oferta B ofrezca un mejor rendimiento en una próxima prueba debido a la superposición de los intervalos de confianza.

La conclusión es que ambas ofertas, la A y la B, se deben considerar ganadoras de la prueba.

Por lo general, no es factible ejecutar la prueba el tiempo suficiente para identificar el verdadero rendimiento relativo de las alternativas y, a menudo, la diferencia de rendimiento entre las alternativas es demasiado pequeña para afectar sustancialmente a la tasa de conversión. En estos casos, el resultado se puede interpretar como una asociación y se pueden considerar otros factores, como la estrategia o la alineación con otros elementos de la página, para determinar qué oferta debemos implementar. Al realizar varias pruebas, hay que estar abierto a la posibilidad de que haya más de un ganador, lo cual, en algunos casos, amplía las posibilidades de desarrollo en el sitio web.

Recuerde que, si lo que desea es identificar la oferta con la mayor tasa de conversión, debe comparar todas las ofertas entre sí. En el ejemplo anterior, hay n = 5 ofertas, por lo que hay que realizar n(n-1)/2 o 5 &#42; (5-1)/2 = 10 comparaciones. En este caso, la corrección de Bonferroni exige que el nivel de relevancia de la prueba sea de 5 %/10 = 0,5 %, lo que corresponde a un nivel de confianza del 99,5 %. No obstante, este nivel de confianza puede requerir que la prueba se ejecute durante un periodo de tiempo demasiado prolongado.

## Inconveniente 3: Ignorar los efectos de la potencia estadística {#section_0D517079B7D547CCAA75F80981CBE12A}

La potencia estadística es la probabilidad de que una prueba detecte una diferencia real en la tasa de conversión de distintas ofertas. Una prueba podría no mostrar una diferencia estadísticamente significativa, incluso cuando existe una diferencia real en la tasa de conversión entre dos ofertas al final, debido a la naturaleza aleatoria, o como a los estadísticos les gusta llamarla, &quot;estocástica&quot;, de los eventos de conversión. Podemos considerarlo mala suerte o casualidad. La imposibilidad de detectar una diferencia verdadera en la tasa de conversión se llama “falso negativo” o “error de tipo II”.

Hay dos factores clave que determinan la efectividad de una prueba. En primer lugar, el tamaño de la muestra, es decir, el número de visitantes incluidos en la prueba. Y, en segundo lugar, la magnitud de la diferencia en la tasa de conversión que quiere que detecte la prueba. Tal vez sea intuitivo, pero si solo le interesa detectar grandes diferencias en la tasa de conversión, existe una mayor probabilidad de que la prueba detecte realmente dichas diferencias. De forma similar, cuanto menor sea la diferencia que quiera detectar, mayor deberá ser el tamaño de la muestra y, por lo tanto, el tiempo para obtener ese tamaño de la muestra requerido.

Hoy en día, los especialistas en marketing emplean una potencia estadística insuficiente en gran cantidad de pruebas. En otras palabras, el tamaño de muestra que utilizan es demasiado pequeño. Esto quiere decir que tienen escasas posibilidades de detectar verdaderos positivos aunque exista una diferencia notable en la tasa de conversión. Es más: si se ejecutan continuamente pruebas con una potencia estadística insuficiente, el número de falsos positivos puede ser equiparable al de verdaderos positivos e, incluso, lo puede sobrepasar. A menudo, esto desemboca en la implementación de cambios neutros en un sitio (una pérdida de tiempo) o cambios que, paradójicamente, reducen las tasas de conversión.

![Tabla de los cuatro resultados posibles de una prueba: verdadero positivo, falso positivo (controlado por el nivel de relevancia), falso negativo (controlado por el nivel de potencia) y verdadero negativo](assets/pitfalls3.png)

Para evitar que esto ocurra, hay que tener en cuenta que el estándar típico para que una prueba arroje resultados fiables es un nivel de confianza del 95 % y una potencia estadística del 80 %. Estos porcentajes indican que la prueba ofrece un 95 % de probabilidad de evitar un falso positivo y un 80 % de evitar un falso negativo.

## Inconveniente 4: uso de pruebas unilaterales {#section_8BB136D1DD6341FA9772F4C31E9AA37C}

Las pruebas unidireccionales requieren una diferencia observada más reducida en las tasas de conversión entre las ofertas para declarar un ganador con un cierto nivel de relevancia. Esto parece interesante porque los ganadores se pueden declarar antes y con más frecuencia que cuando se usan pruebas bidireccionales. Pero de acuerdo con el dicho, &quot;No hay almuerzo gratis&quot;, las pruebas unilaterales tienen un costo.

En una prueba unidireccional, probamos si la oferta B es mejor que la oferta A. El sentido de la prueba se debe establecer antes de que esta comience o, en términos estadísticos, “a priori”. Es decir, hay que decidir si lo que queremos probar es si la prueba B es mejor que la A o si la A es mejor que la B, y esto se debe hacer *antes* de iniciar la prueba. No obstante, si miramos los resultados de la prueba A/B, observamos que la B tiene mejor rendimiento que la A y *luego* decidimos llevar a cabo una prueba unidireccional para ver si la diferencia es estadísticamente relevante, estaríamos infringiendo las presuposiciones de la prueba estadística. Infringir las presuposiciones de la prueba significa que los intervalos de confianza no son fiables y que la prueba tiene una tasa de falsos positivos superior a la esperada.

Las pruebas unidireccionales se pueden ver cómo llevar a juicio una oferta con un juez que ya tiene el veredicto. En una prueba unidireccional, ya ha decidido cuál es la oferta ganadora y desea probarla, en lugar de proporcionar a cada experiencia la misma oportunidad de demostrar que es la ganadora. Este tipo de prueba solo debería usarse en las infrecuentes situaciones en que queramos saber si una oferta es mejor que la otra y no al revés. Para evitar el inconveniente de las pruebas unidireccionales, debemos recurrir a una solución de pruebas A/B que siempre utilice pruebas bidireccionales, como [!DNL Adobe Target].

## Escollo 5: Monitorizar las pruebas {#section_EA42F8D5967B439284D863C46706A1BA}

Habitualmente, los especialistas en marketing monitorizan las pruebas A/B hasta que se obtiene un resultado relevante. Después de todo, ¿por qué probar después de haber alcanzado la relevancia estadística?

Desafortunadamente, no es tan simple. No queremos complicar las cosas, pero lo cierto es que monitorizar los resultados influye negativamente en la relevancia estadística real de la prueba. De hecho, aumenta en gran medida la probabilidad de falsos positivos y disminuye la fiabilidad de los intervalos de confianza.

Esto puede resultar confuso. Parece como si dijéramos que si vemos los resultados a mitad de la prueba, podemos hacer que pierdan su relevancia estadística. Eso no es exactamente lo que está pasando. En el ejemplo siguiente vemos por qué.

Supongamos que simula 10 000 eventos de conversión de dos ofertas, y que ambas ofertas tienen tasas de conversión del 10 %. Las tasas de conversión son las mismas, por lo que no debe detectar ninguna diferencia en el alza de conversión al probar las dos ofertas entre sí. Con un intervalo de confianza del 95 %, la prueba genera la tasa de falsos positivos esperada del 5 % cuando se evalúa después de recopilar las 10 000 observaciones. De modo que, si ejecutamos 100 de estas pruebas, obtendremos de media cinco falsos positivos (en realidad, todos los positivos son falsos en este ejemplo, ya que no hay diferencia en la tasa de conversión de ambas ofertas). Sin embargo, si evaluamos la prueba diez veces durante el proceso (cada 1000 observaciones), resulta que la tasa de falsos positivos sube al 16 %. Al monitorizar la prueba, el riesgo de falsos positivos es más del triple ¿Cómo puede ser?

Para entender por qué sucede esto, hay que tener en cuenta las distintas acciones adoptadas cuando se detecta un resultado relevante y cuando no se detecta. Cuando se detecta un resultado estadísticamente relevante, la prueba se detiene y se declara un ganador. No obstante, si el resultado no tiene relevancia estadística, permitiremos que la prueba continúe. Esta situación favorece enormemente un resultado positivo y, por tanto, distorsiona el nivel de relevancia estadística de la prueba.

Para evitar este problema, debe determinar el tiempo que durará la ejecución de la prueba antes de iniciarla. Aunque puede comprobar los resultados de la prueba para asegurarse de que la ha implementado correctamente, no saque conclusiones ni la detenga antes de alcanzar el número de visitantes necesario. En otras palabras, ¡nada de echar un vistazo!

## Escollo 6: Detener las pruebas de forma prematura {#section_DF01A97275E44CA5859D825E0DE2F49F}

Es tentador detener una prueba si una de las ofertas muestra un rendimiento mejor o peor que las otras en los primeros días de la prueba. Sin embargo, cuando el número de observaciones es bajo, existe una alta probabilidad de que se observe un alza positiva o negativa por casualidad, ya que la tasa de conversión se promedia en un número bajo de visitantes. A medida que la prueba recopila más puntos de datos, las tasas de conversión convergen hacia sus verdaderos valores a largo plazo.

En la ilustración siguiente vemos cinco ofertas que tienen la misma tasa de conversión a largo plazo. La oferta B tuvo una tasa de conversión deficiente durante los primeros 2000 visitantes y la tasa de conversión estimada tarda mucho en volver a la tasa verdadera a largo plazo.

![Gráfico de líneas de la diferencia en la tasa de conversión entre cinco ofertas alternativas y el control: las diferencias son grandes para los primeros miles de visitantes, por ejemplo menos 8 a menos 9 por ciento para la Oferta B, y convergen hacia cero a medida que aumenta el número de visitantes](assets/pitfalls4.png)

Este fenómeno se conoce como &quot;regresión a la media&quot; y puede llevar a decepciones cuando una oferta que mostró un buen rendimiento durante los días iniciales de una prueba no es capaz de mantener el mismo rendimiento al final. También puede causar una pérdida de ingresos cuando una buena oferta no se implementa porque, por casualidad, su rendimiento era insuficiente en los primeros días de una prueba.

Al igual que sucede con la monitorización de la prueba, la mejor forma de evitar estos problemas consiste en determinar un número adecuado de visitantes antes de ejecutar la prueba y, una vez iniciada, dejar que siga su curso hasta que este número de visitantes se haya expuesto a las ofertas.

## Escollo 7: Modificar la asignación de tráfico durante el periodo de prueba {#allocation}

Se recomienda no cambiar los porcentajes de asignación de tráfico durante el periodo de prueba, ya que esto puede distorsionar los resultados de la prueba hasta que los datos se normalicen.

Por ejemplo, supongamos que tiene una Prueba A/B en la que el 80 % del tráfico se asigna a la Experiencia A (el control) y el 20 % del tráfico se asigna a la Experiencia B. Durante el periodo de prueba, cambia la asignación a 50 % para cada experiencia. Después de unos días, cambia la asignación de tráfico a 100% para la Experiencia B.

En esta situación, ¿cómo se asignan los usuarios a las experiencias?

Si cambia manualmente la división de asignación al 100 % para la Experiencia B, los visitantes que originalmente se asignaron a la Experiencia A (el control) permanecen en la experiencia que les asignaron inicialmente (Experiencia A). El cambio en la asignación del tráfico afecta únicamente a los nuevos visitantes.

Si desea cambiar los porcentajes o afectar en gran medida el flujo de visitantes en cada experiencia, le recomendamos que cree una nueva actividad o que copie la actividad y luego edite los porcentajes de asignación de tráfico.

Si cambia los porcentajes de diferentes experiencias durante el periodo de prueba, los datos tardan unos días en normalizarse, especialmente si muchos compradores son visitantes que regresan.

Otro ejemplo: si la asignación de tráfico de la prueba A/B se divide en 50/50 y, a continuación, cambia la división a 80/20, durante los primeros días posteriores al cambio los resultados pueden aparecer distorsionados. Si el tiempo de conversión medio es elevado, es decir, que se tarda varias horas o incluso días en realizar una compra, dichas conversiones demoradas pueden afectar a los informes. Así pues, en esa primera experiencia en la que el número pasó de 50 a 80 y el tiempo de conversión promedio son dos días, tan solo los visitantes del 50 % de la población se están convirtiendo el primer día de la prueba; a pesar de que hoy el 80 % de la población esté entrando en la experiencia. Esto hace que parezca que la tasa de conversión se ha desmoronado, pero se volverá a normalizar cuando este 80 % de los visitantes han tardado dos días para convertirse.

## Escollo 8: No tener en cuenta los efectos de la novedad {#section_90F0D24C40294A8F801B1A6D6DEF9003}

Pueden producirse otros eventos inesperados si no se concede el tiempo suficiente para realizar una prueba. Esta vez el problema no es un problema de estadísticas, sino una reacción al cambio por parte de los visitantes. Si cambia una parte consolidada de su sitio web, es posible que los visitantes que regresan interactúen menos con la oferta nueva al principio por los cambios efectuados en el flujo de trabajo habitual. Esto puede hacer que, temporalmente, una nueva oferta superior tenga un rendimiento inferior hasta que los visitantes que regresan se acostumbren a ella: un pequeño precio que hay que pagar teniendo en cuenta las ganancias a largo plazo que reportará la oferta superior.

Para determinar si la nueva oferta presenta un rendimiento inferior debido a un efecto de novedad o si es realmente inferior, puede segmentar los visitantes en visitantes nuevos y recurrentes y comparar las tasas de conversión. Si la única causa es el efecto de novedad, la nueva oferta gana con los nuevos visitantes. A la larga, cuando los visitantes que regresan se vayan acostumbrando a los nuevos cambios, la oferta también ganará entre estos.

El efecto de la novedad también puede funcionar a la inversa. Los visitantes a menudo reaccionan positivamente a un cambio solo porque introduce algo nuevo. Pasado un tiempo, cuando el contenido se queda anticuado o ya no le resulta tan interesante al visitante, la tasa de conversión cae. Este efecto es más difícil de identificar, pero monitorizar minuciosamente los cambios en la tasa de conversión es fundamental para detectarlo.

## Escollo 9: No tener en cuenta las diferencias en el periodo de consideración {#section_B166731B5BEE4E578816E351ECDEA992}

El periodo de consideración es el tiempo que transcurre desde que la solución de pruebas A/B presenta una oferta a un visitante hasta que este efectúa la conversión. Esto puede ser importante en el caso de las ofertas que afectan al periodo de consideración de forma significativa, como una oferta que establezca un plazo, por ejemplo, “Oferta de tiempo limitado. Haga su pedido antes del domingo&quot;.

Las ofertas de este tipo animan a los visitantes a realizar la conversión antes y se ven favorecidas si la prueba se detiene justo después de que caduque la oferta, ya que es posible que la oferta alternativa tenga un plazo más extenso o que no tenga plazo, lo que significa que tiene un periodo de consideración mayor. La alternativa conseguiría conversiones una vez terminada la prueba, pero si la detiene al final del plazo, las siguientes conversiones no se tendrían en cuenta en la tasa de conversión de la prueba.

En la ilustración siguiente observamos dos ofertas que dos visitantes distintos ven a la vez un domingo por la tarde. El periodo de consideración de la oferta A es breve y el visitante realiza la conversión más tarde ese mismo día. Sin embargo, el periodo de consideración de la oferta B es más extenso y el visitante que la vio piensa en ella un tiempo y acaba efectuando la conversión el lunes por la mañana. Si detiene la prueba el domingo por la noche, la conversión asociada a la oferta A se cuenta en la métrica de conversión de dicha oferta, mientras que la conversión asociada a la oferta B no se contabilizará en la métrica correspondiente de esta oferta. Esto pone en una situación de gran desventaja a la oferta B.

![Cronología de domingo a lunes: la oferta A tiene un período de consideración corto y el visitante se convierte en domingo; la oferta B tiene un período de consideración más largo y el visitante se convierte en lunes](assets/pitfalls5.png)

Si quiere evitar este escollo, debe dejar un tiempo para que los visitantes que estuvieron expuestos a las ofertas de la prueba generen la conversión después de haberse detenido una nueva entrada de la prueba. Con esto, podría ver una comparación justa de las ofertas.

## Escollo 10: Usar métricas que no reflejan los objetivos comerciales {#section_F0CD6DC7993B4A6F9BEEBB31CD1D9BEE}

Los especialistas en marketing pueden sentir la tentación de usar métricas de conversión de tráfico elevado y varianza baja en el embudo superior, como la tasa de pulsaciones (CTR), para alcanzar con mayor rapidez un número adecuado de conversiones de prueba. No obstante, debemos pensar muy bien si la CTR es un medio apropiado para el objetivo comercial que deseamos conseguir. Las ofertas con CTR más altos pueden conllevar menores ingresos. Esto puede ocurrir cuando las ofertas atraen visitantes con una tendencia menor a comprar, o cuando la propia oferta, por ejemplo, una oferta de descuento, conduce a menores ingresos.

![Funnel y métricas de CTR en la parte superior para ganancias de por vida en la parte inferior: mayor tráfico y menos variación en la parte superior, más cerca de los objetivos comerciales en la parte inferior](assets/pitfalls6.png)

Vamos a fijarnos en la oferta para esquiar que hay abajo. Genera una CTR mayor que la oferta de ciclismo, pero, como los visitantes gastan más dinero de media cuando eligen la oferta de ciclismo, los ingresos esperados de exponer dicha oferta a un visitante determinado son más elevados. Por lo tanto, una prueba A/B cuya métrica fuera la CTR elegiría una oferta que no maximizara los ingresos, lo cual podría ser el objetivo esencial del negocio.

![Oferta de esquí con un CTR del 20% y un ingreso promedio de $50, así que se esperan ingresos de $10, en comparación con una oferta de ciclismo con un CTR del 10% y un ingreso promedio de $250, así que se esperan ingresos de $25](assets/pitfalls7.png)

Para evitar este problema, monitorice atentamente las métricas de la empresa a fin de identificar el impacto comercial de las ofertas o, mejor aún, use una métrica que se aproxime más a la meta comercial (si es posible).

## Conclusión: Reconocer y sortear los escollos es la clave para tener éxito en las pruebas A/B {#section_54D33248163A481EBD4421A786FE2B15}

Ahora que ya conoce los escollos más habituales de las pruebas A/B, esperamos que sea capaz de identificar cuándo y dónde podría haber incurrido en uno de estos errores. También esperamos que ahora comprenda mejor algunos de los conceptos de estadística y probabilidad que se usan en las pruebas A/B y que, a veces, parece que solo los matemáticos pueden entender.

Los pasos siguientes sirven para evitar estos escollos y lograr mejores resultados en las pruebas A/B:

* Examine detenidamente cuál es la métrica apropiada para la prueba en función de los objetivos relevantes del negocio.
* Decida un nivel de confianza antes de iniciar la prueba y aténgase a este umbral al evaluar los resultados cuando esta finalice.
* Calcule el tamaño de la muestra (número de visitantes) antes de que iniciar la prueba.
* Antes de detener la prueba, espere a que se llegue al tamaño de la muestra calculado.
* Ajuste el nivel de confianza al realizar la segmentación posterior a la prueba o al evaluar más de una alternativa, por ejemplo, mediante la corrección de Bonferroni.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-common-ab-testing-pitfalls.md}}
