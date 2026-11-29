## Encargo Codex: Verificar integridad y trazabilidad de la wiki

### Objetivo y alcance inmediato
Leer CLAUDE.md, wiki/index.md y wiki/log.md. Ejecutar el verificador existente y caracterizar enlaces, índices, fuentes y páginas huérfanas; corregir defectos comprobados sin inventar contenido. Mantener raw/ inmutable. Delimitar su uso frente al piloto PDF industrial mediante documento de responsabilidades, sin ingestión de documentos privados.

### Criterios específicos de aceptación
python scripts/check_wiki.py y diff --check satisfactorios; pruebas del verificador si se modifica. Índice coherente, afirmaciones trazables y actividad añadida al log sin reescribir historia. Repo público: únicamente ejemplos sintéticos o fuentes con derechos comprobados.

### Fuentes y límites de esta preparación
Inspección GitHub 29/11/2026: README cuando accesible, AGENTS.md cuando localizado, issues/PR relacionadas. No se ha ejecutado código ni revalidado CI en esta preparación. Codex debe inspeccionar código y fijar SHA antes de concluir.

## Protocolo de ejecución y reanudación — 29/11/2026
**Estado: PREPARADA PARA CODEX; no iniciada por la publicación de esta tarea.** Este bloque concreta el siguiente incremento; conserva el historial y los límites de la issue. No es autorización de fusión, despliegue ni ampliación de interfaces.

1. Leer AGENTS.md y las instrucciones aplicables, arquitectura, issue y PR relacionadas. Consultar GitHub actual: una descripción antigua no prevalece sobre el estado/commit comprobado. Inspeccionar árbol completo, rama, HEAD, remoto y cambios locales antes de editar.
2. Registrar línea base: SHA, versiones, comandos de prueba disponibles y resultados. Si una capacidad solo aparece en README, marcarla como declarada, no verificada.
3. Dividir el incremento en unidades pequeñas con entrada, salida, comprobación y fallo definido. Continuar autónomamente dentro del alcance al lanzar la tarea; no solicitar aprobación para lecturas, pruebas locales o correcciones reversibles incluidas.
4. Reutilizar la rama de una PR abierta para el mismo cambio; en otro caso crear una rama dedicada. Una PR por incremento coherente. Si hay cambios ajenos/conflictos, no sobrescribirlos: conservarlos y registrar el bloqueo.
5. Para un defecto funcional, demostrar primero el fallo con un caso que compruebe comportamiento, corregir y repetir la prueba; después ejecutar regresión aplicable. No modificar oráculos ni criterios para obtener verde.
6. Actualizar documentación del cambio y registro de evidencias: fecha, SHA, comando, entorno, código de salida, resultados, limitaciones y enlace CI. Separar pruebas históricas, ejecutadas ahora y no ejecutadas.
7. Revisar diff final (BLOCKER / SHOULD FIX / OPTIONAL), compatibilidad, alcance y secretos. Ejecutar git diff --check. Entregar PR revisable; si falta una aceptación, mantener borrador y explicar el bloqueo.
8. Dejar punto de reanudación en documentación existente o, si no existe, docs/codex/RESUME.md: unidad completada, siguiente unidad, rama/SHA, issue/PR, comando siguiente y dependencia exacta. No cerrar la issue ni marcar criterios sin evidencia.

### Límites comunes
No push directo a main, merge/auto-merge, force-push, releases, archivo/borrado de repositorios, cambios de permisos o infraestructura, conexiones a PLC real, migraciones de datos reales ni llamadas de pago. No alterar contratos públicos compartidos sin decisión específica. No confundir validación de datos o CI con aceptación de ingeniería. Si una parte queda bloqueada por decisión, Excel, documento, licencia o entorno, completar lo independiente y entregar el pedido mínimo concreto.

### Entrega final de Codex
Resumen de resultado; archivos cambiados; pruebas con resultado real; enlace PR y SHA; criterios satisfechos/pendientes; riesgos; reversión de los commits propios; siguiente paso. Ejecutante previsto: Codex al lanzar el encargo (no asignación de sesión acreditada). Aprobador final: propietario; revisión técnica especializada pendiente cuando corresponda.
