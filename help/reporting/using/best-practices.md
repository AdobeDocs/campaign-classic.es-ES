---
product: campaign
title: Prácticas recomendadas para la creación de informes
description: Prácticas recomendadas para la creación de informes de Campaign
feature: Reporting, Monitoring
badge: label="v7" type="Informative" tooltip="Se aplica solo a Campaign Classic v7"
exl-id: 0c7f00f3-b16d-41c5-a7b1-f5a59201bf8c
TQID: 'https://experienceleague.adobe.com/0NZ2bS4K-X1okyD-snv-pBDekzNqmFV5soF-qUOOVKo'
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: cce1f22c34cbd13d063850a7ca636a3b0dfc62f6
workflow-type: ht
source-wordcount: '870'
ht-degree: 100%
---
# Prácticas recomendadas para la creación de informes{#best-practices-reporting}



## Analice sus necesidades{#analyzing-needs}

La utilización de una herramienta de sistema de informes depende del volumen de datos a manipular, de su complejidad y del tipo de sistema de informes que se deben configurar.

Para optimizar la creación, el uso y la duración de un informe, debe revisar las necesidades que desee satisfacer. Este primer análisis le permite identificar el tipo de informe que va crear y la mejor forma de crearlo. Para crear el informe, siga estos pasos:

1. Identificación de la necesidad

   El primer paso es identificar claramente la necesidad: lo que desea mostrar en el informe y cuál es su cometido (monitorización, análisis, exportación de datos, etc.).

   Adobe Campaign ofrece una amplia gama de capacidades de elaboración de informes. Es importante analizar su necesidad para identificar la funcionalidad más adecuada.

   Por ejemplo, puede:

   * Explore los datos de la base de datos y defina las medidas. Obtenga más información [en esta sección](../../reporting/using/ac-cubes.md)
   * Añada indicadores a un informe existente. Obtenga más información [en esta sección](../../reporting/using/about-reports-creation-in-campaign.md)
   * Vista de los datos en la base de datos. Obtenga más información [en esta sección](../../reporting/using/about-descriptive-analysis.md)
   * Creación de un nuevo informe de envío. Obtenga más información [en esta sección](../../reporting/using/about-reports-creation-in-campaign.md)),
   * Exportar datos de la base de datos de Adobe Campaign (mediante un flujo de trabajo; consulte [esta sección](https://experienceleague.adobe.com/es/docs/campaign/automation/workflows/introduction/about-workflows){target="_blank"} (documentación de la versión 8 de Campaign)
   * Cree una tabla dinámica. Obtenga más información [en esta sección](../../reporting/using/creating-a-table.md#creating-a-breakdown-or-pivot-table)
   * Explorar datos agregados. Obtenga más información [en esta sección](../../reporting/using/ac-cubes.md)
   * Utilice un asistente para analizar los datos. Obtenga más información [en esta sección](../../reporting/using/about-descriptive-analysis.md)
   * Analice grandes volúmenes de datos. Obtenga más información [en esta sección](../../reporting/using/about-reports-creation-in-campaign.md)

1. Identificación de la población objetivo

   Después, necesita saber a quién se dirige el informe que desea crear, saber el tipo de público que desea que lo vea y el modo de visualización del informe (en un navegador, en Adobe Campaign, para un objeto específico, para la plataforma completa, etc.).

   También puede crear informes para:

   * Todos los operadores de Adobe Campaign.
   * Operadores con derechos de acceso a una única campaña de marketing.
   * Un operador individual para uso temporal.
   * Todos los operadores con acceso web, etc.

   Estas consideraciones también deben tener en cuenta los problemas relacionados con los derechos de acceso y de seguridad.

1. Definición del contenido

   Luego necesita saber qué tipo de datos desea mostrar: indicadores de entrega, informes sobre los perfiles de base de datos, etc.

   También es necesario conocer la naturaleza de estos datos (simples, resultantes de un cálculo, importantes, etc.), su ubicación (en Adobe Campaign, en un sistema de terceros), la frecuencia de actualización para definir la periodicidad del cálculo (diariamente, semanalmente, sobre la marcha), así como su volumen.

   Los problemas relacionados con los volúmenes de datos y las actualizaciones se deben observar cuidadosamente para evitar problemas en la visualización de informes, especialmente en términos de tiempo. Por lo tanto, se recomienda crear acumulados para precalcular algunos datos fuera del informe. Las tablas que contienen los “logs” de envío y seguimiento pueden incluir millones de registros: esto significa que es necesario acumular los datos a través de un flujo de trabajo para utilizarlo en un informe.

## Optimización del diseño de informes{#optimizing-report-creation}

### Volumen de datos {#data-volume}

Para garantizar un rendimiento óptimo, el volumen de datos manipulados no debe ser demasiado grande.

Es decir:

* El tiempo de cálculo de un informe nunca debe exceder los 5 minutos.

  Del mismo modo, durante la fase de diseño, si el cálculo del informe supera los 60 segundos con un volumen pequeño de datos, se deben modificar los métodos de cálculo.

* Al utilizar el módulo Marketing Analytics, los datos del sistema de informes no deben superar los 10 millones de líneas.

También se recomienda calcular los acumulados por la noche y utilizar estos datos acumulados directamente en los informes. Estos acumulados deben crearse mediante flujos de trabajo de gestión de datos específicos (consultas SQL).

También puede calcular los informes durante la noche y crear automáticamente un historial que se pueda ver en cualquier momento sin sobrecargar la base de datos.

### Consultas {#queries}

Se recomienda utilizar consultas SQL siempre que sea posible y evitar el posprocesamiento por JavaScript. Si es necesario, utilice una actividad de secuencia de comandos en un flujo de trabajo y elimine los datos utilizados para el cálculo. También puede utilizar datos archivados para acelerar el tiempo de procesamiento.

En este caso, se debe utilizar la siguiente sintaxis:

```
if(string(ctx@_historyId)!==""))
```

Las consultas que permiten recopilar los datos mostrados en los informes no deben ser demasiado complejas, especialmente si se aplican a todos los datos de la base de datos. Para mejorar el rendimiento, puede resultar útil filtrar los datos antes de ejecutar estas consultas: esto significa que el cálculo solo incluye parte de los datos.

### Rendimientos {#performances}

Las recomendaciones anteriores permiten optimizar el cálculo del informe.

Además, Adobe Campaign recomienda las siguientes mejoras:

* Trabaje en el modelo de datos: los campos indexados se deben utilizar principalmente para mejorar las fórmulas de cálculo.

  Para buscar un campo indexado rápidamente, observe el nombre de la columna en la interfaz de Adobe Campaign: la flecha de clasificación aparece subrayada en rojo si el campo está indexado.

  Para obtener más información sobre índices, consulte [esta sección](../../configuration/using/data-model-best-practices.md#indexes).

* Asegúrese de que el informe sea escalable: el volumen de datos puede aumentar significativamente con el tiempo.

  Del mismo modo, el volumen de datos manipulado durante las fases de prueba puede diferir del volumen de datos real de la producción. Por este motivo las fases de prueba son importantes.

  Por último, es necesario conocer y adaptar la depuración de los datos cuando sea necesario para una manipulación de datos más sencilla.

  Para obtener más información sobre limpieza y retención de datos, consulte [esta sección](../../configuration/using/data-model-best-practices.md#data-retention).

### Exportación de informes {#exporting-reports}

En [esta sección](../../reporting/using/actions-on-reports.md#exporting-a-report) se describen las recomendaciones específicas para exportar informes.
