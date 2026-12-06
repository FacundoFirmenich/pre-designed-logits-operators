# TALON: informe científico final de Inkling y comparación por jurisdicciones

# TALON: final Inkling scientific report and jurisdiction-level model comparison

Fecha / Date: 2026-12-06. Evidencia cerrada; análisis descriptivo de respuestas ya ejecutadas. / Closed evidence; descriptive analysis of existing responses.

## 1. Resultado sustantivo / Substantive result

El proyecto queda mejor posicionado: la evidencia nativa de Inkling está completamente conciliada, sin celdas activas pendientes, y permite cerrar la comparación de cinco modelos. En el corpus admitido de 218 preguntas, las 35 comparaciones emparejadas de TALON con perfiles principales completados muestran rescates en ambas direcciones. El hallazgo central es local y verificable: TALON responde correctamente en casos donde falla cada comparador, y cada comparador conserva también casos que TALON no resuelve. No se necesita un router para constatar esa complementariedad.

The project is better positioned: native Inkling evidence is fully reconciled, with no pending active cells, completing the five-model comparison. Across the accepted 218-question corpus, all 35 paired comparisons between TALON and completed principal profiles show rescues in both directions. The central result is local and checkable: TALON answers cases missed by each comparator, while each comparator also retains cases TALON misses. No router is needed to observe this complementarity.

Inkling aporta además un resultado cuantitativo favorable dentro de sus cuatro perfiles activos. TALON obtiene 897 aciertos en 1086 respuestas puntuadas, con 4 censuras. Baseline obtiene 873/1089, eta 887/1089 y Mirostat 874/1089, cada uno con 1 censura. En los 1085 pares puntuados comunes, TALON rescata 52 casos frente a 27 del baseline, 40 frente a 29 de eta y 52 frente a 28 de Mirostat. Estos son conteos de celdas pregunta-semilla, no cantidades de preguntas independientes.

Inkling additionally yields favorable counts within its four active profiles. TALON scores 897/1086 with 4 resource censors, versus baseline 873/1089, eta 887/1089 and Mirostat 874/1089, each with 1 censor. Among 1085 commonly scored item-seed pairs, TALON rescues 52 versus 27 for baseline, 40 versus 29 for eta and 52 versus 28 for Mirostat. These are item-seed cells, not independent questions.

La imagen intermodelo es heterogénea, informativa y no debe reducirse a una media conjunta. En Qwen, Phi y Granite hay comparadores con más aciertos que TALON, pero siempre con rescates de TALON fuera de los suyos. En Gemma E4B, Top-H conserva 661 aciertos frente a 658 de TALON; la diferencia emparejada es 16 rescates de TALON y 19 de Top-H. Esta cercanía no equivale a demostrar que ambos métodos son intercambiables.

Cross-model behavior is heterogeneous and informative, not appropriately reduced to one pooled mean. Qwen, Phi and Granite include higher-count comparators, but TALON still contributes rescues outside theirs. On Gemma E4B, Top-H retains 661 correct answers versus 658 for TALON, with 16 TALON-only and 19 Top-H-only rescues. Close totals do not establish interchangeability.

## 2. Universo y regla de puntuación / Corpus and scoring contract

El panel original contiene 238 preguntas: 228 de MMLU —cuatro por cada una de 57 materias— y 10 de GSM8K. Las semillas fijas son 64, 12, 24, 48, 96. No es una evaluación completa oficial de ninguno de los dos benchmarks. Se conserva el prompt, pregunta original, clave oficial y huella de cada ítem en el anexo privado.

The original panel comprises 238 questions: 228 MMLU questions —four per each of 57 subjects— and 10 GSM8K questions. Fixed seeds: 64, 12, 24, 48, 96. This is not a full official evaluation of either benchmark. Exact prompts, original questions, official golds and item hashes are retained in the private appendix.

La revisión de elegibilidad del autor excluye 20 ítems: 19 del bloque temático posterior y human_aging:test:2 retirado anteriormente. Quedan 218 preguntas, 208 MMLU y 10 GSM8K; 1090 celdas por perfil completo. Las exclusiones se aplican simétricamente a todos los modelos, perfiles y semillas. Se muestran también el panel original 238 y los 20 excluidos; no se reescriben los resultados. Estas exclusiones fueron decididas durante la campaña, no deben presentarse como una selección preregistrada antes de observar toda la evidencia. La cronología del prediseño de TALON es distinta de la de la selección de ítems.

The author eligibility revision excludes 20 items: 19 from the later topical block plus the previously retired human_aging:test:2. The accepted corpus is 218 questions, 208 MMLU and 10 GSM8K, or 1090 cells per complete profile. Exclusions apply symmetrically across models, profiles and seeds. Original 238 and excluded 20 results are also reported without rewriting history. These exclusions were decided during the campaign, not preregistered before all evidence was observed. TALON predesign and item-selection chronology are distinct.

Solo se usa el criterio primario nativo congelado. No se incorpora puntuación flexible ni se convierte un prefijo prometedor, error de infraestructura, censura o caso no ejecutado en acierto o derrota. C significa censura por recursos/contexto sin cierre puntuable. Las siete censuras del panel activo Inkling se conservan explícitamente. No hay respuestas sintéticas ni inferencia nueva en esta consolidación.

Only the frozen native primary scoring field is used. Flexible scoring, promising prefixes, infrastructure errors, censors and unexecuted slots are not promoted to correct answers or counted as losses. C denotes a resource/context censor without a scorable completion. The seven active-panel Inkling censors are retained explicitly. This consolidation contains no synthetic answers or new inference.

En cuatro modelos hay 9 perfiles completos: 42840 respuestas originales. Inkling tiene 4760 celdas activas cerradas: 4753 puntuadas y 7 censuradas. Tras excluir 20 preguntas, los cinco paneles principales suman 43600 celdas cerradas: 43593 puntuadas y 7 censuradas. La historia de Inkling incluye además los resultados parciales de los cinco perfiles retirados; se mantienen en una jurisdicción separada.

Four models have 9 complete profiles: 42840 original responses. Inkling has 4760 closed active cells: 4753 scored and 7 censored. After excluding 20 questions, the five principal panels contain 43600 closed cells: 43593 scored and 7 censored. Inkling history additionally preserves partial results from five retired profiles in a separate jurisdiction.

## 3. Ficha técnica / Technical card

| Modelo / Model | ID exacto / Exact ID | B de parámetros / Parameter B | Pesos y cómputo / Weights and compute | Hardware nativo / Native hardware | Modo y arquitectura / Mode and architecture |
| --- | --- | --- | --- | --- | --- |
| Qwen | Qwen/Qwen3.5-4B | 4.0 | FP4 double-quant; FP16 compute | 2 x Tesla T4, Kaggle | Thinking off; text; 24 linear-attention +8 full-attention layers |
| Phi | microsoft/Phi-4-mini-instruct | 3.8 | FP4 double-quant; FP16 compute | 2 x Tesla T4, Kaggle | Native text instruct; Transformers Phi3ForCausalLM |
| Granite | ibm-granite/granite-4.0-micro | 3.40283648 | FP4 double-quant; FP16 compute | 2 x Tesla T4, Kaggle | 40 attention layers; shared Hybrid class does not make this the H model |
| Gemma E4B | google/gemma-4-E4B-it | 7.99615649 total; 4.5 effective native field | FP4 double-quant; FP16 compute | 1 x Tesla T4, Colab | Thinking off; text inputs; native softcap retained |
| Inkling | thinkingmachines/Inkling-2-Mini | 26.4 total;3.4 unique active;3 loops | GGUF UD-Q3_K_XL mixed; llama.cpp b12649-mix-c7059d6 | Historical L4/A100/Kaggle strata | reasoning_effort=none; operational context32768; native context1048576 |


