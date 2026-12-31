# CHANGELOG — Skill de Trébol

Historial de cambios al skill de Trébol distribuido vía [skills.sh](https://www.skills.sh). Las fechas corresponden al campo `last_updated` del frontmatter de `SKILL.md`.

Los integradores pueden preguntarle a su asistente con IA *"¿qué cambió en la última versión del skill de Trébol?"* y recibir un resumen consultando este archivo.

## Fecha por confirmar

- **Nuevo campo `joint_signature` en `/people`**: indica quién más puede firmar un poder mancomunado y cuántas firmas adicionales se necesitan. Viene en `key_people[].roles[].powers[]`. Impacto en integraciones:
  - `signers` trae personas (`names`, `people_id`) o grupos (`value`). Llega vacío si no se sabe quién más debe firmar.
  - `required` no cuenta a quien tiene el poder. `-1` = todos los de `signers`.
  - Es `null` si la persona firma sola (`has_power: true`) o no tiene el poder (`has_power: false`).
  - No incluye montos ni autorizaciones previas: muestra también `limits_description`.
  - Cambio aditivo: `signature_type` y `limits_description` no cambian.

## 2026-12-17

- **Estado de los accionistas en el ítem `siger`**: cada documento trae `shareholders_status`, que dice si `shareholders` ya es definitivo. Impacto en integraciones:
  - `"processing"` mientras Trébol analiza los actos o calcula el cuadro accionario. En ese momento `shareholders` puede traer los socios provisionales de la página principal de SIGER.
  - `"complete"` cuando `shareholders` ya tiene el resultado final.
  - Viene en `GET /verifications/{verification-id}`, en `GET /verification-items/{id}` y en `data` de las consultas `siger` de `external-lookups`.
  - Úsalo en lugar de la ausencia de `shareholders_source`: los ítems consultados antes del cálculo nunca la traen.

## 2026-12-07

- **Accionistas vigentes en el ítem `siger`**: `shareholders` de cada documento sale ahora del cuadro accionario del acto más reciente que pasa las validaciones de completitud; los socios de la página principal de SIGER quedan como respaldo. Impacto en integraciones:
  - Nueva llave `shareholders_source` en cada documento: dice si la lista salió de un acto o de la página principal, con la fecha efectiva del acto, el capital declarado, alertas (`flags`) y los actos descartados (`rejected_candidates`).
  - Cada accionista puede traer `type`: `person` o `company`. No viene cuando no se puede saber.
  - El webhook `verification_item.v2.completed` del ítem `siger` espera a que termine el cálculo, hasta 15 minutos. Si falla o se vence, sale con los socios de la página principal y el flag `extraction_failed` o `extraction_incomplete`.
  - Cada acto del folio trae `is_relevant`: si aporta información vigente sobre la sociedad.
- **Relevancia de cada acta en `GET /v2/verifications/{verification-id}/corporate-history`**: cada acta trae ahora `is_relevant_by_siger` e `is_relevant_by_background`. Impacto en integraciones:
  - Los dos aplican la misma regla de relevancia para el dictamen, cada uno con su propia fuente: el folio del SIGER o los antecedentes de las actas. Se calculan por separado y no se mezclan.
  - Un campo ausente significa que esa fuente no evaluó el acta, no que sea irrelevante.
  - `registry_entries[]` no trae marca de relevancia: la relevancia del folio vive en el acta.
- **Sección `ubos` en la referencia del skill**: `GET /v2/verifications/{id}/ubos` y `GET /v2/companies/{tag}/ubos` ya estaban documentados en la referencia web; la copia del OpenAPI del skill queda sincronizada con ellos.

## 2026-11-06

- **Nuevo evento `verification.v2.edited`**: avisa cuando alguien de tu equipo guarda un cambio en una verificación desde la vista de edición de la plataforma web, para que vuelvas a leerla. Impacto en integraciones:
  - Es opt-in: agrega `verification.v2.edited` al array `events` de tu webhook.
  - Trae quién (`edited_by.email`) y qué campos (`fields_updated`), no los valores. `fields_updated` es descriptivo: ante cualquier evento, relee la verificación completa.
  - Solo lo emiten ediciones de usuarios en la web; los cambios de Trébol (procesamiento de documentos, revisión de operaciones) no.

## 2026-10-28

- **Pipeline de plantillas de dictamen**: actualización de las plantillas de referencia. Sin impacto en integraciones.

## 2026-10-20

- **`verification_item.v2.completed` de ítems `siger` trae `siger_documents`**: dice cómo terminó el paso de documentos. Hasta ahora un ítem `siger` podía completarse con PDFs de actas faltantes sin ninguna señal. Impacto en integraciones:
  - `outcome`: `complete`, `partial` (con `failed_acts`), `failed` (con `reason`) o `not_found` (la empresa no está en SIGER; no es un error).
  - Trae también `downloaded_count` y `failed_count`.
  - No hay evento nuevo ni hace falta cambiar la suscripción: llega en el `verification_item.v2.completed` de siempre. Los demás `item_type` no cambian.

## 2026-10-13

- **Estructura accionaria de holdings**: [guía de `cit_holding_shareholder_structure`](https://docs.gotrebol.com/guia-devs/uso-kyb/todos-paises/estructura-accionaria-holding), hoy el único tipo global. Documenta el `process_reference` de extracción (`extraer estructura accionaria`), los campos observados del grafo de empresas y accionistas, y un ejemplo con datos ficticios. La extracción del documento y la actualización automática del ítem `ubos` tienen requisitos separados.
- **Ítems globales de Trébol**: nueva [guía de consulta y uso](https://docs.gotrebol.com/guia-devs/uso-kyb/todos-paises/items-globales) de los tipos compartidos. `GET /v2/custom-item-types` incluye los tipos globales activos; `is_global: true` los identifica. Son de solo lectura: modificar el tipo o sus procesos devuelve 403. OpenAPI y su referencia del skill quedan sincronizados.
- **Uso por API**: la clasificación automática de un ítem `generic`, sin `client_item_type`, puede seleccionar un tipo global. La guía documenta esta ruta; la consulta del catálogo no habilita el envío directo de un `cit_*` global.

## 2026-10-06

- **Dos RFC de prueba nuevos**: además de A, B y C, dos escenarios que reproducen un solo flujo. Siguen sin consultar fuentes externas y sin cobro. Impacto en integraciones:
  - **`TRB010101DV1`** (D · validación de documentos, 4 ítems `doc_validation`): uno pasa, dos no cumplen su regla (`vr_trebol_antiguedad` y `vr_trebol_vencimiento`) y uno recibe un documento de otro tipo. Llega a `finished` en ~1 minuto.
  - **`TRB010101RF1`** (E · consulta de RFC, 4 ítems sin documentos): SAT de la empresa, SAT de su representante legal, SIGER con seis actos y `siger_shareholders` con las empresas relacionadas de los socios. Llega a `finished` en ~45 s, con los dos SAT; `siger` y `siger_shareholders` se completan después.
  - Un `doc_validation` que no pasa trae `item_internal_status: "validation_failed"` **sin `item_error`**: el motivo se lee en `item_type_validation_result` y `rules_validation_result`. Solo las reglas personalizadas devuelven `validation_rule`.
  - `flows/rfc-de-prueba.md` documenta los dos escenarios; ahora hay cinco RFC de prueba.

## 2026-09-30

- **RFC de prueba para KYB México**: tres RFC crean una verificación completa con una respuesta fija, sin consultar fuentes externas y sin cobro. Sirven para probar la integración, los webhooks y el manejo de errores sin documentos reales. Impacto en integraciones:
  - **`TRB010101OK1`** (todo encontrado, 22 ítems), **`TRB010101NF1`** (no encontrado, 17 ítems) y **`TRB010101ER1`** (error técnico, 17 ítems).
  - Se crean con `POST /verifications` normal. Trébol valida el cuerpo y después reemplaza los ítems por los del escenario; los archivos enviados se ignoran.
  - La verificación avanza en el tiempo y llega a `finished` en unos 2 minutos y medio, así que también sirve para probar respuestas parciales (`pending_extraction`).
  - Nuevo archivo `flows/rfc-de-prueba.md`, con lo que devuelve cada escenario y cómo distinguir «no encontrado» de «error técnico»; nueva sección en `reference/errors.md`.
- **Falla de SIGER**: el valor que emite hoy una consulta SIGER fallida es `item_internal_status: "siger_not_found_ops_forced"`. `siger_error`, `siger_scrap_failed` y `siger_documents_scrap_failed` también indican falla. No lo confundas con `siger_not_found`, que es un resultado definitivo.
- OpenAPI sincronizado: ejemplo `RfcDePrueba` en `POST /verifications`, ejemplos por escenario en `GET /verification-items/{id}` y en `shareholders`.

## 2026-09-29

- **Nueva opción de ítem `file_password`**: los PDF protegidos con contraseña ya se pueden procesar sin desbloquearlos antes. Envía `options.file_password` junto con `file_url` (en `POST /verifications` y `PUT /verifications/{verification-id}/add-items`) o junto con `uploaded_file: true` en `PUT /verification-items/{id}`. Impacto en integraciones:
  - **Por ítem**: la contraseña aplica solo al ítem donde se envía. Entre 1 y 128 caracteres.
  - **Nunca se devuelve**: no aparece en respuestas de la API, en `item_options` ni en webhooks, y Trébol la almacena cifrada en la base de datos.
  - **Nuevo `item_error: invalid_file_password`** cuando la contraseña no abre el PDF. `password_protected_pdf` ahora significa "PDF cifrado y no se envió contraseña"; en ambos casos reenvía el archivo con la contraseña correcta.
  - **Nuevo `400` `invalid_item_options_file_password`** si la contraseña está vacía, no es texto, excede el largo o llega al `PUT` sin `uploaded_file`/`file_url`.
  - Solo aplica a PDF; para imágenes se ignora. Trébol conserva el archivo original cifrado y procesa una copia sin contraseña.
  - **Reintentos con URL**: envía `file_url` y la contraseña correcta en `PUT /verification-items/{id}` sobre el mismo item, sin `uploaded_file: true`.
  - Documentado en [Carga directa](/guia-devs/crear-verificaciones/via-api/carga-directa#pdf-protegido-con-contrasena), `reference/errors.md` y el OpenAPI.

## 2026-09-22

- **`key_people` ya no incluye las menciones sin poderes.** Una mención es un rol con evento `mentioned`: el acta nombra a la persona con ese rol. Una mención no tiene poderes si ningún elemento de su arreglo `powers` tiene `has_power` en `true`. Antes estas menciones aparecían en `key_people` sin poderes y se confundían con un error de extracción. Aplica a todas las verificaciones, incluidas las ya finalizadas, porque el filtro se aplica al leer. Impacto en integraciones:
  - **Aplica a v1 y v2**: `GET /v2/verifications/{verification-id}/people`, `GET /verifications/{verification-id}/people` y `GET /companies/{etiqueta}/people`. Las descripciones de `V2RoleEventName` y `KeyPeopleRole.event` lo documentan.
  - **`key_people[].roles[]`**: Trébol omite las menciones sin poderes. Si todos los roles de una persona eran de ese tipo, la persona no aparece en `key_people`. Una mención con al menos un poder se sigue devolviendo.
  - **Sin cambios**: `signatory_groups`, que sigue incluyendo las menciones aunque no tengan poderes; `full_list`; y los items crudos de `GET /verifications/{verification-id}` (`item_value.signatories[].roles`).
  - Si cruzas `key_people` con `signatory_groups` o `full_list`, una persona puede aparecer en estos y no en `key_people`.
  - Spec, guía de firmantes (con un ejemplo) y copia del skill sincronizadas.

## 2026-09-03

- **Nuevo evento de webhook `verification.v2.findings.updated`**: Trébol ahora notifica cada vez que recalcula los hallazgos de la Síntesis de Dictamen, sin esperar a que la verificación termine. Es opt-in: hay que incluirlo en el array `events` al crear o actualizar el webhook. Impacto en integraciones:
  - **Se emite en cada corrida**, incluidas las provisionales previas al `finished`. Antes los hallazgos solo se podían leer consultando la verificación; ahora llegan solos.
  - **Payload**: `verification_id`, `account_id`, `findings[]` (`severity`, `message`, `missing_field?`), `source` (`provisional` | `final`), `computed_at` y `run_id`. `findings: []` es un resultado válido (corrida limpia).
  - **Sin `account_name`**, igual que `verification.v2.document_status_updated`. Tampoco trae `status` ni `verification_tag`: `status` y el tag (como campo `tag`) salen de `GET /verifications/{verification-id}`; `account_name` no lo trae este evento ni ese endpoint (otros eventos v2 sí lo incluyen), así que tenlo de tu lado.
  - **`severity` es enum cerrado** (`high`/`medium`/`low`): Trébol descarta hallazgos con otro valor antes de guardarlos.
  - **Solo se guarda la corrida más reciente**, no un historial: una corrida nueva sobrescribe a la anterior, y una cuyos reintentos se agotan no se recupera. Persiste cada una si te importa la evolución de los hallazgos.
  - **Deduplicación y orden**: `run_id` identifica la corrida (mismo `run_id` = reentrega, no recálculo); para quedarte con la más reciente ordena por `computed_at`, y `final` gana sobre `provisional`.
  - Documentado en la guía de webhooks y en `flows/webhooks.md`.

## 2026-09-01

- **Síntesis de Dictamen bajo demanda** (`POST /verifications/{verification-id}/findings/run`): nuevo endpoint para pedir una corrida de la Síntesis de Dictamen sin esperar a que la dispare la llegada de un documento. Antes las corridas solo se disparaban internamente al completarse items, así que una integración no tenía forma de pedir un recálculo. Impacto en integraciones:
  - **Es asíncrono**: responde `202 {"status": "queued"}` y la corrida termina unos segundos después. Para saber que terminó, guarda el `findings.computed_at` previo y consulta [Obtener una verificación por su ID](https://docs.gotrebol.com/api-reference/leer-información-de-la-empresa/obtener-una-verificación-por-su-id) cada 3-5 segundos hasta que cambie. No reintentes el `POST` si tu espera se agota: la corrida encolada sigue en curso.
  - **Sin corridas duplicadas**: usa el mismo pipeline con deduplicación que las corridas automáticas, así que llamarlo dos veces no produce dos corridas.
  - **No exige que haya cambiado un documento**, a diferencia de las corridas automáticas: varios hallazgos dependen de la vigencia de los documentos, así que las conclusiones pueden cambiar con el calendario aunque las entradas sean idénticas. En su lugar hay un periodo mínimo entre corridas manuales (300 s por defecto).
  - **`409` con `error_code`** cuando no procede: `not_enabled` (la cuenta no tiene habilitada la revisión), `pending_documents` (con `pending_items`), `already_scheduled` (ya hay una corrida en vuelo) y `recently_run` (con `retry_after_seconds`). El código `up_to_date` existe en el esquema `FindingsRunConflict` pero este endpoint no lo devuelve.
  - Spec y copia del skill sincronizadas con el endpoint, el esquema `FindingsRunConflict` y los cuatro ejemplos de `409`.

## 2026-08-31

- **Síntesis de Dictamen (`findings`) en `GET /verifications/{verification-id}`**: la respuesta ahora incluye un bloque `findings` con los hallazgos de la Síntesis de Dictamen: lo que Trébol detectó como faltante o inconsistente en la documentación de la empresa. Antes no había forma documentada de leerlos desde la API pública. Impacto en integraciones:
  - **Forma**: `items` (lista de hallazgos con `severity` `high`/`medium`/`low`, `message` y opcionalmente `missing_field`), `computed_at` (ISO 8601 de la corrida que los produjo) y `source`.
  - **Solo en el detalle**: el listado `GET /verifications` no trae el campo. Para leer los hallazgos de una verificación, consúltala por su id.
  - **`null` ≠ lista vacía**: el bloque completo es `null` mientras la revisión no se haya ejecutado para esa verificación. Un `items` vacío significa que sí corrió y no encontró nada. Tratar ambos casos igual hace que una verificación sin revisar se reporte como "sin hallazgos".
  - **`source`**: `provisional` = Trébol la calculó antes de completarse la verificación, con un modelo más rápido, y una corrida final puede reemplazarla; sus hallazgos pueden cambiar de severidad o desaparecer. `final` = la calculó al completarse la verificación. Si tu flujo decide a partir de los hallazgos, espera a `final`.
  - Spec y copia del skill sincronizadas, con el schema `VerificationFinding` y ejemplos de los casos `final`, `provisional` y sin hallazgos.

## 2026-08-12

- **`json_schema` en creación de procesos de extracción** (`POST /v2/custom-item-types/{id}/processes`): ahora se puede enviar `json_schema` al crear un proceso de extracción. Cuando se envía, `auto_improve` se establece en `false` automáticamente (enviar `auto_improve: true` junto con `json_schema` devuelve 400). Si no se envía `json_schema`, el comportamiento anterior se mantiene (`auto_improve` debe ser `true`). Misma regla aplica al actualizar (`PATCH`) un proceso con `json_schema`. La guía incluye nueva sección "Estructura del `json_schema`" con formato requerido, campos anulables (`"type": ["string", "null"]`) y tres ejemplos (plano, con arrays anidados, y mixto). Impacto en integraciones:
  - **Creación**: `POST` acepta `json_schema` opcional. Con `json_schema` → `auto_improve` forzado a `false`. Sin `json_schema` → `auto_improve` debe ser `true`.
  - **Actualización**: `PATCH` con `json_schema` → `auto_improve` forzado a `false`.
  - **Sin espera asíncrona**: al proveer `json_schema` propio no hay que esperar a que la mejora automática genere el esquema; el proceso queda listo de inmediato.
  - Spec y copia del skill sincronizadas con los nuevos ejemplos y errores.

## 2026-07-24

- **Corrección del nombre del campo en las respuestas de `doc_splitter`**: los cortes se leen bajo `item_value.split_documents` (con `has_multiple_documents` a la par), NO bajo `value.split_documents`. El schema `PublicVerificationItem` define `item_value` como el contenedor del payload por tipo de ítem (confirmado en `../business-verification/src/lib/verifications/getById.ts:234,873`). La guía, el ResponseExample y la nota de novedades quedaron corregidos.
- **Webhooks: `item_error` ampliado**: `verification_item.v2.completed`, `.internal_status_changed` y `.extraction_completed` ya no listan solo `password_protected_pdf` / `get_input_file_info_failed`. Ahora reflejan la lista real: comunes documentales + códigos específicos de `doc_splitter` y `doc_validation`, tratando el campo como `string` opaco. La doc apunta al schema `PublicVerificationItem.item_error` del OpenAPI como fuente única.
- **Ciclo de vida público de `doc_splitter` aclarado**: `split_success` / `split_failed` son estados **internos** (`internalStatus`), no públicos. La API expone solo `item_status: "pending" | "complete"`; el éxito o fallo se distingue por `item_error`. Regla para consumir cortes: `item_status === "complete"` **y** `item_error` es `null`. Un `add-items` con `file_source: "item"` apuntando a un `doc_splitter` fallado responde `409 source_item_not_ready`.
- **`item_error` de `doc_splitter` desglosado en la spec**: el OpenAPI ahora expone los 3 códigos granulares del backend (`pdf_slice_failed`, `pdf_slice_upload_failed`, `doc_splitter_request_failed`) en vez de agruparlos bajo uno solo. Sirven para elegir estrategia de retry: `pdf_slice_upload_failed` y `doc_splitter_request_failed` suelen resolverse reintentando; `pdf_slice_failed` (PDF corrupto o descarga fallida) requiere reenviar el archivo con un `file_url` nuevo.
- **Aclaración sobre `options.uploaded_file`**: no es una propiedad de creación en `add-items` (no aparece en `options.properties` del schema). Es un **flag booleano** (`true`) que solo se envía en `PUT /verification-items/{id}` como paso 3 del [flujo de carga directa](/guia-devs/crear-verificaciones/via-api/carga-directa), después de subir el archivo al `upload_url` presignado. La spec, la guía de `doc_splitter` y la nota de novedades quedaron corregidas para no listarlo como alternativa a `file_url` en creación.
- **Nuevo tipo de ítem `doc_splitter`**: divide un PDF con varios documentos y devuelve cortes (`split_documents`) con `support_id`, `page_start`, `page_end` y `support_metadata`. Se crea con `POST /verifications` o `PUT /verifications/{id}/add-items` (mismos endpoints que cualquier otro ítem). Impacto en integraciones:
  - **Referenciar un corte desde otro ítem**: nuevo `options.file_source: "item"` + `options.file_source_info: { item_id, support_id }` en `add-items`. `item_id` es el `id` del ítem `doc_splitter`; `support_id` es el `support_id` del corte. No envíes `bucket`/`key`/`support_url`: Trébol resuelve el sub-PDF internamente.
  - **Opciones**: `allowed_item_types` (array de tipos built-in y `cit_*`) o `client_item_type` (atajo para uno solo). Si omites ambos, se usa el catálogo base completo.
  - **`item_error` posibles al fallar**: `password_protected_pdf`, `unsupported_file_type`, `unknown_custom_item_type`, `misconfigured_custom_item_type`, `no_splits_returned`, `pdf_slice_failed`, `pdf_slice_upload_failed`, `doc_splitter_request_failed`.
  - **Solo acepta PDF** como archivo de entrada.
  - Copia del OpenAPI sincronizada: `add-items` ahora lista `doc_splitter` en el enum de `type` y documenta las opciones `file_source` / `file_source_info`.
## 2026-07-30

- **Dominio personalizado de onboarding**: la cuenta puede configurar su propio dominio para las ligas de onboarding desde Personalización (DNS + verificación). Con el dominio verificado, las ligas de inicio quedan `https://<dominio>/<id_slug>` y `onboarding_url` cambia de host conservando su formato. El widget embebido sigue usando el dominio por defecto. Actualizados `flows/widget.md` y la referencia openapi.

## 2026-07-16

- **Campo `classification_status` renombrado a `status` en tipos de ítem personalizados** (`/v2/custom-item-types`): el backend volvió al nombre original `status`. La spec, la guía y el reference del skill quedaron alineados. Impacto en integraciones:
  - Respuestas de `POST`, `GET`, `PATCH` y `LIST` de `/v2/custom-item-types` exponen `status` en lugar de `classification_status`.
  - `PATCH /v2/custom-item-types/{id}` acepta `status` (en lugar de `classification_status`) para archivar/reactivar un tipo (`"active"` | `"archived"`).
  - Si tu código consumía o enviaba `classification_status`, actualízalo a `status`.

## 2026-07-08

- **CRUD de tipos de ítem personalizados actualizado** (`/v2/custom-item-types`): la spec y la guía se alinearon con el backend. Cambios que afectan la integración:
  - **Campos renombrados**: `prompt_id` → `process_reference` en los procesos; el campo de estado del tipo `status` → `classification_status` (en respuestas y en el PATCH del tipo).
  - **`name` debe empezar con el prefijo `cit_`** y no puede contener espacios (usa `_`/`-`). Al crear un tipo ya **no** se envía `process_reference`: el de clasificación se deriva como `<name>_classification`.
  - **Nuevo endpoint `DELETE /v2/custom-item-types/{id}`**: elimina el tipo de forma permanente e irreversible. Para pausarlo (reversible) se sigue usando PATCH `classification_status: "archived"`.
  - **Límites de procesos**: 1 de clasificación, hasta 5 de extracción y hasta 20 de validación por tipo (409 al exceder).
  - **PATCH de proceso** ahora acepta `json_schema` (solo extracción). Eliminar el proceso de clasificación devuelve 409.
  - `friendly_name`: entre 2 y 255 caracteres.
## 2026-07-07

- **Nuevo webhook `verification.v2.document_status_updated`**: se dispara en cada transición del estado documental (`documents_status`) de una verificación, con `previous_documents_status` y `updated_at` en el payload. Permite detectar cuándo el prospecto completa su expediente (`full_upload`) y calcular tiempos de respuesta sin polling. A diferencia de los demás eventos v2, no incluye `account_name`.
- **Enum de `documents_status` corregido en el OpenAPI**: se agregó el valor `pending_external` (documentos completos con pasos externos pendientes, como formularios o UBOs), que faltaba en el spec.
- **Copia del OpenAPI sincronizada**: `reference/openapi.yaml` vuelve a coincidir con el spec canónico (incluye también los parámetros `with_citations` de coordenadas de citas).

## 2026-06-17

- **Pipeline de configuración de plantillas de dictamen**: nuevo sub-pipeline `dictamen-template-pipeline/` integrado dentro del skill de Trébol. Permite configurar plantillas Word (.docx) y PDF de clientes insertando las variables de Trébol en los lugares correctos, para que el endpoint de exportación (`GET`/`POST /v2/verifications/{id}/export/{doc-template-id}`) las autollene. Incluye 6 stages, panel de revisión con 3 personas, helpers Word/PDF y catálogo completo de variables.
- **Endpoint de exportación documentado**: contrato completo del GET y del POST con `key_people` para apoderados; aclarado que la respuesta es `{ download_url }` (no el documento directamente).
- **Catálogo de variables ampliado**: familia `shareholder_person_0_*` (accionista persona física) documentada con campos confirmados contra payload real.
- **Consultas públicas externas**: el OpenAPI ahora documenta la sección `external-lookups` en `GET /v2/verifications/{id}/{entity}` y `GET /v2/companies/{tag}/{section}` (evidencia de auditoría de las consultas a SAT, RENAPO, INE y SIGER: dependencia, sujeto, fecha, resultado y artefactos). Se agregaron los schemas `V2ExternalLookup`, `V2ExternalLookupEvidence`, `V2ExternalLookupsData` y `V2PublicResponseExternalLookups`.
- **Reporte PDF de auditoría**: `GET /verifications/{id}` ahora puede incluir `lookups_report` (`url` firmada + `generated_at`) para descargar el reporte PDF estandarizado de las consultas externas.

## 2026-05-13

- **Cobertura expandida**: agregados stubs para los otros casos de uso de Trébol — `flows/kyb-colombia.md`, `flows/kyb-eeuu.md`, `flows/hipotecas.md` y `flows/nomina.md`. Cada stub incluye items disponibles, ejemplo de payload, reglas de oro del caso y links a la doc canónica para profundizar. Antes el skill solo tenía walk-through detallado de KYB México; ahora cubre toda la matriz de casos de uso documentados.

## 2026-05-12

- **Migración a skills.sh**: el skill ahora se instala con `npx skills add gotrebol/skills` y se actualiza con `npx skills update`. Soporta múltiples editores con IA (Claude Code, Cursor, Codex, GitHub Copilot, Windsurf y otros). Antes solo funcionaba como plugin de Claude Code.
- **Regla de auto-frescura**: si pasaron más de 30 días desde la última actualización del skill, el asistente le recuerda al dev correr `npx skills update` al final de sus respuestas sobre Trébol.
- **CHANGELOG público**: este archivo. Permite al asistente responder preguntas sobre qué cambió en versiones recientes.

## Versiones anteriores

Para cambios previos a 2026-05-12, ver el historial de commits del repo público:

https://github.com/gotrebol/skills/commits/main/skills/trebol
