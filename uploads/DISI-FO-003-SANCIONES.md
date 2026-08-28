DISI-FO-003

DIRECCIÓN DE SISTEMAS DE

INFORMACIÓN

Versión 01

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE

Página 1 de 15

REQUERIMIENTOS

## REQUERIMIENTOS PROCESOS PARA GENERACION DE ANALISIS DE


## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

## CONTENIDO

DISI-FO-003

Versión 01

Página 2 de 15


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Versión 01

Página 3 de 15

## ÍNDICE DE ILUSTRACIONES

## No se encuentran elementos de tabla de ilustraciones.

## ÍNDICE DE TABLAS


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

Versión 01

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Página 4 de 15

# SANCIONES


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Versión 01

Página 5 de 15

## 1. RESUMEN

El presente documento detalla los requerimientos para el desarrollo del módulo de Sanciones dentro del sistema de la Inspección General de Trabajo. Este módulo permite gestionar el expediente administrativo sancionatorio desde que el inspector de trabajo levanta el acta circunstanciada de infracción, hasta la resolución de la sanción, su posible negativa, y la solicitud de exoneración cuando corresponda. El módulo se compone de tres fases: a) la recepción, asignación y análisis del expediente, donde el sistema calcula automáticamente la reincidencia y el rango de multa aplicable con base en el catálogo de prevenciones y el artículo 272 del Código de Trabajo; b) la elaboración y firma de la resolución de Sanción o de Negativa de Sanción, generada mediante el módulo de actas dinámicas; y c) la solicitud y resolución de exoneración, que permite reducir hasta un 50% de la multa impuesta cuando el infractor corrige la falta dentro del plazo legal.

## 2. ANTECEDENTES

Actualmente, la imposición de sanciones administrativas por incumplimiento de la normativa laboral se realiza de forma manual. El expediente se traslada físicamente entre el inspector, la unidad de sanciones y el delegado departamental, lo que implica escaneo, fotocopiado y traslados manuales en cada etapa, generando demoras, riesgo de pérdida de información y dificultad para dar seguimiento a los plazos establecidos en el artículo 271 BIS del Código de Trabajo.

El Decreto 7-2017 del Congreso de la República reformó el Código de Trabajo para fortalecer los procedimientos de la Inspección de Trabajo, facultando a los Delegados Departamentales para resolver sanciones. Esto hace necesario contar con un sistema digital que estandarice el cálculo de la multa, dé continuidad a la información recopilada en los módulos de Recepción de Denuncia, Inspección, Verificación y Operativos, y garantice trazabilidad completa desde la infracción hasta el cierre del expediente.

## 3. OBJETIVOS

## Objetivo General:

Diseñar e implementar un módulo informático que permita la recepción, análisis, resolución y trazabilidad de los expedientes de sanción laboral, de forma eficiente, estandarizada y conforme a los plazos establecidos en el Código de Trabajo.

## Objetivos Específicos:

- 1. Digitalizar el proceso de imposición de sanciones administrativas, eliminando el traslado físico de expedientes entre el inspector, la unidad de sanciones y el delegado.

- 2. Automatizar el cálculo de la reincidencia y del rango de multa aplicable, con base en el catálogo de prevenciones y el artículo 272 del Código de Trabajo.

- 3. Estandarizar la generación de las resoluciones de Sanción, Negativa de Sanción y Exoneración mediante el módulo de actas dinámicas.


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

- 4. Controlar los plazos legales de traslado del acta de infracción y de emisión de la resolución, conforme al artículo 271 BIS del Código de Trabajo.

- 5. Dar continuidad a la información y documentación recopilada en los módulos de Recepción de Denuncia, Inspección, Verificación y Operativos, evitando el reingreso manual de datos.

Versión 01

Página 6 de 15

## 4. PROCEDIMIENTO OPTIMIZADO

## 4.1. DESCRIPCIÓN DEL PROCESO OPTIMIZADO

El Módulo de Sanciones inicia cuando el inspector de trabajo constata el incumplimiento de una prevención y levanta el acta circunstanciada de infracción, la cual ya incluye la propuesta de sanción. Esta debe trasladarse al delegado departamental dentro de un plazo máximo de 3 días (Art. 271 BIS Código de Trabajo).

El proceso se desarrolla en tres fases secuenciales:

## 4.1.1. FASE 01 -RECEPCIÓN, ASIGNACIÓN Y ANÁLISIS DEL EXPEDIENTE.

El sistema enruta el expediente según la delegación de origen: si es la Delegación Central, se asigna a la Unidad de Sanciones Administrativas; si es una Delegación Departamental, lo recibe directamente el Delegado Departamental, quien concentra todo el flujo.

El expediente llega completo, y el sistema muestra en un mismo lugar toda la información y los documentos recopilados en las fases previas, organizados por sección de origen: datos generales del expediente, motivos, información del denunciante y del denunciado (cuando el caso proviene de una denuncia), datos de inspección, datos de verificación, y datos del operativo (cuando el caso proviene de un operativo en lugar de una denuncia). Cada sección incluye tanto los campos correspondientes como el documento o acta vinculada, de modo que quien recibe el expediente cuenta con todo el historial del caso sin necesidad de consultar otros módulos por separado.

Para efectos de este proceso, lo indispensable es el acta circunstanciada de infracción que levanta el inspector de trabajo, ya que en ella queda definida la propuesta de sanción.

