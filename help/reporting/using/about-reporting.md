---
product: campaign
title: Introducción a la creación de informes
description: Obtenga información sobre los informes en Campaign Classic v7 y busque las páginas comunes en Campaign v7 y v8
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 24%
---
# Introducción a la creación de informes {#reporting-overview}

>[!NOTE]
>
>Como parte del proceso de transición de la versión 7 a 8 de Campaign, toda la documentación de Campaign Classic se ha optimizado y reorganizado. Ahora, las funciones comunes solo están disponibles en el conjunto de documentación de Campaign v8. Para obtener más información sobre los informes, consulte la [Documentación de Campaign v8](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}.
>
>[![imagen](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Adobe Campaign permite producir estadísticas sobre los datos de la base de datos con informes integrados, análisis descriptivos, informes personalizados y cubos. La mayoría de estas funciones son comunes en las versiones 7 y 8 de Campaign: están documentadas en la documentación de Campaign v8. Esta página los enumera. También presenta lo que es específico de Campaign Classic v7.

## Creación de informes en Campaign v7 y v8 {#v8-documentation}

* [Introducción a los informes](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}: las herramientas de informes y los informes integrados.
* [Informes integrados](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}: cómo obtener acceso a ellos y a los [informes globales](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"} y [informes de envío](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}.
* [Prácticas recomendadas para la creación de informes](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}: analice sus necesidades y optimice el diseño de sus informes.
* [Analizar poblaciones](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}: cree informes de análisis descriptivo con el asistente, administre dichos informes y casos de uso.
* [Crear nuevos informes](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}: los pasos clave para crear un informe personalizado, luego [crear un nuevo informe](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}, recopilar datos, tablas, gráficos, diseño, contenido condicional, funciones avanzadas, propiedades, acceso y acciones.
* [Introducción a los cubos](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}: cree cubos e indicadores y utilice tablas dinámicas para explorar datos.

## Información específica en Campaign v7 {#v7-specificities}

### Volúmenes {#volumes}

* Al utilizar el módulo Marketing Analytics, los datos del sistema de informes no deben superar los 10 millones de líneas.
* Los informes basados en los cubos solo se pueden utilizar como estándar para los volúmenes de datos con menos de 5 millones de líneas de hechos.

>[!CAUTION]
>
>**Marketing Analytics** es un módulo de Adobe Campaign. Debe instalarse en su instancia para poder utilizar los cubos y las tablas dinámicas.

### Tasas de envío de correos electrónicos {#delivery-rates}

En Campaign v7, la tasa **Success** de un envío de correo electrónico evoluciona de la siguiente manera:

* Cuando el mensaje se transmite al servidor de correo, la tasa comienza en el 100 % y el registro es **Enviado**.
* Cuando se informa de una devolución grave, la tasa disminuye y el registro es **Failed**.
* Cuando se informa de una devolución temporal, la tasa no cambia inmediatamente y el registro es **Enviado**.
* Cuando el reintento de una devolución temporal se realiza correctamente, la tasa no cambia y el registro es **Enviado**.
* Cuando falla el reintento, la velocidad disminuye y el registro es **Failed**.

En Campaign v8, el cálculo es diferente cuando el servicio de comentarios de correo electrónico (EFS) administra los comentarios de correo electrónico. Obtenga más información en [Actualización de datos y tasas de entrega de correo electrónico](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}.

### Actualización de datos {#data-freshness}

En Campaign v7, el envío se ejecuta en la instancia de Marketing, lo que permite un retorno más rápido de los comentarios del MTA. En Campaign v8, los registros de envío se copian cada hora de la instancia intermediaria a la instancia de Marketing y los contadores se actualizan cada 10 minutos.
