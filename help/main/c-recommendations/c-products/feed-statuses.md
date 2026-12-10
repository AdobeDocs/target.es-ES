---
keywords: fuente de recommendations;estado de la fuente;error de carga;probar conexión;solución de problemas
description: Obtenga información sobre cómo leer el estado de una fuente, comprender los errores de carga y corregir errores comunes de fuentes en [!DNL Adobe Target] [!DNL Recommendations].
title: Estados de fuentes y errores de carga en [!DNL Target Recommendations]
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=es#premium newtab=true" tooltip="Consulte qué se incluye en Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: ca9a0f01ffff5c8a32c2a9d8d36c18042587c3fa
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 4%
---
# Estados de fuentes y errores de carga {#feed-statuses}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a leer el estado de una fuente, comprender los errores de carga y corregir errores comunes de fuentes.

>[!ENDSHADEBOX]

Use los estados e indicadores de la fuente en la lista **[!UICONTROL Fuentes]** para seguir el progreso de una fuente. Para obtener información sobre cómo crear una fuente, consulte [Fuentes](/help/main/c-recommendations/c-products/feeds.md).

## Estados de fuente {#status}

Estos son los posibles estados de una fuente:

| Estado | Descripción |
|--- |--- |
| **[!UICONTROL Sincronizando]** | Los detalles de configuración de fuente se están guardando en [!DNL Target]. |
| **[!UICONTROL Error de sincronización]** | No se pudieron guardar los detalles de configuración de fuente en [!DNL Target]. Inténtelo de nuevo. |
| **[!UICONTROL Sin ejecución de fuente]** | Ha creado una fuente, pero no se ha programado (la frecuencia se establece en Nunca). |
| Programado para *fecha y hora* | La fuente no se ha ejecutado, pero está programada para ejecutarse en la fecha y la hora establecidas. |
| **[!UICONTROL Esperando la descarga]** | [!DNL Target] se está preparando para descargar el archivo de fuente. |
| **[!UICONTROL Descargando archivo de fuente]** | [!DNL Target] está descargando el archivo de fuente. |
| **[!UICONTROL Importando elementos]** | [!DNL Target] está importando elementos del archivo de fuente. |
| Fuente importada correctamente a las *horas* | [!DNL Target] ha importado el archivo de fuente en su sistema de entrega de contenido. Se han realizado cambios en los atributos del elemento en el sistema de entrega de contenido, y estos se reflejarán próximamente en las recomendaciones enviadas. Si no ve los cambios esperados, vuelva a intentarlo y actualice la página que contiene recomendaciones.<br>Notas:<ul><li>Si los cambios realizados en los atributos de un elemento resultan en la exclusión de un elemento de las recomendaciones, la exclusión se refleja inmediatamente. Si se agrega un elemento nuevo o los cambios en los atributos hacen que el elemento *ya no se excluya* de las recomendaciones, esto no se reflejará hasta la siguiente actualización del algoritmo, que se producirá en un plazo de 24 horas.</li><li>Cuando se muestra este estado, es posible que las actualizaciones aún no se reflejen en la interfaz de usuario de **[!UICONTROL Catalog Search]**. Aparece un estado separado en **[!UICONTROL Búsqueda en el catálogo]** que indica la última vez que se actualizó el catálogo en el que se puede buscar.</li></ul> |
| **[!UICONTROL Importado parcialmente]** | No se han cargado todas las filas del archivo de fuente. Ver [Descubra por qué ha fallado una fuente](#upload-errors). |
| **[!UICONTROL No se pudo indexar]** | Se ha producido un error en la operación de indexación. Inténtelo de nuevo. |
| **[!UICONTROL Servidor No Encontrado]** | Las ubicaciones de FTP, SFTP o URL no son válidas o no se puede acceder a ellas. |

## Descubra por qué ha fallado una fuente {#upload-errors}

Cuando una fuente no puede cargar o importa solo algunos de sus elementos, la columna **[!UICONTROL Estado]** de la lista **[!UICONTROL Fuentes]** muestra **[!UICONTROL Error al cargar]**, **[!UICONTROL Error al analizar los archivos]** o **[!UICONTROL Importado parcialmente]**. Para averiguar qué ha fallado, utilice una de las siguientes opciones.

**Opción 1: abrir los detalles de la fuente**

1. En la lista **[!UICONTROL Fuentes]**, seleccione la fuente con el estado **[!UICONTROL Error al cargar]**, **[!UICONTROL Error al analizar el archivo]** o **[!UICONTROL Importado parcialmente]**.

   El cuadro de diálogo de detalles muestra la fecha y la hora del último intento, el tipo de origen, la ubicación del archivo de fuente y el número de elementos importados en comparación con el número de elementos del archivo.

1. Para una fuente importada parcialmente, haga clic en **[!UICONTROL Revisar elementos con errores]** para mostrar los elementos que no se importaron y el motivo de cada error, con la fila y el identificador de entidad.

   ![Crear página de fuente](../assets/feeds_7.png)

1. Haga clic en **[!UICONTROL Ver historial de carga]** para mostrar las cargas anteriores de la fuente.

1. Si su organización tiene acceso a Colaborador, también puede hacer clic en **[!UICONTROL Solicitar ayuda a un colaborador]** para obtener ayuda con el fin de corregir el error.

   ![Crear página de fuente](../assets/feeds_8.png)

**Opción 2: abrir el historial de carga**

1. En la lista **[!UICONTROL Fuentes]**, haga clic en el icono **[!UICONTROL Más acciones]** ( ![Icono de más acciones](/help/main/assets/icons/MoreSmallList.svg) ) de la fuente y, a continuación, seleccione **[!UICONTROL Ver historial de carga]**.

   ![Crear página de fuente](../assets/feeds_5.png)

1. Select **[!UICONTROL Ver error]** en la ejecución que no pudo ver el motivo.

   ![Crear página de fuente](../assets/feeds_6.png)

1. Si su organización tiene acceso a Colaborador, también puede hacer clic en **[!UICONTROL Solicitar ayuda a un colaborador]** para obtener ayuda con el fin de corregir el error.

Cuando encuentre el motivo, haga clic en **[!UICONTROL Editar fuente]**, cambie la configuración de la fuente o el archivo de fuente y, a continuación, haga clic en **[!UICONTROL Guardar]**.

Para ver las causas de los errores más comunes, consulte [Solucionar los errores de carga de fuentes](#troubleshoot-upload-errors).


## Solucionar errores de carga de fuentes {#troubleshoot-upload-errors}

En la tabla siguiente se enumeran los errores que se pueden producir cuando una fuente no se puede cargar o importa solo algunos de sus elementos, y cómo corregirlos.

| Error | Solución |
|---|---|
| **Archivo no encontrado (404)** | No se ha encontrado ningún archivo en la dirección URL de la fuente. Compruebe que la ruta de acceso del archivo es correcta y que el archivo sigue existiendo. |
| **Acceso denegado (403)** | El servidor que aloja el archivo denegó el acceso. Asegúrese de que el archivo sea de acceso público o de que [!DNL Target] pueda descargarlo. |
| **Error de autenticación (401 o credenciales)** | [!DNL Target] no pudo iniciar sesión en el servidor que hospeda el archivo. Actualice el nombre de usuario y la contraseña de la fuente. |
| **Servidor no encontrado (DNS)** | No se ha podido encontrar la dirección del servidor. Compruebe el nombre de host en la dirección URL de la fuente. |
| **Se rechazó o agotó el tiempo de espera de la conexión** | [!DNL Target] no se pudo conectar con el servidor que hospeda el archivo. Asegúrese de que el servidor está en línea y acepta conexiones. |
| **Error del servidor del cliente** | El servidor que aloja el archivo devolvió un error. Compruebe que el servidor funciona correctamente. |
| **Error al descargar FTP o FTPS** | [!DNL Target] no pudo descargar el archivo desde el servidor FTP. Compruebe el host FTP, la ruta de archivo y las credenciales. |
| **No se pudo recuperar el archivo** | [!DNL Target] no pudo recuperar el archivo. Compruebe que la dirección URL de la fuente sea correcta y accesible. |
| **Formato de archivo no compatible** | El archivo no tiene un formato compatible. Las fuentes deben ser archivos CSV o [!DNL Google Product Feed]. |
| **Falta el encabezado o no es válido** | Falta la fila de encabezado o está incompleta. Asegúrese de que la primera línea contiene todos los nombres de columna necesarios. Ver [formato CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **No se encontró la carpeta FTP** | No se ha encontrado la carpeta FTP en la configuración de la fuente. Compruebe la ruta de la carpeta. |
| **No se encontró la clasificación de Analytics** | [!DNL Target] no pudo encontrar la clasificación [!DNL Analytics] que usa la fuente. Compruebe la clasificación en la configuración de las fuentes. |
| **Importado parcialmente** | Se omitieron algunas filas porque no eran válidas, por lo que [!DNL Recommendations] podría omitir algunos elementos. Revise los elementos con errores y, a continuación, corrija el archivo de origen. Ver [formato CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Error de vaciado** | Error en el lado [!DNL Adobe] al guardar la fuente. Cree un ticket de servicio de atención al cliente. |
| **Cualquier otro error** | Si su organización tiene acceso a Colaborador, haga clic en **[!UICONTROL Solicitar ayuda a un colaborador]** para solucionar el error. |

Una vez solucionado el problema, edita la fuente y usa **[!UICONTROL Probar conexión]** para confirmar que [!DNL Target] pueda acceder a la fuente y, a continuación, guarda la fuente.
