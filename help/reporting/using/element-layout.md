---
product: campaign
title: Diseño de elementos
description: Diseño de elementos
badge-v8: label="Also applies to v8" type="Positive" tooltip="Also applies to Campaign v8"
feature: Reporting, Monitoring
exl-id: 79d5c901-905b-4a0e-adb9-91fd6acb186f
TQID: 'https://experienceleague.adobe.com/do7CqEaE2v7cdpI-mXZ2AQ6L4nsyDnEzEXdC-zHEcs4'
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
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 00c9aab788ae3d4fb600d08b9ab9604e3a14d7af
workflow-type: ht
source-wordcount: '458'
ht-degree: 100%
---
# Diseño de elementos{#element-layout}



Además de los diversos gráficos detallados [aquí](../../reporting/using/creating-a-chart.md#chart-types-and-variants), puede adaptar la visualización y añadir elementos a las páginas de informes.

Puede utilizar contenedores: estos permiten vincular varios elementos de una página y configurar su diseño en columnas o celdas. En [esta sección](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/content/web-forms/defining-web-forms-layout#creating-containers){target="_blank"} (documentación de Campaign v8) se explica detalladamente cómo utilizarlos.

Puede configurar el diseño del informe en la raíz del árbol y recargarlo para cada contenedor. Las páginas se ordenan en columnas. Los contenedores también se ordenan en columnas. Solo los elementos estáticos y gráficos se ordenan en celdas.

## Definición de las opciones de cada página {#defining-the-options-for-each-page}

Puede utilizar las opciones en cada página del informe.

La pestaña **[!UICONTROL General]** permite cambiar el título de la página, además de configurar las posiciones de los pies de ilustración y navegar entre las páginas del informe.

![](assets/s_ncs_advuser_report_wizard_022.png)

El campo **[!UICONTROL Title]** permite personalizar la etiqueta en el encabezado de la página del informe. El título de la ventana se puede configurar mediante la ventana **[!UICONTROL Properties]** del informe. Para obtener más información, consulte [Adición de un encabezado y un pie de página](#adding-a-header-and-a-footer).

Las opciones de **[!UICONTROL Display settings]** permiten seleccionar la posición del pie de ilustración del control dentro de una página del informe y definir el número de columnas de la página. Para obtener más información sobre el diseño de página, consulte la sección **Diseño de elementos** de [esta sección](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/content/web-forms/defining-web-forms-layout#positioning-the-fields-on-the-page){target="_blank"} (documentación de Campaign v8).

Seleccione las distintas opciones de la sección **[!UICONTROL Browse]** para autorizar la navegación desde una página de informes a otra. Si la opción **[!UICONTROL Disable next page]** o **[!UICONTROL Disable previous page]** está seleccionada, los botones **[!UICONTROL Next]** y **[!UICONTROL Previous]** desaparecen de la página del informe.

## Adición de un encabezado y un pie de página {#adding-a-header-and-a-footer}

La ventana de propiedades del informe también permite definir los elementos de diseño, como el título de la ventana o el contenido HTML de los encabezados y pies de página.

Para acceder a la ventana de propiedades, haga clic en el botón **[!UICONTROL Properties]** del informe.

![](assets/reporting_properties.png)

La pestaña **[!UICONTROL Page]** permite personalizar la visualización.

![](assets/s_ncs_advuser_report_properties_04.png)

El contenido configurado en esta pestaña es visible en todas las páginas del informe.

La subpestaña **[!UICONTROL Texts]** permite definir el contenido variable: se tiene en cuenta durante el ciclo de traducción si el informe está diseñado para utilizarse en varios idiomas.

Esto permite crear una lista de fragmentos de texto y vincularlos a identificadores:

![](assets/s_ncs_advuser_report_properties_04a.png)

A continuación, inserte estos identificadores en el contenido HTML del informe:

![](assets/s_ncs_advuser_report_properties_04b.png)

Se sustituyen automáticamente por el contenido apropiado cuando se muestra el informe.

Al igual que para los textos HTML, este modo operativo permite centralizar los textos utilizados en el informe y administrar su traducción. La herramienta de traducción integrada de Adobe Campaign recopila automáticamente los textos creados en esta pestaña.
