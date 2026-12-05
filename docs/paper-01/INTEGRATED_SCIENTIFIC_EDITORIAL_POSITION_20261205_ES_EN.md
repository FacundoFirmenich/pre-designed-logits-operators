# TALON: prediseño, verificación local y posición científica integrada / Predesign, local verification and integrated scientific position

**Autor de TALON y de su arquitectura / Author of TALON and its architecture:** Facundo Firmenich.  
**Documento / Document:** TALON-INTEGRATION-20261205, versión / version 1.0.  
**Fecha / Date:** 2026-12-05.  
**Naturaleza / Nature:** integración científica, metodológica, bibliográfica y editorial; no modificación del operador, de las recetas, de los datos ni de los preregistros / scientific, methodological, literature and editorial integration; no modification of the operator, recipes, data or preregistrations.  
**Convención bilingüe / Bilingual convention:** exposición completa en castellano e inglés; tablas, identificadores, datos y hashes compartidos, no duplicados como nuevas observaciones / complete Spanish and English exposition, with shared tables, identifiers, data and hashes rather than duplicated observations.

## A. Castellano

### 1. Tesis, explanans y explanandum

**Tesis.** El primer artículo puede sostener una contribución autónoma sobre TALON: intervención prediseñada sobre logits, sin entrenamiento ni recalibración del operador, con propiedades estructurales explícitas y una evaluación cuyo objeto principal es la utilidad y complementariedad por jurisdicciones locales. Un router operativo no es un requisito de esa contribución.

**Explanans.** Una transformación fija de la distribución puede conservar el candidato de mayor rango y, sin truncar el soporte, cambiar las probabilidades de continuaciones alternativas. El efecto puede variar con el prefijo, el problema y el modelo aunque el diseño y sus constantes no cambien.

**Explanandum.** Identificar qué instancias rescata TALON, qué instancias pierde, frente a qué comparador, y bajo qué modelo, precisión y protocolo. La pregunta no es fabricar un campeón universal a partir de una media. La amplitud multimodelo y la conservación de resultados desfavorables son componentes del contraste, no elementos a retirar para favorecer la narrativa.

El proyecto está mejor identificado y contextualizado mediante esta integración. La revisión documental no produce nuevas generaciones ni mejora por sí misma sus resultados.

### 2. El prediseño corresponde a TALON mismo

No debe desplazarse el prediseño exclusivamente a una arquitectura madre. Los registros históricos incluyen a TALON, sus hipótesis de respuesta y la orientación a ventajas locales. El protocolo multilingüe registra en H1 la ausencia de una predicción de dominancia general, en H2 los regímenes de ventaja local y en H3 una expectativa sobre la distribución de las aristas de TALON. El mapa de propiedades complementario separa certidumbres, incertidumbres y expectativas derivadas del diseño.

La formulación correcta es **contrastar o verificar expectativas registradas antes de la ejecución correspondiente**, no presentar como inventadas a posteriori las propiedades que ya estaban registradas. Ello no convierte cada expectativa empírica en un teorema: una propiedad formal y una predicción sobre utilidad pertenecen a clases de evidencia diferentes.

Los dos archivos fueron leídos completos, con sus sidecars, desde el repositorio histórico. Sus bytes coinciden con los SHA-256 publicados:

| Fuente histórica | Bytes | SHA-256 recalculado |
|---|---:|---|
| Protocolo multilingüe V1.1 | 24.795 | 3cdf4b57bcc3b3a0485697c28662923c298da7070f6743f8dacbdd22557a58bc |
| Mapa de propiedades sumergidas V1 | 7.802 | 77943710a8adbbf2b7f94349ca8379e36b44f4874998c3b7cd170a974b00ea5a |

El historial de ambos archivos contiene el commit **174df3cde8d5358b0902db2815f6a09262f0b655**, fechado en Git el 12 de junio de 2026 a las 15:19:30 UTC. El protocolo enlaza también anclajes anteriores Phi/Nemotron. Este registro distingue cronología de integridad: un hash identifica contenido; no demuestra por sí solo ni prioridad temporal absoluta ni corrección empírica. El protocolo multilingüe cita resultados Phi anteriores, por lo que su carácter prospectivo se refiere a la ejecución que registra, no a una afirmación de que ningún experimento anterior hubiera ocurrido.

La arquitectura RDS ampliada también está registrada por separado, con fecha interna de freeze 2026-07-02. Su lectura confirma una secuencia causal y predicciones propias; no autoriza a importar su antiguo entorno NF4/T1 a la receta actual.

### 3. Inventario de atributos y alcance exacto

| Atributo de TALON | Contenido que debe preservarse | Límite o verificación pertinente |
|---|---|---|
| Intervención en inferencia pre-softmax | Opera sobre el vector de logits antes de la normalización y el muestreo finales. | Diferenciar el dominio matemático de una regla del punto de inserción en un framework. |
| Completamente training-free | No reentrena ni ajusta los pesos del modelo base. | No confundir con ausencia de ajuste empírico de hiperparámetros: son afirmaciones distintas. |
| Cero recalibración del operador | Diseño y constantes autorales preservados; no búsqueda estocástica posterior para adaptar TALON a cada modelo o resultado. | Una auditoría histórica integral de todas las implementaciones no se sustituye por un hash de un único archivo. |
| White-box del operador | Transformación, selección, constantes, protección y orden de aplicación explícitos y auditables. | White-box no implica automáticamente invertibilidad ni explicabilidad total del LLM. |
| Sin intervención intracapa | No necesita contrastar ni modificar activaciones de capas intermedias ni modificar pesos. | La ejecución normal del propio modelo sigue realizando sus capas y, si corresponde, sus bucles. |
| No truncador | Redistribuye masa mediante logits; no elimina por diseño tokens de las colas. | La propiedad se refiere al soporte admisible con logits finitos; no resucita tokens prohibidos por el modelo o el protocolo. |
| Top-1 preserve | Contrato de conservación del argmax en el punto declarado de la cadena. | No equivale a conservar la probabilidad del líder ni a muestrearlo siempre. Verificar empates, precisión de retorno y estado tras los procesadores. |
| Estático por defecto | Parámetros internos fijos, sin aprendizaje online del operador. | La transformación puede depender de los logits actuales; fijo no significa salida constante. |
| Complementario por diseño | Busca utilidad no redundante en jurisdicciones locales. | La complementariedad empírica se mide; no se garantiza que toda instancia o comparador produzca rescates. |
| Transportable sin recalibración | Misma transformación y constantes entre modelos. | Portabilidad de ejecución no implica igual utilidad, ni éxito en todos los modelos. |
| Evaluado con compresión de pesos | Permite estudiar contratos y utilidad con precisión reducida. | Separar formatos, cómputo y backend; no afirmar resistencia universal de todos los competidores o cuantizaciones. |
| Modular y parte de una arquitectura mayor | Puede integrarse con localización, cartografía y futura autoridad de selección. | Sinergia potencial no equivale a mejora integrada ya medida. |