Con esa información, quien recibe el expediente realiza el análisis técnico apoyado en dos cálculos automáticos del sistema: si existe reincidencia del infractor y cuál es el rango de multa aplicable. El sistema controla que la resolución se emita dentro de un plazo máximo de 10 días (Art. 271 BIS). Del análisis resulta uno de dos caminos: si corresponde, el proceso continúa a la Fase 2; si no corresponde, se emite la resolución de Negativa de Sanción, se notifica a través del Módulo 06 y el expediente se cierra con la Providencia de Archivo.


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Versión 01

Página 7 de 15

## 4.1.1.1. CAMPOS NECESARIOS EN EL PROCESO

| NO. | SECCIÓN | CAMPO | DESCRIPCIÓN | TIPO DE CAMPO | ¿ES OBLIGATORIO? | ¿ES LISTA DESPLEGABLE? | VALORES/DESCRIPCIÓN | ORIGEN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1. |   | Correlativo de sanción | Número correlativo asignado al ingresar a Sanciones | Numérico | Sí | No | Generado por el sistema | Fase Sanción (NUEVO) |
| 2. |   | Delegación de origen | Delegación que remite el expediente | Texto | Sí | No | Central / Departamental | Fase Inspección (heredado) |
| 3. | DATOS GENERALES DEL EXPEDIENTE | Fecha del acta circunstanciada de infracción | Fecha en que el inspector levantó el acta | Fecha | Sí | No | — | Fase Inspección (heredado) |
| 4. |   | Origen del expediente | Indica si el caso proviene de una denuncia o de un operativo | Lista desplegable | Sí | Sí | Denuncia / Operativo | Fase Recepción (heredado) |
| 5. |   | Inspector asignado | Inspector que realizó la actuación | Texto | Sí | No | — | Fase Inspección (heredado) |
| 6. |   | Norma vulnerada | Disposición legal incumplida | Texto | Sí | No | — | Fase Inspección (heredado) |
| 7. | MOTIVOS | Prevención formulada | Prevención específica que no fue subsanada | Texto | Sí | No | — | Fase Audiencia (heredado) |
| 8. |   | Manifestación | Descripción de los hechos que dan origen al caso | Texto | Sí | No | — | Fase Recepción (heredado) |
| 9. |   | Nombre completo | Nombre del denunciante | Texto | Condicional | No | — | Fase Recepción (heredado) |
| 10. | DENUNCIANTE PERSONA | CUI | Documento de identificación | Texto | Condicional | No | — | Fase Recepción (heredado) |
| 11. |   | Dirección | Dirección del denunciante | Texto | Condicional | No | — | Fase Recepción (heredado) |
| 12. |   | Razón social o nombre comercial | Identificación de la empresa o persona individual | Texto | Sí | No | — | Fase Recepción (heredado) |
| 13. | EMPLEADOR | NIT | Número de Identificación Tributaria | Texto | Sí | No | — | Fase Recepción (heredado) |
| 14. |   | Dirección | Dirección del denunciado | Texto | Sí | No | — | Fase Recepción (heredado) |
| 15. |   | Tipo inspección | Clasificación de la inspección realizada | Lista desplegable | Sí | Sí | Catálogo del sistema | Fase Inspección (heredado) |
| 16. |   | Fecha inicio inspección | Fecha en que inició la inspección | Fecha | Sí | No | — | Fase Inspección (heredado) |
| 17. |   | Hora inicio inspección | Hora en que inició la inspección | Hora | Sí | No | — | Fase Inspección (heredado) |
| 18. | DATOS DE INSPECCIÓN | Fecha fin inspección | Fecha en que finalizó la inspección | Fecha | Sí | No | — | Fase Inspección (heredado) |
| 19. |   | Hora fin inspección | Hora en que finalizó la inspección | Hora | Sí | No | — | Fase Inspección (heredado) |
| 20. |   | Observación | Observación registrada por el inspector | Texto | No | No | — | Fase Inspección (heredado) |
| 21. |   | Prevenciones | Prevenciones formuladas durante la inspección | Texto | Sí | No | — | Fase Inspección (heredado) |


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Versión 01

Página 8 de 15

