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

## Alcance y comprobaciones

No se incluyen datos reales, cuentas, secretos, modelos, instaladores ni rutas
privadas del computador. Las relaciones se contrastaron con los scripts
versionados; los diagramas no autorizan una carga real ni representan un
despliegue de producción ya realizado.

Al revisar una modificación: comprobar sintaxis Mermaid, enlaces relativos,
coherencia con el código de referencia y renderizado. Que Miro acepte una
escritura no garantiza que su renderer no muestre errores de sintaxis.