No es científicamente correcto presentar cada atributo aislado como exclusivo mundial. Temperatura positiva, por ejemplo, también puede ser una transformación fija, training-free, no truncadora y conservadora del argmax. La originalidad debe defenderse en la transformación concreta, su conjunto de restricciones, su prediseño documentado y sus resultados no redundantes, no contando etiquetas.

### 4. Receta vigente: intocable

La autoridad documental vigente es el puntero **canon/CURRENT_OPERATOR_RECIPES.json**, que identifica **TALON_AUTHOR_RECIPES_CANON_V3_20261125**, no cualquier archivo antiguo cuyo título contenga también “V3”.

**TALON Mass Right:** temperatura externa 0,85; K=0; P=1; sin QAS en el panel principal; strength=0,7; mass_threshold=0,92; pesos izquierdo/derecho=0,65/1,2; selección mass; política right; mediana/MAD; delta tanh; robust_eps=1e-6; absolute_min_tokens=8; temperatura interna 1. Protección top-1 externa activa. El campo interno preserve_top1=false no significa ausencia del contrato: la protección efectiva está situada fuera del núcleo y debe verificarse allí.

K=0 es la convención que **desactiva Top-K**: funcionalmente no impone un recorte por número de candidatos, sobre un vocabulario finito y admisible. P=1 **desactiva el recorte adicional Top-P**. No significa que TALON sea identidad, ni que todas las probabilidades sean iguales. El baseline es único, T=1. Las semillas actuales son **64, 12, 24, 48, 96**.

Las recetas ajenas permanecen propias: Min-K τ=3/T1; Top-H α=0,4 con identidad HF5.16.1 y top_n=100 expresamente declarados; min-p=0,10/T1; p-less original sin sustituir por norm; Top-Nσ n=1 y corrección de desviación 1; eta ε=0,0006/T1; Mirostat original τ=3 bits, aprendizaje 1, μ inicial=6 y feedback del token muestreado. No se convierte Mirostat en Mirostat2 ni en una aproximación sin feedback.

La documentación antigua con K50/P0,95 se conserva como registro de una configuración de ejecución, no se reinterpreta como diseño original autoral. Cada campaña se atribuye a sus filtros efectivamente ejecutados. Este documento no modifica recetas, cuadernos, código ni resultados.

### 5. Por qué una receta fija es una fortaleza

La receta fija hace contrastable el diseño y reduce grados de libertad analíticos: evita escoger retrospectivamente un ajuste distinto para cada victoria, modelo o problema. K0/P1 evita, además, superponer truncadores externos a la redistribución no truncadora del operador. La complementariedad observada no se obtiene buscando después un mejor TALON para cada celda.

Esto **no prueba que la receta sea óptima**. Ajustes externos podrían mejorar o empeorar resultados. “Es posible que una optimización elevara el rendimiento en ciertas jurisdicciones” es una hipótesis razonable; “mejoraría con alta probabilidad” no está cuantificado por las tablas actuales. No se necesita ese contrafáctico para poner en valor los resultados del diseño fijo.

Un mini benchmark de sensibilidad puede ser útil sin cambiar TALON: ancla K0/P1, y contrastes externos K50/P1, K0/P0,95 y K50/P0,95. La comparación factorial separaría los dos filtros y su interacción. Cinco preguntas y cinco semillas darían 100 generaciones para cuatro entornos, como diagnóstico acotado, no como prueba de óptimo universal. Las instancias, criterios, acoplamiento aleatorio y tratamiento de censuras se fijarían antes de ejecutar; el análisis de preguntas ya vistas se declararía de sensibilidad, no validación ciega. **Es una propuesta no activada ni lanzada por este documento.** No redefine el resultado principal ni cambia la receta aunque aparezca otra configuración favorable. Los usuarios pueden experimentar externamente con sus propios ajustes, identificándolos como variantes.

### 6. Jurisdicciones, rescates e invariantes

Sea una celda comparable x=(modelo/revisión, pregunta, semilla, precisión, protocolo y presupuesto), y C_a(x) el indicador binario de corrección del brazo a. Un rescate TALON frente a b exige C_T(x)=1 y C_b(x)=0; el rescate inverso exige lo contrario. Complementariedad bidireccional exige ambos conjuntos no vacíos en la jurisdicción que se declara. No necesita que TALON gane el saldo agregado.

La tabla V/E/D cuenta preguntas según el número de semillas correctas de cada operador; la tabla de rescates cuenta **pares pregunta-semilla**. No son las mismas unidades. Cinco semillas no son cinco preguntas independientes. Un rescate exclusivo exige que fallen todos los comparadores nombrados y observados en esa misma celda, no todos los métodos de la literatura.

Distinguir:
1. invariantes formales del contrato, como argmax y ausencia de truncamiento;
2. expectativas registradas, como utilidad local y heterogeneidad;
3. regularidades empíricas recurrentes, como rescates bidireccionales en varios modelos;
4. nuevas hipótesis y resultados aún no medidos.

La evidencia verifica predicciones dentro de su alcance; no convierte una regularidad finita en una garantía para cualquier modelo futuro. El preregistro anticipa la orientación local, pero no se le atribuyen retrospectivamente cifras ni todos los comparadores actuales si no constan en él.

### 7. Paneles actuales y lectura sustantiva

Cuatro paneles completos: Qwen3.5-4B, Phi-4-mini-instruct, Granite4.0-micro y Gemma4-E4B-it. Cada uno tiene **238 preguntas × cinco semillas × nueve brazos = 10.710 respuestas**: 228 preguntas MMLU y diez GSM8K. No equivale a haber completado MMLU íntegro ni GSM8K íntegro. La precisión de estos cuatro paneles es FP4 de cuatro bits con doble cuantización y cómputo FP16.

Los 32 contrastes locales completos están en el anexo común. En todos se observan rescates en ambas direcciones. En particular, también aparecen cuando el balance por preguntas es desfavorable para TALON. Eso demuestra no redundancia observada en el panel; no demuestra aún un selector prospectivo que sepa anticipar qué brazo acertará.

Gemma: TALON presenta saldo V-D positivo frente a siete de los ocho comparadores y negativo frente a Top-H (5/225/8). Los rescates TALON/Top-H son 16/21. Sus aciertos totales son 721/1190 y 726/1190 respectivamente, como descriptor secundario. Es un resultado cercano a la cabecera del panel, no victoria absoluta sobre todos.

Granite: tres celdas exclusivas frente a los ocho comparadores ejecutados: GSM8K 101/semilla48, 106/64 y 107/24. No se extrapola esa exclusividad al conjunto de la literatura.

Inkling está incompleto. En una unión reciente verificada de tres segmentos se conservaron 2.119 filas únicas, sin duplicados, de 86 preguntas; no representa todo el cierre de campaña. Los pares completos de TALON muestran rescates TALON/rival 23/17 frente a baseline, 22/18 frente a eta, 22/16 frente a Mirostat y 18/12 frente a Top-Nσ, con 421/421/421/420 pares respectivamente. No son una tabla equilibrada final de todos los rivales y no autorizan todavía “ganador absoluto de Inkling”. Se conservan las respuestas anteriores de los perfiles retirados; no se sustituyen por cero ni se borran.