| NO. | SECCIÓN | CAMPO | DESCRIPCIÓN | TIPO DE CAMPO | ¿ES OBLIGATORIO? | ¿ES LISTA DESPLEGABLE? | VALORES/DESCRIPCIÓN | ORIGEN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 22. |   | Persona receptora | Nombre de la persona que recibió al inspector | Texto | Sí | No | — | Fase Inspección (heredado) |
| 23. |   | Manifiesto de receptor | Manifestación de la persona que recibió al inspector | Texto | No | No | — | Fase Inspección (heredado) |
| 24. |   | Puesto de receptor | Cargo de la persona que recibió al inspector | Texto | No | No | — | Fase Inspección (heredado) |
| 25. |   | Lugar verificación | Lugar donde se llevó a cabo la verificación | Texto | Sí | No | — | Fase Verificación (heredado) |
| 26. |   | Manifiesto denunciado | Descripción del manifiesto del denunciado | Texto | No | No | — | Fase Verificación (heredado) |
| 27. |   | Manifiesto denunciante | Descripción del manifiesto del denunciante | Texto | No | No | — | Fase Verificación (heredado) |
| 28. |   | Manifiesto Inspector | Descripción del manifiesto del inspector | Texto | No | No | — | Fase Verificación (heredado) |
| 29. |   | Conclusión | Conclusión de la verificación | Texto | Sí | No | — | Fase Verificación (heredado) |
| 30. |   | Propuesta de sanción | Cantidad de salarios mínimos propuestos como sanción, por prevención específica | Numérico (entero) | Sí | No | — | Fase Verificación (heredado) |
| 31. |   | Cumplimiento de Prevención | Fecha en que se registró el cumplimiento de la prevención | Fecha y hora | Condicional | No | — | Fase Verificación (heredado) |
| 32. | DATOS DE VERIFICACIÓN | Observación de la Prevención | Observación del inspector sobre la prevención, si la hubiera | Texto | No | No | — | Fase Verificación (heredado) |
| 33. |   | Cumplimiento durante la Verificación | Indica si durante la verificación se cumplió la prevención | Lista desplegable | Sí | Sí | Sí / No | Fase Verificación (heredado) |
| 34. |   | Fecha inicio | Fecha de inicio de la verificación | Fecha | Sí | No | — | Fase Verificación (heredado) |
| 35. |   | Hora inicio | Hora de inicio de la verificación | Hora | Sí | No | — | Fase Verificación (heredado) |
| 36. |   | Fecha fin | Fecha de fin de la verificación | Fecha | Sí | No | — | Fase Verificación (heredado) |
| 37. |   | Hora fin | Hora de fin de la verificación | Hora | Sí | No | — | Fase Verificación (heredado) |
| 38. |   | Asistencia empleador | Indica si el empleador asistió a la verificación | Lista desplegable | Sí | Sí | Sí / No | Fase Verificación (heredado) |
| 39. |   | Asistencia trabajador | Indica si el trabajador asistió a la verificación | Lista desplegable | Sí | Sí | Sí / No | Fase Verificación (heredado) |
| 40. |   | Tipo de Operativo | Describe el tipo de operativo programado | Texto | Condicional | No | — | Fase Operativos (heredado) |
| 41. | OPERATIVO DATOS DEL | Fecha de Inicio del Operativo | Fecha oficial en que inicia el operativo | Fecha | Condicional | No | — | Fase Operativos (heredado) |


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Versión 01

Página 9 de 15

| NO. | SECCIÓN | CAMPO | DESCRIPCIÓN | TIPO DE CAMPO | ¿ES OBLIGATORIO? | ¿ES LISTA DESPLEGABLE? | VALORES/DESCRIPCIÓN | ORIGEN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 42. |   | Fecha Fin del Operativo | Fecha en que finaliza el operativo | Fecha | Condicional | No | — | Fase Operativos (heredado) |
| 43. |   | Hora de inicio de operativo | Hora en que da inicio el operativo | Hora | Condicional | No | — | Fase Operativos (heredado) |
| 44. |   | Hora de finalización de operativo | Hora en que finaliza el operativo | Hora | Condicional | No | — | Fase Operativos (heredado) |
| 45. |   | Observación de lo que establece el inspector | Observaciones del inspector durante la visita | Texto | Condicional | No | — | Fase Operativos (heredado) |
| 46. |   | Prevención legal a denunciado o representante | Advertencia formal para que subsanen una omisión o corrijan un error | Lista desplegable | Condicional | Sí | Catálogo del sistema | Fase Operativos (heredado) |
| 47. |   | Fundamento legal de la prevención | Fundamento legal que respalda la prevención | Lista desplegable | Condicional | Sí | Catálogo del sistema | Fase Operativos (heredado) |
| 48. |   | Fecha límite de resolución | Vencimiento del plazo de 10 días para resolver | Fecha | Sí | No | Calculado por el sistema | Fase Sanción (NUEVO) |
| 49. |   | Resultado de reincidencia | Indica si el infractor reincide | Lista desplegable | Sí | Sí | Sí / No | Fase Sanción (NUEVO) |
| 50. |   | Literal del artículo 272 aplicable | Literal (a-g) determinado por el catálogo de prevenciones; si hay varias prevenciones incumplidas, se toma el de mayor rango | Texto (autogenerado) | Sí | No | Determinado por el catálogo de prevenciones (mantenido por el administrador) | Fase Sanción (NUEVO) |
| 51. | MÓDULO DE SANCIONES | Rango mínimo de la multa | Límite inferior del rango legal, en salarios mínimos | Numérico (autogenerado) | Sí | No | Según el literal (campo 50) | Fase Sanción (NUEVO) |
| 52. |   | Rango máximo de la multa | Límite superior del rango legal, en salarios mínimos | Numérico (autogenerado) | Sí | No | Según el literal (campo 50) | Fase Sanción (NUEVO) |
| 53. |   | Cantidad de prevenciones incumplidas | Total de prevenciones incumplidas registradas en el acta, como referencia para graduar el monto | Numérico (autogenerado) | Sí | No | Conteo automático | Fase Sanción (NUEVO) |
| 54. |   | Resultado del análisis | Determinación final del análisis técnico | Lista desplegable | Sí | Sí | Sanción / Negativa de Sanción | Fase Sanción (NUEVO) |

*Tabla 1-Campos necesarios en el proceso Fase 01*

## 4.1.1.2. DOCUMENTOS NECESARIOS EN EL PROCESO

