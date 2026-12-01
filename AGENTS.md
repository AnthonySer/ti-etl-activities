# Instrucciones para agentes

## Proyecto y mapa rápido

Sistema Integral de Tickets TI INKACROPS: aplicación de escritorio Tkinter y flujo ETL Python para procesar Excel, validar asignaciones usuario-área, consultar SQL Server en modo de solo lectura, mantener revisiones y maestro histórico, y producir reportes Excel/Word (incluido Anexo 5). `main.py` es la entrada: sin argumentos abre la interfaz; con archivo ejecuta procesamiento por consola.

- `interfaz.py`, `panel_principal.py`, `ventana_validacion.py`: interfaz y flujos de validación.
- `core/`: esquema oficial de 11 columnas, ETL, procesamiento, revisiones, asignaciones, consolidación, reimportación y reportes.
- `database/` y `config/`: acceso/repositorio SQL, resolución y configuración.
- `data/`, `input/`, `output/`, `plantillas/`, `reportes/`, `logs/`: datos operativos y artefactos; tratarlos como potencialmente reales.
- `tests/`: pruebas `unittest`. `docs/`: manuales y documentación técnica.
- Para orientación detallada, consulta selectivamente `README.md`, los documentos pertinentes de `docs/` y `graphify-out/GRAPH_REPORT.md`.

## Navegación y análisis

- En tareas que crucen módulos, investiguen arquitectura, dependencias o impacto, usa Graphify como mapa: consulta las secciones relevantes de `graphify-out/GRAPH_REPORT.md` y búsquedas selectivas en `graphify-out/graph.json` o la skill/herramienta Graphify disponible.
- Sigue las relaciones hasta los archivos y símbolos pertinentes; lee solo el código necesario y confirma en fuente las relaciones importantes. Distingue hechos del grafo de inferencias.
- No leas el JSON completo, no repitas exploraciones ya realizadas y no uses el grafo para cambios simples o ubicaciones conocidas.
- Comprueba razonablemente su vigencia si hay señales de desactualización. Si falta o está obsoleto, usa búsquedas selectivas convencionales. No regeneres el grafo por defecto ni instales/actualices Graphify sin autorización.
- Si un cambio altera arquitectura o dependencias reflejadas, informa que el grafo puede requerir actualización; no lo regeneres salvo petición expresa.

## Implementación y protección de datos

- Ajusta el análisis al alcance: cambio simple, localización y verificación proporcional; cambio entre módulos, identifica impacto y dependencias antes de editar; cambio arquitectónico/ETL/datos, plantea etapas y riesgos.
- Reutiliza el diseño existente, mantén responsabilidades separadas y compatibilidad. Haz cambios pequeños; evita duplicación, dependencias nuevas y refactorizaciones ajenas al pedido.
- No corrijas problemas no relacionados, alteres cambios locales del usuario ni crees temporales/documentación sin necesidad. Si la petición es solo análisis o planificación, no modifiques código ni datos.
- Protege `data/`, `input/`, `output/`, `reportes/`, `plantillas/` y `logs/`: no alteres maestros, históricos, revisiones, entradas, reportes ni plantillas oficiales salvo que la tarea lo requiera explícitamente. No elimines registros para resolver validaciones; conserva vínculos usuario/empresa/área y nombres de origen.
- Usa datos ficticios o copias para pruebas. No escribas en SQL ni ejecutes operaciones SQL destructivas sin autorización explícita; las consultas del producto son de solo lectura. No expongas credenciales/conexiones ni transmitas datos corporativos a servicios externos sin autorización.
- Respeta el esquema del detalle Excel de exactamente 11 columnas y el comportamiento documentado de reimportación/consolidación (las filas ausentes no se eliminan; equivalencias de solicitantes requieren confirmación y no fusionan tickets automáticamente).

## Verificación y documentación

- Ejecuta primero pruebas existentes focalizadas; amplía según impacto. Usa la suite completa solo ante riesgo transversal. No repitas verificaciones sin cambios relevantes, no uses datos reales y no cambies pruebas para ocultar fallos.
- Separa fallos preexistentes de los introducidos y reporta solo verificaciones realmente ejecutadas. No afirmes validación pendiente.
- Consulta solo documentación relacionada. Actualízala si cambia instalación, configuración, arquitectura o comportamiento documentado; revisa antes de reemplazar contenido.

## Comunicación y prioridades

Al cerrar, resume resultado y causa raíz si aplica, archivos afectados, Graphify utilizado o no, pruebas y resultados, pendientes/riesgos y necesidad de actualizar el grafo. Sé breve y proporcional; no solicites confirmación innecesaria cuando la implementación esté autorizada.

Prioridades: seguridad e integridad de datos, correctitud y reglas de negocio, compatibilidad, mantenibilidad, rendimiento y, finalmente, ahorro de recursos. La eficiencia no justifica reducir calidad.
