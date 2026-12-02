---
product: campaign
title: Introducción a las actualizaciones
description: Más información sobre las actualizaciones de Campaign Classic
feature: Release Notes
role: User
level: Beginner
exl-id: 7a05fdff-8f9d-4e8d-812e-0f1509db5499
TQID: 'https://experienceleague.adobe.com/xs5sqsIqs9u-a9TrKo5EgFIpNTtxhy8y0-YIlDyUxp0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: e737155048b50f18207ab7d2f3dfd4a4b0d48557
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 99%
---
# Actualizaciones de la versión {#rn-overview}

Adobe Campaign Classic publica periódicamente actualizaciones de productos que aportan nuevas funciones y corrección de errores, además mejoran el rendimiento, la seguridad y la facilidad de uso. Estas actualizaciones se publican como **versiones de producto**. Encontrará información detallada sobre cada nueva versión en las [Notas de la versión](latest-release.md).

<!--
## Product versions

For Campaign, the version naming is the following:

1. Campaign Major version are v7 and v8.
1. A Minor version is a sub-version of a Major version. For example: v7.3, v7.4.
1. A Patch version is a post-release fix. For example: v7.3.2, v7.3.3.


Aligned with this naming, Campaign has 3 types of upgrades:

1. Major Upgrades - A major upgrade is an upgrade to a new version of Adobe Campaign (ex: v7 to v8)
1. Minor Upgrades - A minor upgrade brings new features, enhancements and fixes (ex: 7.4.X to 7.5.X)
1. Patch Upgrades - A patch upgrade includes fixes only (ex: 8.5.1 to 8.5.2)
-->

## Estados de la versión {#rn-statuses}

Cada nueva versión viene con un estado que se identifica con un color en las [Notas de la versión](latest-release.md).

| Estado | Descripción |
|---|---|
| [!BADGE Disponibilidad general]{type=Positive} | Última versión estable, validada en producción y recomendada por Adobe. |
| [!BADGE Disponibilidad limitada]{type=Informative} | Solo implementación bajo demanda. |
| [!BADGE Obsoleto]{type=negative} | Sin implementación. No se ha corregido ningún error. Se deben actualizar las implementaciones existentes. |

## Ciclo de lanzamiento {#rn-cycle}

Adobe Campaign se actualiza periódicamente. Esta frecuencia regular de actualizaciones tiene como objetivo ofrecerle lo más novedoso y lo mejor, mantener el entorno seguro y mejorar su experiencia con nuestro producto.

Esta es la razón por la que es esencial que **ejecute la versión estable más reciente** de Adobe Campaign. También le asegura una mejor experiencia de asistencia, ya que la identificación, reproducción y corrección de un problema en una compilación reciente suele ser mucho más rápida. Además, muchos problemas que puede encontrar ya se han corregido en las compilaciones más recientes.

>[!NOTE]
>
> Cada compilación es acumulativa: incluye todas las funcionalidades, mejoras y correcciones proporcionadas en compilaciones anteriores de la misma versión, además de sus propios cambios. No es necesario instalar cada una de las compilaciones intermedias para beneficiarse de las correcciones anteriores: al instalar la compilación más reciente, estará actualizado con todas las correcciones incluidas en las compilaciones anteriores.

