# Diagramas de CuyiElite

Fuentes Mermaid editables de la arquitectura implementada del piloto. El
[tablero de Miro](https://miro.com/app/board/uXjVEICZgzA=/) conserva la composición
visual y permite navegar entre las figuras y exportarlas para la tesis.

**Corte del código:** `origin/dev` en `41f218cdb241369483ca90b88283dc35bf1c38f8`.
**Fecha de elaboración:** 29/11/2026. Las figuras describen ese corte; no atribuyen
implementación a los ajustes posteriores de las pruebas con el Centro Lope.

## Consultar y actualizar

1. Abrir la figura en Miro para explorarla o exportarla como imagen.
2. Consultar el archivo `.mmd` correspondiente para revisar su código Mermaid.
   También puede abrirse en un visor compatible con Mermaid 10.
3. Al modificar el proyecto, contrastar código, ADR y migraciones; actualizar
   juntos la fuente y la figura en Miro, registrando el nuevo corte de referencia.

Los `.mmd` son las fuentes versionadas; Miro es su presentación visual. Una
captura exportada no sustituye la fuente. No se requiere iniciar Docker ni el
backend para consultar estos archivos.

Las imágenes JPEG que ya existían en esta carpeta se conservan como material
histórico; no son exportaciones actualizadas de estas fuentes. En particular,
`Secuencia3LWW.jpeg` no describe la resolución por versiones implementada.

## Arquitectura, cliente y sincronización

| Figura | Fuente editable | Vista en Miro |
|---|---|---|
| 01. C4 nivel 1: contexto | [Mermaid](01-c4-contexto.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466209) |
| 02. C4 nivel 2: contenedores | [Mermaid](02-c4-contenedores.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466208) |
| 03. C4 nivel 3: componentes API | [Mermaid](03-c4-componentes-api.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466207) |
| 07. SQLite y operación offline | [Mermaid](07-sqlite-offline.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466506) |
| 08. Secuencia delta | [Mermaid](08-secuencia-sync-delta.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466508) |
| 09. Conflictos e idempotencia | [Mermaid](09-flujo-conflictos.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466509) |
| 14. Sesión, roles y continuidad offline | [Mermaid](14-secuencia-auth.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937500971) |
| 15. Despliegue del piloto local | [Mermaid](15-despliegue-local.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937500966) |

En C4 un contenedor es una unidad de ejecución o almacenamiento, no un sinónimo
de Docker. Ionic/React se entrega con Capacitor en Android y Electron en Windows.
La [entrada FastAPI](../../backend/app/main.py) enlaza controladores, servicios,
repositorios y DTO. RF, reglas y RAG son módulos del proceso Python; Ollama es
un servicio opcional.

**La sincronización implementada no es LWW.** Usa `base_version`, recibos por
`operation_id`, snapshots y resolución explícita de conflictos. El
[coordinador](../../client/src/data/work.sync.coordinator.ts) hace replay de
solicitudes preparadas, pull previo, push elegible y pull posterior. El viewer
omite el push y conserva los pendientes locales.

| Protocolo | Entidades y cursor |
|---|---|
| v1 | `galpon`, `poza`; cursor firmado propio |
| v2 | `cuyes`, `partos`, `pesajes`, `eventos`, `parto_crias`; cursor separado de v1 |
| v3 | Categorías y alertas de solo lectura; historial y contador derivados independientes |

V1 y v2 filtran el mismo historial central de dominio. Un push puede tener
resultados parciales: la unidad transaccional es una operación, no todo el lote.
El [servicio v2](../../backend/app/services/sync_v2.py) guarda negocio,
publicación y recibo en la misma conexión. La comunicación es HTTP/JSON con
Bearer JWT; asincronía offline no implica broker ni WebSocket.

El esquema local se contrasta con [dominio](../../client/src/data/work.schema.ts),
[outbox/inbox y contexto](../../client/src/data/work.sync.schema.ts) y
[derivados](../../client/src/data/work.derived.schema.ts). Las líneas de la vista
local son asociaciones; no todas son FK de SQLite. Los conflictos viven en la
outbox, sin tabla `sync_conflicts` separada.

La [sesión cliente](../../client/src/data/auth.session.ts) conserva el access en
memoria y el refresh en almacenamiento nativo seguro. Los valores por defecto
son access de 15 minutos, refresh de 30 días y vigencia de escritura offline de
7 días. La revocación central se comprueba online y no borra datos locales.

El despliegue mostrado es local: PostgreSQL en Docker y Uvicorn como proceso
del portátil. Principal y Ensayo mantienen bases/perfiles separados y usan el
puerto 8000 por turnos; ADB reverse enlaza el teléfono. Los accesos privados de
Escritorio no se incluyen ni se presentan como instaladores portables.

## Modelo de datos central

| Figura | Fuente editable | Vista en Miro |
|---|---|---|
| 04. Dominio productivo y evaluación | [Mermaid](04-der-dominio.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466364) |
| 05. Acceso, ámbitos y sincronización | [Mermaid](05-der-auth-sync.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466363) |
| 06. Procedencia ETL y corpus RAG | [Mermaid](06-der-importacion-rag.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466362) |

El DER representa el modelo efectivo después del
[bootstrap](../../db/ddl/central/) y las
[migraciones incrementales 0001–0009](../../db/migrations/central/), no solamente
el DDL histórico. Muestra claves, relaciones y atributos principales; no es un
diccionario exhaustivo de todas las columnas técnicas y timestamps repetidos.

- La identidad del animal es `id` UUID. `codigo_identificacion` no es único tras
  0001; repetir chapa no autoriza fusionar registros.
- Los siete modelos publicables llevan ámbito y versión. `mortalidad` existe en
  el esquema central, pero no se transporta por los protocolos v1/v2 actuales.
- `parto_crias.cuy_id` es único. El CHECK 0005 impide que un pesaje tenga
  `parto_id` y `evento_id` simultáneamente; permite ambos nulos.
- Las líneas del DER representan FK físicas. `record_id` de historiales,
  `entidad_id` de correspondencias, `causa_id` de alertas, IDs de auditoría y
  `device_id` de recibos son referencias lógicas donde el DDL no declara FK.
- El lote tiene clave global `(huella_archivo, parser_version, mapeo_version)`;
  el replay exige el mismo `lote_id` y ámbito. El ámbito nullable en el DDL de
  0009 no autoriza promover un manifiesto sin contexto válido.
- Categorías y alertas usan `sync_derived_changes` y un contador propio.
  `schema_migrations` registra checksums del runner. El catálogo operativo local
  del corpus no se dibuja como tabla creada por las migraciones versionadas.

## IA, evaluación y carga revisada

| Figura | Fuente editable | Vista en Miro |
|---|---|---|
| 10. Inferencia: reglas y RF | [Mermaid](10-inferencia-ml-rf.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466885) |
| 11. Evidencia, categoría oficial y alertas | [Mermaid](11-evaluacion-oficial-alertas.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466887) |
| 12. Arquitectura RAG | [Mermaid](12-arquitectura-rag.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937466886) |
| 13. ETL y promoción transaccional | [Mermaid](13-etl-promocion.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937500967) |
| 16. Entrenamiento y validación RF | [Mermaid](16-entrenamiento-validacion-rf.mmd) | [Abrir](https://miro.com/app/board/uXjVEICZgzA=/?moveToWidget=3458764691937644002) |

### Clasificación y evaluación

Las [reglas](../../ml/rules/criterios.py) determinan la clase. El RF es apoyo
separado; el [cargador](../../ml/model/artifact.py) comprueba SHA-256 antes de
deserializar. Sin modelo configurado, las reglas siguen disponibles. La consulta
informativa de [ML](../../backend/app/controllers/ml.py) no persiste categoría
ni genera alertas.

La [evaluación oficial](../../backend/app/services/evaluation.py) es una acción
autorizada con evidencia revisada y control de versiones. Dos abortos producen
resultado provisional, sin categoría oficial ni alerta nueva. El cuarto parto
es un fundamento confirmado independiente; sin fecha validada, causa y límite
de fecha no se inventan y la alerta permanece sin vencimiento. Una categoría
previa puede conservarse como histórica. Ninguna recomendación ejecuta descarte.

El [entrenamiento](../../ml/model/train.py) y la
[evaluación agrupada](../../ml/model/evaluate.py) ocurren fuera de la API. La
[metadata reconciliada](../../ml/models/metadata.json) registra 2.256 filas
leídas, 805 usadas y 275 grupos por código crudo de madre. Las etiquetas vienen
de reglas; sin identidad global reconciliada no se acredita deduplicación entre
archivos ni separación por animal. No se afirma validación experta independiente.

### RAG

El pipeline [extrae](../../rag/src/extract.py) y
[fragmenta](../../rag/src/chunk.py) el PDF autorizado, conserva página física y
genera embeddings E5 de 768 dimensiones. La
[recuperación](../../rag/src/retrieve.py) usa similitud coseno, umbral por defecto
`0.807566308073` y `top_k=5` por defecto. El
[embedder](../../rag/src/embed.py) se comparte por proceso y modelo.

La [generación](../../rag/src/generate.py) es extractiva con `LLM_PROVIDER=none`;
Ollama es opcional y tiene respaldo extractivo ante fallos. El contrato público
del asistente sigue siendo `{respuesta, fuentes}`. Una cita no acredita por sí
sola pertinencia; B8 y los límites documentados no se representan como resueltos.

### ETL

El flujo de [decisiones](../../tools/lope_import/decisions.py),
[manifiesto](../../tools/lope_import/manifest.py) y
[promoción](../../tools/lope_import/promote.py) admite solo correspondencias
aceptadas con identidad, revisor y evidencia. El dry-run revierte su transacción.
La promoción autorizada escribe negocio e invoca
[`publicar_cambios`](../../backend/app/services/publication.py) en la misma
conexión, sin un segundo publicador. Un fallo revierte dominio y metadatos.

La [matriz canónica](../verificaciones/matriz-carga-real-lope.md) sigue definiendo
los requisitos de carga real. Un flujo implementado o un ensayo sintético no
equivalen a aceptar correspondencias reales ni autorizar una promoción concreta.

## Alcance y comprobaciones

No se incluyen datos reales, cuentas, secretos, modelos, instaladores ni rutas
privadas del computador. Las relaciones se contrastaron con los scripts
versionados; los diagramas no autorizan una carga real ni representan un
despliegue de producción ya realizado.

Al revisar una modificación: comprobar sintaxis Mermaid, enlaces relativos,
coherencia con el código de referencia y renderizado. Que Miro acepte una
escritura no garantiza que su renderer no muestre errores de sintaxis.

Las secuencias 08 y 14 incluyen la corrección de puntos y coma en los mensajes:
Mermaid los interpreta como separadores de instrucciones. Sus fuentes usan
comas y ambas secuencias se observaron renderizadas después de la corrección.