Los criterios primario y flexible permanecen separados sobre las mismas respuestas. No se escoge el evaluador que favorece al candidato ni se computa un fallo de infraestructura o una censura por contexto como error semántico.

### 8. Escala y diversidad arquitectónica: no confundir ejes

Separar escalabilidad intrafamilia, transferencia interfamilia, diversidad de mecanismo de secuencia, sparsity/MoE, precisión y hardware. El autor aporta antecedentes históricos de escalabilidad: se conservan como línea de evidencia a enlazar con sus cuadernos, no como una ejecución nueva ni como prueba extraída exclusivamente de los cuatro paneles actuales.

Qwen3.5-4B combina Gated DeltaNet/atención lineal y atención completa. El Granite del panel actual es **4.0-micro sin H**: su revisión 56111ae135df9c53a78c99028e7bc24035a9e979 contiene 40 capas de atención y cero expertos. La clase compartida GraniteMoeHybridForCausalLM no basta para atribuirle Mamba. **4.0-h-micro** tiene 36 capas Mamba y cuatro de atención; sus campañas previas sí existen y están documentadas en este chat.

Inkling2Mini es un transformer MoE con bucles y pesos compartidos: 24 capas almacenadas, con las 12 centrales ejecutadas tres veces. La fuente autoral declara 26,4B parámetros totales, 3,4B activos únicos y 5,4B activaciones efectivas de pesos por token. Es un eje arquitectónico contemporáneo distinto, no una arquitectura Mamba ni un modelo de solo 3,4B parámetros totales. Nuestra campaña usa un GGUF UD-Q3_K_XL y backend propio, no la misma FP4/FP16 de los cuatro paneles. No adjudicar a arquitectura sola diferencias que incluyen formato y backend.

La noticia de lanzamiento es del **20 de noviembre de 2026**. Su actualidad refuerza el interés de la prueba; no demuestra por sí misma superioridad de TALON. Ausencia de cadena de pensamiento visible tampoco significa ausencia de cómputo interno iterativo.

### 9. Granite H histórico: recuperado, separado, no obligatorio

Se recuperaron los mensajes nativos del 14 de noviembre de 2026 y el protocolo local del kernel **fjfmad/cfl-granite-h-micro-intermodel-01/1**. Registra Granite H revisión d5f01a3ea75f088947be3aae039f4ad52837dfde, 15 problemas GSM8K, diez semillas históricas 11/22/33/44/55/66/77/88/99/110, tres brazos y 450 generaciones previstas, NF4 doble cuantización con cómputo FP16.

El cierre histórico informa 450/450 salidas verificadas. Marcadores estrictos baseline/TALON/Top-H: 71/63/37; sensibilidad flexible: 108/109/94. Frente a Top-H, V/E/D estricto 8/5/2; frente a baseline 4/3/8. Es una evidencia histórica de jurisdicciones y transporte, no el mismo panel actual de 238 preguntas.

Existe además una adenda de controles Granite/Granite H cuyo freeze documenta K50/P0,95. Ello no identifica por sí solo los filtros de todas las otras corridas H. El protocolo de la primera campaña recuperada no explicita K/P en sus campos de nivel superior; la atribución efectiva debe cerrarse contra el payload y runtime exactos antes de equipararla con K0/P1.

Decisión editorial: posible referencia breve o contraste suplementario; no mezclar sus respuestas, semillas, evaluador, precisión o filtros con la matriz actual. Una campaña nueva comparable se decidirá por valor informativo y tiempo disponible, no se vuelve requisito de envío. No se borra el antecedente ni se declara que Granite H no fue ejecutado.

### 10. Revisión individual de los ocho competidores

Se comprobaron los papers originales y sus secciones de método, configuración experimental y apéndices pertinentes a modelos y selección de parámetros. No se presenta esto como una nueva demostración de todas sus pruebas matemáticas ni como un censo de toda la industria. Las versiones y localizadores están en el anexo común.

Conclusión sobre amplitud: **en seis de los ocho artículos hay al menos cuatro configuraciones de modelos contando sus ampliaciones**. Por tanto, el argumento “la mayoría solo usa uno o dos modelos” no se sostiene para este elenco. Sí es defendible comparar cantidad de familias y mecanismos, escala, precisión, constancia de receta y publicación de resultados adversos. Contar evaluadores o modelos meramente citados como nuevos generadores inflaría injustamente esos números.

Conclusión sobre calibración: hay diferencias reales. Top-H selecciona α empíricamente en 50 ejemplos de desarrollo; eta busca parámetros maximizando MAUVE; min-p explora umbrales y explicita criterios de selección. Pero **p-less original es intrínsecamente libre de hiperparámetros**, y Mirostat tiene un objetivo de sorpresa y control por feedback: no es correcto describir a todos como calibraciones estocásticas equivalentes. En Min-K, una grilla de sensibilidad no demuestra por sí sola que el valor por defecto fuera optimizado retrospectivamente.

No se identificó declaración de preregistro en los textos consultados mediante inspección del diseño y búsqueda de “prereg”/“pre-reg”. Esto se registra como **preregistro no localizado en estas fuentes**, no como prueba de que ningún autor tenga registros externos.

La mayoría de estos métodos también son training-free y auditables. Top-H define un truncamiento en probabilidades; una implementación puede escribir la máscara en logits antes del muestreo. No se lo excluye de la comparación por esa interfaz. Min-K y Top-Nσ operan explícitamente con logits y truncan; TALON conserva su diferencia no truncadora.

### 11. DoLa: coste funcional en esta campaña, no exclusión conceptual

DoLa contrasta información de capas intermedias y construye puntuaciones antes del softmax final. No entrena necesariamente pesos ni está fuera del espacio pre-softmax. Su exclusión del panel principal es una decisión operativa ante el coste temporal observado en nuestra implementación/campaña; se conservan sus resultados previos.

Su paper reporta un overhead por token de 1,01–1,08× en su propio hardware/configuración. No debe convertirse una lentitud observada aquí en una afirmación universal de que DoLa siempre tarda 30–40% más. Latencia por token, longitud de respuesta y tiempo hasta EOS son magnitudes diferentes.

La regla local de 110% del tiempo del comparador más lento, si se usa, es una evaluación nuestra de presupuesto equiparado, no receta del autor ni un límite intrínseco de DoLa. Debe definirse sin incluir retrospectivamente nuevos comparadores y mostrarse junto al resultado final no acotado cuando exista. No se generan nuevas repeticiones aleatorias simplemente cambiando la semilla de un perfil greedy.

### 12. Las tres capas del artículo