Como usuario alojado, se beneficia automáticamente de la actualización con la última versión estable sin tener que realizar ninguna acción. Conozca más en la [parte actualización anual](#yearly-upgrade). Si migra desde una versión antigua, Adobe le recomienda que la actualice primero a esta versión.

## Revisiones {#hotfixes}

En casos excepcionales, Adobe puede proporcionar una revisión específica para el cliente para solucionar un problema antes de que una corrección esté disponible en una versión estándar. Las solicitudes de revisión se evalúan caso por caso y no forman parte del ciclo de lanzamiento estándar.

Las solicitudes de revisión deben tramitarse a través del Servicio de atención al cliente de Adobe. Si se aprueba, se prepara una revisión para el cliente y la compilación del producto afectados. Una revisión no es una versión general para todos los clientes, pero Adobe puede aprobar compartirla con otros clientes afectados tras evaluarla.

Es posible que los detalles de la revisión no se incluyan en las notas de la versión públicas cuando se entregue. Adobe puede incluir posteriormente una corrección de la revisión en una versión estándar para la versión aplicable. No se garantizan la inclusión ni la temporización. Consulte las notas de la versión para ver los cambios incluidos en cada versión estándar.

Este proceso de revisión específico del cliente es independiente de la política de parches de seguridad críticos descrita anteriormente, en virtud de la cual Adobe puede aplicar parches de seguridad críticos a entornos alojados sin previo aviso.

### Parches de seguridad para entornos alojados {#security-patching}

Para proteger la integridad de los entornos alojados, Adobe se reserva el derecho de aplicar parches de seguridad críticos en cualquier momento y sin previo aviso, para solucionar las vulnerabilidades lo antes posible. Estos parches se implementan sin interrupciones del servicio. Esta práctica es coherente con los estándares de gobernanza de seguridad de Adobe, según los cuales la urgencia de solucionar una vulnerabilidad crítica tiene prioridad sobre las notificaciones avanzadas.

## Recomendaciones {#rn-recommendations}

Para garantizar una configuración estable, Adobe le recomienda que instale **la misma compilación** en todos los servidores que se ejecuten en la misma configuración de cliente.

Además, salvo que se indique lo contrario en las [Notas de la versión](latest-release.md), la consola del cliente debe tener **la misma versión** como instancia de servidor.

Para mantener la implementación actualizada, asegúrese de leer las páginas [Funciones obsoletas y eliminadas](../../rn/using/deprecated-features.md) y [Matriz de compatibilidades](../../rn/using/compatibility-matrix.md) con cada nueva versión.

## Proceso de actualización{#process-upgrade}

Como cliente alojado de Managed Services o híbrido, póngase en contacto con el equipo del Servicio de atención al cliente para que se actualice su entorno.

Como cliente On-premise, puede realizar la actualización. Para ello, [descargue la última versión estable (GA)](https://experience.adobe.com/#/downloads/content/software-distribution/es/campaign.html) y actualice todos sus entornos.

Obtenga más información sobre el [proceso de actualización](../../production/using/build-upgrade.md) y consulte las [preguntas frecuentes sobre la actualización de la versión](../../platform/using/faq-build-upgrade.md).

## Actualización anual {#yearly-upgrade}

Adobe se ha comprometido a proporcionarle la mejor experiencia y valor a través de nuestras soluciones de software. La organización se esfuerza por garantizarle el acceso a las versiones más actuales de la tecnología relevante que usan nuestras soluciones para cumplir sus tareas.

Adobe Campaign Classic, en concreto, utiliza una amplia gama de tecnologías para ofrecer valor. Esta combinación de tecnologías requiere que actualice las instancias de Campaign Classic de forma regular, lo que garantiza que se utilicen las versiones más actualizadas para ofrecer seguridad, estabilidad y rendimiento superiores.

Como usuario alojado, se beneficia automáticamente de la actualización con la última compilación de GA sin tener que realizar ninguna acción. Obtenga más información en las preguntas frecuentes a continuación.

### ¿Por qué necesita mi organización esta actualización?

Como cliente alojado, si se ha identificado su cuenta como que necesita actualizar una o más de las tecnologías relacionadas con Campaign Classic y actualizar su infraestructura a la versión actual (por ejemplo, de v7.2.1 a v7.3.3) y/o a la versión (por ejemplo, de v7 a v8), Adobe le notifica directamente.

Si es un cliente On-Premise o híbrido que ejecuta en una versión anterior, Adobe le recomienda pasarse a la compilación estable más reciente (GA).

Esto garantiza que su cuenta está segura frente a vulnerabilidades y que usa la tecnología de rendimiento actualizada. Esta actualización también posiciona su cuenta para recibir actualizaciones más sencillas y regulares que requieren menos trabajo manual y menos intervención.

### ¿Cuál es el proceso y la cronología de esta actualización?

El equipo de Adobe está aquí para acompañar y guiar a su organización en este recorrido.

Un equipo de representantes del Servicio de atención al cliente, gerentes de productos, ingenieros, especialistas en TechOps y consultores de productos está preparado para ayudarle y garantizar que la experiencia sea fluida.

### Ventajas

<tr>
  <td>
      <img alt="Seguridad" src="assets/do-not-localize/security.png"/>
    <div>
    <strong>Seguridad mejorada</strong>
    </div>
    <ul>
    <li>La combinación de tecnologías para impulsar Adobe Campaign Classic funciona de manera conjunta con el fin de ofrecer valor.</li>
    <li>Todas las instancias deben actualizarse para garantizar la seguridad.</li>
    <li>La seguridad necesita un enfoque constante y mantenimiento proactivo.</li>
    <li>Los riesgos de seguridad son omnipresentes y no se pueden pasar por alto: cada actualización para Campaign Classic mejora la seguridad.</li>
    </ul>
  </td>

<td>
      <img alt="Asistencia técnica" src="assets/do-not-localize/support.png" />
    <div>
    <strong>Compatibilidad mejorada</strong>
    </div>
    <ul>
    <li>La mayoría de los problemas más graves se pueden evitar y se resuelven con las actualizaciones.</li>
    <li>Las actualizaciones regulares ayudan a reducir los desafíos y aumentar la eficiencia al eliminarlos.</li>
    <li>El volumen del Servicio de atención al cliente se reduce, lo que permite una resolución más rápida y una mayor atención a los problemas que no están relacionados con las actualizaciones.</li>
    </ul>
  </td>
</tr>

<tr>
  <td>
      <img alt="Mantenimiento" src="assets/do-not-localize/maintenance.png"/>
    <div>
    <strong>Mantenimiento y estabilidad mejorados</strong>
    </div>
    <ul>
    <li>Con el tiempo, el equipo de Adobe Campaign identifica las formas de mejorar la estabilidad y el rendimiento del producto, así como de solucionar problemas conocidos.</li>
    <li>La actualización actualiza la instancia con estas mejoras y elimina los desafíos comunes a los que se enfrentan las organizaciones que experimentan un rápido crecimiento y/o complejidad en sus instancias de Campaign Classic.</li>
    <li>Las mejoras de la pila tecnológica de Campaign Classic se ven en los equipos de marketing y TI de su organización.</li>
    </ul>
  </td>

<td>
      <img alt="Generar actualización" src="assets/do-not-localize/upgrades.png" />
    <div>
    <strong>Actualizaciones más sencillas</strong>
    </a>
    </div>
    <ul>
    <li>El esfuerzo y la complejidad de actualizar la instancia de Campaign Classic aumentan entre dos versiones.</li>
    <li>Cuanto más espere su organización, más compleja será la actualización (y mayores serán las vulnerabilidades a las que estará expuesta).</li>
    <li>Las actualizaciones regulares reducen el tiempo de inactividad para la actualización y el riesgo de regresión.</li>
    </ul>
  </td>
</tr>
</table>

## Recursos adicionales{#support}

* [Buscar la versión de Campaign](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version).
* [Ayuda y asistencia](../../campaign-classic-home.md)
* [Versiones del Panel de control](https://experienceleague.adobe.com/docs/control-panel/using/release-notes.html?lang=es)
* [Funciones obsoletas y eliminadas](../../rn/using/deprecated-features.md)
* [Preguntas frecuentes sobre la actualización de versiones](../../platform/using/faq-build-upgrade.md)

Para mantenerse informado sobre los nuevos lanzamientos de la solución [!DNL Adobe CX Enterprise], suscríbase a la [Actualización prioritaria de productos de Adobe](https://www.adobe.com/es/subscription/priority-product-update.html).
