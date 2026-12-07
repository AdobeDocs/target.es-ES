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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# Preguntas más frecuentes sobre públicos y segmentación {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**En esta página:** Encuentre respuestas a preguntas frecuentes acerca de audiencias y segmentación de experiencias en [!DNL Adobe Target].

>[!ENDSHADEBOX]

Con frecuencia se plantean las siguientes preguntas sobre la segmentación de experiencias y las audiencias, y sobre cómo evalúa [!DNL Target] los valores utilizados para segmentarlas.

## Evaluar direcciones URL y valores {#evaluate}

+++ ¿Cómo evalúa [!DNL Target] las direcciones URL en el direccionamiento?

[!DNL Target] evalúa las direcciones URL de forma diferente en función de si se usa la segmentación de URL de audiencia al crear una actividad o la segmentación de URL al crear una audiencia.

Tenga en cuenta la siguiente URL:

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**Direccionamiento de URL de audiencia**

Para aplicar el direccionamiento de URL de audiencia al crear una actividad, en la página **[!UICONTROL Experiencias]** (paso uno del flujo de trabajo guiado de tres pasos), haga clic en el icono **[!UICONTROL Configurar]** ( ![Configurar icono](/help/main/assets/icons/Setting.svg) ), haga clic en **[!UICONTROL Entrega de páginas]** y, a continuación, especifique la dirección URL que desee.