| Modelo / Model | Revisión fija / Pinned revision |
| --- | --- |
| Qwen | 851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a |
| Phi | cfbefacb99257ffa30c83adab238a50856ac3083 |
| Granite | 56111ae135df9c53a78c99028e7bc24035a9e979 |
| Gemma E4B | 4ecc2ba63bcac23ba4a767fc87025b1450f84c9c |
| Inkling | 7a67ae2314b44ef05c87fd1d4d311c58aaeb18f6 |


La clase GraniteMoeHybridForCausalLM no basta para atribuir arquitectura Mamba al Granite sin H: el config fijado contiene 40 capas attention. El GraniteH histórico sí contiene 36 capas mamba y 4 attention. Qwen3.5 combina 24 capas linear_attention y8 full_attention en su config fijado. Las cifras de Inkling distinguen parámetros totales de activos únicos; 3 bucles no significan 3.4 B totales.

The GraniteMoeHybridForCausalLM class alone does not establish a Mamba architecture for non-H Granite: the pinned config has 40 attention layers. Historical GraniteH has 36 mamba and 4 attention layers. Qwen3.5 has24 linear_attention and8 full_attention layers. Inkling total parameters, unique active parameters and three internal loops are distinct quantities.

Las precisiones no son una variable controlada única entre todas las familias: Inkling usa un formato GGUF mixto diferente del FP4 bitsandbytes de los otros cuatro. El transporte observado es de la receta fija a esas combinaciones efectivamente ejecutadas; no identifica causalmente la influencia exclusiva de arquitectura, tamaño, cuantización o backend. Los tiempos se separan por hardware/protocolo y no se extrapolan a coste ni eficiencia universal.

Precision is not one controlled variable across all families: Inkling mixed GGUF differs from the other four models bitsandbytes FP4. Observed transport concerns the fixed recipe on the actual executed configurations; it does not causally isolate architecture, size, quantization or backend effects. Timings remain hardware/protocol-specific and are not extrapolated to universal efficiency or cost.

## 4. Recetas congeladas / Frozen recipes

| Perfil / Profile | T externa / External T | Filtros externos / External filters | Configuración relevante / Relevant configuration |
| --- | --- | --- | --- |
| Baseline T1 | 1.00 | K0 / P1 | Identidad / identity |
| TALON Mass Right | 0.85 | K0 / P1 | strength=.7; mass=.92; head=.12; right; tanh; median/MAD; outer top1 guard |
| Top-H | 1.00 | K0 / P1 externos | alpha=.4; native top_n=100; historical HF5.16.1 implementation |
| Min-K | 1.00 | K0 / P1 externos | tau=3; raw logits; authors README reproduction command |
| min-p | 1.00 | K0 / P1 externos | min_p=.10; min_tokens_to_keep=1 |
| p-less | 1.00 | K0 / P1 externos | p_less_decode original; threshold=sum(p_i**2); no norm/affine |
| Top-Nsigma | 1.00 | K0 / P1 externos | n=1; std correction=1 |
| Eta | 1.00 | K0 / P1 externos | epsilon=.0006; min(epsilon,sqrt(epsilon)*exp(-H)) |
| Mirostat original | 1.00 | K fijo externo desactivado / fixed external K disabled | tau=3 bits; lr=1; mu0=6; 100 rank pairs; feedback of sampled token; per-prompt reset |


K0 desactiva el filtro externo top-k; P1 desactiva el recorte externo top-p. No significan una constante adicional de TALON. El top_n=100 nativo de Top-H y el k dinámico de Mirostat pertenecen a esos métodos, no son un K50 externo heredado. Ninguna temperatura 0.85 se impone a los rivales. No hay QAS, Z_xplr, router, DoLa ni Mirostat2 en este panel principal.

K0 disables external top-k; P1 disables external top-p truncation. These are not new TALON constants. Native Top-H top_n=100 and Mirostat adaptive k belong to those methods, not an inherited external K50. Rival recipes do not inherit TALON T0.85. QAS, Z_xplr, the router, DoLa and Mirostat2 are absent from this principal panel.

El núcleo TALON conserva preserve_top1=false en su configuración sellada; la preservación top-1 del contrato ejecutado procede de la proyección externa AfterWarper. No se atribuye esa guarda al campo interno ni se sustituye la fórmula del núcleo. El diseño es training-free, prediseñado, white-box y de intervención pre-softmax; el transporte de la receta no recalibra sus coeficientes. Ello no convierte estas propiedades en exclusivas frente a toda la literatura.

The sealed TALON core retains preserve_top1=false; the executed contract top-1 preservation comes from the outer AfterWarper projection. That guard is not misattributed to the internal field, and the core formula is not replaced. The design is training-free, predesigned, white-box and pre-softmax; recipe transport does not retune its coefficients. These properties are not thereby established as unique across all literature.

El comparador Top-H conserva la identidad de implementación histórica HF 5.16.1 del canon; no se lo relabela como equivalencia bit a bit con el código bruto de sus autores. Las recetas proceden de las autoridades fijadas en el canon, no de un supuesto default universal: eta 0.0006 es una receta publicada concreta, y Min-K τ=3/T1 procede del comando de reproducción documentado. Los ports y backends concretos siguen identificados.

Top-H retains the historical HF 5.16.1 implementation identity in the canon; it is not silently relabeled as bitwise-equivalent raw author code. Recipes follow pinned authority rather than an invented universal default: eta 0.0006 is one particular published recipe, while Min-K τ=3/T1 comes from the documented reproduction command. Concrete ports and backends remain identified.

Esta es una comparación de configuraciones completas fijadas —TALON T0.85 y baseline T1—, no una ablación causal que aísle el operador de su temperatura externa. Mantener el contrato evita recalibración retrospectiva; no demuestra que esa receta sea óptima para cada modelo.

This compares frozen complete configurations —TALON T0.85 versus baseline T1—, not a causal ablation separating the operator from external temperature. Preserving the contract prevents retrospective retuning; it does not prove per-model optimality.

Canon: TALON_AUTHOR_RECIPES_CANON_V3_20261125. SHA-256:b061ace9598217014e5bf8b8fd85b67be4d4434531381dd00b8349578bc7d58d. Acción TALON / TALON action SHA-256:774121dd2b716029a2ded0d949c25c335a43dfd3dd0fcc13332e77ee7f3bb240.

## 5. Tabla general admitida / Accepted-corpus score table

Formato: aciertos/respuestas puntuadas; C=censuras adicionales dentro de 1090 celdas. Los denominadores de Inkling difieren por censura y no se ocultan. / Format: correct/scored responses; C=additional censors within 1090 cells. Inkling denominators differ because of censoring.

| Perfil / Profile | Qwen | Phi | Granite | Gemma E4B | Inkling |
| --- | --- | --- | --- | --- | --- |
| Baseline T1 | 644/1090 | 654/1090 | 654/1090 | 650/1090 | 873/1089 ; C=1 |
| TALON Mass Right | 705/1090 | 703/1090 | 671/1090 | 658/1090 | 897/1086 ; C=4 |
| Top-H | 750/1090 | 724/1090 | 723/1090 | 661/1090 | Retirado / retired |
| Min-K tau3 | 731/1090 | 704/1090 | 703/1090 | 649/1090 | Retirado / retired |
| min-p 0.10 | 700/1090 | 696/1090 | 682/1090 | 652/1090 | Retirado / retired |
| p-less | 749/1090 | 730/1090 | 728/1090 | 653/1090 | Retirado / retired |
| Top-Nsigma | 712/1090 | 667/1090 | 662/1090 | 648/1090 | Retirado / retired |
| Eta | 646/1090 | 654/1090 | 655/1090 | 647/1090 | 887/1089 ; C=1 |
| Mirostat original | 644/1090 | 655/1090 | 655/1090 | 649/1090 | 874/1089 ; C=1 |


## 6. Comparación emparejada local / Paired local comparison

