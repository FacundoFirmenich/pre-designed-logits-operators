# TALON / Inkling-2-Mini — dos checkpoints locales / two local checkpoints
Cortes / snapshots: Kaggle, 294 filas nuevas / new rows; Colab A100, 2026-12-04 15:43:25 UTC, 166 filas nuevas / new rows. Resultados provisionales de una campaña en curso / interim results from an ongoing campaign.

## Castellano

Tesis: se verifican dos rescates locales exclusivos de TALON frente a los cuatro comparadores activos de estos paneles, no una superioridad universal ni una ventaja general de velocidad.
Explanans: perfiles de decodificación congelados sobre las mismas preguntas y cinco semillas.
Explanandum: qué combinaciones pregunta-semilla acierta cada perfil cuando los otros fallan.

### Ficha técnica
- Modelo: thinkingmachines/Inkling-2-Mini, revisión 7a67ae2314b44ef05c87fd1d4d311c58aaeb18f6; 26,4B parámetros totales; 3,4B activos base, 5,4B efectivos por token en tres pasadas.
- Pesos: unsloth/Inkling-2-Mini-GGUF, UD-Q3_K_XL; no NF4 ni FP4 de bitsandbytes.
- Backend: b12649-mix-c7059d6; contexto 32768; sin límite experimental de tokens por respuesta. EOS y agotamiento de contexto se conservan por separado.
- Benchmark: MMLU test, identificadores exactos en las tablas; semillas [64,12,24,48,96].
- TALON Mass Right: T=0,85, top-k=0, top-p=1. Baseline T=1; Top-Nσ, eta sampling y Mirostat original conservan sus perfiles congelados. Las comparaciones describen perfiles completos; no aíslan causalmente solo el operador de su temperatura.
- Hardware: Kaggle, un modelo repartido entre dos Tesla T4; Colab A, una A100-SXM4-40GB. No se combinan sus tiempos ni se tratan como réplicas del mismo ítem.
- Top-H, Min-P, Min-K y P-less están retirados prospectivamente solo para Inkling por la regla operativa ya documentada; su evidencia anterior permanece. No participan DoLa, QAS ni Z_xplr en este panel.

Cada celda es un recuento final de aciertos entre cinco semillas, S(j,a)=sum_s 1[respuesta(j,a,s)=clave(j)]. No es una media entre preguntas.

### Kaggle: segundo bloque equilibrado completo
| Pregunta exacta | Baseline | TALON | Top-Nσ | Eta | Mirostat |
|---|---:|---:|---:|---:|---:|
| moral_disputes:test:2 | 4/5 | 5/5 | 4/5 | 4/5 | 4/5 |
| moral_scenarios:test:2 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| professional_accounting:test:2 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| professional_law:test:2 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| security_studies:test:2 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |

En moral_disputes, semilla 24, TALON acertó y los otros cuatro perfiles fallaron. Frente a cada uno, 1 victoria, 4 empates y 0 derrotas: es UN rescate coincidente contra cuatro perfiles, no cuatro casos independientes. TALON terminó con EOS en 44,728794 s y 434 tokens; los rivales dieron respuestas erróneas en 0,116–0,190 s. El rescate no estaba disponible a 6, 8, 11 ni 14 s. En otra semilla de este mismo ítem, TALON tardó 998,587973 s para acertar: se conserva este coste adverso. En las otras cuatro preguntas no hay diferencia final de exactitud. Por tiempos, security_studies presenta 4/5 aciertos Top-Nσ a 6 s y 5/5 a 8 s, mientras los otros tienen 5/5 a 6 s.

### A100: primer bloque de cinco preguntas nuevas completas
| Pregunta exacta | Baseline | TALON | Top-Nσ | Eta | Mirostat |
|---|---:|---:|---:|---:|---:|
| professional_medicine:test:2 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| us_foreign_policy:test:2 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| astronomy:test:3 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| college_computer_science:test:3 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| conceptual_physics:test:3 | 0/5 | 1/5 | 0/5 | 0/5 | 0/5 |