| NO. | NOMBRE DEL DOCUMENTO | DESCRIPCIÓN | ORIGEN |
| --- | --- | --- | --- |
| 1. | Documento de Adjudicación | Documento generado automáticamente al crear el expediente, que respalda el número de adjudicación | Fase Recepción (heredado) |
| 2. | Cálculo de Prestaciones Laborales | Documento con el cálculo de prestaciones laborales asociado al caso | Fase Recepción (heredado) |
| 3. | Acta de Inspección | Documento generado durante la fase de Inspección | Fase Inspección (heredado) |
| 4. | Acta circunstanciada de infracción | Documento generado durante la fase de Verificación | Fase Verificación (heredado) |


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

Versión 01

## ANÁLISIS DE PROCESOS PARA GENERACIÓN DE REQUERIMIENTOS

Página 10 de 15

| NO. | NOMBRE DEL DOCUMENTO | DESCRIPCIÓN | ORIGEN |
| --- | --- | --- | --- |
| 5. | Acta de Operativo | Documento generado durante la fase de Operativos, cuando el caso proviene de un operativo en lugar de una denuncia | Fase Operativos (heredado) |

Tabla 2-Documentos necesarios en el proceso Fase 01

## 4.1.1.3. FUNCIONALIDADES NECESARIAS EN EL PROCESO

| NO. | FUNCIONALIDAD | DESCRIPCIÓN DETALLADA | RELEVANCIA/APLICACIÓN |
| --- | --- | --- | --- |
| 1. | Recepción del expediente | Muestra en un mismo lugar los datos y documentos heredados de Recepción, Inspección, Verificación y Operativos | Da continuidad digital entre módulos, sin necesidad de consultarlos por separado |
| 2. | Asignación automática por cola | Distribuye los casos entre analistas disponibles de la Unidad de Sanciones (Central) | Reparte la carga de trabajo de forma objetiva |
| 3. | Control del plazo de resolución | Alerta si el análisis y la resolución no se completan dentro de los 10 días (Art. 271 BIS) | Da trazabilidad al plazo legal |
| 4. | Cálculo automático de reincidencia | Consulta el histórico de sanciones del infractor | Determina si corresponde incrementar la multa en la Fase 2 |
| 5. | Cálculo automático del rango de multa | Determina el rango en salarios mínimos según el tipo de infracción | Estandariza la base de cálculo que usará la Fase 2 |
| 6. | Determinación del resultado del análisis | Registra si el caso amerita Sanción o Negativa de Sanción, con base en el análisis técnico | Define el tipo de resolución que se elaborará en la Fase 2 |

*Tabla 3-Funcionalidades necesarias en el proceso Fase 01*

## 4.1.2. ELABORACIÓN Y FIRMA DE RESOLUCIÓN

Con el resultado del análisis técnico definido en la Fase 01 , el sistema genera automáticamente el borrador de la resolución correspondiente mediante el módulo de actas dinámicas, utilizando la plantilla predeterminada por el administrador del sistema para cada tipo de resolución. El sistema sustituye los tags de la plantilla con los datos del expediente, incluyendo, cuando corresponde imponer sanción, el monto de la multa que se determina dentro del rango calculado en la Fase 1, considerando la cantidad de prevenciones incumplidas y, si aplica, el incremento del 50% por reincidencia.

Quien elabora la resolución puede ajustar el contenido del borrador mediante los tags disponibles y revisarlo a través de una vista previa antes de continuar. Si es el Delegado Departamental quien elabora directamente, firma la resolución con firma electrónica avanzada una vez que está conforme. Si es la Unidad de Sanciones Administrativas de la Delegación Central quien elabora, traslada el borrador al Delegado Central para su revisión; si el delegado identifica algún aspecto que deba corregirse, devuelve el expediente mediante un previo de trámite, con las observaciones correspondientes, para que sea ajustado antes de continuar, y si está conforme, lo firma con firma electrónica avanzada. Una vez firmada, la resolución se traslada al Módulo 06 para su notificación.

*4.1.2.1. CAMPOS NECESARIOS EN EL PROCESO*

| NO. | SECCIÓN | CAMPO | DESCRIPCIÓN | TIPO DE CAMPO | ¿ES OBLIGATORIO? | ¿ES LISTA DESPLEGABL E? | VALORES/DESCRIPCIÓN | ORIGEN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1. |   | Tipo de resolución | Determinación que llega de la Fase 1 | Lista desplegable | Sí | Sí | Sanción / Negativa de Sanción | Fase 01 Sanción - Análisis (heredado) |
| 2. | ANÁLISIS DATOS HEREDADOS DEL | Literal del artículo 272 aplicable | Literal determinado en la Fase 1 | Texto | Sí | No | — | Fase 01 Sanción - Análisis (heredado) |
| 3. |   | Rango mínimo de la multa | Límite inferior calculado en la Fase 1 | Numérico | Sí | No | En salarios mínimos | Fase 01 Sanción - Análisis (heredado) |


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

Versión 01

## ANÁLISIS DE PROCESOS PARA GENERACIÓN DE REQUERIMIENTOS

Página 11 de 15

