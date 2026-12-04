# Inkling V8 — enmienda operacional / operational amendment

## Español

Esta enmienda prepara la continuación de la cohorte congelada de Inkling-2-Mini. No modifica TALON, los comparadores, las preguntas ni las semillas. Cambia únicamente la política de presupuesto de las futuras ejecuciones y conserva la historia de los segmentos anteriores.

### Identidad científica

- Modelo: `thinkingmachines/Inkling-2-Mini`, revisión `7a67ae2314b44ef05c87fd1d4d311c58aaeb18f6`.
- Pesos: `Inkling-2-Mini-UD-Q3_K_XL.gguf`, revisión `8078d149286eec7193795413b9e0643da6d11fa1`; SHA-256 `e2d03e8c92ac21cff0e3309b95f40dfd27d1825184f0d2bc09db249797273639`. Esta cuantización GGUF mixta no es bitsandbytes FP4 ni NF4.
- Backend: `b12649-mix-c7059d6`, commit `189f431bf58f433d376d718c7788b1bf4467fa72`.
- Semillas, en orden: **64, 12, 24, 48, 96**.
- Contexto operacional: **32.768 tokens**. No se introduce un máximo experimental de tokens por respuesta. El agotamiento del contexto se conserva como censura, no como respuesta incorrecta.
- Perfiles activos: baseline T=1, TALON Mass Right, Top-Nσ, eta sampling y Mirostat original. TALON mantiene T=0,85, top-k=0 y top-p=1; los comparadores conservan sus recetas congeladas.
- Min-K, p-less, Top-H y min-p permanecen retirados prospectivamente **solo para Inkling**; sus resultados anteriores no se eliminan. Top-Nσ continúa activo: estadística y econometría no constituyen todavía reincidencia temática suficientemente independiente para su retirada en esta campaña.
- `reasoning_effort=none` y el prefijo de respuesta directa no garantizan la ausencia de razonamiento verbalizado por este modelo.

### Presupuesto, continuidad y custodia

La autorización del investigador retira los límites propios de horas y unidades para las futuras partes. No elimina los límites físicos o los del proveedor. Tampoco modifica retroactivamente la configuración de una ejecución ya activa.

Las tres fuentes de continuación fueron preparadas y verificadas íntegramente en custodia privada: **959 + 1.050 + 1.050 = 3.059 celdas pendientes**. La parte A conserva 90 respuestas evaluadas y una censura por contexto de su segmento anterior. No se repiten celdas cerradas. Una respuesta interrumpida por recursos se reinicia desde su semilla original; no se afirma continuación exacta a mitad de tokens.

Se verificó la identidad del AST de construcción de operadores y del bucle de generación antes y después de retirar los controles presupuestarios. Se preservan los índices originales de las preguntas y la rotación original de nueve brazos, omitiendo los perfiles retirados, sin reindexar la rotación a cinco.

Los checkpoints guardan respuestas y eventos; el ZIP terminal se verifica por lectura remota completa antes del ACK de custodia y la liberación de GPU. La gracia de custodia posterior al final científico es de 900 segundos; **no es un límite de generación**. Los tiempos se mantienen separados por hardware: A100, L4 y dos T4 no se agrupan como un mismo despliegue.

**Estado al registrar esta enmienda:** fuentes verificadas y preparadas; lanzamiento de las tres partes aún bloqueado por el control automático de ejecución que mantiene el presupuesto anterior. La ejecución Kaggle v1 existente continúa con dos T4 y no fue relanzada. Preparación y autorización del investigador no equivalen a ejecución remota efectiva.

### Checkpoint científico parcial ya obtenido

Cinco preguntas MMLU `test:2` completas, con cinco semillas y cinco perfiles:

| Pregunta | Baseline | TALON | Top-Nσ | Eta | Mirostat |
|---|---:|---:|---:|---:|---:|
| high_school_psychology | 5 | 5 | 5 | 5 | 5 |
| human_aging | 2 | 0 | 1 | 2 | 2 |
| human_sexuality | 5 | 4 | 5 | 5 | 5 |
| machine_learning | 0 | 0 | 0 | 0 | 0 |
| management | 5 | 5 | 5 | 5 | 5 |

Son aciertos finales por pregunta sobre cinco semillas en dos T4. No hay rescates exclusivos de TALON en este bloque. Se conservan sus déficits locales; no se extrapola superioridad o inferioridad universal ni se recalibra a partir de estos resultados. Este bloque no sustituye otras jurisdicciones, incluida la recuperación exclusiva de marketing observada en otro segmento.

## English

This amendment prepares continuation of the frozen Inkling-2-Mini cohort. It does not change the operators, questions or seeds. It prospectively removes investigator-imposed wall-clock and compute-unit ceilings while retaining provider limits, finite-context censoring, frequent checkpoints and mandatory GPU release.

Scientific identity is shared with the Spanish section: pinned model, GGUF weights, backend, seeds **64/12/24/48/96**, 32,768-token operational context and five active profiles. TALON remains T=0.85, top-k=0 and top-p=1. The four withdrawn profiles remain prospectively ineligible only for Inkling; their adverse evidence is preserved. Top-Nσ remains eligible following the investigator's thematic-independence clarification.

The three verified continuation packages cover **3,059 pending cells**: 959 in A and 1,050 each in B and C. A retains 90 scored rows plus one context censor from its previous segment. Closed cells are not repeated. Resource-interrupted trajectories restart from their original seed; exact mid-token continuation is not claimed.

Operator-construction and answer-generation-loop ASTs were checked unchanged. Original question indices and the original nine-profile rotation are retained, skipping ineligible profiles. The 900-second post-science custody grace is not a generation cutoff. Full terminal archives require complete remote readback before custody acknowledgement. A100, L4 and dual-T4 timings remain separate.

At registration, these are **verified prepared sources, not three running Colab jobs**: execution review still retained the earlier budget ceiling. The existing dual-T4 Kaggle job remained running and was not restarted. The table above reports a completed five-question local checkpoint, not a full-campaign conclusion. It contains no TALON-exclusive rescues and preserves local adverse outcomes without retuning or universal claims.

Private operational source, credentials and account-control details are intentionally not published in this public repository.
