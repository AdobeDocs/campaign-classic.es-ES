---
product: campaign
title: Otras características específicas de la integración de v7
description: Descubra lo que solo se aplica a las implementaciones locales e híbridas de Campaign v7 para las integraciones que también están disponibles en Campaign v8
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '984'
ht-degree: 33%
---
# Otras características específicas de la integración de v7 {#other-v7-specificities}

Las siguientes integraciones son comunes en las versiones 7 y 8 de Campaign. Están documentados en la [documentación de Campaign v8](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/integration){target="_blank"}. Esta página describe lo que se aplica solo a las implementaciones locales e híbridas.

## Déclencheur de Experience Cloud {#triggers}

Para obtener más información sobre cómo usar esta característica, consulte la [documentación de Campaign v8](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}.

Estas son las características específicas de las implementaciones locales e híbridas:

* Para implementar Déclencheur de Experience Cloud, actualice el tipo de autenticación al proyecto de Developer Console en el archivo de configuración **config-&lt;instance-name>.xml**, luego ejecute un `config -reload` y reinicie el proceso de canalización:

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* Después de configurar la opción de canalización, reinicie el proceso de canalización para que los cambios surtan efecto:

  ```
  nlserver restart pipelined@instance
  ```

* Si el proceso de canalización falla con el error &quot;Ninguna tarea corresponde a la máscara pipelined@instance&quot;, su versión de Adobe Campaign no admite la canalización. Compruebe si el elemento canalizado está presente en el archivo de configuración. Si no es así, actualice a Campaign 20.3 / Gold Standard 11 o posterior.
* Si el proceso de canalización falla con el error &quot;el sujeto debe ser una organización o cliente válido&quot;, compruebe que el ID de organización (ImsOrgId) esté establecido en el archivo **serverConf.xml**. Compruebe también si un ID de organización vacío en el archivo de configuración de instancia anula al predeterminado. Si es así, elimínelo.

## Adobe Experience Manager {#aem}

Para obtener más información sobre cómo usar esta característica, consulte la [documentación de Campaign v8](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}.

Estas son las características específicas de las implementaciones locales e híbridas:

Recomendamos encarecidamente que cree una zona de seguridad específica para AEM. Para obtener más información, consulte la [Guía de instalación](../../installation/using/security-zones.md). Para permitir que Adobe Experience Manager se conecte a Adobe Campaign mediante inicio de sesión y contraseña, abra el archivo de configuración **serverConf.xml**, acceda al atributo **allowUserPassword** de la zona de seguridad seleccionada y configúrela en **true**.

## Recursos {#assets}

Para obtener más información sobre cómo usar esta característica, consulte la [documentación de Campaign v8](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}.

Estas son las características específicas de las implementaciones locales e híbridas:

En el contexto de un entorno On-Premise de Adobe Campaign, la integración con Assets no está disponible, a menos que AEM Assets también esté on-premise.

Los activos compartidos desde Adobe Experience Cloud se pueden utilizar en los mensajes de correo electrónico y páginas de destino de la siguiente manera:

1. Cree un nuevo correo electrónico o una nueva página de destino.

   Si utiliza recursos de la biblioteca de recursos de Adobe Experience Manager, utilice una plantilla de envíos creada al [configurar la integración](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"} (documentación de Campaign v8).

   Si no tiene esta plantilla específica, asegúrese de que en las **propiedades** de envío, la **[!UICONTROL Content editing mode]** (pestaña **[!UICONTROL Advanced]**) esté configurada como **DCE** y que se proporcione la cuenta externa de AEM que desea utilizar para acceder a la biblioteca de recursos de AEM Assets.

1. En la ventana de edición, seleccione la opción para añadir una imagen:

   * Si está utilizando el [modo de edición estándar](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=es#adding-images){target="_blank"}, seleccione **[!UICONTROL Image]** > **[!UICONTROL Select a shared asset]**.

     ![](assets/dam_insert_image_standard.png)

   * Si está usando el [modo de edición avanzado](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"} (documentación de Campaign v8) (DCE), vaya a un bloque de imagen y, a través del menú contextual, seleccione **[!UICONTROL Select a shared asset]**.

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >No se pueden insertar imágenes compartidas desde Adobe Campaign en el [acceso web](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"} (documentación de Campaign v8) al utilizar DCE.

1. En la ventana de selección que se abre, seleccione una imagen y, a continuación, confirme la selección.

   Las imágenes disponibles provienen de la biblioteca de Adobe Experience Cloud o de la biblioteca de AEM Assets, según la configuración de la instancia de Adobe Campaign. Consulte la sección [Configuración del acceso a Assets](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"} (documentación de Campaign v8).

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>Si se utiliza la integración con Adobe Target, se puede utilizar una imagen compartida como imagen predeterminada. Consulte [esta página](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/ac-at){target="_blank"} (documentación de Campaign v8).

## Adobe Target {#target}

Para obtener más información sobre cómo usar esta característica, consulte la [documentación de Campaign v8](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}.

Estas son las características específicas de las implementaciones locales e híbridas:

Como cliente alojado o híbrido, póngase en contacto con su representante de Adobe para configurar la integración con Adobe Target. Los pasos siguientes solo se aplican a clientes locales.

Esta integración requiere:

* [!DNL Adobe CX Enterprise] y organizaciones de Adobe Target
* Un “rawbox” de Adobe Target determinada para establecer la conexión con Adobe Campaign

Para configurar esta integración en Adobe Campaign, siga los pasos a continuación:

1. Instale el paquete integrado **[!UICONTROL Integration with the Adobe Experience Cloud]**. [Más información](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   Esto le permite acceder a los recursos compartidos a través del Digital Asset Manager.

1. Permita la conexión mediante IMS (servicio de conexión con Adobe ID) para utilizar imágenes compartidas mediante Adobe Experience Cloud en sus correos electrónicos. [Más información](../../integrations/using/about-adobe-id.md)
1. Navegue a **[!UICONTROL Administration > Platform > Options]** para configurar las opciones del servidor y la organización (inquilino) de Adobe Target:

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]**: servidor de Adobe Target utilizado para la integración. Esta opción está seleccionada de forma predeterminada. Este valor corresponde al **[!UICONTROL Domain Server]** de Adobe Target, seguido del valor **/m2**. Por ejemplo: **tt.omtrdc.net/m2**.
   * **[!UICONTROL TNT_TenantName]**: nombre de organización de Adobe Target. Este valor corresponde al nombre de **[!UICONTROL Client]** de Adobe Target.

>[!CAUTION]
>
>Para las arquitecturas híbridas y alojadas, estas opciones deben configurarse en todos los servidores, incluidos el [servidor intermediario](../../installation/using/mid-sourcing-server.md) y la [instancia de ejecución](../../message-center/using/configuring-instances.md#execution-instance).

## Uso compartido de públicos {#audience-sharing}

Para obtener más información sobre cómo usar esta característica, consulte la [documentación de Campaign v8](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}.

Estas son las características específicas de las implementaciones locales e híbridas:

Antes de enviar una solicitud a Adobe para la integración de uso compartido de audiencias, asegúrese de que Adobe Identity Management System (IMS) esté habilitado en su sistema. [Más información](../../integrations/using/about-adobe-id.md).
