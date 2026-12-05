---
keywords: resolución de problemas;preguntas más frecuentes;FAQ;FAQs;objetivos;públicos
description: Vea las preguntas más frecuentes (FAQ) sobre audiencias y segmentación de experiencias utilizadas en actividades de Adobe [!DNL Target].
title: ¿Dónde puedo encontrar preguntas y respuestas acerca de objetivos y audiencias?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 49%
---
# Preguntas más frecuentes sobre públicos y segmentación

Lista de preguntas más frecuentes sobre públicos y segmentación de experiencias.

## ¿Cómo evalúa [!DNL Target] las direcciones URL en el direccionamiento? {#url}

Target evalúa las direcciones URL de forma diferente en función de si utiliza el direccionamiento de URL de audiencia al crear una actividad o si utiliza el direccionamiento de URL al crear una audiencia.

Tenga en cuenta la siguiente URL:

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

### Segmentación de URL de audiencia

Para aplicar el direccionamiento de URL de audiencia al crear una actividad, en la página **[!UICONTROL Experiencias]** (paso uno del flujo de trabajo guiado de tres pasos), haga clic en el icono **[!UICONTROL Configurar]** ( ![Configurar icono](/help/main/assets/icons/Setting.svg) ), haga clic en **[!UICONTROL Entrega de páginas]** y, a continuación, especifique la dirección URL que desee.

