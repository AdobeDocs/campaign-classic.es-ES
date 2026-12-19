---
product: campaign
title: Instalación de paquetes integrados de Campaign Classic
description: Obtenga información sobre cómo instalar paquetes integrados de Campaign
feature: Installation, Application Settings
badge-v7-prem: label="On-premise/hybrid only" type="Caution" url="https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/architecture-and-hosting-models/hosting-models-lp/hosting-models.html?lang=es" tooltip="Applies to on-premise and hybrid deployments only"
exl-id: 2bc077c4-ed65-4157-bfc9-df5d0442f476
TQID: 'https://experienceleague.adobe.com/o-8uf081NQCy3ZB8mmLk0Gm8J9Pu--Zh4znqn3HUjr0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e656c701-3899-4db3-989c-de0980ddfffa
    internal-label: Installation
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '1493'
ht-degree: 17%
---
# Instalación de paquetes integrados de Campaign Classic{#installing-campaign-standard-packages}



## Acerca de los paquetes integrados {#campaign-standard-packages}

Los paquetes integrados contienen un conjunto de funciones que se pueden instalar según sus necesidades y según su contrato. La lista completa de paquetes integrados de Campaign está disponible a continuación.

>[!CAUTION]
>
>Solo puede instalar paquetes que correspondan a las opciones mencionadas en su contrato de licencia.
>
>La instalación de un nuevo paquete puede afectar a toda la plataforma: debe probarse y validarse antes de la implementación final.
>
>Una vez instalado un paquete, no se puede desinstalar.
>
>Como cliente alojado o híbrido, póngase en contacto con Adobe para que implemente un nuevo paquete integrado.

Para instalar un paquete integrado:

1. En la consola del cliente de Adobe Campaign, acceda al asistente de importación de paquetes desde **[!UICONTROL Tools > Advanced > Import package]**.
1. Seleccione **[!UICONTROL Install a standard package]**.
1. En la lista de paquetes, marque los paquetes que desea instalar.
   >[!NOTE]
   >
   >Cuando un paquete aparece en gris, significa que ya está instalado o que no es compatible con su instancia. La compatibilidad se detalla en la tabla siguiente.
1. Haga clic en **[!UICONTROL Next]**, luego en **[!UICONTROL Start]** para iniciar la instalación del paquete.

   Una vez instalados los paquetes, la barra de progreso muestra el **100 %** y puede ver el siguiente mensaje en los registros de instalación: **[!UICONTROL Installation of packages successful]**.

1. **[!UICONTROL Close]** la ventana de instalación.

Los paquetes ya están instalados.

### Lista de paquetes integrados... {#list-of-standard-packages}

La siguiente tabla enumera todos los paquetes integrados de Campaign.

