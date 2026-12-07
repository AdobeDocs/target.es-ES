---
keywords: Script de perfil;atributos de script de perfil;prácticas recomendadas de script de perfil;depurar;depuración;scripts;scripts de perfil;atributos;atributo;parámetro
description: Obtenga información sobre los atributos específicos del visitante que se almacenan en el perfil del visitante para proporcionar información sobre los que se pueden utilizar en las actividades de Adobe [!DNL Target].
title: ¿Qué son los atributos de perfil?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: 6c689629-bbd3-461e-9a68-5b16d4eb4250
TQID: https://experienceleague.adobe.com/jW4BCxf12N2GRN4ZsxNR1xBd0upkEc-FjuTEQ4KvKis
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '2439'
ht-degree: 53%
---
# Atributos de perfil {#profile-attributes}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información acerca de los atributos de perfil específicos del visitante en [!DNL Adobe Target], cómo crear y depurar scripts de perfil, y las prácticas recomendadas y la referencia de JavaScript para scripts.

>[!ENDSHADEBOX]

Los atributos de perfil de [!DNL Adobe Target] son parámetros específicos de un visitante. Estos atributos se almacenan en el perfil del visitante para proporcionar información acerca de ese visitante que puede utilizar en las actividades de.

Un perfil de usuario contiene información demográfica y de comportamiento de un visitante de una página web. Esta información puede incluir la edad, el género, los productos comprados, la última visita, etc. [!DNL Target] utiliza esta información para personalizar el contenido proporcionado a ese visitante. Cuando un visitante navega por el sitio web o regresa para otra sesión, los atributos de perfil guardados se pueden utilizar para segmentar el contenido o registrar información para filtrar segmentos.

## Tipos de atributos de perfil {#attribute-types}

Se encuentran disponibles los siguientes tipos de atributos de perfil:

