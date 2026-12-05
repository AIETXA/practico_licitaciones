# Análisis de licitaciones públicas con inteligencia artificial

## 1. Objetivo del ejercicio

Identificar oportunidades de contratación pública española relacionadas con el desarrollo web, el software y la inteligencia artificial (IA), incluyendo licencias, servicios SaaS y mantenimiento de aplicaciones. El ejercicio transforma documentación administrativa y técnica dispersa en información estructurada, comparable y útil para una primera selección comercial.

El propósito es demostrar la capacidad de utilizar IA para resolver un problema práctico, organizar información, detectar inconsistencias y diseñar un proceso susceptible de automatización. No constituye una evaluación definitiva de la viabilidad de presentar una oferta.

## 2. Herramientas y tecnologías utilizadas

- **Plataforma de Contratación del Sector Público (PLACSP):** búsqueda y selección inicial de expedientes.
- **ChatGPT:** lectura asistida de documentos, extracción de datos, clasificación, identificación de alertas y generación de resultados estructurados mediante instrucciones en lenguaje natural.
- **PDF y documentación complementaria:** formatos de entrada de los anuncios, pliegos y demás documentos aportados.
- **JSON:** representación estructurada de la información de cada expediente.
- **Excel (.xlsx):** consolidación de resultados en una tabla de consulta y comparación.
- **Markdown:** documentación del ejercicio.

El flujo se realizó de forma interactiva, con selección y aportación manual de documentos y análisis asistido por IA. No se desarrolló una aplicación autónoma, un scraper ni una integración con una API de contratación pública.

## 3. Fuentes de información