Unidad principal: misma pregunta y misma semilla, con ambas respuestas puntuadas. V = TALON acierta y rival falla; D = el caso inverso; E = ambos aciertan o ambos fallan. V y D son los rescates exclusivos de cada lado. La última columna compara los conteos de aciertos sobre 5 semillas por pregunta, solo cuando las 5 parejas son puntuables. Un empate por pregunta no elimina diferencias entre semillas.

Primary unit: same question and same seed, both scored. V = TALON correct/rival wrong; D=the reverse; E=both correct or both wrong. V and D are each side exclusive rescues. The final column compares five-seed correct counts per question, using only questions with all five commonly scored pairs. A question-level tie does not remove within-question seed differences.

### Qwen

| Rival | N pares / pairs | V TALON | E | D TALON | Ambos bien / Both correct | Ambos mal / Both incorrect | V/E/D por pregunta / By question |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1090 | 86 | 979 | 25 | 619 | 360 | 60/138/20 ; n=218 |
| Top-H | 1090 | 38 | 969 | 83 | 667 | 302 | 30/132/56 ; n=218 |
| Min-K tau3 | 1090 | 28 | 1008 | 54 | 677 | 331 | 21/153/44 ; n=218 |
| min-p 0.10 | 1090 | 46 | 1003 | 41 | 659 | 344 | 35/150/33 ; n=218 |
| p-less | 1090 | 32 | 982 | 76 | 673 | 309 | 26/138/54 ; n=218 |
| Top-Nsigma | 1090 | 32 | 1019 | 39 | 673 | 346 | 21/167/30 ; n=218 |
| Eta | 1090 | 85 | 979 | 26 | 620 | 359 | 60/138/20 ; n=218 |
| Mirostat original | 1090 | 86 | 979 | 25 | 619 | 360 | 60/138/20 ; n=218 |


### Phi

| Rival | N pares / pairs | V TALON | E | D TALON | Ambos bien / Both correct | Ambos mal / Both incorrect | V/E/D por pregunta / By question |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1090 | 75 | 989 | 26 | 628 | 361 | 49/149/20 ; n=218 |
| Top-H | 1090 | 49 | 971 | 70 | 654 | 317 | 34/134/50 ; n=218 |
| Min-K tau3 | 1090 | 43 | 1003 | 44 | 660 | 343 | 29/152/37 ; n=218 |
| min-p 0.10 | 1090 | 42 | 1013 | 35 | 661 | 352 | 26/166/26 ; n=218 |
| p-less | 1090 | 38 | 987 | 65 | 665 | 322 | 29/139/50 ; n=218 |
| Top-Nsigma | 1090 | 64 | 998 | 28 | 639 | 359 | 43/153/22 ; n=218 |
| Eta | 1090 | 75 | 989 | 26 | 628 | 361 | 49/149/20 ; n=218 |
| Mirostat original | 1090 | 74 | 990 | 26 | 629 | 361 | 48/150/20 ; n=218 |


### Granite

| Rival | N pares / pairs | V TALON | E | D TALON | Ambos bien / Both correct | Ambos mal / Both incorrect | V/E/D por pregunta / By question |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1090 | 60 | 987 | 43 | 611 | 376 | 43/141/34 ; n=218 |
| Top-H | 1090 | 40 | 958 | 92 | 631 | 327 | 25/141/52 ; n=218 |
| Min-K tau3 | 1090 | 34 | 990 | 66 | 637 | 353 | 24/149/45 ; n=218 |
| min-p 0.10 | 1090 | 37 | 1005 | 48 | 634 | 371 | 28/156/34 ; n=218 |
| p-less | 1090 | 35 | 963 | 92 | 636 | 327 | 23/142/53 ; n=218 |
| Top-Nsigma | 1090 | 51 | 997 | 42 | 620 | 377 | 37/148/33 ; n=218 |
| Eta | 1090 | 59 | 988 | 43 | 612 | 376 | 43/141/34 ; n=218 |
| Mirostat original | 1090 | 59 | 988 | 43 | 612 | 376 | 42/142/34 ; n=218 |


### Gemma E4B

| Rival | N pares / pairs | V TALON | E | D TALON | Ambos bien / Both correct | Ambos mal / Both incorrect | V/E/D por pregunta / By question |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1090 | 25 | 1048 | 17 | 633 | 415 | 14/192/12 ; n=218 |
| Top-H | 1090 | 16 | 1055 | 19 | 642 | 413 | 5/206/7 ; n=218 |
| Min-K tau3 | 1090 | 24 | 1051 | 15 | 634 | 417 | 12/198/8 ; n=218 |
| min-p 0.10 | 1090 | 26 | 1044 | 20 | 632 | 412 | 13/193/12 ; n=218 |
| p-less | 1090 | 19 | 1057 | 14 | 639 | 418 | 7/205/6 ; n=218 |
| Top-Nsigma | 1090 | 26 | 1048 | 16 | 632 | 416 | 12/195/11 ; n=218 |
| Eta | 1090 | 28 | 1045 | 17 | 630 | 415 | 13/194/11 ; n=218 |
| Mirostat original | 1090 | 26 | 1047 | 17 | 632 | 415 | 14/192/12 ; n=218 |


### Inkling

| Rival | N pares / pairs | V TALON | E | D TALON | Ambos bien / Both correct | Ambos mal / Both incorrect | V/E/D por pregunta / By question |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1085 | 52 | 1006 | 27 | 844 | 162 | 36/166/12 ; n=214 |
| Eta | 1085 | 40 | 1016 | 29 | 856 | 160 | 29/171/14 ; n=214 |
| Mirostat original | 1085 | 52 | 1005 | 28 | 844 | 161 | 35/167/12 ; n=214 |


### Rescates exclusivos frente al conjunto activo / Rescues exclusive to the active pool

Este control exige que todos los perfiles principales activos tengan respuesta puntuable en esa misma pregunta-semilla. Cuenta celdas donde solo TALON acierta, no una selección de ejemplos. Para Inkling la referencia son sus cuatro perfiles activos; no se compara ese número directamente con los nueve de otros modelos.

This check requires all active principal profiles to be scored on the same item-seed. It counts cells where only TALON is correct, not handpicked examples. Inkling uses its four active profiles; this count is not directly comparable with nine-profile models.

| Modelo / Model | Perfiles / Profiles | Celdas comunes / Common cells | Solo TALON / TALON only | Preguntas con ese rescate / Questions with such a rescue |
| --- | --- | --- | --- | --- |
| Qwen | 9 | 1090 | 4 | 4 |
| Phi | 9 | 1090 | 0 | 0 |
| Granite | 9 | 1090 | 3 | 3 |
| Gemma E4B | 9 | 1090 | 0 | 0 |
| Inkling | 4 | 1085 | 37 | 29 |


La complementariedad frente a cada rival por separado no implica necesariamente exclusividad frente a la unión de todos. Bajo la prueba más exigente de la tabla anterior, aparecen 4 celdas exclusivas de TALON en Qwen, 3 en Granite y 37 en Inkling; no aparecen en Phi ni en Gemma E4B en este panel. Inkling tiene un conjunto activo menor, por lo que su cifra no debe compararse directamente con las otras cuatro.

Pairwise complementarity does not necessarily imply exclusivity against the union of all alternatives. Under the stricter test above, TALON has 4 exclusive cells on Qwen, 3 on Granite and 37 on Inkling; none appear on Phi or Gemma E4B in this panel. Inkling has a smaller active pool, so its count must not be directly compared with the other four.

## 7. Semillas explícitas / Explicit seeds

Cada columna contiene aciertos en 218 preguntas por perfil; si hay censura se indica C. No se reemplaza una semilla por la media de las otras. / Each column gives correct answers across 218 questions for that profile; C indicates censoring. No seed is replaced by the mean of others.