| Tipo de parámetro | Descripción |
|--- |--- |
| mbox | Se pasan directamente a través del código de la página cuando el mBox se crea. Ver [Pasar parámetros a un mbox global](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=es){target=_blank}.<P>**Nota**: [!DNL Target] tiene un límite de 50 atributos de perfil únicos por llamada de mbox. Si se deben pasar más de 50 atributos de perfil a [!DNL Target], páselos mediante el método **[!UICONTROL API de actualización de perfil]**. Para obtener más información, consulte [Actualizar perfiles](https://experienceleague.adobe.com/docs/target-dev/developer/api/profile-apis/profile-api-overview.html?lang=es){target=_blank}. |
| Perfil | Definido directamente con un fragmento de código de JavaScript. Estos extractos pueden almacenar totales acumulados, como, por ejemplo, el importe total que un consumidor ha gastado, y se ejecutan en cada solicitud de mbox. Consulte [Scripts de perfil](#profile-scripts). |

## Scripts de perfil {#profile-scripts}

Defina un atributo de script de perfil con su fragmento de código de JavaScript asociado. Los scripts de perfil capturan atributos de visitantes en varias visitas. Son fragmentos de código definidos dentro de [!DNL Target] que utilizan una forma de JavaScript del lado del servidor. Por ejemplo, un script de perfil puede capturar la frecuencia con la que un visitante visita el sitio y ver cuándo fue la última vez que lo hizo.

Los scripts de perfil no son lo mismo que los parámetros de perfil. Los parámetros de perfil capturan información sobre los visitantes mediante la implementación con código de mbox de [!DNL Target].

### Creación de un script de perfil {#create}

Cree un script de perfil para capturar un atributo de visitante con un fragmento de código de JavaScript. Los scripts de perfil están disponibles en la ficha **[!UICONTROL Audiencias]** de la interfaz [!DNL Target].

1. Haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Scripts de perfil]**.

   ![Pestaña Scripts de perfil](/help/main/c-target/c-visitor-profile/assets/create-script.png)

1. Elija una de las siguientes opciones:

   * **Crear un nuevo script de perfil:** Haga clic en **[!UICONTROL Crear script]** y, a continuación, escriba el script.

     ![Cuadro de diálogo Crear script de perfil](/help/main/c-target/c-visitor-profile/assets/profile-script.png)

   * **Copie un script de perfil existente:** En la lista **[!UICONTROL Scripts de perfil]**, haga clic en el menú avanzado del script deseado y, a continuación, haga clic en **[!UICONTROL Duplicar]**. A continuación, la copia se puede editar para crear un script de perfil similar.

     ![Cuadro de diálogo Crear script de perfil](/help/main/c-target/c-visitor-profile/assets/profile-script-2.png)

### Ejecución de scripts de perfil {#how-scripts-run}

Los scripts ejecutan “catchers” de atributos de perfil en cada solicitud de ubicación. Cuando se recibe una solicitud de ubicación, [!DNL Target] determina qué actividad debe ejecutarse y muestra el contenido que es apropiado para esa actividad y esa experiencia. [!DNL Target] también rastrea el éxito de la actividad y ejecuta cualquier script de perfil relevante. Este proceso permite rastrear información sobre la visita, como la ubicación del visitante, la hora del día, la cantidad de veces que el visitante ha estado en el sitio, si el visitante ha realizado compras con anterioridad, etc. A continuación, esta información se agrega al perfil del visitante para realizar un mejor seguimiento de la actividad de ese visitante en el sitio.

Los atributos de script de perfil tienen la etiqueta `user.` insertada antes del nombre de atributo. Por ejemplo:

```
if (mbox.name == 'Track_Interest') { 
    if (profile.get('model') == "A5" &&; profile.get('subcat') == "KS6") { 
        return (user.get('A5KS6') || 0) + 1; 
    } 
}
```

Tenga en cuenta lo siguiente:

* Haga referencia a los atributos de script de perfil (incluido el que se está usando) en el código con `user.get('parameterName')`.
* Guarde las variables a las que posiblemente se vaya a tener acceso la próxima vez que se ejecute el script (en la siguiente solicitud de mbox) con `user.setLocal('variable_name', 'value')`. Haga referencia a la variable con `user.getLocal('variable_name')`. Este proceso es útil para situaciones que necesitan la fecha y la hora de la última solicitud.

  Estos valores persisten del mismo modo que un script de perfil, pero solo se puede acceder a ellos dentro del script en el que se establecieron.

* Los parámetros y valores distinguen entre mayúsculas y minúsculas. Haga coincidir las mayúsculas y minúsculas de los parámetros y valores recibidos durante la actividad o prueba.
* Consulte la [referencia de JavaScript para parámetros de perfil de secuencia de comandos](#javascript-reference) para obtener más sintaxis de JavaScript.
* El parámetro permanece en el perfil después de deshabilitar el script. Los usuarios cuyos perfiles ya contienen un parámetro que se utiliza en la audiencia de una actividad podrán participar en esa actividad.
* Los scripts de perfil no se pueden eliminar mientras se utilizan en una actividad.
* No se recomienda crear scripts de perfil dependientes que utilicen el resultado de un script de perfil en otro script de perfil. No se garantiza el orden de ejecución de scripts del perfil.

### Tarjetas de información de script de perfil {#info-cards}

Las tarjetas emergentes con información sobre scripts de perfil, similares a las tarjetas de información de ofertas, muestran las actividades que hacen referencia al script de perfil seleccionado, junto con otros metadatos. Para abrir una tarjeta, haga clic en el icono **[!UICONTROL Información]** del script de perfil deseado en la lista (**[!UICONTROL Audiencias]** > **[!UICONTROL Scripts de perfil]**).

La ficha **[!UICONTROL Información de script]** contiene el nombre, la descripción y el código de script del script de perfil.

![Tarjeta de información de script de perfil](assets/profile_script_info_card.png)

La ficha **[!UICONTROL Uso de scripts]** muestra las audiencias y actividades que hacen referencia al script de perfil seleccionado. Haga clic en **[!UICONTROL Ver detalles completos]** para abrirlo.

![Tarjeta de información de script de perfil > Pestaña Uso de script](assets/profile_script_info_card_usage_tab.png)

>[!NOTE]
>
>La ficha **[!UICONTROL Uso de scripts]** no muestra las actividades que hacen referencia al script de perfil seleccionado en las situaciones siguientes:
>
> * La actividad está en estado **[!UICONTROL Borrador]**.
> * El contenido u oferta utilizado en la actividad emplea variables de script (una oferta en línea dentro de la actividad o una oferta de la biblioteca de ofertas).

### Scripts de perfil deshabilitados por Target {#disabled}

[!DNL Target] deshabilita automáticamente los scripts de perfil en determinadas situaciones, como cuando tardan mucho en ejecutarse o tienen demasiadas instrucciones.

Cuando se deshabilita un script de perfil, aparece un icono de alerta amarillo ![profile_script_invalid image](assets/profile_script_invalid.png) junto al script de perfil en la interfaz de usuario de Target, como se ilustra a continuación:

Al pasar el ratón por encima, aparecen los detalles del error, como se muestra a continuación:

![imagen profile_script_hover](assets/profile_script_hover.png)

Estas son las razones habituales por las que el sistema deshabilita los scripts de perfil:

* Se hace referencia a una variable indefinida.
* Se hace referencia a un valor no válido. Este error suele deberse a valores de redirección URL y otros datos introducidos por el usuario sin la validación adecuada.
* Se están utilizando demasiadas instrucciones JavaScript. [!DNL Target] tiene un límite de 2000 instrucciones JavaScript por script, pero este límite no se puede calcular manualmente leyendo JavaScript. Por ejemplo, Rhino trata todas las llamadas de función y “nuevas” llamadas como 100 instrucciones. Cualquier llamada a cualquier función consume 100 instrucciones. Además, el tamaño de los datos de entrada, como los valores URL, puede afectar a la contabilización de instrucciones.
* No se siguen los elementos resaltados en la sección [prácticas recomendadas](#best).

## Prácticas recomendadas {#best}

Las siguientes directrices ayudan a escribir scripts de perfil simplificados que fallan correctamente, de modo que los scripts se procesan sin forzar una detención de script del sistema. Estas directrices son el resultado de prácticas recomendadas que han demostrado funcionar de manera eficiente, y deben aplicarse junto con los principios y recomendaciones de la comunidad de desarrollo de Rhino.

### Escribir scripts simples {#write-simple}

* Establezca el valor del script actual en una variable local del script de usuario y establezca una conmutación por error a una cadena en blanco.
* Valide la variable local y asegúrese de que no se trate de una cadena en blanco.
* Utilice funciones de manipulación basadas en cadenas en lugar de expresiones regulares.
* Utilice bucles limitados en lugar de bucles sin fin o continuos.
* Mantenga los scripts de perfil pequeños y lo más simples posible.
* Evite las expresiones regulares o utilice solo expresiones regulares simples. Incluso las expresiones simples pueden requerir muchas instrucciones para evaluarlas.
* En una regex, tener punto y asterisco al principio (p. ej.: `/.*match/`, `/a|.*b/`) casi nunca es necesario. La búsqueda de regex comienza desde todas las posiciones en una cadena (a menos que se enlace con `^`), por lo que se asume un punto y un asterisco. La ejecución de la secuencia de comandos se puede interrumpir si este regex coincide con datos de entrada lo suficientemente largos (que pueden contener varios cientos de caracteres).
* Evite la recursión.
* Si los scripts de perfil se vuelven demasiado complejos, considere la posibilidad de utilizar [tokens de respuesta](/help/main/administrating-target/response-tokens.md) en su lugar.

### Mantente dentro de los límites {#limits}

Los scripts de perfil pueden ejecutar un número limitado de instrucciones. La recuento de instrucciones no es obvio, pero los scripts que exceden las 2000 instrucciones se desactivan automáticamente.

| Límite | Valor |
| --- | --- |
| Caracteres de un script | No supere los 1.300 |
| Iteraciones de bucle en un script | No exceda de 50 |
| Instrucciones de JavaScript por script | No supere los 2.000. Consulte [Scripts de perfil deshabilitados por Target](#disabled) para ver cómo se cuentan las instrucciones. |
| Instrucciones de JavaScript en total | [!DNL Adobe] recomienda menos de 5000 |
| Scripts de perfil activos | No debe superar los 300 |

Tenga en cuenta no solo el rendimiento de un script, sino también el rendimiento combinado de todos los scripts. Cada script se ejecuta con cada llamada de mbox individual, por lo que solo se deben ejecutar tantos scripts como sea necesario.

### Errores de prueba y control {#test-failures}

* Scripts de perfil de prueba de rendimiento antes de agregarlos a [!DNL Target]. Todos los scripts de perfil se ejecutan en cada solicitud de mbox. Si los scripts de perfil no se ejecutan correctamente, las solicitudes de mbox tardan más en ejecutarse, lo que puede afectar al tráfico y la conversión.
* Si falla todo, ajuste la secuencia de comandos en un try/catch.

Para obtener más información, consulte la documentación del motor JS Rhino.

## Depuración de scripts de perfil {#debug}

>[!NOTE]
>
>El uso de [!DNL console.log] en un script de perfil no genera el valor del perfil, ya que los scripts de perfil se ejecutan en el servidor.

Se pueden utilizar los métodos siguientes para depurar scripts de perfil:

* **Agregar scripts de perfil como tokens de respuesta:** En [!DNL Target], haga clic en **[!UICONTROL Administración]**, haga clic en **[!UICONTROL Tokens de respuesta]** y, a continuación, habilite el script de perfil para depurarlo.

  Cada vez que se carga una página del sitio con [!DNL Target], parte de la respuesta de [!DNL Target] contiene el valor del script de perfil dado, como se muestra a continuación:

  ![imagen debug_profile_script_1](assets/debug_profile_script_1.png)

* **Use la herramienta de depuración mboxTrace:** Este método requiere un token de autorización que se puede generar haciendo clic en **[!UICONTROL Target]** > **[!UICONTROL Administración]** > **[!UICONTROL Implementación]** > **[!UICONTROL Generar token de autorización]** en la sección **[!UICONTROL Herramientas de depuración]**.

  Luego agregue estos dos parámetros a la dirección URL de la página después de &quot;?&quot;: `mboxTrace=window&authorization=YOURTOKEN`.

  Añadir estos parámetros proporciona algo más de información que el token de respuesta, ya que muestra una instantánea del perfil anterior a la ejecución y otra posterior a la ejecución. También muestra todos los perfiles disponibles.

  ![imagen debug_profile_script_2](assets/debug_profile_script_2.png)

## Captura de datos desde una capa de datos {#data-layer}

Los scripts de perfil no pueden leer una página directamente, incluida una página que reside en una capa de datos, porque se ejecutan en el servidor. Los datos deben pasarse a través de una solicitud de mbox o a través de otros [métodos de obtención de datos en Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=es){target=_blank}. Una vez que los datos están en [!DNL Target], los scripts de perfil pueden leer los datos como un parámetro de mbox o un parámetro de perfil.

## Referencia de JavaScript para parámetros de perfil de secuencia de comandos {#javascript-reference}

Se requieren conocimientos básicos de JavaScript para utilizar de forma eficaz los parámetros de perfil de secuencia de comandos. Esta sección sirve como referencia rápida para esta funcionalidad.

Los parámetros de perfil de secuencia de comandos se encuentran en la pestaña mboxes/perfiles. Se pueden escribir programas de JavaScript que devuelvan cualquier tipo de JavaScript (cadena, entero, matriz, etc.).

### Ejemplos de parámetros de perfil de secuencia de comandos {#examples}

**Nombre:** *user.recency*

```
var dayInMillis = 3600 * 24 * 1000;
if (mbox.name == 'orderThankyouPage') {
    user.setLocal('lastPurchaseTime', new Date().getTime());
}
var lastPurchaseTime = user.getLocal('lastPurchaseTime');
if (lastPurchaseTime) {
    return ((new Date()).getTime() - lastPurchaseTime) / dayInMillis;
}
```

Crea una variable por día según se mide en milisegundos. Si el nombre del mbox es `orderThankyouPage`, establece un atributo de perfil de usuario local (invisible) denominado `lastPurchaseTime` para mostrar el valor de la fecha y la hora actuales. El valor de la última compra se lee y, si se define, [!DNL Target] devuelve el tiempo que ha pasado desde la última compra, dividido por el número de milisegundos en un día (lo que resulta en el número de días desde la última compra).

**Nombre:** *user.frequency*

```
var frequency = user.get('frequency') || 0;
if (mbox.name == 'orderThankyouPage') {
    return frequency + 1;
}
```

Crea una variable denominada `frequency`, iniciándola en el valor anterior o 0, si no había ningún valor anterior. Si el nombre del mbox es `orderThankyouPage`, se devuelve el valor incrementado.

**Nombre:** *user.monetaryValue*

```
var monetaryValue = user.get('monetaryValue') || 0;
if (mbox.name == 'orderThankyouPage') {
    return monetaryValue + parseInt(mbox.param('orderTotal'));
}
```

Crea una variable llamada `monetaryValue`, buscando el valor actual para un visitante determinado (o configurándolo en 0 si no había ningún valor anterior). Si el nombre del mbox es `orderThankyouPage`, se devuelve un nuevo valor monetario sumando el valor anterior y el valor del parámetro `orderTotal` que se pasa al mbox.

**Nombre:** adobeQA

```
if (page.param("adobeQA"))
     return page.param("adobeQA");
else if (page.param("adobeqa"))
     return page.param("adobeqa");
else if (mbox.param("adobeQA"))
     return mbox.param("adobeQA");
```

Crea una variable llamada `adobeQA` para rastrear a un usuario durante [Control de calidad de la actividad](/help/main/c-activities/c-activity-qa/activity-qa.md).

### Objetos y métodos {#objects}

Los parámetros de perfil de script pueden hacer referencia a los siguientes objetos y métodos:

| Objeto o método | Detalles |
| --- | --- |
| `page.url` | La dirección URL actual |
| `page.protocol` | El protocolo usado para la página (http o https). |
| `page.domain` | El dominio URL actual (todo antes de la primera barra). Por ejemplo, `www.acme.com` en `http://www.acme.com/categories/men_jeans?color=blue&size=small`. |
| `page.query` | La cadena de consulta de la página actual. Todo después de “?”. Por ejemplo, `blue&size=small` en `http://www.acme.com/categories/mens_jeans?color=blue&size=small`. |
| `page.param('<par_name>')` | El valor del parámetro indicado por `<par_name>`. Por ejemplo, para la dirección URL `http://www.google.com/search?hl=en& q=what+is+asdf&btnG=Google+Search`, `page.param('hl')` devuelve &quot;en&quot;. |
| `page.referrer` | El mismo conjunto de operaciones que se aplica arriba se aplica al referente y al aterrizaje (por ejemplo, referrer.url es la dirección URL del referente). |
| `landing.url`, `landing.protocol`, `landing.query`, y `landing.param` | Similar a la de la página, pero para la página de destino.<P>Para que la URL de la página de destino funcione según lo previsto, establezca la variable `context` > `browser` > `host`. |
| `mbox.name` | El nombre del mbox activo. |
| `mbox.param('<par_name>')` | Un parámetro de mbox por el nombre dado en el mbox activo. |
| `profile.get('<par_name>')` | El parámetro de perfil de usuario creado por el cliente por el nombre `<par_name>`. Por ejemplo, si el usuario configura un parámetro de perfil denominado “gender”, el valor se puede extraer usando “profile.gender”. Devuelve el valor de “`profile.<par_name>`” configurado para el visitante actual; devuelve nulo si no se ha establecido ninguno. Tenga en cuenta que `profile.get(<par_name>)` se califica como una llamada a una función. |
| `user.get('<par_name>')` | Devuelve el valor de “`user.<par_name>`” configurado para el visitante actual; devuelve nulo si no se ha establecido ninguno. |
| `user.categoryAffinity` | Devuelve el nombre de la mejor categoría. |
| `user.categoryAffinities` | Devuelve una matriz con las mejores categorías. |
| `user.isFirstSession` | Devuelve verdadero si es la primera sesión del visitante. |
| `user.browser` | Devuelve el agente de usuario en el encabezado HTTP. Por ejemplo, un destino de expresión solo puede dirigirse a usuarios de Safari: `if (user.browser != null && user.browser.indexOf('Safari') != -1) { return true; }` |

### Operadores comunes {#operators}

Todos los operadores de JavaScript estándar están presentes y pueden utilizarse. Los operadores JavaScript se pueden utilizar en cadenas y números (así como en otros tipos de datos). Una breve explicación:

| Operador | Descripción |
| --- | --- |
| `==` | Indica igualdad. Es verdadero cuando los operandos de ambos lados son iguales. |
| `!=` | Indica desigualdad. Es verdadero cuando los operandos de ambos lados no son iguales. |
| `<` | Indica que la variable a la izquierda es menor que la variable de la derecha. Se evaluará como false si las variables son iguales. |
| `>` | Indica que la variable a la izquierda es mayor que la variable de la derecha. Se evaluará como false si las variables son iguales. |
| `<=` | Igual que `<`, excepto si las variables son iguales, que entonces se evaluará como true. |
| `>=` | Igual que `>`, excepto si las variables son iguales, que entonces se evaluará como true. |
| `&&` | Lógicamente, “AND” une las expresiones a la izquierda y a la derecha, y es solo verdadero si ambos lados lo son (falso en caso contrario). |
| `\|\|` | Lógicamente, “OR” es una disyuntiva entre las expresiones a la izquierda y a la derecha, y es solo verdadero si uno de los lados lo es (falso en caso contrario). |
| `//` | Comprueba si el origen contiene todos los elementos que el booleano de destino contiene (origen de matriz, destino de matriz).<br>`//` extrae la subcadena del destino (correspondiente a regexp) y la descodifica `Array/*String*/ decode(String encoding, String regexp, String target)`.<br>La característica también admite el uso de valores de cadena constantes, agrupación (`condition1 \|\| condition2) && condition3`) y expresiones regulares (`/[^a-z]$/.test(landing.referring.url)`). |

## Vídeo de formación {#training-video}

+++ Scripts de perfil

Este vídeo incluye información sobre el uso y la creación de scripts de perfil:

* Explicar qué es un script de perfil
* Explicar en qué se diferencia un script de perfil de un parámetro de perfil
* Crear un script de perfil simple
* Usar el menú Token disponible para acceder a las opciones disponibles
* Habilitar y deshabilitar scripts de perfil

>[!VIDEO](https://video.tv.adobe.com/v/3507910?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-profile-parameters.md}}