<table> 
 <thead> 
  <tr> 
   <th> Paquete </th> 
   <th> Descripción </th> 
   <th> Tipo de instancia </th>
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Entrega<br /> </td> 
   <td> Supervisa los envíos y los problemas que se puedan detectar cuando se envían mensajes. <a href="../../delivery/using/about-delivery-monitoring.md">Más información</a><br /> </td> 
   <td> Todos</td> 
  </tr> 
  <tr> 
   <td> Campañas de marketing (Campaign)<br /> </td> 
   <td> Define, optimiza, ejecuta y analiza las comunicaciones y las campañas de marketing. <a href="https://experienceleague.adobe.com/docs/campaign/campaign-v8/campaigns/campaigns.html?lang=es" target="_blank">Más información</a><br /> </td> 
   <td> Marketing</td>
  </tr> 
  <tr> 
   <td> Recursos de mercadotecnia (MRM)<br /> </td> 
   <td> Controla las acciones de marketing de forma cooperativa mediante la administración y el seguimiento de las tareas, los presupuestos y los recursos de marketing. <a href="https://experienceleague.adobe.com/docs/campaign/automation/mrm/about-marketing-resource-management.html?lang=es" target="_blank">Más información</a> <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Motor de ofertas (interacción)<br /> </td> 
   <td> Responde en tiempo real durante una interacción con un contacto determinado (un cliente o destinatario) mediante la realización de una o varias ofertas adaptadas.  Opcional. <a href="../../interaction/using/interaction-and-offer-management.md#packages-configuration">Más información</a> <br /> </td> 
   <td> Todo<br /> </td> 
  </tr> 
  <tr> 
   <td> Control del motor de oferta con instancia de ejecución. Opcional.<br /> </td> 
   <td> Paquete que se instalará en la instancia de control para el motor de oferta (interacción). <a href="../../interaction/using/distributed-architectures.md#packages-configuration">Más información</a> </td> 
   <td> Marketing<br /> </td>  
  </tr> 
  <tr> 
   <td> Motor de ofertas para instancias de ejecución. Opcional.<br /> </td> 
   <td> Paquete que se va a instalar en instancias de ejecución para el motor de oferta (interacción). <a href="../../interaction/using/distributed-architectures.md">Más información</a> </td> 
   <td> Mid, Execution <br /> </td>  
  </tr> 
  <!--
  tr> 
   <td> Lead Management (Leads) (deprecated)<br /> </td> 
   <td> Simplifies the process of building and maintaining the entire leads management life cycle. <br /> </td> 
   <td> Yes<br /> </td> 
   <td> Optional, <a href="https://helpx.adobe.com/campaign/kb/deprecated-and-removed-features.html">Learn More</a> </td> 
  </tr
  --> 
  <tr> 
   <td> Redes sociales (Marketing social) <br /> </td> 
   <td> Sincroniza Adobe Campaign con X (anteriormente conocido como Twitter) y Facebook. <a href="../../social/using/about-social-marketing.md">Más información</a> <br /> </td> 
   <td> Todos</td> 
  </tr> 
  <tr> 
   <td> Control de mensajes transaccionales (Centro de mensajes - Control)<br /> </td> 
   <td> Gestiona los mensajes de déclencheur generados a partir de eventos activados desde sistemas de información. Opcional. <a href="../../message-center/using/about-transactional-messaging.md">Más información</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Ejecución de mensaje transaccional (Centro de mensajes - Ejecución) <br /> </td> 
   <td> Garantiza una mayor disponibilidad y una mejor gestión de la carga. Opcional. <a href="../../message-center/using/about-transactional-messaging.md">Más información</a><br /> </td> 
   <td> Ejecución<br /> </td>
  </tr> 
  <tr> 
   <td> Canal LINE<br /> </td> 
   <td> Envía envíos mediante el canal LINE con Adobe Campaign. Opcional. La mensajería transaccional (paquete del centro de mensajes) es obligatoria. <a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/send/other-channels/line" target="_blank">Más información</a> (Documentación de la versión 8 de Campaign) <br /> </td> 
   <td> Todo<br /> </td> 
  </tr> 
  <tr> 
   <td> Canal de correo postal<br /> </td> 
   <td> Envía envíos mediante el canal de correo postal con Adobe Campaign. Opcional. <a href="../../delivery/using/about-direct-mail-channel.md">Más información</a><br /> </td> 
   <td> Todo<br /> </td>
  </tr> 
  <tr> 
   <td> Canal móvil (SMS) <br /> </td> 
   <td> Envía envíos mediante el canal móvil/SMS con Adobe Campaign. Opcional. <a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/send/sms/sms" target="_blank">Más información</a> (Documentación de la versión 8 de Campaign) <br /> </td> 
   <td> Todo<br /> </td> 
  </tr> 
   <tr> 
   <td> Canal de teléfono<br /> </td> 
   <td> Realiza envíos a través del canal telefónico con Adobe Campaign. Se utiliza para el centro de llamadas. Opcional. <a href="../../delivery/using/communication-channels.md">Más información</a> <br /> </td> 
   <td> Todo<br /> </td> 
  </tr> 
  <tr> 
   <td> Canal de aplicaciones móviles<br /> </td> 
   <td> Utiliza la plataforma Adobe Campaign para enviar notificaciones personalizadas a los terminales iOS y Android a través de aplicaciones. Opcional. <a href="../../delivery/using/about-mobile-app-channel.md">Más información</a> <br /> </td> 
   <td> Todo<br /> </td> 
  </tr> 
  <tr> 
   <td> Administrador de contenido<br /> </td> 
   <td> Crea boletines informativos o sitios web recurrentes y, a continuación, valida y publica los mensajes. <a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/send/content-management/about-content-management" target="_blank">Más información</a> <br /> </td> 
   <td> </td>
  </tr> 
  <tr> 
   <td> Encuestas en línea (Gestor de encuestas)<br /> </td> 
   <td> Crea y administra formularios en línea para agregar o modificar información de perfil, suscribirse, cancelar la suscripción o un formulario de entrada de competencia. Opcional. <a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/content/surveys/about-surveys" target="_blank">Más información</a> (Documentación de la versión 8 de Campaign) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Análisis de marketing<br /> </td> 
   <td> Permite analizar y medir datos, calcular estadísticas y simplificar y optimizar la creación y el cálculo de informes. Además, puede crear informes y generar poblaciones objetivo. Opcional. <a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes" target="_blank">Más información</a><br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Gestor de respuestas<br /> </td> 
   <td> Mide el éxito y la rentabilidad de las campañas de marketing u ofrece propuestas para todos los canales de comunicación.  Opcional. <a href="https://experienceleague.adobe.com/es/docs/campaign/automation/response-manager/about-response-manager" target="_blank">Más información</a> (Documentación de la versión 8 de Campaign) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Acceso a datos externos (acceso de datos federado)<br /> </td> 
   <td> Proporciona la opción Acceso de datos federados (FDA) para procesar la información almacenada en una o más bases de datos externas, de modo que pueda acceder a datos externos sin cambiar la estructura de los datos de Adobe Campaign.  Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/workflows/advanced-management/accessing-an-external-database-fda.html?lang=es" target="_blank">Más información</a> <br /> </td> 
   <td> Todo<br /> </td> 
  </tr> 
  <tr> 
   <td> Campaign Optimization (Optimización de la campaña)<br /> </td> 
   <td> Controla, filtra y supervisa la entrega de mensajes para que se ajusten mejor a las necesidades y expectativas de los clientes, de acuerdo con las políticas de comunicación de la empresa. Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/campaign-optimization/campaign-typologies.html?lang=es" target="_blank">Más información</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Monitorización de la capacidad de entrega (capacidad de entrega por correo electrónico)<br /> </td> 
   <td> Mide el éxito de las campañas que llegan a la bandeja de entrada de los destinatarios sin rebotar o marcadas como correo no deseado. Opcional. <a href="../../delivery/using/about-deliverability.md">Más información</a> <br /> </td> 
   <td> Todos </td> 
  </tr> 
  <tr> 
   <td> Administración de cupones<br /> </td> 
   <td> Crea un conjunto de cupones para añadirlos a próximas ofertas de marketing. Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/personalize/personalized-coupons.html?lang=es" target="_blank">Más información</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Renderización de la bandeja de entrada (IR)<br /> </td> 
   <td> Permite obtener una vista previa del mensaje enviado en los diferentes contextos en los que se puede recibir y comprobar la compatibilidad en las aplicaciones y los escritorios principales. Opcional. <a href="../../delivery/using/inbox-rendering.md">Más información</a><br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Marketing central/local (Marketing distribuido)<br /> </td> 
   <td> Implementa campañas cooperativas entre entidades centrales (sede central, departamentos de marketing, etc.) y entidades locales (puntos de venta, agencias regionales, etc.). Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/distributed-marketing/about-distributed-marketing.html?lang=es" target="_blank">Más información</a><br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> Conectores CRM<br /> </td> 
   <td> Proporciona varios conectores CRM para vincular la plataforma de Adobe Campaign a los sistemas de terceros.  <a href="../../platform/using/crm-connectors.md">Más información</a> <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Conectores de análisis web<br /> </td> 
   <td> Permite que Adobe Campaign y Adobe Analytics interactúen mediante el paquete de conectores de Web Analytics. No compatible con mensajes transaccionales (paquete del centro de mensajes). <a href="../../integrations/using/gs-aa.md">Más información</a><br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> Integración de AEM<br /> </td> 
   <td> Permite administrar el contenido de los envíos de correos electrónicos y los formularios directamente en Adobe Experience Manager para beneficiarse de las funcionalidades de edición de contenido de AEM, así como de las capacidades de envío de Adobe Campaign. <a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">Más información</a> (Documentación de la versión 8 de Campaign) <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Integración de audiencias compartidas de Adobe Experience Cloud<br /> </td> 
   <td> Permite intercambiar y compartir audiencias y segmentos con soluciones y aplicaciones de Adobe CX Enterprise. Requiere IMS. <a href="https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">Más información</a> (Documentación de la versión 8 de Campaign) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Integración con Adobe Experience Cloud<br /> </td> 
   <td> Permite importar y exportar audiencias y segmentos de distintas soluciones de CX Enterprise en Adobe Campaign. Opcional. <a href="../../integrations/using/configuring-ims.md#installing-the-package">Más información</a> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Reglamento de protección de datos de privacidad<br /> </td> 
   <td> Contiene funcionalidad adicional para ayudarle con el cumplimiento de la privacidad en Campaign Classic. <a href="https://helpx.adobe.com/es/campaign/kb/acc-privacy.html">Más información</a> <br /> </td> 
   <td> Todos</td> 
  </tr> 
  <tr> 
   <td> Transferir a intermediario <br /> </td> 
   <td> Detalla la instalación y configuración de un servidor intermediario, así como la implementación de una instancia que permite a terceros enviar mensajes en modo intermediario. Opcional. <a href="../../installation/using/mid-sourcing-server.md">Más información</a> <br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> Mid-sourcing platform<br /> </td> 
   <td> Esta configuración es una solución intermedia óptima entre una configuración alojada (ASP) y la internalización. Los componentes de ejecución salientes se llevan a cabo en un servidor "intermediario" alojado en Adobe Campaign. Opcional. <a href="../../installation/using/mid-sourcing-server.md">Más información</a> <br /> </td> 
   <td> Intermediario </td> 
  </tr> 
  <tr> 
   <td> Compatibilidad con AMP<br /> </td> 
   <td> Permite utilizar la nueva AMP interactiva para el formato de correo electrónico y enviar correos electrónicos dinámicos. Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-interactive-content.html?lang=es" target="_blank">Más información</a> <br /> </td> 
   <td> Todos </td> 
  </tr> 
  <tr> 
   <td> Conector ACS (obsoleto)<br /> </td> 
   <td> Vincula Adobe Campaign v7 y Adobe Campaign Standard. Se trata de una función integrada en Campaign v7 que duplica automáticamente los datos en Campaign Standard, lo que une lo mejor de ambas aplicaciones. Opcional.<br /> </td> 
   <td> Marketing </td> 
  </tr> 
 </tbody> 