1. **Contribución del operador.** Definición exacta de TALON, constantes y propiedades por diseño; prediseño documentado; mecanismo de redistribución sin truncamiento y contrato top-1.
2. **Demostración empírica.** Jurisdicciones, victorias/empates/derrotas, rescates en ambas direcciones, pérdidas y transporte con receta fija. Distinguir resultados de recetas completas y efecto causal aislado del operador: T0,85 frente a baseline T1 no aísla por sí solo el efecto de TALON.
3. **Contexto arquitectónico existente.** TALON es un módulo de un programa mayor prediseñado. Una nota y, si ayuda, un esquema acotado permiten situarlo; no se cargan al primer artículo todos los compromisos de validación del sistema completo.

La combinación diseño + evidencia local es el argumento científico principal. La arquitectura mayor añade genealogía, modularidad y una agenda concreta, pero no presta automáticamente sus resultados ni sus posibles sinergias a TALON. No se afirma que la analogía bihemisférica esté neurocientíficamente validada por este benchmark.

### 13. Paper 2: router previsto, no condición pendiente de Paper 1

La continuación editorial propuesta es un segundo artículo sobre selección/enrutamiento. No es una idea improvisada: el registro RDS anterior ya declara una secuencia future-only: memoria previa → inferencia del router → congelación de la ruta → generación → evidencia post hoc → actualización para decisiones posteriores.

El primer artículo puede terminar en demostrar complementariedad. El segundo deberá demostrar selección prospectiva útil, abstención y tratamiento de evidencia sin fuga de información. Un oracle retrospectivo sirve para describir posibilidades, no para atribuir rendimiento ejecutable al router.

Recomendación: un párrafo en discusión indicando que existe ese diseño y una referencia al registro pertinente. Un apéndice breve solo si aclara interfaces y no desplaza la contribución. No prometer resultados del segundo artículo ni convertir su implementación en tarea obligatoria de este envío.

### 14. QAS/CAS, Z-Explorer y otras variantes: preservar sin confundir

QAS es una particularización de CAS y localiza coordenadas de intervención; no se reduce a eliminar vocabulario de salida. Fidelidad token a token, preservación distribucional, tamaño del soporte, coste de construcción, coste del operador y tiempo de generación son objetivos distintos. No transportar aceleraciones CPU o de rutas parciales como aceleración end-to-end en GPU.

Conservar las identidades históricas —convencional, GPU exacta y exact V2, y otros CAS documentados— sin inventar un “CAS genérico” que las sustituya. El nuevo candidato residual o aprendido es una variante separada; no recalibra TALON ni convierte todo el sistema en incondicionalmente training-free si incorpora un adaptador entrenado.

La propuesta residual define c*=LSE(u_B)-LSE(z_B), v_S=u_S-c*, v_B=z_B, donde u=T(z), S es el soporte QAS y B su complemento. En aritmética exacta, con conjuntos no vacíos y logits finitos, esta compensación puede conservar las probabilidades de TALON en S y su masa total en B. No prueba automáticamente top-1, identidad de tokens muestreados, utilidad semántica ni aceleración. Se conserva como candidato analítico y experimental, no como resultado de la matriz actual.

Z-Explorer tiene linajes cartográficos y exploratorios que deben identificarse por implementación. No confundir un analizador post hoc con BZ/ZX activos ni convertir un score de transformación en un score de corrección. Ni QAS ni Z son necesarios para que el primer artículo tenga una contribución autónoma sobre TALON. Su incorporación exige aporte propio medido y no desplazar el centro.

El recíproco negativo y la inversión simple conservan su procedencia y sus registros separados. Esta integración no los redefine, no los renombra como variantes con/sin truncamiento y no los añade silenciosamente al panel actual.

### 15. Candidatura a ICML y camino crítico

La contribución puede presentarse como método y hallazgo empírico dentro de la categoría General de ICML, sin necesitar demostrar toda la arquitectura ni el router. La guía oficial evalúa solidez, claridad, significancia y originalidad, incluyendo combinaciones e interpretaciones nuevas; no requiere que todo método gane universalmente.

La posición actual es prometedora y defendible como programa de artículo, **no una certificación de aceptación ni de manuscrito ya listo**. Fortalezas: prediseño trazable, objetivo local explícito, cuatro paneles completos, un modelo contemporáneo en curso, adversos conservados y comparadores múltiples. Pendientes: terminar y reconciliar Inkling, cerrar anexos reproducibles y cobertura temática, precisar magnitud/estabilidad de rescates, y mantener separados mecanismo, protocolo y evaluación. El volumen de respuestas no sustituye diversidad suficiente de preguntas y tareas.

MMLU/GSM8K seleccionados no sostienen por sí solos universalidad de tarea. HumanEval+ y otros benchmarks discutidos son extensiones posibles, no resultados ya completados. Un mini benchmark diagnóstico no sustituye validación de publicación.

Fechas oficiales comprobadas: **abstract 14 de enero de 2027; artículo completo 22 de enero de 2027, 23:59 AoE**. El 20–21 puede ser un cierre interno prudente. El abstract debe ser sustantivo, no un placeholder, y la lista de autores queda fijada en ese hito. No ampliar arquitecturas por inercia si retrasa cerrar la contribución central.

### 16. Cierre sustantivo y reglas de continuidad

El avance de este checkpoint es integrar correctamente lo ya registrado y lo observado: el prediseño pertenece a TALON; la receta K0/P1 y sus constantes siguen intactas; se conservan los contrastes favorables y desfavorables; la complementariedad es un objeto legítimo del primer artículo y el router una continuación independiente.

La revisión de competidores fortalece la comparación donde existe evidencia —por ejemplo, diferencias entre parámetros elegidos empíricamente y receta autoral fija— y elimina generalizaciones que no se sostienen, como reducir a todos los rivales a uno o dos modelos o a calibración del mismo tipo. Recuperar Granite H amplía el background sin mezclarlo con el panel actual ni atribuir a los registros recuperados un freeze que aún no se haya verificado.

Este documento es retrospectivo e integrador, no un nuevo preregistro anterior a los datos. No modifica la historia, no cambia parámetros, no autoriza selecciones post hoc como confirmación ni afirma que haya arrancado una ejecución nueva. No publica notas privadas de incidentes, credenciales ni el chat. La siguiente decisión crítica sigue siendo cerrar el Atlas con evidencia nativa y anexos trazables, manteniendo el foco editorial en TALON.

## B. English

### 1. Thesis and explanatory target

Paper 1 can make a self-contained contribution about TALON: a predesigned inference-time logit intervention, without training or empirical retuning of its operator constants, with explicit structural contracts and a primary focus on prompt-local utility and complementarity. A deployed router is not a necessary component of that contribution.

A fixed transformation can preserve the highest-ranked token while changing sampled continuations without truncating the admissible support. Its effects may vary with prefixes, tasks and models even though its design remains unchanged. The scientific target is to identify recoveries, losses and their jurisdictions, not to manufacture a universal winner by averaging them away. This integration improves identification and interpretation; it does not generate new experimental results.

### 2. TALON itself was predesigned

Predesign must not be attributed only to a larger parent architecture. The historical multilingual protocol explicitly registers local advantage as the target, rejects an expected general champion, and states directional expectations for TALON. The submerged-property map distinguishes structural commitments, uncertainty and design-derived empirical expectations.