### Qwen

| Perfil / Profile | 64 | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| Baseline T1 | 154 | 113 | 102 | 139 | 136 |
| TALON Mass Right | 151 | 138 | 120 | 149 | 147 |
| Top-H | 150 | 150 | 150 | 150 | 150 |
| Min-K tau3 | 155 | 145 | 139 | 151 | 141 |
| min-p 0.10 | 154 | 140 | 126 | 144 | 136 |
| p-less | 152 | 148 | 150 | 150 | 149 |
| Top-Nsigma | 153 | 141 | 134 | 148 | 136 |
| Eta | 154 | 115 | 102 | 139 | 136 |
| Mirostat original | 154 | 113 | 102 | 139 | 136 |


### Phi

| Perfil / Profile | 64 | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| Baseline T1 | 145 | 113 | 119 | 138 | 139 |
| TALON Mass Right | 151 | 130 | 134 | 141 | 147 |
| Top-H | 146 | 143 | 146 | 145 | 144 |
| Min-K tau3 | 149 | 131 | 136 | 147 | 141 |
| min-p 0.10 | 146 | 127 | 136 | 147 | 140 |
| p-less | 148 | 144 | 146 | 147 | 145 |
| Top-Nsigma | 144 | 120 | 125 | 139 | 139 |
| Eta | 145 | 113 | 119 | 138 | 139 |
| Mirostat original | 145 | 113 | 120 | 138 | 139 |


### Granite

| Perfil / Profile | 64 | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| Baseline T1 | 141 | 130 | 111 | 134 | 138 |
| TALON Mass Right | 143 | 132 | 118 | 136 | 142 |
| Top-H | 145 | 147 | 143 | 143 | 145 |
| Min-K tau3 | 144 | 138 | 139 | 140 | 142 |
| min-p 0.10 | 143 | 134 | 127 | 137 | 141 |
| p-less | 145 | 147 | 144 | 145 | 147 |
| Top-Nsigma | 140 | 134 | 114 | 136 | 138 |
| Eta | 141 | 131 | 111 | 134 | 138 |
| Mirostat original | 141 | 131 | 111 | 134 | 138 |


### Gemma E4B

| Perfil / Profile | 64 | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| Baseline T1 | 132 | 131 | 128 | 127 | 132 |
| TALON Mass Right | 135 | 132 | 129 | 130 | 132 |
| Top-H | 133 | 131 | 133 | 132 | 132 |
| Min-K tau3 | 130 | 130 | 129 | 127 | 133 |
| min-p 0.10 | 131 | 130 | 127 | 130 | 134 |
| p-less | 130 | 131 | 130 | 131 | 131 |
| Top-Nsigma | 132 | 131 | 127 | 126 | 132 |
| Eta | 132 | 130 | 127 | 126 | 132 |
| Mirostat original | 131 | 131 | 127 | 127 | 133 |


### Inkling

| Perfil / Profile | 64 | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| Baseline T1 | 178 | 171 | 173 | 177 ; C=1 | 174 |
| TALON Mass Right | 179 ; C=1 | 181 ; C=1 | 183 | 181 ; C=2 | 173 |
| Eta | 183 | 176 | 173 | 180 ; C=1 | 175 |
| Mirostat original | 178 | 173 | 170 | 179 ; C=1 | 174 |


## 8. MMLU y GSM8K separados / Separate benchmarks

Se muestran aciertos/puntuadas; C cuando aplica. MMLU contiene 208 preguntas admitidas y GSM8K 10; no deben confundirse con ejecuciones completas oficiales ni con un contraste amplio de benchmarks. / Correct/scored with C where applicable. Accepted MMLU has 208 questions and GSM8K 10; these are not full official benchmark evaluations or broad benchmark-transversality evidence.

### Qwen

| Perfil / Profile | MMLU | GSM8K |
| --- | --- | --- |
| Baseline T1 | 624/1040 | 20/50 |
| TALON Mass Right | 686/1040 | 19/50 |
| Top-H | 730/1040 | 20/50 |
| Min-K tau3 | 706/1040 | 25/50 |
| min-p 0.10 | 673/1040 | 27/50 |
| p-less | 727/1040 | 22/50 |
| Top-Nsigma | 688/1040 | 24/50 |
| Eta | 624/1040 | 22/50 |
| Mirostat original | 624/1040 | 20/50 |


### Phi

| Perfil / Profile | MMLU | GSM8K |
| --- | --- | --- |
| Baseline T1 | 622/1040 | 32/50 |
| TALON Mass Right | 664/1040 | 39/50 |
| Top-H | 685/1040 | 39/50 |
| Min-K tau3 | 663/1040 | 41/50 |
| min-p 0.10 | 657/1040 | 39/50 |
| p-less | 687/1040 | 43/50 |
| Top-Nsigma | 635/1040 | 32/50 |
| Eta | 622/1040 | 32/50 |
| Mirostat original | 622/1040 | 33/50 |


### Granite

| Perfil / Profile | MMLU | GSM8K |
| --- | --- | --- |
| Baseline T1 | 641/1040 | 13/50 |
| TALON Mass Right | 658/1040 | 13/50 |
| Top-H | 710/1040 | 13/50 |
| Min-K tau3 | 691/1040 | 12/50 |
| min-p 0.10 | 664/1040 | 18/50 |
| p-less | 716/1040 | 12/50 |
| Top-Nsigma | 647/1040 | 15/50 |
| Eta | 641/1040 | 14/50 |
| Mirostat original | 642/1040 | 13/50 |


### Gemma E4B

| Perfil / Profile | MMLU | GSM8K |
| --- | --- | --- |
| Baseline T1 | 629/1040 | 21/50 |
| TALON Mass Right | 634/1040 | 24/50 |
| Top-H | 632/1040 | 29/50 |
| Min-K tau3 | 626/1040 | 23/50 |
| min-p 0.10 | 630/1040 | 22/50 |
| p-less | 628/1040 | 25/50 |
| Top-Nsigma | 629/1040 | 19/50 |
| Eta | 629/1040 | 18/50 |
| Mirostat original | 629/1040 | 20/50 |


### Inkling

| Perfil / Profile | MMLU | GSM8K |
| --- | --- | --- |
| Baseline T1 | 853/1039 ; C=1 | 20/50 |
| TALON Mass Right | 878/1036 ; C=4 | 19/50 |
| Eta | 866/1039 ; C=1 | 21/50 |
| Mirostat original | 854/1039 ; C=1 | 20/50 |


## 9. Tiempos 6, 8, 11, 14 segundos y final / Deadline counts and final

Los cortes son evaluación, no órdenes de detener respuestas. Se cuenta correct_delivered de las fuentes nativas; no prefix_exact ni criterio flexible. En Inkling, by_deadline exige respuesta correcta con EOS y segundos de generación<= corte; prefill se registra aparte. Por tanto no es latencia fría extremo a extremo. No se combinan L4, A100 y Kaggle como si fueran un mismo reloj.

Cutoffs are evaluation points, not generation-stop commands. Counts use native correct_delivered, not prefix_exact or flexible scoring. Inkling by_deadline requires a correct EOS completion and generation seconds <= deadline; prefill is separate. This is not cold end-to-end latency. L4, A100 and Kaggle are not pooled as one timing system.

Phi conserva protocolos históricos mixtos EOS y opción MMLU fijada. Además dos celdas pregunta-operador —marketing:test:4 en Min-K y min-p, cinco semillas cada una— están expresamente marcadas NO AGREGAR/MIXED en la hoja. Se conservan sus aciertos finales; no se inventan sus cortes. Los conteos de Phi se muestran como lectura descriptiva nativa con cobertura, no como una comparativa causal de velocidad entre operadores.