![URL de entrega de página](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

El direccionamiento de URL de audiencia busca una coincidencia de URL exacta. Si la dirección URL coincide, Target no tiene en cuenta ninguna lógica adicional. En la URL anterior, si la actividad está configurada para activarse en `www.example.com`, la URL coincide con las siguientes URL porque la segmentación de URL de audiencia no depende de las consultas:

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

Más allá de la segmentación de audiencia en la dirección URL, también puede especificar valores específicos que se pueden incluir en la consulta.

Los objetivos de URL de audiencia y de URL agregados mediante **[!UICONTROL Reglas de plantilla]** se evalúan como objetivos de URL (consulte Direccionamiento de URL a continuación).

### Segmentación de URL {#url-targeting}

Para aplicar el direccionamiento de URL, al crear una audiencia, haga clic en arrastrar **[!UICONTROL Páginas del sitio]** y suéltela en el panel **[!UICONTROL Crear audiencias]**, haga clic en **[!UICONTROL Páginas del sitio]**, seleccione una opción de la primera lista desplegable (**[!UICONTROL Página actual]**, **[!UICONTROL Página anterior]** o **[!UICONTROL Página de aterrizaje]**), seleccione **[!UICONTROL URL]** de la segunda lista desplegable, especifique un evaluador y luego especifique la URL que desee.

![Páginas del sitio > Página actual > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

La segmentación por URL transforma la dirección URL en un conjunto de reglas para evaluar:

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* Dominio = `example.com`
* Ruta = `path1/path2/path3`
* Consulta = `queryStringParam1=test123&queryStringParam2=test7`

## Al crear cadenas de URL complejas, ¿evalúa [!DNL Target] la dirección URL completa?

Si utiliza el mismo nombre de parámetro más de una vez en una cadena URL, HTTP tiene en cuenta el nombre del primer parámetro e ignora los parámetros subsiguientes con el mismo nombre.

Por ejemplo, en la siguiente cadena URL:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

se evalúa la primera instancia del parámetro `Category` y se omite el segundo parámetro `Category`.

Una práctica recomendada es tener varios valores asociados a una sola categoría, como se muestra a continuación:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

## Al crear audiencias, ¿por qué las audiencias prediseñadas en la biblioteca [!DNL Target] se encuentran en otras categorías? {#section_9EBF5B0F9DF94168A15B92B905CCF7E0}

Las audiencias prediseñadas de la categoría Biblioteca de objetivos son audiencias heredades y existentes de otras categorías. Por ejemplo, la audiencia heredada Biblioteca de objetivos > Nuevos visitantes tiene un equivalente actualizado: Perfil del visitante > Nuevo visitante.

Se recomienda utilizar las audiencias más nuevas porque han mejorado su rendimiento. Es posible que algunos clientes que utilicen audiencias prediseñadas heredadas, de modo que no se han eliminado de la interfaz de Target.

## ¿Cómo sé de qué manera se dividirá el tráfico entre los públicos? {#section_067EEFB956E7465CBF77EC86834470AB}

De manera predeterminada, el tráfico se divide a partes iguales entre las experiencias. Sin embargo, puede especificar objetivos de porcentaje para cada experiencia. En este caso, se genera un número aleatorio que se utiliza para elegir la experiencia que se mostrará. Es posible que los porcentajes resultantes no coincidan exactamente con los objetivos especificados, pero con más tráfico resulta necesario dividir las experiencias para aproximarse a los objetivos.

## ¿Qué experiencia se muestra si un usuario cumple los criterios de una actividad que contiene varias experiencias con varias audiencias aptas? {#section_94A60B11212D48FD8AB0803C6C7E7253}

El usuario cumple los criterios de la primera experiencia o audiencia que se muestra en la página de **[!UICONTROL Target]** de la actividad.

Por ejemplo, supongamos que la experiencia/audiencia incluye Windows como Experiencia A, iOS como Experiencia B y California como Experiencia C. Un usuario de California que utiliza un dispositivo Windows cumple los requisitos para la Experiencia A (audiencia de Windows) y la Experiencia C (audiencia de California). Este usuario vería la Experiencia A porque aparece en la lista anterior por encima de Experiencia C en la página de Target.

## ¿Por qué los nombres de las mismas audiencias en [!DNL Target] , Adobe Audience Manager (AAM) y la biblioteca de audiencias en los servicios principales son diferentes? {#section_F67E61A607B6444C8DAA4F99C3E95AED}

Los nombres de los públicos en [!DNL Target] son únicos; sin embargo, en [!DNL AAM] y en la [!DNL Audience Library], varios públicos pueden tener el mismo nombre (si están en carpetas diferentes). Cuando [!DNL Target] encuentra un nombre de público que coincide con el de un público [!DNL AAM] o [!DNL Audience Library], [!DNL Target] añade &quot;#&lt;number>&quot; al nombre.

Por ejemplo, es posible que vea las siguientes públicos: “Usuarios en PC” (en [!DNL AAM]) y “Usuarios en PC #1” (en [!DNL Target]).

## ¿Por qué no puedo cambiar el nombre de una audiencia? {#section_54E420556F534D20836E261E253D8B97}

Algunos públicos destinatarios están predefinidos, como “Nuevos visitantes” y “Visitantes que repiten”. Los usuarios no pueden cambiar el nombre de estas audiencias predefinidas.

## ¿Por qué no se muestran todos los parámetros de perfil en la interfaz de usuario de [!DNL Target]? {#section_3CD947D15C984EE9AD19550220E0E8BD}

[!DNL Target] tiene un límite de 50 atributos de perfil únicos por llamada de mbox. Si necesita pasar más de 50 atributos de perfil a [!DNL Target], puede hacerlo por medio del método de API **[!UICONTROL Profile Update]**. Para obtener más información, consulte [Profile Update](https://developers.adobetarget.com/api/#authentication-tokens) en la documentación de la API de Adobe Target.

## ¿Por qué los visitantes ven experiencias para una actividad AP que no deberían ver? {#section_41CECEAE0881446A8D9F3B016857914B}

Las actividades de personalización automatizada se evalúan una vez por sesión. Si hubo sesiones activas que se han calificado para una experiencia en particular y ahora se han agregado nuevas ofertas, los usuarios verán el nuevo contenido junto con las ofertas que se mostraron anteriormente. Debido a que anteriormente se han calificado para esas experiencias, todavía las verían durante la sesión. Si desea evaluar esto en cada visita de página, debe cambiar al tipo de actividad de segmentación de experiencias (XT).

## ¿Por qué los cambios realizados en las audiencias creadas mediante API no se reflejan en la interfaz de usuario de [!DNL Target]? {#section_6BEB237CAC004A06A290F9644E5BF0FB}

A diferencia de las ofertas y los scripts de perfil, los cambios realizados por API en los públicos creados mediante Target Standard no se sincronizan con la interfaz de usuario de Target.

## Las cadenas que representan números (números de coma flotante también son compatibles) se comparan como números.{#strings-that-represent-numbers}

Si la parte izquierda y derecha de expresiones igual se pueden analizar en un número, las dos partes se comparan como números, no como cadenas.

Por ejemplo:

| Valor | Criterios de segmentación | Resultado |
| --- | --- | --- |
| 1.0 | igual a 1 | true |
| 1 | igual a IgnoreCase 1.0 | true |
| 1,230 | igual a 1 | true |
| 1,500 | igual a 1,5 | true |
| 1,200 | menor que 2 | true |
| 2 | mayor que 3,0 | false |
| 045 | igual a 45 | true |

Los números escritos en notación científica siempre se comparan como cadenas.

Por ejemplo,

“4e-2” solo es igual a “4e-2”. *No* será igual a “0,04”.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