| NO. | SECCIÓN | CAMPO | DESCRIPCIÓN | TIPO DE CAMPO | ¿ES OBLIGATORIO? | ¿ES LISTA DESPLEGABL E? | VALORES/DESCRIPCIÓN | ORIGEN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4. |   | Rango máximo de la multa | Límite superior calculado en la Fase 1 | Numérico | Sí | No | En salarios mínimos | Fase 01 Sanción - Análisis (heredado) |
| 5. |   | Resultado de reincidencia | Resultado calculado en la Fase 1 | Lista desplegable | Sí | Sí | Sí / No | Fase 01 Sanción - Análisis (heredado) |
| 6. |   | Cantidad de prevenciones incumplidas | Conteo obtenido en la Fase 01 | Numérico | Sí | No | — | Fase Sanción - Análisis (heredado) |
| 7. |   | Monto determinado | Monto que fija quien elabora la resolución, dentro del rango heredado | Numérico | Condicional (si Sanción) | No | Debe estar entre el rango mínimo y máximo (campos 3 y 4) | Fase 02 Sanción (NUEVO) |
| 8. |   | Salario mínimo vigente | Valor en quetzales del salario mínimo mensual/diario | Numérico (parámetro) | Condicional (si Sanción) | No | Configurado y actualizado por el administrador del sistema | Fase 02 Sanción (NUEVO) |
| 9. | CÁLCULO DE LA MULTA | Monto base de la multa (Q) | Resultado de convertir el monto determinado a quetzales | Numérico (calculado) | Condicional (si Sanción) | No | Monto determinado × Salario mínimo vigente | Fase 02 Sanción (NUEVO) |
| 10. |   | Monto final de la multa (Q) | Monto que se incorpora a la resolución | Numérico (calculado) | Condicional (si Sanción) | No | Monto base × 1.5 si hay reincidencia; Monto base si no la hay | Fase 02 Sanción (NUEVO) |
| 11. |   | Estado de la resolución | Situación actual del documento | Lista desplegable | Sí | Sí | Borrador / En revisión / Previo de trámite / Firmada | Fase 02 Sanción (NUEVO) |
| 12. | ESTADO Y TRÁMITE | Observaciones del previo de trámite | Observaciones del delegado al devolver el borrador | Texto | Condicional | No | Se llena solo cuando el Delegado Central devuelve el borrador para corrección | Fase 02 Sanción (NUEVO) |
| 13. |   | Elaborado por | Persona que generó/ajustó el borrador | Texto (autogenera do) | Sí | No | Analista de la Unidad de Sanciones Administrativas o Delegado Departamental, según corresponda | Fase 02 Sanción (NUEVO) |
| 14. | FIRMA | Firmante | Delegado que firma la resolución | Texto (autogenera do) | Sí | No | Delegado Central o Delegado Departamental | Fase 02 Sanción (NUEVO) |
| 15. |   | Fecha de firma | Fecha en que se firma la resolución | Fecha | Sí | No | — | Fase 02 Sanción (NUEVO) |
| 16. |   | Hora de firma | Hora en que se firma la resolución | Hora | Sí | No | - | Fase 02 Sanción (NUEVO) |
| 17. |   | Tipo de firma | Mecanismo de firma utilizado | Texto | Sí | No | Firma electrónica avanzada | Fase 02 Sanción (NUEVO) |

*Tabla 4-Campos necesarios en el proceso Fase 02*

## 4.1.2.2. DOCUMENTOS NECESARIOS EN EL PROCESO

| NO. | NOMBRE DEL DOCUMENTO | DESCRIPCIÓN |
| --- | --- | --- |
| 1. | Resolución de Sanción | Documento generado mediante el módulo de actas dinámicas cuando el resultado del análisis es Sanción; se elabora, ajusta y firma dentro de esta fase |
| 2. | Resolución de Negativa de Sanción | Documento generado mediante el módulo de actas dinámicas cuando el resultado del análisis es Negativa de Sanción; se elabora, ajusta y firma dentro de esta fase |

*Tabla 5-Documentos necesarios en el proceso Fase 02*


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Versión 01

Página 12 de 15

## 4.1.2.3. FUNCIONALIDADES NECESARIAS EN EL PROCESO

| NO. | FUNCIONALIDAD | DESCRIPCIÓN DETALLADA | RELEVANCIA/APLICACIÓN |
| --- | --- | --- | --- |
| 1. | Generación automática de la resolución mediante actas dinámicas | El sistema utiliza el módulo de actas dinámicas para generar el borrador de la Resolución de Sanción o de Negativa de Sanción, sustituyendo automáticamente los tags de la plantilla correspondiente (configurable por el administrador, una para cada tipo de resolución) con los datos del expediente | Estandariza el contenido de las resoluciones en todas las delegaciones y elimina errores por ingreso manual de datos |
| 2. | Edición del borrador con vista previa | Permite a quien elabora la resolución ajustar el contenido generado mediante los tags disponibles, y visualizar el resultado antes de continuar | Da flexibilidad para adaptar el texto a las particularidades del caso, sin perder la base estandarizada de la plantilla |
| 3. | Cálculo automático del monto final de la multa | El sistema calcula el monto final en quetzales a partir del monto determinado, el salario mínimo vigente y el incremento del 50% si existe reincidencia | Evita errores de conversión y asegura que el incremento por reincidencia se aplique de forma consistente |
| 4. | Enrutamiento condicional según delegación | Si la resolución la elabora el Delegado Departamental, la envía directo a firma; si la elabora la Unidad de Sanciones Administrativas, la envía al Delegado Central para revisión y firma | Refleja la diferencia real de flujo entre Delegaciones Departamentales (un solo responsable) y la Delegación Central (elaboración y firma separadas) |
| 5. | Devolución mediante previo de trámite | El Delegado Central puede devolver el borrador a la Unidad de Sanciones con observaciones, cuando identifica algo que debe corregirse antes de firmar | Da control de calidad a la resolución sin necesidad de reiniciar el expediente |
| 6. | Firma electrónica avanzada | El sistema permite al delegado firmar electrónicamente la resolución una vez conforme | Da validez legal al documento y elimina el proceso de firma física |
| 7. | Traslado automático al Módulo 06 | Una vez firmada, la resolución se traslada automáticamente al Módulo 06 para su notificación | Da continuidad digital al expediente sin reingreso manual de datos entre módulos |