En conceptual_physics, el único acierto es TALON/semilla48, con EOS, 417 tokens y 25,363679 s. Cada comparación emparejada da 1 victoria, 4 empates y 0 derrotas, según la clave oficial. No hubo aciertos en ese ítem a 6/8/11/14 s. En college_computer_science todos terminan acertando 5/5, pero a 14 s: baseline4, TALON1, Top-Nσ4, eta4 y Mirostat1. Las primeras tres preguntas alcanzan 5/5 con todos los perfiles antes de 6 s. Por tanto no se afirma dominancia temporal de TALON.

### Significado, límites y decisión
Respecto al checkpoint A100 anterior de cuatro preguntas completas todas saturadas, la quinta añade discriminación local: TALON rescata una celda que los cuatro comparadores no resuelven. En Kaggle, el rescate antes parcial queda confirmado tras completar cinco semillas. Son dos jurisdicciones distintas, no una prueba interhardware del mismo ítem ni una estimación de superioridad poblacional. La exactitud depende aquí de la clave oficial; no sustituye un examen sustantivo de validez de cada pregunta. No se seleccionaron estos dos bloques para resumir toda la campaña ni se borran los bloques adversos anteriores.

El ítem human_aging:test:2 fue retirado por decisión explícita del autor respecto de la calidad de la pregunta; permanece íntegro en los datos y resultados oficiales históricos. El reemplazo está DIFERIDO hasta terminar la ejecución, será del campo aproximado, claro antes de observar respuestas y se aplicará a todos los operadores y semillas por igual. Esta decisión posterior a observar resultados debe declararse. Ninguna entrada, puntuación histórica ni ejecución activa fue cambiada para producir estas tablas.

Siguiente contraste: seguir la campaña congelada, completar los siguientes bloques equilibrados y conservar también censuras, costes y resultados adversos. Estos datos apoyan complementariedad local en el panel activo; no prueban unicidad frente a todos los métodos existentes ni la arquitectura mayor.

## English

Thesis: two TALON-only local rescues are verified against the four active comparators in these panels; neither universal superiority nor a general speed advantage is established.
Explanans: frozen decoding profiles, matched questions and five fixed seeds.
Explanandum: which question-seed cells each profile solves when the others fail.

Model, weights, backend, seeds, profile settings and hardware are specified above. The two tables are native bilingual data tables: each entry counts correct completed answers out of five seeds. The Kaggle and A100 timing distributions are kept separate. These are full-profile comparisons; temperature is not causally isolated from the operator. EOS and context exhaustion are distinct, and censors are not scored as incorrect answers.

Kaggle moral_disputes:test:2: TALON scores5/5 and each comparator4/5. Seed24 is the sole additional rescued cell: TALON44.728794s/434tokens/EOS, all four comparators incorrect in0.116–0.190s. Against each comparator this is1win/4ties/0losses, but only ONE independent rescued cell. The rescue was unavailable at6/8/11/14s. TALON also required998.587973s on another correct seed of the same item; this adverse latency is retained. The other four Kaggle questions tie5/5 at completion.

A100 conceptual_physics:test:3: TALON1/5 versus0/5 for each comparator. The correct cell is seed48,25.363679s,417tokens,EOS. Again1win/4ties/0losses against each comparator, and no correct answer by6/8/11/14s. The other four A100 questions tie5/5 at completion. On college_computer_science, correct completions by14s are baseline4,TALON1,Top-Nsigma4,eta4,Mirostat1; no general latency dominance is claimed.

The A100 fifth question adds local discrimination to the previous four saturated questions; the Kaggle five-seed completion confirms its previously partial rescue. These are different jurisdictions, not same-item interhardware replication or population-level evidence. They do not replace earlier adverse blocks. Counts use the official benchmark key and do not by themselves establish item validity.

The exact human_aging:test:2 item was retired from the author's accepted scientific item set for question-quality reasons, not relabeled in the raw history. Its later replacement is deferred until the ongoing run finishes; it must be clearly specified before observing new outputs and applied to every profile and seed. The post-observation origin of this decision must be disclosed. No live inputs or historical raw outcomes were changed.

Continue the frozen campaign and report the next balanced blocks, retaining resource censors and adverse results. The present evidence supports local complementarity within the active panel, not uniqueness against every decoder or validation of the broader architecture.