The appropriate description is testing expectations recorded before the corresponding execution, not deriving their existence retrospectively from favorable outputs. Formal guarantees and empirical utility predictions remain distinct.

Both historical documents were read completely and matched their published SHA-256 sidecars. The shared table in section A.2 records their byte counts and exact hashes. Their file histories identify commit 174df3cde8d5358b0902db2815f6a09262f0b655, dated June 12, 2026, 15:19:30 UTC. Earlier Phi/Nemotron hash anchors are referenced separately. Hashes establish content identity, not empirical truth or absolute first-invention chronology. The multilingual protocol itself references earlier Phi experiments, so its prospective status is scoped to the execution it registers.

The separately read July 2 RDS expanded-architecture preregistration establishes additional architectural lineage and predictions. It does not replace the current TALON recipe with its historical NF4/T1 environment.

### 3. Attribute bundle and claim boundaries

The shared attribute table is part of the full bilingual specification. TALON acts in logit space before final softmax; does not train or modify the LLM's weights or internal activations; has an explicit, auditable transformation and frozen operator constants; redistributes rather than truncates probability mass; preserves top-1 at the declared contract boundary; and is static by default while still responding to current logits.

White-box does not automatically mean invertible. Top-1 preservation concerns rank, not unchanged leading probability or an obligation to sample the leader. Support preservation applies to finite, admissible logits, not previously forbidden tokens. Mathematical support and floating-point underflow must be distinguished. Fixed parameters do not imply an input-independent output.

Complementarity is a design objective; bidirectional recoveries must be measured in each declared jurisdiction. The same operator can transfer without retuning while exhibiting heterogeneous utility. Quantized execution does not establish universal quantization robustness. Modularity creates a legitimate integration opportunity, not an already demonstrated synergy gain.

Training-free, white-box, nontruncation and argmax preservation are not individually exclusive to TALON. Positive-temperature scaling shares several such properties. Novelty must be established through the actual transformation, its joint constraints, documented predesign and nonredundant effects.

### 4. Current recipe remains unchanged

The authoritative recipe pointer is canon/CURRENT_OPERATOR_RECIPES.json, pointing to TALON_AUTHOR_RECIPES_CANON_V3_20261125. An older document with “V3” in its filename must not override that pointer.

TALON Mass Right uses external temperature 0.85, K=0, P=1, no QAS in the main panel, strength 0.7, mass threshold 0.92, left/right weights 0.65/1.2, mass selection, right policy, median/MAD standardization, tanh delta, robust epsilon 1e-6, eight minimum selected coordinates, and internal temperature 1. The effective outer top-1 guard is enabled. Internal preserve_top1=false must not be mistaken for absence of the outer contract.

K=0 disables the additional Top-K filter; P=1 disables additional Top-P truncation. These settings do not make TALON an identity or the distribution uniform. There is one T1 baseline. Current seeds are 64, 12, 24, 48, 96. External competitors retain their documented author recipes as specified in the shared recipe description, including the exact original Mirostat state update and declared HF Top-H implementation identity.

Older filtered executions are preserved with their actual settings; they do not redefine the author's original design. No recipe, notebook, code, frozen result or historical preregistration is changed by this document.

### 5. Fixed-recipe testing versus optimization

Keeping one recipe reduces analyst degrees of freedom and makes the design directly testable across models and local cases. K0/P1 additionally avoids placing external truncators after a nontruncating intervention. This does not prove that the recipe is performance-optimal. Other external settings might help or hurt; no quantified probability of improvement is inferred.

A bounded sensitivity study could compare K0/P1, K50/P1, K0/P0.95 and K50/P0.95 with TALON itself untouched. Five questions and five seeds would produce 100 diagnostic generations across four environments. Instances, endpoints, random-stream handling and censoring must be fixed before execution; reused questions are a sensitivity study, not blinded confirmation. This is a proposal, not an activated or launched experiment and not permission to replace the primary recipe with a favorable result. Users remain free to create clearly labeled external variants.

### 6. Local units and kinds of invariance

A matched cell comprises model/revision, question, seed, precision, protocol and budget. A TALON-only recovery means TALON succeeds where the named rival fails; the reverse recovery is defined symmetrically. Bidirectional complementarity requires nonempty recovery sets in both directions within the specified jurisdiction and does not require a favorable overall net count.

Question-level W/T/L compares correct seed counts per question. Recovery counts compare individual question-seed outcomes. Five seeds are not five independent questions. Exclusive recovery refers only to the named, observed comparators.

Separate formal invariants, registered empirical expectations, recurrent observed patterns and new hypotheses. Finite cross-model observations do not make complementarity a theorem for every future model. The older preregistration must not be rewritten as though it had predicted every exact count or every comparator later used.

### 7. Current panels and results

Qwen3.5-4B, Phi-4-mini-instruct, Granite4.0-micro and Gemma4-E4B-it each have 238 questions, five seeds and nine arms: 10,710 responses per model. The selected questions comprise 228 MMLU items and ten GSM8K items, not the full benchmarks. All four use double-quantized FP4 weights with FP16 compute.

The shared annex contains all 32 final local comparisons. Each shows recoveries in both directions, including comparisons whose question-level balance is unfavorable to TALON. This establishes observed nonredundancy, not a prospective selector.

Gemma has a positive question-level net balance against seven of eight comparators, but not Top-H: 5 wins, 225 ties and 8 losses, with 16 TALON-only versus 21 Top-H-only recoveries. Secondary correct totals are 721 versus 726 out of 1,190. This is near the top of this panel, not an absolute win over all rivals.

Granite has three exclusive TALON cells against the eight tested comparators: GSM8K 101/seed48, 106/64 and 107/24. The exclusivity does not extend to all published methods.

Inkling remains incomplete. A verified recent three-segment union contains 2,119 unique rows over 86 questions, without duplicates; it is not the whole campaign. On matched cells TALON/rival recoveries are 23/17 against baseline, 22/18 against eta, 22/16 against Mirostat and 18/12 against Top-Nσ, with 421/421/421/420 pairs respectively. These unequal, partial cohorts cannot establish an all-comparator final winner. Previously generated results of prospectively withdrawn profiles remain evidence.

Primary and flexible scoring stay separate. Infrastructure failures and context censoring are not silently converted into semantic errors.

### 8. Scale, architecture and historical coverage

Within-family scaling, cross-family transfer, sequence-processing mechanisms, sparsity, precision and hardware are different axes. The author's historical scaling evidence should remain linked to its exact notebooks and outputs rather than being erased or claimed as new evidence from the present four-model panel.

Qwen3.5 combines Gated DeltaNet/linear attention with full attention. The current Granite4.0-micro revision has forty attention layers and no experts; a shared implementation class does not make it Mamba. Granite4.0-h-micro has thirty-six Mamba layers and four attention layers. Historical H campaigns do exist.