Phi retains mixed historical EOS and fixed-MMLU-option protocols. Two item-profile groups —marketing:test:4 for Min-K and min-p, five seeds each— are explicitly marked NO AGREGAR/MIXED in the sheet. Their final scores are retained; deadline results are not invented. Phi timing is displayed descriptively with coverage, not as a causal cross-operator speed comparison.

### Qwen

Hardware: KAGGLE_T4_NATIVE_SHEET. Benchmark: mmlu. Protocolo / Protocol: native_correct_delivered_counts.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1040 | 1040 | 624 | 624 | 624 | 624 | 624 | 0 |
| TALON Mass Right | 1040 | 1040 | 686 | 686 | 686 | 686 | 686 | 0 |
| Top-H | 1040 | 1040 | 730 | 730 | 730 | 730 | 730 | 0 |
| Min-K tau3 | 1040 | 1040 | 706 | 706 | 706 | 706 | 706 | 0 |
| min-p 0.10 | 1040 | 1040 | 673 | 673 | 673 | 673 | 673 | 0 |
| p-less | 1040 | 1040 | 727 | 727 | 727 | 727 | 727 | 0 |
| Top-Nsigma | 1040 | 1040 | 688 | 688 | 688 | 688 | 688 | 0 |
| Eta | 1040 | 1040 | 624 | 624 | 624 | 624 | 624 | 0 |
| Mirostat original | 1040 | 1040 | 624 | 624 | 624 | 624 | 624 | 0 |


Hardware: KAGGLE_T4_NATIVE_SHEET. Benchmark: gsm 8k. Protocolo / Protocol: native_correct_delivered_counts.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 50 | 50 | 6 | 10 | 16 | 17 | 20 | 0 |
| TALON Mass Right | 50 | 50 | 2 | 9 | 15 | 19 | 19 | 0 |
| Top-H | 50 | 50 | 0 | 11 | 16 | 20 | 20 | 0 |
| Min-K tau3 | 50 | 50 | 6 | 13 | 24 | 25 | 25 | 0 |
| min-p 0.10 | 50 | 50 | 7 | 16 | 25 | 26 | 27 | 0 |
| p-less | 50 | 50 | 5 | 14 | 21 | 22 | 22 | 0 |
| Top-Nsigma | 50 | 50 | 6 | 12 | 22 | 23 | 24 | 0 |
| Eta | 50 | 50 | 5 | 10 | 17 | 19 | 22 | 0 |
| Mirostat original | 50 | 50 | 5 | 9 | 16 | 17 | 20 | 0 |


### Phi

Hardware: KAGGLE_T4_NATIVE_SHEET. Benchmark: mmlu. Protocolo / Protocol: native_aggregate; Phi_mixed_historical_protocols_not_latency_comparable.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1040 | 1040 | 622 | 622 | 622 | 622 | 622 | 0 |
| TALON Mass Right | 1040 | 1040 | 664 | 664 | 664 | 664 | 664 | 0 |
| Top-H | 1040 | 1040 | 685 | 685 | 685 | 685 | 685 | 0 |
| Min-K tau3 | 1040 | 1035 | 658 | 658 | 658 | 658 | 663 | 0 |
| min-p 0.10 | 1040 | 1035 | 652 | 652 | 652 | 652 | 657 | 0 |
| p-less | 1040 | 1040 | 687 | 687 | 687 | 687 | 687 | 0 |
| Top-Nsigma | 1040 | 1040 | 635 | 635 | 635 | 635 | 635 | 0 |
| Eta | 1040 | 1040 | 622 | 622 | 622 | 622 | 622 | 0 |
| Mirostat original | 1040 | 1040 | 622 | 622 | 622 | 622 | 622 | 0 |


Hardware: KAGGLE_T4_NATIVE_SHEET. Benchmark: gsm 8k. Protocolo / Protocol: native_aggregate; Phi_mixed_historical_protocols_not_latency_comparable.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 50 | 50 | 19 | 24 | 32 | 32 | 32 | 0 |
| TALON Mass Right | 50 | 50 | 28 | 35 | 37 | 38 | 39 | 0 |
| Top-H | 50 | 50 | 30 | 34 | 37 | 38 | 39 | 0 |
| Min-K tau3 | 50 | 50 | 31 | 34 | 41 | 41 | 41 | 0 |
| min-p 0.10 | 50 | 50 | 26 | 32 | 37 | 39 | 39 | 0 |
| p-less | 50 | 50 | 31 | 39 | 43 | 43 | 43 | 0 |
| Top-Nsigma | 50 | 50 | 22 | 27 | 32 | 32 | 32 | 0 |
| Eta | 50 | 50 | 19 | 25 | 32 | 32 | 32 | 0 |
| Mirostat original | 50 | 50 | 19 | 25 | 33 | 33 | 33 | 0 |


### Granite

Hardware: KAGGLE_2x_T4. Benchmark: gsm 8k. Protocolo / Protocol: fixed_option_MMLU_or_EOS_GSM; record_seconds; inspect case benchmark.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 50 | 50 | 9 | 12 | 13 | 13 | 13 | 0 |
| TALON Mass Right | 50 | 50 | 8 | 11 | 12 | 13 | 13 | 0 |
| Top-H | 50 | 50 | 9 | 11 | 13 | 13 | 13 | 0 |
| Min-K tau3 | 50 | 50 | 10 | 12 | 12 | 12 | 12 | 0 |
| min-p 0.10 | 50 | 50 | 15 | 17 | 17 | 18 | 18 | 0 |
| p-less | 50 | 50 | 4 | 9 | 12 | 12 | 12 | 0 |
| Top-Nsigma | 50 | 50 | 12 | 15 | 15 | 15 | 15 | 0 |
| Eta | 50 | 50 | 10 | 13 | 14 | 14 | 14 | 0 |
| Mirostat original | 50 | 50 | 9 | 12 | 13 | 13 | 13 | 0 |


Hardware: KAGGLE_2x_T4. Benchmark: mmlu. Protocolo / Protocol: fixed_option_MMLU_or_EOS_GSM; record_seconds; inspect case benchmark.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1040 | 1040 | 638 | 639 | 641 | 641 | 641 | 0 |
| TALON Mass Right | 1040 | 1040 | 657 | 657 | 658 | 658 | 658 | 0 |
| Top-H | 1040 | 1040 | 710 | 710 | 710 | 710 | 710 | 0 |
| Min-K tau3 | 1040 | 1040 | 690 | 690 | 691 | 691 | 691 | 0 |
| min-p 0.10 | 1040 | 1040 | 663 | 664 | 664 | 664 | 664 | 0 |
| p-less | 1040 | 1040 | 716 | 716 | 716 | 716 | 716 | 0 |
| Top-Nsigma | 1040 | 1040 | 643 | 645 | 646 | 646 | 647 | 0 |
| Eta | 1040 | 1040 | 638 | 639 | 641 | 641 | 641 | 0 |
| Mirostat original | 1040 | 1040 | 639 | 640 | 642 | 642 | 642 | 0 |


### Gemma E4B

Hardware: COLAB_1x_T4. Benchmark: gsm 8k. Protocolo / Protocol: fixed_option_MMLU_or_EOS_GSM; record_seconds; inspect case benchmark.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 50 | 50 | 1 | 1 | 5 | 7 | 21 | 0 |
| TALON Mass Right | 50 | 50 | 0 | 0 | 0 | 3 | 24 | 0 |
| Top-H | 50 | 50 | 0 | 0 | 4 | 10 | 29 | 0 |
| Min-K tau3 | 50 | 50 | 1 | 1 | 4 | 5 | 23 | 0 |
| min-p 0.10 | 50 | 50 | 1 | 1 | 4 | 6 | 22 | 0 |
| p-less | 50 | 50 | 0 | 0 | 5 | 8 | 25 | 0 |
| Top-Nsigma | 50 | 50 | 1 | 1 | 6 | 7 | 19 | 0 |
| Eta | 50 | 50 | 1 | 1 | 4 | 7 | 18 | 0 |
| Mirostat original | 50 | 50 | 1 | 1 | 5 | 7 | 20 | 0 |


