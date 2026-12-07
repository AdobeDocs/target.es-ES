---
keywords: administración de la relación con los clientes;servicio de registro de clientes;crs;crm;mbox3rdpartyid;atributos del cliente;segmentación;csv;crm;adobe experience cloud people
description: Aprenda a utilizar los datos de clientes empresariales de una base de datos de administración de la relación con los clientes (CRM) para la segmentación de contenido en [!DNL Adobe Target].
title: ¿Qué son los atributos del cliente y cómo se utilizan?
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 14%
---
# Atributos del cliente {#customer-attributes}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar los datos de clientes empresariales de una base de datos de administración de la relación con los clientes (CRM) para la segmentación de contenido en [!DNL Adobe Target] y a resolver los problemas más frecuentes.

>[!ENDSHADEBOX]

Los datos de clientes empresariales de las bases de datos de administración de la relación con los clientes (CRM) se pueden usar para la segmentación de contenido en [!DNL Adobe Target] mediante el servicio Atributos del cliente.

Los datos de clientes empresariales recopilados a través de múltiples fuentes y almacenados dentro de bases de datos CRM se pueden usar en [!DNL Target] para ofrecer de forma estratégica el contenido más relevante para los clientes, centrándose específicamente en los clientes que regresan. Las Audiencias y los Atributos del cliente aúnan la recopilación y el análisis de datos con las pruebas y la optimización, lo que hace que los datos y las perspectivas sean procesables.

## Funcionamiento de los atributos del cliente {#overview}

El servicio [Atributos del cliente](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=es) forma parte de [!DNL Adobe Experience Cloud] y proporciona a las empresas una herramienta para insertar los datos de sus clientes en la plataforma [!DNL Experience Cloud].

Los datos introducidos en [!DNL Experience Cloud] están disponibles para todos los flujos de trabajo de [!DNL Experience Cloud]. [!DNL Target] utiliza estos datos para dirigirse a los clientes que regresan en función de los atributos. [!DNL Adobe Analytics] consume estos atributos, que pueden utilizarse para el análisis y la segmentación.

![ejemplo de crs](/help/main/c-target/c-visitor-profile/assets/crs.png)

## Antes de empezar {#before-you-begin}

Tenga en cuenta la siguiente información al trabajar con atributos del cliente y [!DNL Target].

### Requisitos previos y cargas {#prerequisites-uploads}

