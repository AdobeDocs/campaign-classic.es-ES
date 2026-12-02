---
product: campaign
title: Acerca de las integraciones de Campaign
description: Utilice otras soluciones de Adobe y combine sus diferentes capacidades con Campaign
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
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
source-git-commit: 503b0c03759c7ca69626252699555a1c7724c324
workflow-type: tm+mt
source-wordcount: '921'
ht-degree: 83%
---
# Introducción a las integraciones de Adobe Campaign {#about-campaign-integrations}

[!DNL Adobe CX Enterprise] es un conjunto completo de las mejores soluciones integradas en una plataforma de datos común con un conjunto común de potentes soluciones y aplicaciones.

Obtenga más información sobre las integraciones funcionales disponibles entre Adobe Campaign y las soluciones de [!DNL CX Enterprise] en [esta página](https://experienceleague.adobe.com/es/docs/core-services/interface/administration/integrations){_blank}.

La lista completa de soluciones y servicios de aplicaciones de Adobe que se pueden integrar con Adobe Campaign, así como la documentación asociada, está disponible en [esta sección](#experience-cloud-integrations).

>[!NOTE]
>
>Como parte del proceso de transición de la versión 7 a 8 de Campaign, toda la documentación de Campaign Classic se ha optimizado y reorganizado. Ahora, las funciones comunes solo están disponibles en el conjunto de documentación de Campaign v8. Para obtener más información sobre cómo integrar Campaign con sus soluciones, consulte la documentación de [Campaign v8](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/integration){target=_blank}.
>
>[![imagen](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>Estas integraciones requieren implementar el sistema de administración de identidades (IMS) de Adobe para iniciar sesión con un Adobe ID. [Obtenga más información en esta página](../../integrations/using/about-adobe-id.md).
>

## Vinculación de soluciones {#working-with-experience-cloud-solutions}

Se pueden vincular varias soluciones a [!DNL CX Enterprise]. La **organización** es la entidad del cliente que permite a un administrador configurar grupos y usuarios y controlar el inicio de sesión único (SSO) en [!DNL CX Enterprise]. La organización funciona como una empresa de inicio de sesión que abarca todos los productos y soluciones de [!DNL CX Enterprise]. Generalmente, la organización es el nombre de la empresa. Sin embargo, una empresa puede tener muchas organizaciones.

La administración de la organización y la vinculación de cuentas [!DNL CX Enterprise] se describen detalladamente en el portal de ayuda de [Adobe Experience Cloud](https://experienceleague.adobe.com/es/docs/core-services/interface/administration/organizations){_blank}.

## Administración de cookies e identidades {#id-and-cookies}

Al instalar Adobe Campaign o al integrar una instalación existente con [!DNL CX Enterprise], se activa el [Servicio de identidad de Adobe Experience Cloud](https://experienceleague.adobe.com/es/docs/id-service/using/home){_blank}. Este servicio reemplaza la cookie permanente que utiliza principalmente Adobe Campaign para las funciones de seguimiento.

El Servicio de identidad de Adobe Experience Cloud (servicio de ID) proporciona un ID universal y persistente que identifica a sus visitantes en todas las soluciones en el [!DNL CX Enterprise].

Se asigna un ID de visitante único a los destinatarios que generen registros de seguimiento. Esta ID se guarda en el campo **[!UICONTROL Requester UUID (@sourceID)]** de la tabla **[!UICONTROL nms:trackingLogRcp]**. **Por lo tanto, ya no se pueden utilizar los datos de seguimiento de los destinatarios existentes antes de implementar el servicio de ID de visitante**.

A partir de ese momento, el ID será reconocido por las demás soluciones de [!DNL CX Enterprise] que tengan el mismo CNAME. [Más información](https://experienceleague.adobe.com/es/docs/id-service/using/reference/analytics-reference/cname){_blank}.

## Integraciones de [!DNL CX Enterprise] {#experience-cloud-integrations}

Las tablas siguientes proporcionan acceso a la documentación de integración de [!DNL CX Enterprise] disponible.

### Integraciones comunes de las versiones 7 y 8 {#v8-documentation}

Estas integraciones son comunes en las versiones 7 y 8 de Campaign. Solo se documentan en la documentación de Campaign v8. La información que se aplica solo a implementaciones locales e híbridas está disponible en las páginas vinculadas en la tabla.

<table> 
 <thead> 
  <tr> 
   <th> Soluciones y aplicaciones<br /> </th> 
   <th> Ejemplos de uso<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> Configure esta integración para crear contenido de correo electrónico o formularios asignados a la base de datos de Adobe Campaign directamente en <strong>Adobe Experience Manager</strong>.<br /> <p><a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">Obtenga más información</a> sobre la integración de Adobe Campaign con Adobe Experience Manager. Consulte también <a href="other-v7-specificities.md#aem">detalles locales e híbridos</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> Configure esta integración para insertar imágenes que <strong>Adobe Target</strong> calcula dinámicamente cuando se abre el correo electrónico que Adobe Campaign crea y envía<br /> <p><a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/ac-at" target="_blank">Obtenga más información</a> sobre la integración de Adobe Campaign con Adobe Target. Consulte también <a href="other-v7-specificities.md#target">detalles locales e híbridos</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> Configure esta integración para compartir segmentaciones de público entre las soluciones CX Enterprise y las aplicaciones que utilice.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">Obtenga más información</a> sobre las integraciones de Adobe Campaign y Adobe Audience Manager. Consulte también <a href="other-v7-specificities.md#audience-sharing">detalles locales e híbridos</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Recursos</strong><br /> </td> 
   <td> Configure esta integración para insertar recursos de su biblioteca de CX Enterprise en los correos electrónicos y las páginas de destino creadas en Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">Más información</a> sobre la integración de Adobe Campaign con Assets. Consulte también <a href="other-v7-specificities.md#assets">detalles locales e híbridos</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> Configure esta integración para insertar recursos de su biblioteca de <strong>AEM Assets</strong> en correos electrónicos y páginas de destino creados en Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">Obtenga más información</a> sobre la integración de Adobe Campaign con AEM Assets. Consulte también <a href="other-v7-specificities.md#assets">detalles locales e híbridos</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Activadores de Experience Cloud</strong><br /> </td> 
   <td> Configure la integración entre los <strong>Activadores de Adobe Experience Cloud</strong> y Adobe Campaign para enviar mensajes de correo electrónico personalizados a sus clientes como reacción ante comportamientos específicos que se rastrean en el sitio web de Adobe Analytics.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">Obtenga más información</a> sobre la integración de Adobe Campaign con los activadores de Experience Cloud. Consulte también <a href="other-v7-specificities.md#triggers">detalles locales e híbridos</a>.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### Integraciones de V7 {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> Soluciones y aplicaciones<br /> </th> 
   <th> Ejemplos de uso<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Plataforma de datos de clientes en tiempo real de Adobe (RTCDP)</strong><br /> </td> 
   <td> Configure la integración entre Adobe Campaign y Adobe Real-time Customer Data Platform (RTCDP) para compartir datos de segmentos e importar públicos a Adobe Campaign.<br /> <p><a href="../../integrations/using/get-started-sources-destinations.md">Obtenga más información</a> sobre Campaign: integración de la plataforma de datos del cliente en tiempo real de Adobe.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Sistema de administración de identidades (IMS) de Adobe, Adobe ID</strong><br /> </td> 
   <td> Configure Adobe IMS para conectarse a Adobe Campaign con el mismo Adobe ID que para las demás soluciones de CX Enterprise.<br /> Debe utilizar un Adobe ID para iniciar sesión con el objetivo de utilizar determinadas funcionalidades vinculadas a las integraciones de CX Enterprise.<br /> <p><a href="../../integrations/using/about-adobe-id.md">Obtenga más información</a> sobre la implementación de la Adobe ID con Adobe Campaign.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Conector de Adobe Analytics</strong><br /> </td> 
   <td> Configure esta integración para que Adobe Campaign y Adobe Analytics puedan interactuar mediante segmentos en relación con el comportamiento del usuario tras una campaña de correo electrónico. A la inversa, envía indicadores y atributos de las campañas de correo electrónico que envía Adobe Campaign a Adobe Analytics.<br /> <p><a href="../../integrations/using/gs-aa.md">Obtenga más información</a> acerca de la integración de conectores Campaign - Analytics.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