La fuente inicial fue la [Plataforma de Contratación del Sector Público](https://contrataciondelestado.es/). El análisis se basó exclusivamente en el listado de búsqueda facilitado y en los documentos aportados durante el ejercicio, incluidos documentos de perfiles de contratación autonómicos, como la plataforma catalana.

| Documento | Información utilizada |
|---|---|
| Ficha de publicación y anuncio de licitación | Expediente, órgano, objeto, publicación, enlace, presupuesto, plazo de presentación y criterios resumidos, cuando constan. |
| Documento de pliegos publicado en la plataforma | Información resumida del procedimiento y referencias a los pliegos; no equivale al contenido íntegro de estos. |
| PCAP (Pliego de Cláusulas Administrativas Particulares) | Condiciones económicas y administrativas, duración, prórrogas, pagos, solvencia, baremo, fórmulas y bajas anormales. |
| PPT (Pliego de Prescripciones Técnicas) | Alcance real de los trabajos, prestaciones, requisitos técnicos y condiciones de ejecución. |
| Informes de necesidad, resoluciones, anexos y otros documentos | Contexto, justificación y contraste de datos, según disponibilidad. |

No todos los expedientes disponían de los mismos documentos. Cuando solo se aportaron anuncios o documentos resumidos, el análisis se limitó a su contenido; no se atribuyeron a los pliegos cláusulas que no se habían podido consultar directamente.

## 4. Metodología de búsqueda

Se utilizó el buscador de licitaciones de PLACSP con los siguientes parámetros, según el listado facilitado:

| Filtro | Valor |
|---|---|
| País | España |
| Estado | Publicada |
| Fecha de publicación desde / hasta | 24/11/2026 |
| Importe máximo | 70.000 € |
| CPV | 48000000 — Paquetes de software y sistemas de información |
| CPV | 72000000 — Servicios TI: consultoría, desarrollo de software, Internet y apoyo |
| Tipo de contrato, procedimiento y restantes filtros | Sin restricciones adicionales |

La búsqueda devolvió 18 resultados. Los documentos se aportaron por tandas y se agruparon por número de expediente. Al finalizar, se contrastó el listado original con los expedientes analizados: se detectó una entrega repetida de Antequera y se incorporó el expediente pendiente de Calviá 2000, completando los 18 expedientes únicos.

El límite de importe corresponde al filtro del buscador, no necesariamente al valor estimado ni al presupuesto total de todos los años. La muestra corresponde a una búsqueda concreta, no a un inventario exhaustivo del mercado.

## 5. Criterios de filtrado y clasificación

El CPV sirvió como filtro inicial, pero la clasificación se basó en el objeto y las prestaciones documentadas:

| Clasificación | Criterio |
|---|---|
| **Sí** | Desarrollo web, software, IA, licencias, SaaS, mantenimiento de aplicaciones y servicios tecnológicos directamente relacionados. Se incluyeron también determinados servicios cloud y de oficina técnica digital. |
| **Dudosa** | Prestaciones mixtas o servicios con componente tecnológico cuya relación con el software no es suficientemente directa. |
| **No** | Prestaciones predominantemente ajenas al alcance definido, aunque aparezcan en los CPV seleccionados. |

En contratos divididos en lotes se identificó el alcance relevante. Por ejemplo, Menorca se clasificó como Sí exclusivamente por el lote 4 (licencia AutoCAD LT), de 1.500 € sin IVA; el Excel conserva el presupuesto global del expediente.

El encaje es una valoración razonada, no una acreditación de solvencia, habilitación comercial ni capacidad efectiva para licitar.

## 6. Extracción y análisis mediante IA

Se proporcionaron a ChatGPT una plantilla Excel, un JSON de ejemplo y reglas explícitas de extracción. El procedimiento seguido fue:

1. Identificar el expediente y agrupar sus documentos, evitando duplicidades.
2. Extraer los datos básicos y resumir el objeto y los trabajos solicitados.
3. Identificar presupuesto base sin y con IVA, valor estimado, duración, prórrogas y pagos.
4. Desglosar criterios de adjudicación, puntuaciones, fórmulas de precio y reglas de baja anormal cuando estuvieran disponibles.
5. Registrar fecha y hora de cierre, plataforma de presentación y requisitos relevantes.
6. Clasificar el encaje, justificarlo y consolidar una fila por expediente en Excel, junto con su JSON individual.

Las reglas de calidad establecidas fueron utilizar únicamente la evidencia aportada, identificar la fuente por documento y cláusula o página cuando fuera posible, registrar datos ausentes mediante `null` y `no_consta`, marcar cálculos e inferencias con `DEDUCIDO:` y recoger contradicciones en `alertas` sin resolverlas arbitrariamente. Se priorizó la primera publicación frente a actualizaciones posteriores y se procuró representar fechas en ISO 8601 con zona horaria e importes como números.

Estas reglas orientaron el trabajo, pero no se implementó un validador automático que garantice su cumplimiento uniforme. Las referencias normativas citadas por los pliegos no se ampliaron con información externa cuando sus detalles no estaban incluidos en la documentación.

## 7. Resultados obtenidos

El Excel definitivo contiene 18 expedientes únicos y los 18 JSON individuales son legibles como JSON válido.

| Clasificación | Expedientes | Porcentaje |
|---|---:|---:|
| Sí | 15 | 83,33 % |
| Dudosa | 2 | 11,11 % |
| No | 1 | 5,56 % |
| **Total** | **18** | **100 %** |

Los porcentajes se calculan sobre el número de expedientes, no sobre su importe. Las dos licitaciones dudosas corresponden a asistencia informática de Galdakao y anonimización documental de la Generalitat de Catalunya. La descartada corresponde a la instalación de megafonía de la Diputación de Cáceres.

El análisis permitió identificar oportunidades de IA documental, licencias empresariales, SaaS y mantenimiento, además de restricciones relevantes como autorizaciones de fabricante y certificaciones. También se detectaron contradicciones, por ejemplo, entre los tres meses y los tres años de suscripción mencionados en la documentación de Antequera.

Los resultados reflejan la documentación aportada y no acreditan que las oportunidades sigan abiertas ni que una empresa concreta pueda concurrir a ellas.

## 8. Estructura de los archivos

```text
README.md                      # Documentación del ejercicio
tabla_acumulada_final.xlsx    # Resultado consolidado definitivo
licitacion_01.json            # Análisis individual de Reus
...
licitacion_18.json            # Análisis individual de Calviá 2000
```

El esquema anterior identifica los archivos principales, sin imponer una organización física de carpetas. También se utilizaron `tabla_candidatas.xlsx` y `01_CONMIX-0310-2026.json` como plantillas de entrada, y `tabla_acumulada.xlsx` como versión intermedia. Los documentos originales constituyen la evidencia de respaldo y conviene conservarlos junto con los resultados.

**Excel definitivo:** nueve columnas: número, expediente, órgano, título, enlace, primera publicación, importe, encaje y motivo. La columna IMPORTE utiliza el presupuesto base sin IVA según el análisis documental, no necesariamente el importe mostrado en el buscador.

**JSON individuales:** contienen los bloques `datos_basicos`, `que_piden`, `cuanto_pagan`, `baremo`, `cierre`, `encaje`, `alertas` y `no_consta`. Algunos incluyen información adicional, como el desglose de lotes. Las fuentes se registran principalmente por bloque. Las fichas legibles se presentaron durante el análisis en el chat; no constituyen una colección independiente de archivos.

## 9. Reproducción del proceso

1. Acceder a PLACSP y aplicar los filtros del apartado 4. Conservar el listado original de resultados.
2. Descargar la ficha o anuncio, PCAP, PPT y documentos complementarios disponibles para cada expediente.
3. Facilitar a ChatGPT las plantillas y las reglas del apartado 6, junto con los documentos agrupados por expediente, en tandas manejables.
4. Revisar los datos extraídos contra los documentos originales, especialmente importes, fechas, fórmulas y requisitos excluyentes.
5. Generar los JSON y consolidar el Excel manteniendo una fila por expediente; contrastar el conjunto final con el listado inicial.

Para reproducir el análisis histórico con mayor fidelidad, utilizar los documentos conservados en lugar de depender de una nueva búsqueda: el estado de publicación y la disponibilidad de los documentos pueden cambiar. La IA puede producir resultados diferentes entre ejecuciones, por lo que la revisión humana sigue siendo necesaria. No existe un comando o script de ejecución integral entregado con el proyecto.

## 10. Limitaciones y propuestas de mejora

### Limitaciones actuales

- Cobertura documental desigual: faltan fichas, enlaces, fechas o pliegos completos en varios expedientes. En Calviá, por ejemplo, se conocen los 80 puntos de precio y 20 técnicos por el anuncio, pero no la fórmula exacta ni las bajas anormales.
- La revisión de los archivos finales muestra fechas de Excel almacenadas en formatos mixtos (texto ISO y fechas numéricas de Excel), campos vacíos y diferencias en la estructura interna de algunos JSON. No se ha realizado una validación exhaustiva de cada dato contra todos los originales.
- El listado del buscador y el Excel no siempre muestran el mismo importe: Galdakao figura con 33.057,85 € en el listado y 66.115,70 € como presupuesto base sin IVA en el análisis del PCAP; Galicia figura con 29.040 € en el listado y 24.000 € sin IVA en el análisis. Estas diferencias deben contrastarse antes de utilizar los importes para decisiones económicas. Se conservan los resultados existentes.
- La clasificación es cualitativa y depende de la interpretación del alcance. No sustituye una revisión jurídica, técnica o comercial.
- La búsqueda, descarga, revisión y consolidación se realizaron de forma asistida, sin monitorización automática ni actualización periódica.

### Mejoras futuras (no implementadas)

- Automatizar la obtención de anuncios y metadatos mediante fuentes oficiales de datos abiertos, comprobando previamente su cobertura y condiciones de acceso.
- Incorporar descarga y versionado documental, deduplicación por identificador y extracción de texto con tratamiento de tablas y OCR cuando sea necesario.
- Definir un JSON Schema común y validaciones de tipos, fechas, importes, IVA, sumas de puntuaciones y coherencia entre documentos.
- Registrar evidencias por campo y separar datos literales, cálculos, inferencias y discrepancias pendientes de revisión.
- Incorporar una fase de aprobación humana y generar automáticamente el Excel desde los JSON validados, evitando inconsistencias entre ambos formatos.
- Añadir búsquedas periódicas, alertas de cierre y seguimiento de cambios en los anuncios, con un registro de ejecución y errores.

El resultado actual constituye una prueba de concepto de análisis documental asistido por IA. Su principal aportación es convertir información heterogénea en un conjunto organizado de oportunidades, dejando identificados los datos pendientes y las bases para una automatización posterior.