* Algunos requisitos previos deben cumplirse antes de usar el servicio **[!UICONTROL Atributos del cliente]**. Para obtener más información, consulte [Atributos del cliente](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=es#section_BD38693AFBF34926BA28E964963B4EA0).
* Tenga en cuenta las limitaciones relacionadas con las cargas de archivos, como se documenta en [Archivos y fuentes de datos de atributos del cliente](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=es). Como práctica recomendada:

  * Cargar archivos grandes únicos (dentro de los [límites especificados](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=es)). Se prefieren archivos grandes únicos sobre varios archivos más pequeños.
  * Si la carga debe dividirse en varios archivos, asegúrese de que cada archivo de un lote se procese completamente antes de enviar el siguiente archivo del lote.

### Disponibilidad de datos {#data-availability}

* [!DNL Adobe] no garantiza que el 100% de los datos de atributos del cliente (perfil del visitante) procedentes de bases de datos CRM se incorporarán a [!DNL Experience Cloud] y, por lo tanto, estarán disponibles para su uso como destino en [!DNL Target]. En el diseño actual, existe la posibilidad de que no se incorpore un pequeño porcentaje de datos (hasta el 0,1 % de los lotes de producción grandes).
* La duración de los datos de Atributos del cliente importados de [!DNL Experience Cloud] a [!DNL Target] depende de la duración del perfil del visitante, que es de 14 días de forma predeterminada. Para obtener más información, consulte [Duración del perfil del visitante](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime).

### Identificación de visitante {#visitor-identification}

* Si los parámetros `vst.*` son los únicos que identifican al visitante, el perfil &quot;autenticado&quot; existente no se recupera siempre y cuando `authState` no esté autenticado (0). El perfil entra en juego solamente si `authState` se cambia a AUTHENTICATED (1).

  Por ejemplo, si el parámetro `vst.myDataSource.id` se usa para identificar al visitante (donde `myDataSource` es el alias del origen de datos) y no hay ningún MCID ni ID de terceros, al usar el parámetro `vst.myDataSource.authState=0` no se recupera el perfil que podría haberse creado mediante una importación de Atributos del cliente. Si el comportamiento deseado es recuperar el perfil autenticado, `vst.myDataSource.authState` debe tener el valor de 1 (AUTHENTICATED).

* No se pueden enviar los siguientes caracteres en `mbox3rdPartyID`: signo más (+) y barra diagonal (/).

## Usar datos CRM en [!DNL Target] {#use-crm-data}

Use datos CRM en [!DNL Target] cargando un archivo de datos de cliente al servicio [!DNL Customer Attributes] y suscribiendo [!DNL Target] a los atributos.

Complete los siguientes pasos para usar datos CRM en [!DNL Target], como se muestra abajo:

![flujo de trabajo crm](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

Encontrará instrucciones detalladas para completar cada una de las tareas siguientes en [Crear un origen de atributo de cliente y cargar el archivo de datos](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=es).

1. En [!DNL Experience Cloud], haga clic en el icono de menú ( ![icono de menú](/help/main/c-target/c-visitor-profile/assets/menu-icon.png) ) y, a continuación, haga clic en **[!UICONTROL Atributos del cliente]**.

   ![People](/help/main/c-target/c-visitor-profile/assets/people.png)

1. Cree un archivo de datos.

   Exporte datos de clientes desde CRM al formato CSV para crear un archivo .csv. También puede crear un archivo zip o gzip para su carga. Asegúrese de que la primera fila del archivo CSV sea el encabezado y que todas las filas (datos del cliente) tengan el mismo número de entradas.

   La siguiente ilustración muestra un ejemplo de archivo de datos de cliente empresarial:

   ![muestra de crs](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   La siguiente ilustración muestra un ejemplo de archivo .csv de cliente empresarial:

   ![muestra de csv](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. Cree un origen de atributos y cargar el archivo de datos.

   Especifique un Nombre y una Descripción de la fuente de datos y el ID de alias. El identificador de alias es un identificador único que se utilizará en el código de atributos del cliente en `VisitorAPI.js`.

   >[!IMPORTANT]
   >
   >El nombre de la fuente de datos y el nombre del atributo no pueden contener un punto.

   El archivo de datos debe cumplir con los requisitos de carga de archivos y no debe superar los 100 MB. Si el archivo es demasiado grande o los datos deben cargarse de forma recurrente, los archivos pueden cargarse a través de FTP.

   * **HTTPS:** Arrastre y suelte el archivo de datos .csv o haga clic en **[!UICONTROL Examinar]** para cargar desde el sistema de archivos.
   * **FTP:** Haga clic en el vínculo FTP para [cargar el archivo a través de FTP](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=es). En primer lugar, proporcione una contraseña para el servidor FTP proporcionado por Adobe. Especifique la contraseña y haga clic en **[!UICONTROL Listo]**.

   A continuación, transfiera el archivo CSV, ZIP o GZIP al servidor FTP. Una vez completada la transferencia de archivos, cree un archivo con el mismo nombre y una extensión `.fin`. Transfiera este archivo vacío al servidor. Esto indica un final de la transferencia y [!DNL Experience Cloud] comienza a procesar el archivo de datos.

1. Valide el esquema.

   El proceso de validación permite asignar nombres para mostrar y descripciones en atributos cargados (cadenas, números enteros, números, etc.). Asigne cada atributo a su tipo de datos, nombre para mostrar y descripción correctos.

   Haga clic en **[!UICONTROL Guardar]** después de completar la validación del esquema. El tiempo de carga del archivo varía en función del tamaño.

   ![Validar esquema](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. Configure suscripciones y activar el origen de atributos.

   Haga clic en **[!UICONTROL Añadir suscripción]** y, a continuación, seleccione la solución para suscribirse a estos atributos. [Configurar suscripciones](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=es) configura el flujo de datos entre [!DNL Experience Cloud] y las soluciones. Activar el origen de atributos permite el flujo de datos a las soluciones suscritas. Los registros de cliente que se han cargado coinciden con las señales de ID entrantes del sitio web o la aplicación. Para ver los límites aplicables a este paso, consulte [Límites](#limits).

### Límites {#limits}

Tenga en cuenta las siguientes limitaciones al cargar archivos de datos y suscribirse a atributos:

| Límite | Valor |
| --- | --- |
| Tamaño máximo de archivo para cada carga con el método HTTP | 100 MB |
| Tamaño máximo de archivo para cada carga mediante el método FTP | 4 GB |
| Número de atributos a los que puede suscribirse | 5 para [!DNL Target Standard] y 200 para [!DNL Target Premium] |

## Usar atributos del cliente en [!DNL Target] {#use-in-target}

Los atributos del cliente se pueden usar en [!DNL Target] de las siguientes maneras.

### Creación de audiencias de segmentación {#targeting-audiences}

En [!DNL Target], seleccione un atributo del cliente en la sección **[!UICONTROL Perfil del visitante]** al crear una audiencia. Todos los atributos del cliente tienen el prefijo &lt;data_source_name> en la lista. Combine estos atributos según sea necesario con otros atributos de datos para crear públicos.

![Público de Target](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### Creación de scripts de perfil mediante tokens {#profile-scripts}

Se puede hacer referencia a los atributos del cliente en los scripts de perfil con el formato `crs.get('<Datasource Name>.<Attribute name>')`.

Este script de perfil puede usarse directamente en ofertas para enviar atributos que pertenecen al visitante actual.

### Usar mbox3rdPartyID en el sitio web {#mbox3rdpartyid}

Para una implementación correcta, pase `mbox3rdPartyId` como parámetro al mbox global dentro del método `targetPageParams()`. El valor de `mbox3rdPartyId` debe establecerse en el ID de cliente presente en el archivo de datos CSV.

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Uso del servicio de Experience Cloud ID {#experience-cloud-id}

Si se utiliza el servicio Experience Cloud ID, se debe establecer un ID de cliente y un estado de autenticación para que utilicen atributos del cliente en la segmentación. Para obtener más información, consulte [ID de cliente y estado de autenticación](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=es).

Para obtener más información acerca del uso de los atributos del cliente en [!DNL Target], vea [Crear y cargar datos de atributos del cliente](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=es).

## Problemas encontrados con frecuencia {#issues}

Pueden encontrarse los siguientes problemas al trabajar con atributos del cliente y [!DNL Target].

| Problema | Detalles |
| --- | --- |
| Los atributos del cliente se eliminan porque el perfil es demasiado grande | No hay límite de caracteres en un campo concreto del perfil del usuario, pero si el perfil supera los 64 K, se trunca eliminando los atributos más antiguos hasta que el perfil vuelva a estar por debajo de 64 K. |
| Los atributos no aparecen en la biblioteca de audiencias en [!DNL Target], ni siquiera después de varios días | Suele deberse a un problema de conexión de Pipeline. Como solución, pida al equipo de Atributos del cliente que vuelva a publicar la fuente. |
| La entrega no funciona basada en el atributo | El perfil todavía no se ha actualizado en el perímetro. Como solución, pida al equipo de Atributos del cliente que vuelva a publicar la fuente. |
| Problemas de implementación | La ID de visitante no se pasó correctamente (la ID se pasó en `mboxMCGVID` en lugar de `setCustomerId`), o la ID de visitante se pasó correctamente pero el estado de AUTENTICACIÓN no se estableció en Autenticado o `mbox3rdPartyId` no se pasó correctamente. |
| `mboxUpdate` no se realizó correctamente | `mboxUpdate` no se realizó correctamente con `mbox3rdPartyId`. |
| Los atributos del cliente no se importan en [!DNL Target] | Si no se encuentran los datos de Atributos del cliente en [!DNL Target], asegúrese de que la importación se produjo en los últimos *x* días, donde *x* es el valor de [!DNL Target] [Duración del perfil del visitante](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) (14 días de forma predeterminada). |

## Vídeo de formación {#training-video}

+++ Carga de datos sin conexión mediante Atributos del cliente

Este vídeo muestra cómo se importan sin conexión datos de CRM, servicio de asistencia, punto de venta y otros datos de marketing al servicio [!DNL Customer Attributes] y cómo dichos datos se asocian a los visitantes mediante sus identificadores conocidos.

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
