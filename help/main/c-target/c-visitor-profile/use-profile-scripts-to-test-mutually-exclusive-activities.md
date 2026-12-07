---
keywords: Script de perfil;atributos de script de perfil;actividades mutuamente exclusivas
description: Aprenda a utilizar atributos de perfil para configurar pruebas en Adobe [!DNL Target] que comparen varias actividades pero que no permitan que los mismos visitantes participen en cada actividad.
title: ¿Puedo usar scripts de perfil para probar actividades mutuamente exclusivas?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '750'
ht-degree: 22%
---
# Uso de scripts de perfil para probar actividades mutuamente exclusivas {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar los atributos de perfil de [!DNL Adobe Target] para configurar pruebas que comparen dos o más actividades sin permitir que los mismos visitantes participen en cada actividad.

>[!ENDSHADEBOX]

La prueba de actividades mutuamente exclusivas evita que un visitante de una campaña afecte a los resultados de la prueba para el resto de actividades. Cuando un visitante participa en varias actividades, puede resultar difícil determinar si el alza positiva o negativa se debió a la experiencia del visitante con una actividad o si las interacciones entre varias actividades afectaron a los resultados de una o más actividades.

Por ejemplo, se pueden probar dos áreas de un sistema de comercio electrónico: hacer que el botón &quot;Agregar al carro de compras&quot; sea rojo en lugar de azul y un nuevo proceso de cierre de compra que reduzca el número de pasos de cinco a dos. Si ambas actividades tienen el mismo evento de éxito (una compra completada), puede resultar difícil determinar si el botón rojo mejora las conversiones o si esas mismas conversiones también aumentaron debido al proceso de cierre de compra mejorado. Al separar las pruebas en actividades mutuamente excluyentes, cada cambio se puede probar de forma independiente.

## Antes de empezar {#before-you-begin}

Tenga en cuenta la siguiente información al utilizar estos scripts de perfil:

* El script de perfil debe ejecutarse antes de que se inicie la actividad y debe permanecer sin cambios durante la actividad.
* Esta técnica reduce la cantidad de tráfico en la actividad, lo que podría requerir que la actividad se ejecute más tiempo. Tenga en cuenta este hecho al estimar la duración de la actividad.

## Configuración de dos actividades {#two-activities}

Configure dos actividades en las que cada visitante vea un grupo diferente de visitantes, de modo que ningún visitante participe en ambas actividades.

1. Para ordenar a los visitantes en grupos en los que cada uno ve una actividad diferente, cree un atributo de perfil. Un atributo de perfil puede clasificar a un visitante en uno de dos o más grupos. Para definir un atributo de perfil denominado “twogroups”, cree la secuencia de comandos siguiente:

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   Las siguientes líneas de la secuencia de comandos determinan el grupo del visitante:

   | Línea | Qué hace |
   | --- | --- |
   | `if (!user.get('twogroups'))` | Determina si el atributo de perfil *twogroups* está establecido para el visitante actual. Si el atributo ya está establecido, no se requiere ninguna otra acción. |
   | `var ran_number=Math.floor(Math.random() *100)` | Declara una nueva variable denominada ran_number, establece su valor en un decimal aleatorio entre 0 y 1 y, a continuación, lo multiplica por 100 y lo redondea a la baja para crear un rango de 100 (0-100). Este intervalo es útil para especificar un porcentaje de visitantes que ven la actividad. |
   | `if (ran_number <= 49)` | Inicia una rutina que determina el grupo al que pertenece el visitante. Si el número devuelto está entre 0 y 49, el visitante se asigna a GrupoA. Si el número es 50-100, el visitante se asigna al grupo B. El grupo determina qué actividad ve el visitante. |

1. Después de crear el atributo de perfil, configure la primera actividad para que se dirija a la población deseada; para ello, es necesario que el parámetro de perfil de usuario `user.twogroups` coincida con el valor especificado para GrupoA.

   >[!NOTE]
   >
   >Seleccione uno de los primeros mbox de la página. Este código determina si un visitante experimenta la actividad. Siempre que el navegador encuentre primero un mbox, se puede utilizar para definir este valor.

1. Configure la segunda actividad para que el parámetro de perfil de usuario `user.twogroups` coincida con el valor especificado para GrupoB.

## Configuración de tres o más actividades {#three-or-more}

La configuración de tres o más actividades mutuamente exclusivas es similar a la de dos, pero se debe cambiar el atributo de perfil JavaScript para crear un grupo independiente para cada actividad y determinar quién ve cada una. La generación de números aleatorios es diferente, dependiendo de si se crea un número impar o par de grupos.

Por ejemplo, para crear cuatro grupos, use el siguiente JavaScript:

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

En este ejemplo, la coincidencia que se utiliza para generar el número aleatorio que asigna un visitante a un grupo es la misma que con solo dos grupos. Se genera un decimal aleatorio y, a continuación, se redondea a la baja para crear un número entero.

### Usar un número impar de grupos {#odd-groups}

Si se crea un número impar de grupos o cualquier número en el que 100 no se divide uniformemente, no redondee el decimal hacia abajo a un entero. Si no se redondea el decimal, es posible especificar intervalos que no sean enteros. Para ello, cambie la siguiente línea:

| | Línea |
| --- | --- |
| Reemplazar | `var ran_number=Math.floor(Math.random()*100);` |
| con | `var ran_number=Math.random()*100;` |

Por ejemplo, para colocar a los visitantes en tres grupos iguales, use el siguiente código:

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