Inkling2Mini is a looped MoE transformer, not Mamba: 24 stored layers, with the middle twelve executed three times. Its authors specify 26.4B total parameters, 3.4B unique active parameters and 5.4B effective weight activations per token. Its November 20, 2026 release makes it a timely architecture test, not an automatic demonstration of TALON superiority. Our GGUF UD-Q3_K_XL execution differs from the four-model FP4/FP16 condition. Absence of visible chain-of-thought does not imply absence of internal iterative computation.

The recovered historical Granite H protocol concerns a distinct 15-question, ten-seed, three-arm NF4/FP16 run with 450 planned outputs. Its native closure reports strict baseline/TALON/Top-H totals of 71/63/37 and flexible totals of 108/109/94. These remain historical results, not rows in the current panel. A later two-Granite addendum explicitly contains K50/P0.95, while the first recovered protocol does not establish every effective K/P field at top level. Its exact embedded runtime must be linked before claiming equivalence to K0/P1.

Use this as a short contextual reference or supplementary contrast if appropriate. Repeating H with the current protocol is an optional schedule-dependent decision, not a new prerequisite for Paper 1.

### 9. Eight-paper competitor review

The shared literature table identifies each original article, its main and supplementary models, relevant benchmarks and parameter-selection evidence. The review concerns experimental design and implementation claims, not a new proof audit of every theorem or a census of industry.

Six of these eight articles contain at least four evaluated model configurations when extensions are included. Thus the claim that most of this comparator set used only one or two models is unsupported. Family and mechanism breadth, size, precision, fixed-recipe transport and disclosure of adverse results are more informative comparisons than an unqualified checkpoint count.

Calibration practices differ. Top-H selects alpha empirically on development outputs; eta maximizes MAUVE over candidate values; min-p explores thresholds and documents selection. Original p-less is hyperparameter-free. Mirostat uses feedback around a target surprise; Min-K sensitivity sweeps alone do not prove retrospective default optimization. No preregistration statement was located in the inspected texts or their “prereg”/“pre-reg” searches; this is a bounded search result, not proof that no external record exists.

Many comparators are also training-free and auditable. A probability-defined truncation rule may be implemented by masking logits before final sampling. TALON's nontruncating transformation remains a meaningful distinction without incorrectly excluding those interfaces.

### 10. DoLa and time

DoLa uses intermediate-layer information and constructs scores before final softmax. It remains a legitimate pre-softmax reference. Its removal from the main concurrent panel reflects observed temporal cost in our implementation/campaign, not conceptual disqualification.

The original paper reports 1.01–1.08x per-token overhead in its own setup. This must not be replaced by a universal claim based on a slower local implementation. Per-token latency, response length and time to EOS are distinct. Our optional 110% matched-time evaluation is not an author parameter, must have frozen comparator membership and should remain separate from uncapped final outcomes. Changing only a seed does not create independent stochastic replications of a greedy profile.

### 11. Three layers and the second paper

The main paper should first define TALON and its exact structural contracts, then show local empirical recoveries and losses across models under a fixed recipe, and finally place that contribution within its pre-existing larger architecture.

The current T0.85 TALON versus T1 baseline comparison is a comparison of complete recipes; it does not by itself isolate the operator's causal effect from temperature. Such attribution must be qualified or supported separately, without silently adding new controls or changing the sealed operator.

The larger architecture warrants a concise discussion paragraph and possibly a tightly scoped diagram or appendix. It does not supply unmeasured synergy claims or require the first paper to validate a bihemispheric neuroscience analogy.

A second article on routing is a concrete proposed continuation with documented RDS lineage: prior memory, routing, frozen action, generation, post-hoc evidence, and updates only for later decisions. Paper 1 may end with empirical complementarity. Paper 2 must establish prospective selection, abstention and leakage-free learning. A retrospective oracle is not an executable router result.

### 12. QAS, Z-Explorer and separate operator variants

QAS is a CAS instance that localizes intervention rather than necessarily restricting output vocabulary. Token fidelity, distributional fidelity, support size, construction cost, operator cost and full-generation latency remain distinct. CPU or partial-route speedups must not be relabeled as GPU end-to-end acceleration. Preserve conventional, GPU-exact, exact-V2 and other documented CAS identities.

The residual proposal c*=LSE(u_B)-LSE(z_B), v_S=u_S-c*, v_B=z_B is a separate analytical and experimental candidate. Under its finite-logit/nonempty-set assumptions, the scalar correction matches full-TALON probabilities in S and total mass in B. It does not establish top-1, sampled-token identity, semantic benefit or speed. A learned adapter remains distinct from training-free TALON and requires its own claims.

Post-hoc Z cartography and active BZ/ZX lineages must not be conflated. Transformation scores are not correctness measures. Neither QAS nor Z is required for the autonomous TALON contribution; inclusion requires an independently measured role. The negative reciprocal and simple inverse retain their separate provenance and are not silently renamed or added to the present panel.

### 13. ICML and substantive closure

ICML's General contribution category can accommodate a method plus local empirical findings. Evaluation is based on soundness, presentation, significance and originality rather than mandatory universal wins or a fully deployed larger architecture.

The program is promising but not acceptance-certified or automatically submission-ready. Its strengths are traceable predesign, explicit locality, four complete panels, a contemporary architecture campaign, multiple comparators and retained adverse outcomes. Complete Inkling and the reproducible local atlas, qualify mechanism/protocol attribution, and avoid treating response volume as independent task coverage. Additional benchmarks remain possible future extensions unless actually executed and verified.

Official deadlines checked: January 14, 2027 for the abstract and January 22, 2027, 23:59 AoE for the full paper. January 20–21 is a sensible internal target. The abstract must be substantive and author membership is fixed at that milestone.

This is a retrospective integration, not a preregistration predating the results. It changes no operator, recipe, historical freeze or experimental output, and does not claim that a new runtime has been launched. Private incident records, credentials and chat content are excluded. The next decisive step remains closing the native-evidence Atlas while preserving an operator-centered Paper 1 and a separate router continuation.

## C. Datos compartidos / Shared data

### C1. Comparaciones locales finales / Final local comparisons

V/E/D y W/T/L cuentan preguntas; rescates cuentan pares pregunta-semilla. Δ es TALON menos rival en aciertos de celdas emparejadas. / W/T/L counts questions; recoveries count question-seed pairs; delta is TALON minus rival on matched-cell correctness. Los datos no son nuevas inferencias / These data are not new model inferences.