![URL de entrega de página](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

El direccionamiento de URL de audiencia busca una coincidencia de URL exacta. Si la dirección URL coincide, [!DNL Target] no considera ninguna lógica adicional. En la URL anterior, si la actividad está configurada para activarse en `www.example.com`, la URL coincide con las siguientes URL porque la segmentación de URL de audiencia no depende de las consultas:

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

Más allá de la segmentación de audiencia en la dirección URL, también se pueden especificar valores específicos que se pueden incluir en la consulta.

Los objetivos de URL de audiencia y de URL agregados mediante **[!UICONTROL Reglas de plantilla]** se evalúan como objetivos de URL (consulte Direccionamiento de URL a continuación).

**Direccionamiento de URL**

Para aplicar el direccionamiento de URL, al crear una audiencia, arrastra **[!UICONTROL Páginas del sitio]** y suéltala en el panel **[!UICONTROL Crear audiencias]**, haz clic en **[!UICONTROL Páginas del sitio]**, selecciona una opción de la primera lista desplegable (**[!UICONTROL Página actual]**, **[!UICONTROL Página anterior]** o **[!UICONTROL Página de aterrizaje]**), selecciona **[!UICONTROL URL]** de la segunda lista desplegable, especifica un evaluador y luego especifica la URL que desees.

![Páginas del sitio > Página actual > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

La segmentación por URL transforma la dirección URL en un conjunto de reglas para evaluar:

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* Dominio = `example.com`
* Ruta = `path1/path2/path3`
* Consulta = `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ Al crear cadenas de URL complejas, ¿evalúa [!DNL Target] la dirección URL completa?

Si el mismo nombre de parámetro se utiliza más de una vez en una cadena URL, HTTP considera el primer nombre de parámetro e ignora los parámetros subsiguientes con el mismo nombre.

Por ejemplo, en la siguiente cadena URL:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

se evalúa la primera instancia del parámetro `Category` y se omite el segundo parámetro `Category`.

Una práctica recomendada es tener varios valores asociados a una sola categoría, como se muestra a continuación:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ ¿Cómo compara [!DNL Target] las cadenas que representan números?

Las cadenas que representan números (números de coma flotante también son compatibles) se comparan como números. Si la parte izquierda y derecha de expresiones igual se pueden analizar en un número, las dos partes se comparan como números, no como cadenas.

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

Los números escritos en notación científica siempre se comparan como cadenas. Por ejemplo, &quot;4e-2&quot; solo es igual a &quot;4e-2&quot;. No es *not* igual a &quot;0,04&quot;.

+++

## Audiencias y perfiles {#audiences-profiles}

+++ Al crear audiencias, ¿por qué las audiencias prediseñadas en la biblioteca [!DNL Target] se encuentran en otras categorías?

Las audiencias prediseñadas de la categoría Biblioteca de objetivos son audiencias heredades y existentes de otras categorías. Por ejemplo, la audiencia heredada Biblioteca de objetivos > Nuevos visitantes tiene un equivalente actualizado: Perfil del visitante > Nuevo visitante.

La práctica recomendada es utilizar las audiencias más nuevas, ya que han mejorado el rendimiento. Es posible que algunos clientes usen audiencias prediseñadas heredadas, por lo que no se han eliminado de la interfaz [!DNL Target].

+++

+++ ¿Por qué los nombres de las mismas audiencias en [!DNL Target], Adobe Audience Manager (AAM) y la biblioteca de audiencias en los servicios principales son diferentes?

Los nombres de las audiencias de [!DNL Target] son únicos. Sin embargo, en [!DNL AAM] y en [!DNL Audience Library] se puede usar el mismo nombre para varias audiencias (si están en carpetas diferentes). Cuando [!DNL Target] encuentra un nombre de audiencia que corresponde a una audiencia [!DNL AAM] o [!DNL Audience Library], [!DNL Target] anexa &quot;#&lt;number>&quot; al nombre.

Por ejemplo, se pueden ver las siguientes audiencias: &quot;Usuarios de PC&quot; (en [!DNL AAM]) y &quot;Usuarios de PC #1&quot; (en [!DNL Target]).

+++

+++ ¿Por qué no puedo cambiar el nombre de una audiencia?

Algunas audiencias de [!DNL Target] están predefinidas, como &quot;Nuevos visitantes&quot; y &quot;Visitantes que repiten&quot;. Los usuarios no pueden cambiar el nombre de estas audiencias predefinidas.

+++

+++ ¿Por qué no se muestran todos los parámetros de perfil en la interfaz de usuario de [!DNL Target]?

[!DNL Target] tiene un límite de 50 atributos de perfil únicos por llamada de mbox. Si se deben pasar más de 50 atributos de perfil a [!DNL Target], páselos mediante el método de API **[!UICONTROL Profile Update]**. Para obtener más información, consulte [Actualización de perfil](https://developers.adobetarget.com/api/#authentication-tokens).

+++

+++ ¿Por qué los cambios realizados en las audiencias creadas mediante API no se reflejan en la interfaz de usuario de [!DNL Target]?

A diferencia de las ofertas y los scripts de perfil, los cambios realizados por la API en las audiencias creadas mediante [!DNL Target Standard] no se sincronizan con la interfaz de usuario de [!DNL Target].

+++

## Experiencias y tráfico {#experiences-traffic}

+++ ¿Cómo sé de qué manera se dividirá el tráfico entre los públicos?

De manera predeterminada, el tráfico se divide a partes iguales entre las experiencias. Sin embargo, se pueden especificar objetivos de porcentaje para cada experiencia. En este caso, se genera un número aleatorio que se utiliza para elegir la experiencia que se mostrará. Es posible que los porcentajes resultantes no coincidan exactamente con los objetivos especificados, pero si hay más tráfico significa que las experiencias se dividen más cerca de los objetivos.

+++

+++ ¿Qué experiencia se muestra si un usuario cumple los criterios de una actividad que contiene varias experiencias con varios públicos aptos?

El usuario cumple los requisitos para la primera experiencia/audiencia que se muestre en la página **[!UICONTROL Target]** de la actividad.

Por ejemplo, supongamos que la experiencia/audiencia incluye Windows como Experiencia A, iOS como Experiencia B y California como Experiencia C. Un usuario de California que utiliza un dispositivo Windows cumple los requisitos para la Experiencia A (audiencia de Windows) y la Experiencia C (audiencia de California). A este usuario se le muestra la Experiencia A porque aparece en la lista superior a la Experiencia C en la página **[!UICONTROL Target]**.

+++

+++ ¿Por qué los visitantes ven experiencias para una actividad AP que no deberían ver?

Las actividades de personalización automatizada se evalúan una vez por sesión. Si había sesiones activas que se habían clasificado para una experiencia en particular y desde entonces se han añadido nuevas ofertas, los usuarios ven el nuevo contenido junto con las ofertas mostradas anteriormente. Los usuarios que anteriormente cumplían los requisitos para esas experiencias siguen viéndolas durante la sesión. Para evaluar esto en cada visita a la página, cambie al tipo de actividad Segmentación de experiencias (XT).

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