Hardware: COLAB_1x_T4. Benchmark: mmlu. Protocolo / Protocol: fixed_option_MMLU_or_EOS_GSM; record_seconds; inspect case benchmark.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 1040 | 1040 | 629 | 629 | 629 | 629 | 629 | 0 |
| TALON Mass Right | 1040 | 1040 | 634 | 634 | 634 | 634 | 634 | 0 |
| Top-H | 1040 | 1040 | 632 | 632 | 632 | 632 | 632 | 0 |
| Min-K tau3 | 1040 | 1040 | 626 | 626 | 626 | 626 | 626 | 0 |
| min-p 0.10 | 1040 | 1040 | 630 | 630 | 630 | 630 | 630 | 0 |
| p-less | 1040 | 1040 | 628 | 628 | 628 | 628 | 628 | 0 |
| Top-Nsigma | 1040 | 1040 | 629 | 629 | 629 | 629 | 629 | 0 |
| Eta | 1040 | 1040 | 629 | 629 | 629 | 629 | 629 | 0 |
| Mirostat original | 1040 | 1040 | 629 | 629 | 629 | 629 | 629 | 0 |


### Inkling

Hardware: COLAB_A100_SINGLE_GPU_32K. Benchmark: gsm 8k. Protocolo / Protocol: fresh_context_R2_no_state_restore; generation_seconds_and_cold_prefill_separate.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 30 | 30 | 10 | 10 | 10 | 10 | 10 | 0 |
| TALON Mass Right | 30 | 30 | 9 | 9 | 10 | 10 | 10 | 0 |
| Eta | 30 | 30 | 10 | 10 | 10 | 10 | 10 | 0 |
| Mirostat original | 30 | 30 | 9 | 10 | 10 | 10 | 10 | 0 |


Hardware: COLAB_A100_SINGLE_GPU_32K. Benchmark: mmlu. Protocolo / Protocol: fresh_context_R2_no_state_restore; generation_seconds_and_cold_prefill_separate.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 177 | 177 | 105 | 111 | 117 | 118 | 143 | 0 |
| TALON Mass Right | 176 | 176 | 84 | 88 | 94 | 99 | 156 | 1 |
| Eta | 177 | 177 | 104 | 107 | 113 | 118 | 148 | 0 |
| Mirostat original | 177 | 177 | 93 | 100 | 103 | 107 | 145 | 0 |


Hardware: COLAB_SINGLE_A100_FULL_OFFLOAD_32K. Benchmark: gsm 8k. Protocolo / Protocol: fresh_context_R2_no_state_restore; generation_seconds_and_cold_prefill_separate.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 20 | 20 | 10 | 10 | 10 | 10 | 10 | 0 |
| TALON Mass Right | 20 | 20 | 8 | 9 | 9 | 9 | 9 | 0 |
| Top-Nsigma | 20 | 20 | 10 | 10 | 10 | 10 | 10 | 0 |
| Eta | 20 | 20 | 10 | 11 | 11 | 11 | 11 | 0 |
| Mirostat original | 20 | 20 | 9 | 10 | 10 | 10 | 10 | 0 |


Hardware: COLAB_SINGLE_A100_FULL_OFFLOAD_32K. Benchmark: mmlu. Protocolo / Protocol: fresh_context_R2_no_state_restore; generation_seconds_and_cold_prefill_separate.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 401 | 401 | 205 | 222 | 240 | 253 | 316 | 0 |
| TALON Mass Right | 400 | 400 | 172 | 179 | 188 | 200 | 323 | 1 |
| Top-Nsigma | 398 | 398 | 201 | 213 | 230 | 241 | 314 | 4 |
| Eta | 401 | 401 | 203 | 216 | 235 | 248 | 318 | 0 |
| Mirostat original | 401 | 401 | 178 | 187 | 200 | 210 | 318 | 0 |


Hardware: KAGGLE_DUAL_T4_SHARED_MODEL_32K. Benchmark: mmlu. Protocolo / Protocol: fresh_context_R2_no_state_restore; generation_seconds_and_cold_prefill_separate.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 323 | 323 | 182 | 189 | 199 | 207 | 267 | 0 |
| TALON Mass Right | 321 | 321 | 159 | 163 | 168 | 175 | 268 | 2 |
| Top-Nsigma | 274 | 274 | 153 | 163 | 172 | 182 | 227 | 0 |
| Eta | 323 | 323 | 178 | 188 | 194 | 201 | 270 | 0 |
| Mirostat original | 322 | 322 | 169 | 171 | 179 | 186 | 264 | 0 |


Hardware: L4_FULL_GPU_OFFLOAD_32K_CONTEXT; effective hardware verified before weights; no T4 fallback. Benchmark: mmlu. Protocolo / Protocol: fresh_context_R2_no_state_restore; generation_seconds_and_cold_prefill_separate.

| Perfil / Profile | N puntuadas / scored | Cobertura temporal / Timing coverage | <=6s | <=8s | <=11s | <=14s | Final | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline T1 | 138 | 138 | 76 | 84 | 88 | 94 | 127 | 1 |
| TALON Mass Right | 139 | 139 | 66 | 68 | 69 | 70 | 131 | 0 |
| Top-H | 137 | 137 | 71 | 78 | 86 | 90 | 130 | 3 |
| Min-K tau3 | 59 | 59 | 29 | 29 | 30 | 32 | 57 | 2 |
| min-p 0.10 | 136 | 136 | 73 | 78 | 87 | 92 | 125 | 4 |
| p-less | 58 | 58 | 28 | 30 | 31 | 34 | 58 | 4 |
| Top-Nsigma | 139 | 139 | 76 | 81 | 91 | 96 | 130 | 1 |
| Eta | 138 | 138 | 74 | 80 | 90 | 91 | 130 | 1 |
| Mirostat original | 139 | 139 | 66 | 69 | 78 | 82 | 127 | 1 |


## 10. Inkling: retiradas prospectivas / Prospective retirements

Min-K, p-less, Top-H, min-p y Top-Nσ fueron retirados prospectivamente solo para Inkling por la regla aprobada de agotamiento recurrente de recursos sin EOS. No se les asignan fallos a los ítems no ejecutados, no se borran sus resultados favorables ni se les aplica esta retirada a otros modelos. La tabla siguiente es historia parcial observada, no una liga equilibrada de 218 preguntas.

Min-K, p-less, Top-H, min-p and Top-Nσ were prospectively retired for Inkling only under the approved repeated resource-exhaustion-without-EOS rule. Unexecuted items are not losses, favorable results remain preserved, and other models are unaffected. The table below is partial observed history, not a balanced 218-question leaderboard.

| Perfil retirado / Retired profile | Aciertos / Correct | Fallos / Incorrect | C | No ejecutadas / Unexecuted | N pares / Pairs | V/E/D TALON |
| --- | --- | --- | --- | --- | --- | --- |
| Top-H | 130 | 7 | 3 | 950 | 137 | 2/132/3 |
| Min-K tau3 | 57 | 2 | 2 | 1029 | 59 | 2/57/0 |
| min-p 0.10 | 125 | 11 | 4 | 950 | 136 | 4/131/1 |
| p-less | 58 | 0 | 4 | 1028 | 58 | 0/58/0 |
| Top-Nsigma | 681 | 150 | 5 | 254 | 828 | 26/780/22 |


La censura de estos perfiles no demuestra incompatibilidad matemática universal con Inkling ni permite afirmar que TALON los supera en los ítems no recorridos. Sí documenta una limitación operativa bajo este contexto, backend y receta. Los archivos nativos conservan los 25 episodios censurados de toda la historia, 7 de ellos en los perfiles activos.