| Modelo / Model | Rival | V / E / D · W / T / L (238 preguntas / questions) | Rescates TALON / TALON-only | Rescates rival / Rival-only | Δ aciertos / correct |
|---|---|---:|---:|---:|---:|
| Qwen | Baseline T=1 | 62 / 154 / 22 | 88 | 27 | 61 |
| Qwen | Top-H | 36 / 144 / 58 | 45 | 85 | -40 |
| Qwen | Min-K τ=3 | 22 / 168 / 48 | 29 | 58 | -29 |
| Qwen | min-p 0,10 | 37 / 165 / 36 | 48 | 44 | 4 |
| Qwen | p-less | 31 / 151 / 56 | 37 | 78 | -41 |
| Qwen | Top-nσ | 22 / 182 / 34 | 33 | 43 | -10 |
| Qwen | Eta | 62 / 154 / 22 | 87 | 28 | 59 |
| Qwen | Mirostat original | 62 / 154 / 22 | 88 | 27 | 61 |
| Phi | Baseline T=1 | 54 / 162 / 22 | 80 | 28 | 52 |
| Phi | Top-H | 37 / 146 / 55 | 53 | 79 | -26 |
| Phi | Min-K τ=3 | 31 / 167 / 40 | 45 | 47 | -2 |
| Phi | min-p 0,10 | 29 / 181 / 28 | 45 | 37 | 8 |
| Phi | p-less | 31 / 152 / 55 | 40 | 74 | -34 |
| Phi | Top-nσ | 46 / 168 / 24 | 67 | 30 | 37 |
| Phi | Eta | 54 / 162 / 22 | 80 | 28 | 52 |
| Phi | Mirostat original | 53 / 163 / 22 | 79 | 28 | 51 |
| Granite | Baseline T=1 | 46 / 158 / 34 | 65 | 43 | 22 |
| Granite | Top-H | 27 / 158 / 53 | 42 | 94 | -52 |
| Granite | Min-K τ=3 | 25 / 168 / 45 | 36 | 66 | -30 |
| Granite | min-p 0,10 | 30 / 174 / 34 | 40 | 48 | -8 |
| Granite | p-less | 24 / 160 / 54 | 36 | 94 | -58 |
| Granite | Top-nσ | 40 / 165 / 33 | 55 | 42 | 13 |
| Granite | Eta | 46 / 158 / 34 | 64 | 43 | 21 |
| Granite | Mirostat original | 45 / 159 / 34 | 64 | 43 | 21 |
| Gemma | Baseline T=1 | 17 / 207 / 14 | 32 | 19 | 13 |
| Gemma | Top-H | 5 / 225 / 8 | 16 | 21 | -5 |
| Gemma | Min-K τ=3 | 14 / 215 / 9 | 30 | 16 | 14 |
| Gemma | min-p 0,10 | 15 / 209 / 14 | 32 | 22 | 10 |
| Gemma | p-less | 7 / 225 / 6 | 19 | 14 | 5 |
| Gemma | Top-nσ | 15 / 210 / 13 | 33 | 18 | 15 |
| Gemma | Eta | 16 / 209 / 13 | 35 | 19 | 16 |
| Gemma | Mirostat original | 17 / 207 / 14 | 33 | 19 | 14 |

### C2. Papers originales: cobertura y selección / Original papers: coverage and parameter selection

