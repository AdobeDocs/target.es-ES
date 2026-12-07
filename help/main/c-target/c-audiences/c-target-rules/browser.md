---
keywords: opciones del explorador;tipo;tipo de explorador;idioma del explorador;idioma;versión;versión del explorador
description: Aprenda a crear audiencias en [!DNL Adobe Target] para segmentar usuarios que usen un explorador específico u opciones específicas del explorador cuando visiten la página.
title: ¿Puedo segmentar visitantes según el tipo de explorador?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 21%
---
# [!UICONTROL Explorador] {#browser}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a segmentar o excluir visitantes de una audiencia en función del explorador que usen, su idioma o versión, y cómo se actualizaron los atributos de iPad y iPhone.

>[!ENDSHADEBOX]

La categoría [!UICONTROL Explorador] del generador de audiencias identifica como objetivo a los usuarios que usan un explorador específico u opciones específicas del explorador cuando visitan una página. Se pueden segmentar los siguientes navegadores:

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Ópera]**
* [!DNL iPad]
* [!DNL iPhone]

## Elija cómo segmentar los navegadores {#how-to-target}

Existen dos maneras de segmentar exploradores.

### Audiencia creada previamente {#pre-built-audience}

Utilice la audiencia prediseñada para segmentar solo los visitantes que utilizan un explorador específico para visitar el sitio. Por ejemplo, para una extensión [!DNL Chrome], solo se debe dirigirse a [!DNL Chrome] usuarios.

Al configurar la actividad, seleccione el explorador en la lista desplegable. Esta opción dirige la actividad únicamente a los visitantes que usan el navegador especificado.