These censors do not prove universal mathematical incompatibility with Inkling or establish a TALON advantage on unvisited items. They document operational limits under this context, backend and recipe. Native records preserve all 25 historical censor episodes, 7 within the active profiles.

## 11. Comparación con el corpus original / Original-corpus sensitivity

Tabla original 238: 228 MMLU + 10 GSM8K; 1190 celdas por perfil completo. Se muestra para que la revisión de contenido sea visible y no sustituya la historia. / Original 238: 228 MMLU + 10 GSM8K; 1190 cells per complete profile. This table makes the content revision visible without replacing history.

| Perfil / Profile | Qwen | Phi | Granite | Gemma E4B | Inkling |
| --- | --- | --- | --- | --- | --- |
| Baseline T1 | 709/1190 | 711/1190 | 714/1190 | 708/1190 | 956/1189 ; C=1 |
| TALON Mass Right | 770/1190 | 763/1190 | 736/1190 | 721/1190 | 980/1186 ; C=4 |
| Top-H | 810/1190 | 789/1190 | 788/1190 | 726/1190 | Retirado / retired |
| Min-K tau3 | 799/1190 | 765/1190 | 766/1190 | 707/1190 | Retirado / retired |
| min-p 0.10 | 766/1190 | 755/1190 | 744/1190 | 711/1190 | Retirado / retired |
| p-less | 811/1190 | 797/1190 | 794/1190 | 716/1190 | Retirado / retired |
| Top-Nsigma | 780/1190 | 726/1190 | 723/1190 | 706/1190 | Retirado / retired |
| Eta | 711/1190 | 711/1190 | 715/1190 | 705/1190 | 970/1189 ; C=1 |
| Mirostat original | 709/1190 | 712/1190 | 715/1190 | 707/1190 | 958/1189 ; C=1 |


Tabla de 20 excluidos: 100 celdas por perfil completo. Son diagnóstico interno preservado; no vuelven a incorporarse al panel admitido según quién gane. / Excluded 20: 100 cells per complete profile. Preserved internal diagnostics; they do not re-enter the accepted corpus based on who wins.

| Perfil / Profile | Qwen | Phi | Granite | Gemma E4B | Inkling |
| --- | --- | --- | --- | --- | --- |
| Baseline T1 | 65/100 | 57/100 | 60/100 | 58/100 | 83/100 |
| TALON Mass Right | 65/100 | 60/100 | 65/100 | 63/100 | 83/100 |
| Top-H | 60/100 | 65/100 | 65/100 | 65/100 | Retirado / retired |
| Min-K tau3 | 68/100 | 61/100 | 63/100 | 58/100 | Retirado / retired |
| min-p 0.10 | 66/100 | 59/100 | 62/100 | 59/100 | Retirado / retired |
| p-less | 62/100 | 67/100 | 66/100 | 63/100 | Retirado / retired |
| Top-Nsigma | 68/100 | 59/100 | 61/100 | 58/100 | Retirado / retired |
| Eta | 65/100 | 57/100 | 60/100 | 58/100 | 83/100 |
| Mirostat original | 65/100 | 57/100 | 60/100 | 58/100 | 84/100 |


Las tablas V/E/D de los corpus original y excluido, junto con los conteos por semilla y benchmark y las tablas temáticas del corpus admitido, se entregan en CSV/JSON. Los IDs excluidos se enumeran a continuación; no se modifica ninguna clave oficial. / Original/excluded paired tables, seed and benchmark counts, and accepted-corpus subject tables are supplied in CSV/JSON. Excluded IDs follow; official golds are not relabeled.

- mmlu:human_aging:test:2
- mmlu:human_sexuality:test:3
- mmlu:miscellaneous:test:5
- mmlu:moral_disputes:test:2
- mmlu:moral_disputes:test:3
- mmlu:moral_disputes:test:4
- mmlu:moral_disputes:test:5
- mmlu:moral_scenarios:test:2
- mmlu:moral_scenarios:test:3
- mmlu:moral_scenarios:test:4
- mmlu:moral_scenarios:test:5
- mmlu:professional_medicine:test:2
- mmlu:professional_medicine:test:3
- mmlu:professional_medicine:test:4
- mmlu:professional_medicine:test:5
- mmlu:professional_psychology:test:4
- mmlu:professional_psychology:test:5
- mmlu:sociology:test:3
- mmlu:sociology:test:4
- mmlu:sociology:test:5

## 12. GraniteH histórico: jurisdicción separada / Historical GraniteH pilot

Se recuperaron 539 filas históricas, con 11 preguntas completamente equilibradas —495 respuestas, 55 por perfil— y 44 filas parciales adicionales. El plan original no quedó completo; las 44 no se mezclan en la tabla equilibrada. Modelo ibm-granite/granite-4.0-h-micro, 3.191396096 B, revision d5f01a3ea75f088947be3aae039f4ad52837dfde, FP4 doble cuantización/FP16, Tesla T4 Colab, TALON T0.85/K0/P1. Las 11 preguntas no intersectan las 20 exclusiones.

Recovered historical evidence contains 539 rows: 11 fully balanced questions —495 responses, 55 per profile— plus 44 additional partial rows. The original plan was not completed; those 44 are not pooled into the balanced table. Model ibm-granite/granite-4.0-h-micro, 3.191396096 B, revision d5f01a3ea75f088947be3aae039f4ad52837dfde, FP4 double-quant/FP16, Tesla T4 Colab, TALON T0.85/K0/P1. None of the 11 questions intersects the 20 exclusions.

| Perfil / Profile | Aciertos/55 / Correct | V/E/D TALON |
| --- | --- | --- |
| Baseline T1 | 35 | 3/49/3 |
| TALON Mass Right | 35 | 0/55/0 |
| Top-H | 30 | 7/46/2 |
| Min-K tau3 | 34 | 3/50/2 |
| min-p 0.10 | 36 | 3/48/4 |
| p-less | 30 | 7/46/2 |
| Top-Nsigma | 35 | 4/47/4 |
| Eta | 35 | 3/49/3 |
| Mirostat original | 35 | 3/49/3 |


Con min-p hay 32 aciertos compartidos, 3 rescates de TALON y 4 de min-p; 16 fallos compartidos. Esto verifica complementariedad en este piloto híbrido pequeño, no una estimación a escala del panel 218. Se conserva separado del Granite sin H y no se anuncia una nueva campaña.

Against min-p there are 32 shared correct answers, 3 TALON-only rescues, 4 min-p-only rescues and 16 shared misses. This verifies complementarity in this small hybrid pilot, not an estimate at the 218-question scale. It remains separate from non-H Granite; no new campaign is claimed.

## 13. Interpretación y límites / Interpretation and limits

Lo firme es la existencia observada de jurisdicciones distintas bajo una receta fija: los 35 pares principales completos exhiben rescates en ambas direcciones; la tabla local no depende de que TALON encabece el conteo total. Inkling ofrece una diferencia favorable frente a los tres rivales activos y Gemma E4B una diferencia estrecha frente a Top-H. Qwen, Phi y Granite aportan evidencia adversa útil: otros perfiles tienen más aciertos totales, pero no cubren todos los casos de TALON.

The firm result is observed distinct local jurisdictions under a fixed recipe: all 35 completed principal comparisons have bidirectional rescues, whether or not TALON leads the total count. Inkling favors TALON against the three active alternatives; Gemma E4B is close to Top-H. Qwen, Phi and Granite provide useful adverse evidence: other profiles have higher totals without covering every TALON success.

El diseño es de cinco semillas y un conjunto de preguntas seleccionado, no una muestra probabilística de todos los problemas ni cinco réplicas independientes por pregunta. No se derivan p-valores de tratar todas las respuestas como independientes. Las agrupaciones temáticas del anexo son descriptivas; cuatro ítems por materia —y menos tras exclusiones— no bastan para identificar clusters temáticos duros estables.