| Método / Method · versión / version | Modelos generadores y ampliaciones / Generator models and extensions | Selección y evidencia metodológica / Selection and methodological evidence | Localizadores / Locators |
|---|---|---|---|
| Top-H · 2509.02510v2 | 3 principales: Llama3.1-8B, Qwen2.5-3B, Phi3-Mini; + Llama3.3-70B: 4 total. / 3 main + one large extension. | α se elige con 50 muestras de desarrollo, grilla 0,1–0,9/paso0,05; α0,4. / Empirical development selection. | §6.1, §6.2, App.C2/C5; [paper](https://arxiv.org/html/2509.02510v2) |
| Min-K · 2604.11012v1 | Llama3-8B/70B y Qwen3-4B/30B: 4. / Four checkpoints, two families. | Grilla τ/T1–10 y justificación de τ3; sensibilidad no equivale automáticamente a optimización retrospectiva. / Sensitivity plus default rationale. | §4, §5.4, App.B/G; [paper](https://arxiv.org/html/2604.11012v1) |
| min-p · 2407.01082v8 | Al menos 6 modelos/tamaños directos: Mistral7B/123B y Llama1B/3B/8B/70B; ablation OpenChat reutilizada, separada. / At least six directly evaluated model/size configurations, reused OpenChat ablation separate. | Umbrales0,05/0,1 y otros; criterios empíricos y tablas de mejores ajustes. / Threshold sweeps and empirical selection described. | §5.1/5.2, App.A2/B1/B2/B6/C3; [paper](https://arxiv.org/html/2407.01082v8) |
| p-less · 2509.23234v6 | 3 principales Llama2-7B, Mistral7B, Llama3-70B; + DeepSeek-R1-Distill-Qwen7B: 4. | Original sin hiperparámetros; variantes y generalización Rényi estudiadas aparte. / Original is hyperparameter-free; variants are distinct. | §4, App.C1/C5/C7; [paper](https://arxiv.org/html/2509.23234v6) |
| Top-Nσ · 2411.07641v1 | Un principal: Llama3-8B-Instruct. / One principal model. | n1 recomendado con motivación empírica y discusión de sensibilidad; cuatro tareas de razonamiento. / Empirical n1 recommendation. | §4.1 y PDF p.5/8; [paper](https://arxiv.org/pdf/2411.07641v1) |
| eta · 2210.15191v1 | Cuatro GPT2:124M,355M,774M,1,5B; una familia. / Four sizes of one family. | Barrido por modelo maximizando MAUVE, 2–5 semillas de validación y cinco de test. / Explicit validation/test selection. | §5.1, Tabla1; [paper](https://arxiv.org/pdf/2210.15191v1) |
| Mirostat · 2007.14966v2 | GPT2-117M principal; análisis adicional de tamaños GPT2 y CTRL, sin equipararlo a un panel uniforme. / One principal model plus explicitly differentiated diagnostics. | Feedback hacia sorpresa objetivo; varios τ, evaluación humana favorece≈3. No es aprendizaje de pesos. / Feedback target rather than LLM training. | §5/5.2/5.4, Fig3d, App.F; [paper](https://arxiv.org/pdf/2007.14966v2) |
| DoLa · 2309.03883v2 | Llama7/13/33/65B; MPT7B; GPT2Medium:6, con roles distintos. / Four main sizes plus two distinct appendices. | Buckets elegidos con validación; selección dinámica de capa; α0,1, repetición1,2. / Validation-chosen buckets and dynamic layer contrast. | §2.2/3.1/4.2, App.G/N; [paper](https://arxiv.org/html/2309.03883v2) |

**Unidad de conteo / Counting unit:** checkpoint/modelo/tamaño generador distinto, no juez, comparador auxiliar o paper citado; los análisis y extensiones no implican igual cobertura de todas las tareas. / A distinct generator checkpoint/model/size, not a judge or merely cited model; extensions do not imply uniform task coverage.

### C3. Matriz de evidencia / Evidence matrix

| Afirmación / Claim | Estado / Status | Consecuencia / Consequence |
|---|---|---|
| La orientación local de TALON está registrada antes de la campaña actual. / TALON's local orientation was recorded before the current campaign. | DOCUMENTALMENTE VERIFICADA / DOCUMENTARILY VERIFIED | Citar el registro exacto, no atribuirlo a una reconstrucción posterior. / Cite the actual record. |
| K0/P1 es la receta vigente. / K0/P1 is current. | CANON VIGENTE VERIFICADO / CURRENT CANON VERIFIED | No cambios en este documento. / No changes here. |
| Hay rescates en ambas direcciones en los32 contrastes completos. / Both-direction recoveries in all32 complete contrasts. | OBSERVADO EN ESTE PANEL / OBSERVED IN THIS PANEL | No implica garantía universal ni selector. / No universal guarantee or selector implied. |
| TALON gana a todos en Gemma. / TALON beats all Gemma comparators. | NO SOSTENIDO / NOT SUPPORTED | Top-H conserva ventaja pequeña. / Top-H retains a small advantage. |
| Inkling tiene un ganador final absoluto. / Inkling has a final absolute winner. | AÚN NO ADJUDICABLE / NOT YET ADJUDICABLE | Campaña incompleta, perfiles/censuras preservados. / Incomplete campaign. |
| Los rivales mayoritariamente usan1–2 modelos. / Most rivals use1–2 models. | NO SOSTENIDO PARA ESTE ELENCO / NOT SUPPORTED FOR THIS SET | Comparar familias, mecanismos y diseño, no esa generalización. / Compare actual design dimensions. |
| Ningún rival es libre de calibración. / No rival is free from calibration. | NO SOSTENIDO / NOT SUPPORTED | p-less original es un contraejemplo relevante. / Original p-less is a relevant counterexample. |
| El conjunto exacto TALON es único mundialmente. / TALON's exact bundle is globally unique. | NOVEDAD A ADJUDICAR CONTRA FÓRMULAS / NOVELTY REQUIRES FORMULA-LEVEL COMPARISON | Los ocho papers no constituyen un censo mundial exhaustivo. / Eight papers are not a worldwide census. |
| Existe antecedente Granite H. / Granite H historical run exists. | PROTOCOLO Y CIERRE NATIVO RECUPERADOS / PROTOCOL AND NATIVE CLOSURE RECOVERED | Mantenerlo separado hasta cerrar identidad efectiva. / Keep it separate pending full effective-protocol linkage. |
| Paper1 necesita un router validado. / Paper1 needs a validated router. | NO ES REQUISITO DE SU TESIS / NOT REQUIRED BY ITS THESIS | Router como continuación concreta, no condición de publicación. / Router as distinct continuation. |

## D. Fuentes, lectura y custodia / Sources, reading and custody

- [Repositorio histórico CFL](https://github.com/FacundoFirmenich/cfl_logitsprocessors), revisado en commit d903f1b76054ec4caabcddb8847955ac42eb1a5c.
- [Protocolo multilingüe en commit histórico](https://github.com/FacundoFirmenich/cfl_logitsprocessors/blob/174df3cde8d5358b0902db2815f6a09262f0b655/PREREG_TALM_TALON_NATIVE_MULTILINGUAL_MATRIX_V1_1_LINGUISTIC_PREEXEC.md).
- [Mapa de propiedades en commit histórico](https://github.com/FacundoFirmenich/cfl_logitsprocessors/blob/174df3cde8d5358b0902db2815f6a09262f0b655/SUBMERGED_PROPERTY_MAP_NATIVE_MULTILINGUAL_TALM_TALON_V1.md).
- [RDS ampliado](https://github.com/FacundoFirmenich/cfl_logitsprocessors/blob/d903f1b76054ec4caabcddb8847955ac42eb1a5c/preregistrations/2026-07-02-rds-expanded-architecture-v1.0/RDS_EXPANDED_ARCHITECTURE_PREREGISTRATION_v1.0.md), leído completo, 14.015 bytes, SHA-256 f6024181bc6280ae84c74ebf8ee07db4de99f1a89a0242a1562d1632a5ea10ef.
- [Canon vigente de recetas](https://github.com/FacundoFirmenich/pre-designed-logits-operators/blob/c303df32e842b7a1f09ab1e1d65499d8c6a88bf7/canon/recipes/v3/39_CANON_RECETAS_AUTORES_Y_TALON_V3_20261125_ES_EN.md), leído completo; fuente JSON identificada por el puntero.
- Paneles Qwen/Phi: tablas nativas verificadas,238 preguntas y2.142 filas pregunta-operador por modelo, cada una con cinco etiquetas de semilla. / Verified native tables,238 questions and2,142 question-operator rows per model, with five labeled seeds.
- Granite: paquete completo GRANITE_10710_COMPLETE_RESULTS_AND_LOCAL_ATLAS_e66c660923d088fc.zip,5.435.192 bytes; SHA-256 e66c660923d088fc703639c181fcdf17b23aef1d04b6000881365497b72ec6c1; REPORT.json leído completo y verificado.
- Gemma: paquete terminal SHA-256 3ff3095adbadd655c8ca543b2ae2bca03ec1ab1274c05f37b16cca46fb69362f;10.678 filas actuales más32 padres preservados,10.710 claves únicas. / Current rows plus preserved parents, not a truncated final count.
- Los anexos crudos y recibos privados mantienen su custodia separada. Este documento no hace públicos sus contenidos ni sustituye la entrega pregunta por pregunta. / Raw appendices and private receipts remain separately held; this document does not publish their contents or replace question-level delivery.
- Granite H histórico: protocolo y recibo locales originales; cierre nativo del chat de2026-11-14 y nota PAPER01_CONTRASTE_GRANITE_ES_EN.md. Estos son antecedentes recuperados, no una nueva reejecución. / Recovered original protocol, receipt and native closure, not a new execution.
- [Arquitectura oficial Inkling2Mini](https://thinkingmachines.ai/news/inkling-2-mini/); [configuración en revisión usada](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/7a67ae2314b44ef05c87fd1d4d311c58aaeb18f6/config.json).
- [Configuración del Granite actual](https://huggingface.co/ibm-granite/granite-4.0-micro/blob/56111ae135df9c53a78c99028e7bc24035a9e979/config.json); [GraniteH](https://huggingface.co/ibm-granite/granite-4.0-h-micro); [Qwen3.5](https://huggingface.co/Qwen/Qwen3.5-4B).
- [ICML2027: llamada oficial](https://icml.cc/Conferences/2027/CallForPapers), [fechas](https://icml.cc/Conferences/2027/Dates), [tipos de contribución](https://icml.cc/Conferences/2027/ContributionTypes), [criterios de revisión](https://icml.cc/Conferences/2027/ReviewerInstructions).
- [Implementación HF de procesadores de logits](https://huggingface.co/docs/transformers/main/en/internal/generation_utils), usada para distinguir dominio de la regla e interfaz de aplicación; no reemplaza el pin de la implementación efectivamente ejecutada.

**Corte / Cutoff:** verificaciones documentales y resultados disponibles en este chat a2026-12-05. No se afirma cierre de Inkling ni activación de un nuevo experimento. / Documentary verification and results available in this task as of2026-12-05; no claim of completed Inkling or newly activated experiments.
