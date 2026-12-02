---
product: campaign
title: Marketing viral y social
description: Marketing viral y social
feature: Social Marketing
badge-v8: label="Also applies to v8" type="Positive" tooltip="Also applies to Campaign v8"
exl-id: 10fd561f-1b07-490e-9f66-d67e44a0def5
TQID: 'https://experienceleague.adobe.com/gqy658GwCAAH6KoDuzsYLqn-U2YgKaSeIKdpsy0cuYY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
  - id: c35aa8ae-39a1-5077-a11b-97cb512e4004
    internal-label: Social Marketing
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 00c9aab788ae3d4fb600d08b9ab9604e3a14d7af
workflow-type: ht
source-wordcount: '582'
ht-degree: 100%
---
# Marketing viral y social{#viral-and-social-marketing}

Adobe Campaign le permite configurar herramientas para potenciar el marketing viral.

Esto permite que los destinatarios de los envíos o los visitantes del sitio web puedan compartir información con su red, desde añadir un vínculo a su perfil de Facebook o X (anteriormente conocido como Twitter) hasta enviar un mensaje a un amigo.

![](assets/s_ncs_user_viral_icons.png)

>[!CAUTION]
>
>Para que los vínculos añadidos funcionen correctamente, la página espejo correspondiente debe estar disponible. Para ello, incluya el vínculo a la página espejo en la entrega.

## Redes sociales: compartir un vínculo {#social-networks--sharing-a-link}

Para permitir que los destinatarios de una entrega compartan el contenido de los mensajes con los miembros de su red, debe incluir el bloque personalizado correspondiente.

![](assets/s_ncs_user_viral_add_link.png)

>[!NOTE]
>
>De forma predeterminada, este vínculo no está disponible en la lista de bloques. Puede acceder a él haciendo clic en **[!UICONTROL Other...]** y seleccionando el bloque **[!UICONTROL Social network sharing links]**.

![](assets/s_ncs_user_viral_add_link_via_others.png)

La renderización se realiza de la forma siguiente:

![](assets/s_ncs_user_viral_add_link_rendering.png)

Cuando el destinatario hace clic en el icono de una de las redes sociales mostradas, se redirige automáticamente a su cuenta y puede compartir el contenido del mensaje mediante un vínculo. Esto permite a los miembros de su red acceder a la comunicación.

>[!NOTE]
>
>Este bloque personalizado contiene todos los vínculos (para la entrega de mensajes y poder compartir con todas las redes sociales). Puede modificarse para adecuarse a sus necesidades. Sin embargo, la configuración está reservada para usuarios avanzados. Para editar el bloque personalizado correspondiente, vaya al nodo **[!UICONTROL Resources > Campaign management > Personalization blocks]** en el árbol de Adobe Campaign.

## Marketing viral: enviar a un amigo {#viral-marketing--forward-to-a-friend}

Un servicio viral permite llevar a cabo acciones de recomendación, y estas acciones permiten reenviar un mensaje a un amigo. El perfil del o los destinatarios secundarios se almacena temporalmente en la base de datos (en una tabla específica). Los mensajes reenviados incluyen un vínculo para que el destinatario secundario se suscriba: si lo hace, se añade a la base de datos de Adobe Campaign.

El reenvío de mensajes se basa en los mismos principios que los vínculos de la red social.

Siga estos pasos:

1. Añada el bloque personalizado **[!UICONTROL Social network sharing links]** al cuerpo del mensaje original.
1. El destinatario del mensaje puede hacer clic en el icono **[!UICONTROL Email]** para enviar este mensaje a uno o varios amigos.

   ![](assets/s_ncs_user_viral_email_link.png)

   Un formulario de recomendación permite introducir las direcciones de correo electrónico de los destinatarios secundarios.

   ![](assets/s_ncs_user_viral_email_msg.png)

   El mensaje se envía cuando el destinatario principal hace clic en el botón **[!UICONTROL Next]**.

   >[!NOTE]
   >
   >El contenido de este mensaje se puede personalizar para adecuarse a sus necesidades. Se crea a partir de la plantilla **[!UICONTROL Transfer of original message]**, que se almacena en el nodo **[!UICONTROL Administration > Campaign management > Technical delivery templates]**.
   >
   >También se puede cambiar el formulario de reenvío de mensajes que se pone a disposición del destinatario que realiza el reenvío. Para ello, es necesario cambiar la aplicación web **Viral form** almacenada en el nodo **[!UICONTROL Resources > Online > Web applications]**.

1. En el mensaje reenviado, un vínculo permite al destinatario secundario guardar su perfil en la base de datos. Se proporciona un formulario de entrada para este fin.

   ![](assets/s_ncs_user_viral_create_account_form.png)

   >[!NOTE]
   >
   >Esta configuración se puede adaptar. Para ello, debe modificar la aplicación web **Recipient subscription** almacenada en el nodo **[!UICONTROL Resources > Online > Web applications]**.
   >
   >Para obtener más información sobre las aplicaciones web, consulte [esta sección](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/content/web-applications/about-web-applications){target="_blank"} (documentación de la versión 8 de Campaign).

   Una vez validados, se les envía un mensaje de confirmación: el registro solo es definitivo cuando activen el vínculo en el mensaje de confirmación. Este mensaje se crea en función de la plantilla **[!UICONTROL Registration confirmation]**, que se almacena en el nodo **[!UICONTROL Administration > Campaign management > Technical delivery templates]**.

   El destinatario secundario se añade a la carpeta **Destinatarios** de la base de datos y se suscribe (de forma predeterminada) al servicio informativo **Newsletter**.

## Seguimiento del uso compartido en redes sociales {#tracking-social-network-sharing}

Se hace un seguimiento del uso compartido y acceso a la información compartida. A esta información, recopilada por Adobe Campaign, se puede acceder por dos vías:

* en la pestaña de la entrega **[!UICONTROL Tracking]** (o individualmente para cada destinatario):

  ![](assets/s_ncs_user_network_del_tracking_tab.png)

* en un informe específico **[!UICONTROL Sharing to social networks]**:

  ![](assets/s_ncs_user_viral_report.png)