*Tabla 6-Funcionalidades necesarias en el proceso Fase 02*

## 4.1.3. SOLICITUD Y RESOLUCIÓN DE EXONERACIÓN

Dentro del plazo de cinco días hábiles siguientes a la notificación de la Sanción, y antes de pagar la multa, el empleador presenta en Ventanilla el memorial de solicitud de exoneración, manifestando que corrigió la falta por la que fue sancionado. Ventanilla digitaliza y registra la solicitud, y el sistema la traslada a la bandeja del delegado que resolvió la sanción, junto con el expediente completo.

El delegado asigna un inspector para realizar la verificación en campo. El sistema muestra primero al inspector que tiene asignado el expediente, y a continuación el resto de inspectores ordenados de menor a mayor carga laboral (cantidad de inspecciones o verificaciones que tienen actualmente asignadas), para apoyar la decisión del delegado. Una vez asignado, el inspector agenda la visita de verificación, utilizando la misma estructura de programación ya existente en el sistema.

El inspector se constituye en el centro de trabajo, en la fecha y hora agendadas, para verificar si la falta fue corregida. Si el empleador no tiene a la mano la documentación de respaldo durante la visita, el inspector agenda una segunda visita de verificación en las oficinas de la Delegación, donde el empleador debe presentar la documentación correspondiente. Con el resultado de la verificación, el inspector levanta una nueva acta y la traslada al delegado.

Con base en esa acta, el delegado decide si corresponde exonerar el 50% de la multa. Si procede, el sistema genera automáticamente el borrador de la Resolución de Exoneración mediante el módulo de actas dinámicas, bajo el mismo esquema de elaboración y firma definido en la Fase 2 (firma directa si la elabora el Delegado Departamental; revisión con posibilidad de previo de trámite si la elabora la Unidad de Sanciones Administrativas). Una vez firmada, se traslada al Módulo 06 para su notificación.

Notificada la resolución de exoneración, el sancionado cuenta con un plazo para pagar el monto reducido; si paga dentro de ese plazo, el sistema genera automáticamente la Providencia de Archivo y el expediente se cierra. Si no paga, el expediente se traslada al Módulo 07 (Juicio Ejecutivo), donde se ejecuta el monto original de la multa, sin el descuento del 50%.


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Notificada la resolución de exoneración, el sancionado cuenta con cinco (5) días hábiles para pagar el monto reducido. Si paga dentro de ese plazo, el sistema genera automáticamente la Providencia de Archivo y el expediente se cierra. Si no paga, el expediente se traslada directamente al Módulo 07 (Juicio Ejecutivo) al vencer el plazo, sin periodo de espera adicional, ya que el sistema no depende de tiempos de traslado físico de documentación. Se ejecuta el monto original de la multa, sin el descuento del 50%.

Versión 01

Página 13 de 15

## 4.1.3.1. CAMPOS NECESARIOS EN EL PROCESO