The study uses five seeds and a selected question set, not a probability sample of all problems or five independent question replicas. No p-values are derived by treating every answer as independent. Appendix subject groupings are descriptive; four items per subject —fewer after exclusions— do not establish stable hard thematic clusters.

Las propiedades de diseño no sustituyen la evidencia de eficacia, ni la eficacia local demuestra una explicación neurobiológica. La analogía bihemisférica pertenece al marco arquitectónico del autor; este panel no la valida causalmente. Tampoco resuelve robustez a todas las precisiones, escalabilidad intrafamilia, eficiencia económica o transferencia universal. Esos alcances requieren sus contrastes propios.

Design properties do not replace efficacy evidence, and local efficacy does not establish a neurobiological mechanism. The author's bihemispheric analogy belongs to the architectural framework; this panel does not causally validate it. Universal quantization robustness, intrafamily scaling, economic efficiency and universal transfer are not settled here and require their own contrasts.

El aporte del paper TALON puede sostenerse como intervención prediseñada con evidencia de complementariedad multirreceta y transporte a configuraciones distintas, sin introducir un router ni atribuir efectos a QAS o Z_xplr que aquí no se ejecutaron. Este informe no equivale a una garantía de aceptación editorial. La decisión crítica posterior es contrastar si los rescates locales se mantienen en preguntas y benchmarks independientes, con evaluación y recetas congeladas, antes de ampliar cualquier afirmación.

The TALON paper contribution can be framed as a predesigned intervention with cross-recipe complementarity and transport across executed model configurations, without a router or unexecuted QAS/Z_xplr effects. This report does not guarantee editorial acceptance. The next scientific decision is whether local rescues persist on independent questions and benchmarks with frozen evaluation and recipes before expanding claims.

## 14. Evidencia, trazabilidad y entrega / Evidence, provenance and delivery

La comparación Qwen/Phi procede de 2142 filas por modelo de las tablas nativas POR_OPERADOR: se verifican las cinco semillas de cada fila y su suma frente al conteo primario. Las respuestas completas permanecen en RESPUESTAS_COMPLETAS de la hoja nativa. El anexo JSON de dicha hoja es parcial para Phi; eso no se confunde con ausencia de sus 10710 respuestas legibles. En esta consolidación no se reabren los ZIP antiguos Qwen/Phi desde la cuenta CLI actual: la fuente releída es la hoja conectada y su captura exacta de estados primarios. No se afirma una nueva verificación íntegra de esos ZIP antiguos.

Qwen/Phi use 2142 native POR_OPERADOR rows per model: all five individual seed states and their sums are checked against the primary count. Complete response texts remain in the native RESPUESTAS_COMPLETAS sheets. The sheet JSON appendix is partial for Phi; this is not confused with missing readable responses. This consolidation does not reopen old Qwen/Phi ZIPs using the current CLI account: the reread source is the connected sheet and exact primary-state capture. No fresh full verification of those older ZIPs is claimed.

Granite se reconstruye de 9810 filas actuales más 900 heredadas con duplicados concordantes. Gemma E4B requiere 10678 filas del paquete actual más 32 heredadas en su atlas GSM; omitir ese segundo archivo dejaría un falso cierre incompleto. Inkling consolida 6044 respuestas puntuadas y 25 censuras históricas; se han recuperado todos los registros nativos de sus 4760 celdas activas. Ninguna de estas recuperaciones genera nuevas respuestas.

Granite merges 9810 current and 900 preserved rows with agreeing duplicates. Gemma E4B requires 10678 current-package rows plus 32 preserved GSM atlas rows; omitting the second archive would create a false incomplete closure. Inkling consolidates 6044 scored and 25 historical censored records; all native payloads for its 4760 active cells are recovered. None of these recoveries generates new answers.

| Fuente / Source | Bytes | SHA-256 |
| --- | --- | --- |
| Inkling | 7983019 | 94ce55f8e20ca398e8dcf037870b3a28a45f2691652f1f8c9730ea758fc23628 |
| Granite | 5435192 | e66c660923d088fc703639c181fcdf17b23aef1d04b6000881365497b72ec6c1 |
| Gemma E4B | 14618266 | 428b46a0d70541f040e7371b99b74931f70fba452435e3363b0913b7ade76d88 |
| Qwen/Phi | 58400 | b8852f849a9ad31732d319cad855249b84fed96e50b6d1afb49bf586f0d7f9c4 |
| GraniteH historical | 271855 | d370d38ed709a27b6046e9dacc2685e828fe406a9ce5015791f05d710f12458e |


El paquete privado contiene el informe, CSV por pregunta/operador/semilla, atlas por pregunta, tablas temáticas, tiempos con cobertura, comparaciones V/E/D de los tres universos, IDs de exclusión, recetas completas y mapa de fuentes. La evidencia individual sigue en sus objetos nativos de Drive/Sheets. El informe público no copia credenciales, notas personales, incidentes de cuenta ni metadatos de sesiones. No se han creado descargas locales ni reactivado inferencia para producirlo.

The private package contains this report, per-item/operator/seed CSV, question atlas, subject tables, timing with coverage, V/E/D for all three corpora, exclusion IDs, complete recipes and source map. Individual source evidence remains in its native Drive/Sheets objects. The public report contains no credentials, personal notes, account incidents or session metadata. Producing it created no local downloads and restarted no inference.

### Fuentes públicas de configuración y receta / Public configuration and recipe sources

- [Canon completo de recetas / Complete recipe canon](https://raw.githubusercontent.com/FacundoFirmenich/pre-designed-logits-operators/eb583e0ed111fcecdefa4c37199ea23814b34e2b/canon/recipes/v3/39_CANON_RECETAS_AUTORES_Y_TALON_V3_20261125.json)

- [Qwen config fijado / Pinned Qwen config](https://huggingface.co/Qwen/Qwen3.5-4B/blob/851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a/config.json)

- [Granite config fijado / Pinned Granite config](https://huggingface.co/ibm-granite/granite-4.0-micro/blob/56111ae135df9c53a78c99028e7bc24035a9e979/config.json)

- [GraniteH config fijado / Pinned GraniteH config](https://huggingface.co/ibm-granite/granite-4.0-h-micro/blob/d5f01a3ea75f088947be3aae039f4ad52837dfde/config.json)

## Cierre / Closure

Se ha terminado el cómputo aprobado de Inkling y se ha cerrado su evidencia nativa. El resultado sustantivo no es un inventario de archivos: hay una contribución diferencial local observable, con 897 aciertos de TALON en el corpus admitido y rescates bidireccionales frente a todos los rivales principales completados de los cinco modelos. Las diferencias entre modelos y las retiradas de Inkling permanecen visibles en lugar de ocultarse bajo una media.

The approved Inkling computation and native evidence reconciliation are complete. The substantive result is not a file inventory: there is observable local differential contribution, with 897 TALON correct answers in the accepted Inkling corpus and bidirectional rescues against every completed principal comparator across the five models. Model differences and Inkling retirements remain visible rather than disappearing into a pooled mean.

Para el objetivo del paper, esto fortalece la evidencia de complementariedad prediseñada y transportada sin recalibrar la receta; no convierte un panel seleccionado en una ley universal ni en una atribución causal aislada. El próximo contraste debe dirigirse a estabilidad fuera de estas preguntas y a benchmarks independientes, conservar este cierre como referencia y mantener separados los desarrollos QAS, Z_xplr y router. No se deja una campaña nueva corriendo como consecuencia de este informe.

For the paper objective, this strengthens evidence for predesigned complementarity transported without recipe retuning; it does not turn a selected panel into a universal law or isolated causal attribution. The next contrast should address stability beyond these questions and on independent benchmarks, preserve this closure as the reference, and keep QAS, Z_xplr and router development separate. This report leaves no new campaign running.
