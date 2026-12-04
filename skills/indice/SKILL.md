---
name: indice
description: "Índice de los 53 formularios de Resoluciones judiciales civiles: autos, sentencias y actas — Resoluciones judiciales I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Resoluciones judiciales civiles: autos, sentencias y actas — Resoluciones judiciales I: índice de formularios

> Plugin `formularios-resoluciones-judiciales-civiles` · 53 formularios · normativa revisada el 25-11-2026.

## Qué es

Modelos de los autos y sentencias que dicta el juez en el proceso civil (despacho de ejecución, medidas cautelares, competencia, homologación de acuerdos…) y de las actas, oficios, mandamientos, edictos y cédulas del tribunal. Los decretos, providencias y diligencias tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-resoluciones-judiciales-civiles:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-resoluciones-judiciales-civiles-resoluciones-2`: Resoluciones judiciales II
- `formularios-resoluciones-judiciales-civiles-resoluciones-3`: Resoluciones judiciales III
- `formularios-resoluciones-judiciales-civiles-tramite-y-actas`: Escritos de trámite y Actas, estatutos y escrituras

### Resoluciones judiciales (autos, decretos, providencias, diligencias) (53)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1797 | Auto que acuerda una medida cautelar sin oír antes al demandado | `auto-acuerda-medida-cautelar-sin-oir-antes-demandado-civ-1797` |
| CIV-1800 | Auto que acuerda suspender la ejecución por admitirse la revisión o rescisión de una sentencia firme | `auto-acuerda-suspender-ejecucion-admitirse-revision-civ-1800` |
| CIV-1802 | Auto de medidas inmediatas sobre custodia de los hijos y uso de la vivienda familiar | `auto-medidas-inmediatas-sobre-custodia-hijos-uso-civ-1802` |
| CIV-1803 | Auto que admite a trámite la solicitud de divorcio de mutuo acuerdo | `auto-admite-tramite-solicitud-divorcio-mutuo-acuerdo-civ-1803` |
| CIV-1807 | Auto que admite la demanda contenciosa de separación con medidas provisionales simultáneas | `auto-admite-demanda-contenciosa-separacion-medidas-civ-1807` |
| CIV-1808 | Auto que admite demanda de separación contenciosa con medidas provisionales previas de otro órgano | `auto-admite-demanda-separacion-contenciosa-medidas-civ-1808` |
| CIV-1809 | Auto que admite a trámite la petición de designación judicial de un árbitro único | `auto-admite-tramite-peticion-designacion-judicial-civ-1809` |
| CIV-1810 | Auto que admite a trámite la demanda de determinación de la filiación de un menor | `auto-admite-tramite-demanda-determinacion-filiacion-civ-1810` |
| CIV-1843 | Auto de inhibición del juez civil a favor del Juzgado de Violencia sobre la Mujer | `auto-inhibicion-juez-civil-favor-juzgado-violencia-civ-1843` |
| CIV-1844 | Auto de la Sección de Violencia sobre la Mujer que requiere de inhibición a la Sección de Familia | `auto-seccion-violencia-sobre-mujer-requiere-inhibicion-civ-1844` |
| CIV-1846 | Auto de requerimiento de inhibición de Violencia sobre la Mujer a Familia tras denuncia del Fiscal | `auto-requerimiento-inhibicion-violencia-sobre-mujer-civ-1846` |
| CIV-1850 | Auto que acuerda cambiar el procedimiento contencioso por uno de mutuo acuerdo | `auto-acuerda-cambiar-procedimiento-contencioso-uno-civ-1850` |
| CIV-1869 | Auto en ejecutoria penal que fija lo debido por pensiones impagadas fijadas en proceso civil | `auto-ejecutoria-penal-fija-lo-debido-pensiones-civ-1869` |
| CIV-1882 | Auto de medidas provisionales previas a la separación sin hijos y sin acuerdo entre las partes | `auto-medidas-provisionales-previas-separacion-sin-civ-1882` |
| CIV-1883 | Auto que aprueba el nuevo convenio regulador de divorcio con la estipulación modificada | `auto-aprueba-nuevo-convenio-regulador-divorcio-civ-1883` |
| CIV-1896 | Auto de archivo por acumulación objetiva de acciones indebida no subsanada | `auto-archivo-acumulacion-objetiva-acciones-indebida-no-civ-1896` |
| CIV-1900 | Auto de sobreseimiento del proceso por repudiación de la herencia por los sucesores del demandado | `auto-sobreseimiento-proceso-repudiacion-herencia-civ-1900` |
| CIV-1906 | Auto que aparta definitivamente al juez del asunto por interés indirecto | `auto-aparta-definitivamente-juez-asunto-interes-civ-1906` |
| CIV-1907 | Auto del juez civil que se abstiene por enemistad manifiesta | `auto-juez-civil-abstiene-enemistad-manifiesta-civ-1907` |
| CIV-1912 | Auto que acuerda la sucesión procesal por subrogación o cesión del crédito ejecutivo | `auto-acuerda-sucesion-procesal-subrogacion-cesion-civ-1912` |
| CIV-1931 | Auto de sobreseimiento y archivo tras requerir a la parte para que nombre nuevo procurador | `auto-sobreseimiento-archivo-tras-requerir-parte-nombre-civ-1931` |
| CIV-1934 | Auto que acuerda celebrar la vista a puerta cerrada | `auto-acuerda-celebrar-vista-puerta-cerrada-civ-1934` |
| CIV-1972 | Auto que apremia con multas al ejecutado tras declarar personalísimo el hacer | `auto-apremia-multas-ejecutado-tras-declarar-civ-1972` |
| CIV-2023 | Auto que admite el allanamiento del ejecutante si el crédito del tercerista no consta en título | `auto-admite-allanamiento-ejecutante-si-credito-civ-2023` |
| CIV-2051 | Auto que alza la suspensión de la ejecución tras desestimarse la revisión o rescisión de sentencia | `auto-alza-suspension-ejecucion-tras-desestimarse-civ-2051` |
| CIV-2086 | Auto de sobreseimiento de la ejecución provisional cuando es imposible devolver el bien | `auto-sobreseimiento-ejecucion-provisional-cuando-es-civ-2086` |
| CIV-2097 | Auto que adopta medida cautelar sustitutoria pese a sentencia íntegramente desestimatoria apelada | `auto-adopta-medida-cautelar-sustitutoria-pese-civ-2097` |
| CIV-2102 | Auto que adopta una medida cautelar solicitada junto con la demanda | `auto-adopta-medida-cautelar-solicitada-junto-demanda-civ-2102` |
| CIV-2106 | Auto de desistimiento en proceso monitorio con oposición del demandado | `auto-desistimiento-proceso-monitorio-oposicion-civ-2106` |
| CIV-2107 | Auto de allanamiento parcial y ejecución por lo reconocido en monitorio de más de 2.000 euros | `auto-allanamiento-parcial-ejecucion-lo-reconocido-civ-2107` |
| CIV-2110 | Auto de ejecución con embargo de bienes concretos en monitorio de más de 2.000 euros | `auto-ejecucion-embargo-bienes-concretos-monitorio-mas-civ-2110` |
| CIV-2119 | Auto que acuerda una diligencia final extraordinaria de ampliación del dictamen pericial económico | `auto-acuerda-diligencia-final-extraordinaria-civ-2119` |
| CIV-2145 | Auto que acuerda de oficio intervenir el caudal hereditario | `auto-acuerda-oficio-intervenir-caudal-hereditario-civ-2145` |
| CIV-2148 | Auto que admite el juicio de división de herencia y la intervención del caudal hereditario | `auto-admite-juicio-division-herencia-intervencion-civ-2148` |
| CIV-2152 | Auto que acepta el requerimiento de otro tribunal para acumular los autos | `auto-acepta-requerimiento-otro-tribunal-acumular-autos-civ-2152` |
| CIV-2155 | Auto del tribunal requerido que deniega la acumulación y remite los autos al tribunal superior | `auto-tribunal-requerido-deniega-acumulacion-remite-civ-2155` |
| CIV-2157 | Auto que acumula el juicio de divorcio al de modificación de medidas de separación | `auto-acumula-juicio-divorcio-modificacion-medidas-civ-2157` |
| CIV-2171 | Auto de sobreseimiento de ejecución provisional tras revocación total de condena de hacer | `auto-sobreseimiento-ejecucion-provisional-tras-civ-2171` |
| CIV-2172 | Auto que acuerda continuar la ejecución provisional | `auto-acuerda-continuar-ejecucion-provisional-civ-2172` |
| CIV-2184 | Auto que archiva la ejecución provisional al poner el ejecutado la suma a disposición del tribunal | `auto-archiva-ejecucion-provisional-poner-ejecutado-civ-2184` |
| CIV-2903 | Auto del tribunal superior que resuelve la discrepancia y deniega la acumulación de procesos | `auto-tribunal-superior-resuelve-discrepancia-deniega-civ-2903` |
| CIV-2925 | Auto que admite la demanda y une las medidas provisionales previas tramitadas en otro tribunal | `auto-admite-demanda-une-medidas-provisionales-previas-civ-2925` |
| CIV-2928 | Auto que admite a trámite la demanda de alimentos en juicio verbal | `auto-admite-tramite-demanda-alimentos-juicio-verbal-civ-2928` |
| CIV-2937 | Auto que admite la demanda de eficacia civil de una sentencia eclesiástica de nulidad | `auto-admite-demanda-eficacia-civil-sentencia-civ-2937` |
| CIV-2947 | Auto que adopta medidas provisionalísimas antes de la demanda de nulidad, separación o divorcio | `auto-adopta-medidas-provisionalisimas-antes-demanda-civ-2947` |
| CIV-2956 | Auto que adopta medidas provisionales previas a la demanda matrimonial con hijos menores | `auto-adopta-medidas-provisionales-previas-demanda-civ-2956` |
| CIV-2964 | Auto que admite la reconvención y da diez días para contestarla | `auto-admite-reconvencion-da-diez-dias-contestarla-civ-2964` |
| CIV-2967 | Auto que admite la demanda matrimonial y emplaza al demandado y al Ministerio Fiscal | `auto-admite-demanda-matrimonial-emplaza-demandado-civ-2967` |
| CIV-3008 | Auto que adopta medidas provisionales previas a la demanda de nulidad, separación o divorcio | `auto-adopta-medidas-provisionales-previas-demanda-civ-3008` |
| CIV-3009 | Auto que adopta medidas provisionales sobre los hijos menores pedidas en la demanda matrimonial | `auto-adopta-medidas-provisionales-sobre-hijos-menores-civ-3009` |
| CIV-3011 | Auto que aprueba las medidas del nuevo convenio en la separación o divorcio de mutuo acuerdo | `auto-aprueba-medidas-nuevo-convenio-separacion-civ-3011` |
| CIV-3012 | Auto que acuerda seguir por mutuo acuerdo el proceso contencioso de separación o divorcio | `auto-acuerda-seguir-mutuo-acuerdo-proceso-contencioso-civ-3012` |
| CIV-3028 | Auto que acuerda la diligencia preliminar contra el otro implicado en el accidente y su aseguradora | `auto-acuerda-diligencia-preliminar-contra-otro-civ-3028` |