| NO. | SECCIÓN | CAMPO | DESCRIPCIÓN | TIPO DE CAMPO | ¿OBLIGATORIO ? | ¿LISTA DESPLEGABLE? | VALORES/DESCRIPCIÓ N | ORIGEN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1. |   | Número de solicitud | Correlativo asignado al registrar la solicitud | Numérico (autogenera do) | Sí | No | Generado por el sistema | Fase Exoneración (NUEVO) |
| 2. | EXONERACIÓN SOLICITUD DE | Fecha de recepción en Ventanilla | Fecha en que se recibió el memorial | Fecha | Sí | No | — | Fase Exoneración (NUEVO) |
| 3. |   | Manifestación del empleador | Descripción de cómo se corrigió la falta, según el memorial | Texto | Sí | No | — | Fase Exoneración (NUEVO) |
| 4. |   | Monto original de la multa | Monto impuesto en la Fase 2 | Numérico | Sí | No | — | Fase Sanción (heredado) |
| 5. |   | Fecha de notificación de la Sanción | Fecha en que el Módulo 06 notificó la resolución | Fecha | Sí | No | — | Fase Sanción (heredado - Módulo 06) |
| 6. | DATOS HEREDADOS DE LA SANCIÓN | Delegación / Delegado que resolvió la sanción | Identifica quién impuso la sanción | Texto | Sí | No | — | Fase Sanción (heredado) |
| 7. |   | Inspector que llevó el caso originalmente | Inspector que levantó el acta circunstanciada de infracción | Texto | Sí | No | — | Fase Inspección (heredado) |
| 8. |   | Inspector asignado para verificación | Inspector que realizará la visita de verificación | Lista desplegable | Sí | Sí | Por defecto el inspector original; lista ordenada de menor a mayor carga laboral | Fase Exoneración (NUEVO) |
| 9. |   | Carga laboral del inspector | Cantidad de inspecciones/verifica ciones actualmente asignadas | Numérico (autogenera do) | Sí | No | — | Fase Exoneración (NUEVO) |
| 10. |   | Fecha de la visita de verificación | Fecha agendada por el inspector | Fecha | Sí | No | — | Fase Exoneración (NUEVO) |
| 11. | ASIGNACIÓN Y AGENDAMIENTO | Hora de inicio de la visita | — | Hora | Sí | No | — | Fase Exoneración (NUEVO) |
| 12. |   | Hora de fin de la visita | Se completa al finalizar la visita | Hora | No | No | — | Fase Exoneración (NUEVO) |
| 13. |   | Estado de la visita | Situación de la visita agendada | Lista desplegable | Sí | Sí | Programada / Realizada / Reprogramada / Cancelada | Fase Exoneración (NUEVO) |
| 14. |   | Lugar de la verificación | Dónde se realiza la visita | Lista desplegable | Sí | Sí | Centro de trabajo / Delegación | Fase Exoneración (NUEVO) |
| 15. |   | ¿Documentación presentada en la visita? | Indica si el empleador tuvo a la mano el respaldo | Lista desplegable | Sí | Sí | Sí / No | Fase Exoneración (NUEVO) |
| 16. |   | Manifiesto del empleador | Declaración del empleador durante la visita | Texto | No | No | — | Fase Exoneración (NUEVO) |
| 17. | RESULTADO DE LA VERIFICACIÓN | Manifiesto del inspector | Observaciones del inspector | Texto | Sí | No | — | Fase Exoneración (NUEVO) |
| 18. |   | Conclusión de la verificación | Resultado narrativo de la visita | Texto | Sí | No | — | Fase Exoneración (NUEVO) |
| 19. |   | ¿Se corrigió la falta? | Resultado de la verificación | Lista desplegable | Sí | Sí | Sí / No | Fase Exoneración (NUEVO) |


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

ANÁLISIS DE PROCESOS PARA

GENERACIÓN DE REQUERIMIENTOS

Versión 01

Página 14 de 15

| NO. | SECCIÓN | CAMPO | DESCRIPCIÓN | TIPO DE CAMPO | ¿OBLIGATORIO ? | ¿LISTA DESPLEGABLE? | VALORES/DESCRIPCIÓ N | ORIGEN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 20. |   | Fecha de la segunda visita | Agendada por el inspector en la Delegación | Fecha | Condicional | No | Solo si no se presentó documentación en la primera visita | Fase Exoneración (NUEVO) |
| 21. | SEGUNDA VISITA (si aplica) | Hora de la segunda visita | — | Hora | Condicional | No | — | Fase Exoneración (NUEVO) |
| 22. |   | Resultado de la segunda visita | ¿Se corrigió la falta, con la documentación ya presentada? | Lista desplegable | Condicional | Sí | Sí / No | Fase Exoneración (NUEVO) |
| 23. |   | Resultado del análisis | Decisión del delegado con base en el acta de verificación | Lista desplegable | Sí | Sí | Procede exoneración / No procede exoneración | Fase Exoneración (NUEVO) |
| 24. |   | Monto exonerado (50%) | Reducción aplicada sobre la multa original | Numérico (calculado) | Condicional | No | Monto original × 0.5 | Fase Exoneración (NUEVO) |
| 25. |   | Monto final a pagar | Saldo que debe pagar el sancionado | Numérico (calculado) | Condicional | No | Monto original − Monto exonerado | Fase Exoneración (NUEVO) |
| 26. | RESOLUCIÓN DE EXONERACIÓN | Estado de la resolución | Situación del documento | Lista desplegable | Sí | Sí | Borrador / En revisión / Previo de trámite / Firmada | Fase Exoneración (NUEVO) |
| 27. |   | Firmante | Delegado que firma la resolución | Texto (autogenera do) | Sí | No | Delegado Central o Departamental | Fase Exoneración (NUEVO) |
| 28. |   | Fecha de firma | — | Fecha | Sí | No | — | Fase Exoneración (NUEVO) |
| 29. |   | Hora de firma | - | Hora | Sí | No | - | Fase Exoneración (NUEVO) |
| 30. |   | Tipo de firma | Mecanismo utilizado | Texto | Sí | No | Firma electrónica avanzada | Fase Exoneración (NUEVO) |

Tabla 7-Campos necesarios en el proceso Fase 03

## 4.1.3.2. DOCUMENTOS NECESARIOS EN EL PROCESO

| NO. | NOMBRE DEL DOCUMENTO | DESCRIPCIÓN |
| --- | --- | --- |
| 1. | Resolución de Sanción | Documento que dio origen al derecho de solicitar la exoneración; se muestra como referencia del expediente |
| 2. | Memorial de solicitud de exoneración | Documento presentado por el empleador en Ventanilla, digitalizado y registrado en el sistema |
| 3. | Documentación de respaldo | Documentos que el empleador adjunta o presenta para acreditar la corrección de la falta (comprobantes de pago, contratos, planillas, etc.) |
| 4. | Acta de verificación de exoneración | Documento que levanta el inspector con el resultado de la visita de verificación (en campo o en la Delegación) |
| 5. | Resolución de Exoneración | Documento generado mediante el módulo de actas dinámicas cuando el delegado determina que procede la exoneración del 50%; se elabora, ajusta y firma dentro de esta fase |
| 6. | Providencia de Archivo | Documento de cierre del expediente, generado cuando el sancionado paga el monto exonerado dentro del plazo |

