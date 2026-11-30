---
product: campaign
title: Importación y exportación de datos
description: Busque las páginas de Campaign v8 que describen importaciones y exportaciones, así como la información específica de las implementaciones locales e híbridas
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 12%
---

# Importación y exportación de datos {#import-and-export-data}

Campaign permite cargar datos de archivos en la base de datos y extraer datos de ella. Puede ejecutar trabajos de una sola toma con los asistentes de importación y exportación o automatizarlos en flujos de trabajo.

>[!NOTE]
>
>Como parte del proceso de transición de la versión 7 a 8 de Campaign, toda la documentación de Campaign Classic se ha optimizado y reorganizado. Ahora, las funciones comunes solo están disponibles en el conjunto de documentación de Campaign v8. Esta página enumera estas páginas y describe la información específica de las implementaciones locales e híbridas.
>
>[![imagen](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## Importación y exportación en la documentación de Campaign v8 {#v8-documentation}

* [Importar y exportar datos](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"} (documentación de Campaign v8): información general de todas las páginas de importación y exportación.
* [Use los asistentes de importación y exportación](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentación de Campaign v8): configure una importación o exportación paso a paso, asigne los campos, reconcilie los datos y administre errores.
* [Importar ejemplos](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"} (documentación de Campaign v8): ejemplos genéricos para importar una lista de destinatarios, agregar nuevos registros, actualizar, insertar y enriquecer datos.
* [Supervisar la ejecución de trabajos](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"} (documentación de Campaign v8): realice un seguimiento de los trabajos de importación y exportación, lea sus registros y rechazos y comprenda sus estados.
* [Comprimir y cifrar archivos](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (documentación de Campaign v8): comprima y cifre los archivos que exporte, y descomprima y descifre los archivos que importe.
* [Prácticas recomendadas del servidor SFTP](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (documentación de Campaign v8): use el servidor SFTP de forma segura y solucione problemas de conexión.
* [Prácticas recomendadas de importación y exportación](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"} (documentación de Campaign v8): mantenga la coherencia de los datos y evite errores comunes.

## Específicas para implementaciones locales e híbridas {#on-premise-hybrid}

### Instalación de las utilidades de compresión y cifrado {#install-utilities}

Si la instalación de Adobe Campaign está in situ, instale la utilidad que desee utilizar (por ejemplo, GPG o GZIP) así como las claves necesarias (clave de cifrado) en el servidor de aplicaciones. A continuación, siga los pasos descritos en [Comprimir y cifrar archivos](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (documentación de Campaign v8).

### Configuración de los comandos de preprocesamiento {#preprocessing-commands}

Si está trabajando con una implementación híbrida, puede configurar los comandos de preprocesamiento utilizados para descomprimir o descifrar archivos directamente desde el archivo de configuración del servidor (serverConf.xml). [Aprenda a configurar comandos de preprocesamiento en el archivo de configuración del servidor](../../installation/using/the-server-configuration-file.md#preprocesscommand).

### requisitos de Panel de control de Campaign {#control-panel}

Para administrar claves GPG o supervisar el almacenamiento del servidor SFTP con el Panel de control de Campaign, la instancia debe actualizarse con la [última versión de GA](../../rn/using/rn-overview.md). Aprenda a comprobar su versión en [esta sección](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version).

Para descifrar archivos con una clave generada en la Panel de control de Campaign, esta también debe estar alojada en AWS. Para comprobar si la instancia está alojada en AWS, siga los pasos detallados en [esta página](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=es){target="_blank"}.

### Solucionar el error &quot;No se pudo resolver el nombre de host&quot; {#resolve-host-name}

Cuando falla una transferencia de archivos con el error &quot;No se pudo resolver el nombre de host&quot;, los registros de sesión y las comprobaciones de lista de permitidos se describen en [Prácticas recomendadas del servidor SFTP](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (Documentación de Campaign v8). Además, si puede acceder al servidor de Adobe Campaign, compruebe lo siguiente:

1. Compruebe si el nombre del servidor se ha agregado al servidor DNS local.
1. Si es así, ejecute el siguiente comando en el servidor de Adobe Campaign para obtener la dirección IP:

   `nslookup <server domain name>`

   Esto confirma que el servidor FTP funciona y se puede acceder a él desde el servidor de aplicaciones Adobe Campaign.

1. Ejecute los comandos tracert y telnet desde el servidor de Adobe Campaign al servidor SFTP para ver si hay algún problema de conexión.