</table>

### Paquete de Message Center {#message-center-package}

Debe instalar canales de entrega (correo electrónico, canal móvil, canal de aplicación móvil, LINE, etc.) antes de instalar la mensajería transaccional (paquete del centro de mensajes). Si ha iniciado un proyecto de centro de mensajes solo de correo electrónico y necesita agregar un canal nuevo posteriormente, debe seguir estos pasos:

1. Instale el nuevo canal, por ejemplo el **canal móvil**, mediante el asistente de importación de paquetes (**[!UICONTROL Tools > Advanced > Import package > Adobe Campaign package]**).
1. Importe el archivo ( **[!UICONTROL Tools > Advanced > Import package > File]**) y seleccione:

   ```
   \datakit\nms\[Your language]\package\messageCenter.xml
   ```

1. En **[!UICONTROL XML data content to import]**, conserve solamente la plantilla de entrega del Centro de mensajes correspondiente al canal relacionado. Por ejemplo, si ha agregado el **canal móvil**, conserve solamente el elemento **entities** correspondiente a la plantilla **[!UICONTROL Mobile transactional message]** (smsTriggerMessage). Si has agregado **Canal de aplicaciones móviles**, conserva solamente las plantillas **mensaje transaccional de iOS** (iosTriggerMessage) y **mensaje transaccional de Android** (androidTriggerMessage).

   ![](assets/messagecenter_install_channel.png)


### Configuración del canal [!DNL LINE]{#line-package}

Para configurar el canal [!DNL LINE], primero debe instalar el paquete [!DNL LINE].

En el contexto de una configuración intermediaria, debe:

* Instale el paquete [!DNL LINE] tanto en la instancia de Marketing como en la de MID

* Configure la cuenta externa [!DNL LINE] en la instancia de mkt para que apunte a la instancia de mid cambiando el modo de envío. [Más información](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/send/other-channels/line#configure-line-external){target="_blank"} (documentación de Campaign v8)

* Configure las credenciales de [!DNL LINE] en la cuenta externa de la instancia MID.

>[!CAUTION]
>
>Las plantillas de entrega del Centro de mensajes para el canal [!DNL LINE] no estarán disponibles si los paquetes del Centro de mensajes están instalados antes de [!DNL LINE].