Tabla 8-Documentos necesarios en el proceso Fase 03

## 4.1.3.3. FUNCIONALIDADES NECESARIAS EN EL PROCESO

| NO. | FUNCIONALIDAD | DESCRIPCIÓN DETALLADA | RELEVANCIA/APLICACIÓN |
| --- | --- | --- | --- |
| 1. | Recepción y registro de la solicitud desde Ventanilla | El sistema permite digitalizar y registrar el memorial de solicitud de exoneración presentado en Ventanilla, y lo traslada automáticamente a la bandeja del delegado que resolvió la sanción, junto con el expediente completo | Da inicio digital al trámite sin necesidad de reingresar datos del expediente ya existente |
| 2. | Asignación del inspector con apoyo de carga laboral | Muestra primero al inspector originalmente asignado al caso, y a continuación el resto de inspectores ordenados de menor a mayor carga laboral | Facilita al delegado una asignación equilibrada, sin depender del criterio manual o del conocimiento personal de la disponibilidad de cada inspector |
| 3. | Agendamiento de la visita de verificación | Permite al inspector programar la fecha y hora de la visita de verificación, reutilizando la misma estructura de programación de visitas del sistema | Estandariza el proceso de agendamiento en todos los módulos que requieren una visita de campo |
| 4. | Agendamiento condicional de segunda visita | Si el empleador no presenta documentación de respaldo durante la primera visita, permite al inspector agendar una segunda visita en las oficinas de la Delegación | Da flexibilidad al proceso sin necesidad de reiniciar la solicitud de exoneración |
| 5. | Generación automática de la Resolución de Exoneración mediante actas dinámicas | El sistema genera el borrador de la Resolución de Exoneración utilizando el módulo de actas dinámicas, bajo el mismo esquema de elaboración y firma de la Fase 2 | Mantiene consistencia documental y evita construir un mecanismo distinto para este tipo de resolución |


DISI-FO-003

## DIRECCIÓN DE SISTEMAS DE INFORMACIÓN

Versión 01

## ANÁLISIS DE PROCESOS PARA GENERACIÓN DE REQUERIMIENTOS

Página 15 de 15

| NO. | FUNCIONALIDAD | DESCRIPCIÓN DETALLADA | RELEVANCIA/APLICACIÓN |
| --- | --- | --- | --- |
| 6. | Cálculo automático del monto exonerado | El sistema calcula automáticamente el monto exonerado (50% de la multa original) y el monto final que debe pagar el sancionado | Elimina errores de cálculo manual y asegura consistencia con el monto impuesto en la Fase 2 |
| 7. | Control del plazo de pago y cierre o enrutamiento automático | El sistema controla el plazo de 5 días hábiles para el pago del monto exonerado; si se paga, genera automáticamente la Providencia de Archivo; si no, traslada el expediente al Módulo 07 (Juicio Ejecutivo) por el monto original | Da trazabilidad al plazo legal y evita demoras administrativas en el traslado a ejecución |

*Tabla 9-Funcionalidades necesarias en el proceso Fase 03*

## 5. ROLES DE USUARIO

| NO. | ROL | DESCRIPCIÓN |
| --- | --- | --- |
| 1. | Inspector de Trabajo | Levanta el acta circunstanciada de infracción que da origen al expediente de sanción. Durante el trámite de exoneración, realiza las visitas de verificación en el centro de trabajo o en la Delegación, agendando la fecha y registrando el resultado en el sistema. |
| 2. | Encargado de Ventanilla | Recibe y digitaliza el memorial de solicitud de exoneración presentado por el sancionado, registrándolo en el sistema para su traslado a la delegación correspondiente. |
| 3. | Analista de la Unidad de Sanciones Administrativas | En la Delegación Central, recibe y analiza el expediente, determina si corresponde sanción, y elabora el borrador de las resoluciones (Sanción, Negativa de Sanción o Exoneración) para revisión y firma del Delegado Central. |
| 4. | Delegado Central | En la Delegación Central, revisa y firma con firma electrónica avanzada las resoluciones elaboradas por la Unidad de Sanciones Administrativas, pudiendo devolverlas mediante un previo de trámite si identifica observaciones que deban corregirse. |
| 5. | Delegado Departamental | En las Delegaciones Departamentales, concentra todo el flujo: recibe y analiza el expediente, determina si corresponde sanción, elabora y firma directamente las resoluciones (Sanción, Negativa de Sanción o Exoneración), y asigna al inspector que realizará la verificación en los trámites de exoneración. |
| 6. | Administrador del Sistema | Mantiene actualizado el catálogo de prevenciones (con su literal y rango de multa según el artículo 272 del Código de Trabajo), el valor del salario mínimo vigente, y las plantillas del módulo de actas dinámicas utilizadas para generar las resoluciones. |

Tabla 10-Roles de usuario