![Usuarios de Chrome de destino](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### Regla para la audiencia personalizada de un navegador {#customized-rule}

Una audiencia personalizada se dirige a varios exploradores o configura reglas o exclusiones para exploradores, versiones de exploradores o idiomas específicos. Esta funcionalidad proporciona una flexibilidad considerable a la hora de segmentar una actividad según los atributos del explorador.

1. En la interfaz [!DNL Target], haga clic en **[!UICONTROL Audiencias]** > **[!UICONTROL Crear audiencia]**.

1. Asigne un nombre a la audiencia y añada una descripción opcional.

1. Arrastre y suelte **[!UICONTROL Browser]** en el panel del generador de audiencias.

   ![Reglas > Explorador](assets/target_browser.png)

1. Haga clic en **[!UICONTROL Select]** y, a continuación, seleccione una de las siguientes opciones. Para obtener más información, consulte [Opciones de explorador](#browser-options).

   * **Tipo:** dirija la actividad a un navegador o exclúyalo.
   * **Idioma:** Dirija la actividad a ciertos navegadores que están configurados para usar idiomas específicos o exclúyalos.
   * **Versión:** dirija la actividad a ciertas versiones del navegador o exclúyalas.

1. (Opcional) Configure reglas adicionales para la audiencia.

1. Haga clic en **[!UICONTROL Finalizado]**.

El siguiente ejemplo muestra una audiencia que incluye [!DNL Microsoft Edge] usuarios de las versiones 91 o 92:

![Target Edge 91 o 92](assets/target_edge.png)

## Opciones del navegador {#browser-options}

Dirija la actividad a visitantes o exclúyalos en función del tipo, el idioma o la versión de navegador que tengan. Si hay varias opciones, se conectan con un parámetro O.

| Opción | Úselo para lo siguiente | Operadores |
| --- | --- | --- |
| **[!UICONTROL Tipo]** | Dirija la actividad a un navegador o exclúyalo. Seleccione uno o varios. | **[!UICONTROL Es igual que]** se dirige a los exploradores seleccionados. **[!UICONTROL No es igual a]** excluye los exploradores seleccionados. |
| **[!UICONTROL Idioma]** | Dirija la actividad ciertos navegadores que estén configurados en idiomas específicos o exclúyalos. Seleccione uno o varios. | **[!UICONTROL Es igual que]** se dirige a los idiomas de explorador seleccionados. **[!UICONTROL No es igual a]** excluye los idiomas de explorador seleccionados. |
| **[!UICONTROL Versión]** | Dirija la actividad a ciertas versiones del navegador o exclúyalas. | **[!UICONTROL Es igual a]**, **[!UICONTROL No es igual a]**, **[!UICONTROL Es mayor que]**, **[!UICONTROL Es mayor o igual que]**, **[!UICONTROL Es menor que]** y **[!UICONTROL Es menor o igual que]** |

### Idioma {#language}

Por ejemplo, si una oferta solo está disponible en inglés, oriente los exploradores con el idioma establecido en inglés. O bien, si una página no tiene habilitada la característica de doble byte, excluya los exploradores configurados en idiomas del este asiático.

La inclusión o exclusión de idiomas de navegador puede proporcionar una segmentación del visitante más precisa que segmentarlos según la ubicación geográfica, al menos en aquellos casos en los que el idioma es más importante que la ubicación. Por ejemplo, para ofrecer un artículo escrito en inglés, diríjase a países de habla inglesa o a navegadores de destino configurados en inglés. Segmentar según el navegador facilita el artículo a los hablantes de español ubicados en países en los que el español no es el principal idioma.

Se pueden segmentar o excluir los siguientes idiomas de explorador: inglés, francés, alemán, japonés, coreano, portugués, ruso, español y chino tradicional.

### Versión {#version}

Por ejemplo, si una página no aparece correctamente en [!DNL Internet Explorer] versión 11 o anterior, cree una audiencia que excluya esas versiones. Configure una regla en la que el tipo de explorador sea igual a [!DNL Internet Explorer] y agregue una segunda regla en la que la versión sea menor o igual que 11.

En el campo de texto solo se pueden introducir versiones principales. Es decir, la versión especificada incluye las versiones secundarias de la principal. Por ejemplo, si se especifica la versión 10, también se incluyen los visitantes de la versión 10.1.

### Audiencias creadas con la interfaz de usuario de [!DNL Target] {#ui}

En adelante se pueden utilizar los siguientes ajustes:

* **Para coincidencias de explorador[!DNL Apple]**: **[!UICONTROL Móvil]** > **[!UICONTROL Proveedor de dispositivo]** **[!UICONTROL coincide]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **Para que el explorador coincida con la tableta**: **[!UICONTROL Móvil]** > **[!UICONTROL es una tableta]** > **[!UICONTROL true]**

  ![móvil es tableta](/help/main/r-release-notes/assets/is-tablet.png)

* **Para las coincidencias de explorador con iPad**: **[!UICONTROL Móvil]** > **[!UICONTROL Nombre de marketing de dispositivo]** **[!UICONTROL coincide]** [!DNL iPad] con un contenedor Y con **[!UICONTROL Móvil]** > **[!UICONTROL Es una tableta]** es [!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **Para las coincidencias de explorador con iPhone**: **[!UICONTROL Móvil]** > **[!UICONTROL Nombre de marketing de dispositivo]** **[!UICONTROL coincide]** [!DNL iPhone] con un contenedor Y con **[!UICONTROL Móvil]** > **[!UICONTROL Es un teléfono móvil]** es [!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

Muchas otras configuraciones son posibles, por ejemplo, cuando se niegan las condiciones. Algunos ejemplos de condiciones negadas son los siguientes:

* **Para el explorador no coincide con iPhone**: **[!UICONTROL Móvil]** > **[!UICONTROL Proveedor de dispositivo]** **[!UICONTROL no coincide]** **[!UICONTROL Apple]** con un contenedor O con **[!UICONTROL Móvil]** > **[!UICONTROL Es un teléfono móvil]** **[!UICONTROL falso]**

  ![No es un teléfono móvil](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **Para el explorador no coincide con iPad**: **[!UICONTROL Móvil]** > **[!UICONTROL Proveedor de dispositivo]** **[!UICONTROL no coincide]** **[!UICONTROL Apple]** con un contenedor O con **[!UICONTROL Móvil]** > **[!UICONTROL Es una tableta]** que es **[!UICONTROL falsa]**

  ![No es tablet](/help/main/r-release-notes/assets/tablet-false.png)

### Audiencias creadas con scripts de perfil {#profile-scripts}

Si `user.browserType` se usa en audiencias heredadas de [!DNL Target Classic] o en scripts de perfil, realice los siguientes cambios:

* **BrowserType es iPhone:** Reemplazar `user.browserType=="iphone"` por `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`.
* **BrowserType no es iPhone:** Reemplazar `user.browserType!="iphone"` por `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`.
* **BrowserType es iPad:** Reemplazar `user.browserType=="ipad"` por `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`.
* **BrowserType no es iPad:** Reemplazar `user.browserType!="ipad"` por `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`.

## Vídeo de formación {#training-video}

+++ Crear audiencias

Este vídeo incluye información sobre el uso de categorías de audiencia:

* Crear públicos
* Definir categorías de audiencias

>[!VIDEO](https://video.tv.adobe.com/v/3507773?captions=spa)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
