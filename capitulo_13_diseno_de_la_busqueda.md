# Parte III: Diseño de arquitecturas de información para espacios digitales

## Capítulo 13: Diseño de la búsqueda

> «La gente solo quiere encontrar la información que necesita. Integrar navegación y búsqueda [...] respalda mejor la forma en que las personas buscan información en la realidad. [...] Que una persona busque o explore es circunstancial. [...] Las necesidades de información dictan el método de búsqueda».  
> — **Jim Kalbach** [1]

En cualquier espacio de información digital, la mayoría de los usuarios combinan dos comportamientos fundamentales de localización: la exploración mediante el sistema de navegación y la búsqueda directa a través del motor de búsqueda interno. Ambos métodos deben coexistir y complementarse. 

Un sistema de navegación aislado solo es admisible en espacios de alcance muy reducido y contenido estático. Por el contrario, proporcionar únicamente un buscador interno resulta insuficiente: sin un sistema de navegación complementario, los usuarios no pueden construir un modelo mental del espacio ni asimilar la terminología del dominio necesaria para redactar consultas precisas.

La búsqueda es una estrategia de recuperación de información eficiente cuando los usuarios persiguen **elementos conocidos (*known items*)** que existen en el sistema y son capaces de formular una consulta textual adecuada. [2, 3] No obstante, la búsqueda es un proceso iterativo en el que, según investigaciones de Jakob Nielsen, **solo un 10% de los usuarios reformulan su consulta original** tras un intento fallido. [4]

Este capítulo aborda los siguientes temas clave:
- Desafíos de la búsqueda en un espacio de información
- Evaluación de la necesidad de un sistema de búsqueda interna
- Valor empresarial de implementar la búsqueda interna
- Optimización de la calidad de los resultados de búsqueda
- Optimización de la experiencia de búsqueda
- Patrones de diseño de interfaz de usuario de búsqueda
- Sistemas de búsqueda especializados y tecnologías avanzadas

---

### Sección 1: Desafíos de la búsqueda en un espacio de información

> «Los usuarios son increíblemente malos encontrando e investigando cosas en la Web. [...] La mayoría recurre a la búsqueda, pero no sabe cómo utilizarla».  
> — **Jakob Nielsen** [5]

La búsqueda impone exigencias operativas y cognitivas complejas [6-8]:

1. **Exigencia de conocimiento del dominio**: Para formular una consulta válida, el usuario debe conocer la terminología técnica y el alcance temático del espacio.
2. **Mayor carga cognitiva (Recuerdo frente a Reconocimiento)**: Explorar mediante navegación se basa en el *reconocimiento* de opciones visibles en pantalla; buscar exige el *recuerdo activo* y la articulación verbal de conceptos desde la memoria del usuario.
3. **Mayor coste de interacción**: Redactar una consulta textual consume tiempo, induce a errores tipográficos, exige esperar la carga de resultados y requiere escanear listados extensos.
4. **Diversidad de objetivos de búsqueda**: Desde la comprobación de un dato atómico puntual hasta exploraciones complejas de investigación o compras sin una idea prefijada.
5. **Contexto físico y restricciones del dispositivo**: Búsquedas en puestos de trabajo de escritorio frente a dispositivos móviles en movilidad con pantallas reducidas, reflejos ambientales y conectividad inestable.

---

### Sección 2: Evaluación de la necesidad de un sistema de búsqueda interna

> «[No] asuma [...] que un motor de búsqueda por sí solo satisfará todas las necesidades de información de los usuarios».  
> — **Peter Morville y Lou Rosenfeld** [9]

Antes de implementar un motor de búsqueda interno, se deben evaluar ocho dimensiones críticas [10-13]:

1. **Conocimiento del dominio y pericia de los usuarios**: Evaluar si el público objetivo domina el vocabulario necesario para formular consultas fructíferas.
2. **Modo dominante de búsqueda de información**: Determinar si predomina la localización de elementos conocidos o la exploración abierta y el descubrimiento fortuito (*serendipity*).
3. **Alcance y volumen del contenido**: Espacios con miles de páginas hacen imprescindible el buscador; espacios pequeños se gestionan mejor mediante una navegación sólida.
4. **Enfoque del contenido**: Aplicaciones transaccionales personales frente a repositorios documentales densos.
5. **Soporte de la terminología del dominio**: Existencia de metadatos estructurados, vocabularios controlados y tesauros.
6. **Coherencia estructural preexistente**: Si la arquitectura de navegación es deficiente, el buscador se convierte en una herramienta de rescate obligatoria.
7. **Frecuencia de actualización del contenido**: La publicación masiva o generación dinámica de información desborda el mantenimiento manual de índices y exige indexación automatizada.
8. **Analítica de registros de búsqueda (*Search Logs*)**: Estudiar las consultas reales revela vacíos de contenido, errores de vocabulario y nuevas necesidades de negocio.

---

### Sección 3: El valor empresarial de implementar la búsqueda interna

> «Cuando su sitio es fácil de buscar, es más probable que los clientes permanezcan en él, consuman su contenido, realicen una compra e incluso se conviertan en compradores recurrentes».  
> — **Louise Vollaire** [14]

- Entre el **30% y el 60% de los visitantes** utilizan el buscador interno, y estos usuarios tienen entre **2 y 4 veces más probabilidades de convertir** que los que solo navegan. [15-17]
- En comercio electrónico, el **43% de los compradores** recurre exclusivamente a la búsqueda y el **49% la utiliza con mayor frecuencia que la navegación**. [18]
- Según Econsultancy, encontrar con éxito el producto deseado en el buscador incrementa la probabilidad de conversión en un **80%**; sin embargo, el **41% de los usuarios fracasa en su primer intento de búsqueda** y solo la mitad lo intenta de nuevo. [19]
- Las pruebas de NN/g demuestran que el primer intento de búsqueda tiene éxito el **64% de las veces**, alcanzando un **74% tras la reformulación de consultas**. [20, 21]

---

### Sección 4: Optimización de la calidad de los resultados de búsqueda

> «La experiencia Google —una experiencia relevante, personalizada y anticipatoria— es lo que sus clientes exigen y esperan».  
> — **Andrea Polonioli** [22]

La calidad de un sistema de búsqueda depende de cuatro pilares: el contenido indexado, el algoritmo de recuperación, la interpretación de la consulta y la ordenación de los resultados. [23, 24]

#### 1. Determinación de qué indexar

> «La indexación es uno de los primeros pasos —tras el rastreo— en el complejo proceso de comprender de qué tratan las páginas».  
> — **Dave Davies** [25]

- **Indexación de elementos semánticos de contenido**: Restringir la indexación al título, cuerpo de texto, autor, URL y metadatos descriptivos, excluyendo menús y cabeceras repetitivas mediante el marcado semántico HTML5:
  - *Elementos a indexar*: `<main>`, `<section>`, `<article>`, `<summary>`.
  - *Elementos a excluir*: `<header>`, `<footer>`, `<aside>`, `<nav>`. [28-31]
- **Indexación por zonas de búsqueda (*Search zones*)**: Particionar el corpus documental por departamentos, tipología de formato, categorías temáticas o fechas para permitir búsquedas acotadas. [32]
- **Indexación Semántica Latente (LSI / LSA)**: Técnica de Procesamiento del Lenguaje Natural (NLP) que analiza la matriz documento-término basada en la hipótesis distributiva: los términos con significados análogos aparecen en contextos sintácticos y distribucionales similares. [33, 34]

#### 2. Equilibrio entre Precisión y Exhaustividad (*Precision vs. Recall*)

> «La precisión es la proporción de elementos recuperados que son relevantes para la consulta; la exhaustividad (*recall*) es la proporción de elementos relevantes que son recuperados».  
> — **Tony Russell-Rose y Tyler Tate** [35]

$$\text{Precisión} = \frac{\text{Documentos relevantes recuperados}}{\text{Total de documentos recuperados}}$$

$$\text{Exhaustividad (Recall)} = \frac{\text{Documentos relevantes recuperados}}{\text{Total de documentos relevantes en el corpus}}$$

- **Priorizar Precisión**: Genera pocos resultados de máxima exactitud; esencial en tareas de verificación de datos atómicos o compras directas.
- **Priorizar Exhaustividad**: Recupera un volumen exhaustivo de resultados aceptando ruido o menor relevancia; indispensable en investigación académica, patentes y diagnósticos médicos. [36-44]

##### Enfoques tradicionales para optimizar la precisión y la exhaustividad:
- *Para precisión*: Puntuación ponderada de palabras clave (*Bag-of-Words* / vectores de términos), modelos de aprendizaje para ordenar (*Learning-to-Rank - LTR*) y Reconocimiento de Entidades Nombradas (*Named-Entity Recognition - NER*). [45-54]
- *Para exhaustividad*: Expansión de consultas (inclusión de sinónimos, lematización y operadores booleanos) y relajación de consultas (supresión de términos no esenciales). [55]

##### Búsqueda basada en Inteligencia Artificial (LLM y NLP):
- **Modelos de lenguaje masivos (LLMs)**: Descomponen consultas en lenguaje natural generando expresiones booleanas optimizadas mediante **TF-IDF (Frecuencia de término - Frecuencia inversa de documento)**:
$$\text{tf-idf}(t, d, D) = \text{tf}(t, d) \times \log\left(\frac{|D|}{|\{d \in D : t \in d\}|}\right)$$
- **Representaciones vectoriales densas (*Dense Embeddings*)**: Codifican el significado conceptual en vectores numéricos dentro de un espacio multidimensional, recuperando coincidencias semánticas exactas sin necesidad de concordancia literal de palabras clave. [56-67]

#### 3. Refinamiento automático de consultas

> «La corrección ortográfica es imprescindible en cualquier motor de búsqueda moderno. Entre el 10% y el 15% de las consultas contienen errores ortográficos».  
> — **Daniel Tunkelang** [68]

##### Corrección ortográfica y tolerancia a erratas
- *Configuración del modelo*: Creación de un índice de n-gramas basado en la **distancia de edición (*Edit distance*)**, un modelo de lenguaje probabilístico y un modelo de errores entrenado para detectar sustituciones, transposiciones, inserciones y omisiones de caracteres.
- *Regla de presentación*:
  - Si la consulta errónea devuelve 0 resultados $\rightarrow$ Autocorregir automáticamente informando al usuario.
  - Si devuelve menos de 10 resultados o la probabilidad del término corregido es alta $\rightarrow$ Mostrar resultados de la consulta original y sugerir: *«¿Quiso decir [término alternativo]?»*. [69-78]

##### Normalización mediante Derivación (*Stemming*) y Lematización (*Lemmatization*)
- **Stemming (Derivación)**: Algoritmo heurístico rápido que suprime sufijos gramaticales para reducir las palabras a su raíz básica (*stem*). Puede provocar **subderivación (*under-stemming*)** al no unificar términos afines o **sobre-derivación (*over-stemming*)** al fusionar palabras con significados dispares.
- **Lemmatization (Lematización)**: Análisis morfológico profundo que etiqueta la categoría gramatical (*Part-of-Speech / POS tagging*) y reduce el término a su lema léxico formal válido en el diccionario, gestionando verbos irregulares y prefijos. [79-92]

##### Vocabularios controlados y metadatos
Integración de tesauros y vocabularios estructurados en el CMS para sugerir términos normalizados mediante autocompletado y casillas de expansión de consulta. [93-101]

##### Gestión de palabras vacías (*Stop Words*)
Tradicionalmente se excluían de la indexación listas de 200-300 palabras vacías (artículos, preposiciones, pronombres) para reducir el índice entre un 35% y un 45%. Los motores modernos basados en NLP indexan el corpus íntegro para preservar el análisis de sentimiento, negaciones (*no*, *sin*) e intenciones de consulta (*«Qué es...»*, *«Cómo hacer...»*). [102-108]

##### Enlace a contenidos similares
Mecanismo de búsqueda de similitud documental (*«Más contenidos como este»*) basado en la extracción de términos representativos y correlación de metadatos. [109]

---

### Sección 5: Ordenación y clasificación de resultados de búsqueda

> «La ordenación es especialmente útil para los usuarios que toman una decisión o realizan una acción. La clasificación por relevancia es más útil cuando se necesita comprender información o aprender».  
> — **Peter Morville y Lou Rosenfeld** [110]

#### Métodos de ordenación (*Sorting*):
- **Alfabética**: Ideal para directorios de personas, marcas, glosarios o catálogos (omitiendo artículos iniciales como *el*, *la*, *los*).
- **Cronológica**: Orden cronológico para agendas y eventos futuros; orden cronológico inverso (lo más reciente primero) para noticias, artículos y comunicados de prensa.
- **Numérica**: Ordenación por precios (ascendente/descendente), valoraciones o dimensiones físicas. [111-113]

#### Algoritmos de clasificación (*Ranking*):
- **Clasificación por relevancia**: Ordenación cuantitativa de mayor a menor coincidencia semántica e intencional.
- **Clasificación por frescura / novedad (*Recency ranking*)**: Ponderación temporal de contenidos publicados o actualizados recientemente (p. ej., en los últimos 30 días).
- **Clasificación por popularidad**: Impulsada por métricas de interacción histórica agregada (número de clics, tiempo de permanencia o *dwell time*, enlaces entrantes y volumen de ventas).
- **Clasificación por formato**: Priorización de páginas HTML sobre documentos binarios (PDF, hojas de cálculo). [114-125]

#### Factores determinantes tradicionales frente a modelos de IA:
- *Factores tradicionales*: Frecuencia y densidad de palabras clave, proximidad de términos, prominencia en títulos/URLs y etiquetas de metadatos manuales. [126-132]
- *Factores de IA*: Análisis lingüístico contextual, desambiguación semántica, autoridad percibida del contenido, intención del usuario, personalización geográfica y métricas de compromiso (CTR y conversiones). [133-138]

---

### Sección 6: Optimización de la experiencia de búsqueda

> «La búsqueda comienza con una necesidad de información expresada en una consulta. [...] La búsqueda es también un viaje: una exploración continua donde lo que encontramos en el camino cambia lo que buscamos».  
> — **Tony Russell-Rose y Tyler Tate** [139]

Para articular una experiencia de búsqueda óptima, deben evaluarse cinco interrogantes estratégicos:
1. **¿Cuáles son los objetivos del usuario?** (Búsqueda de un dato aislado frente a exploración investigativa profunda).
2. **¿Qué nivel de pericia poseen los usuarios?** (Búsqueda en lenguaje natural frente a operadores booleanos o formularios paramétricos avanzados).
3. **¿Cuál es el contexto de uso?** (Entorno laboral concentrado frente a dispositivos móviles con distracciones físicas).
4. **¿Qué tipología y volumen de contenido alberga el sistema?** (Contenido estructurado frente a texto plano; frecuencia de actualización del índice).
5. **¿Qué expectativas previas tienen los usuarios?** (Esperan respuestas directas sintetizadas o listados de hipervínculos estructurados). [140, 141]

---

### Sección 7: Patrones de diseño de interfaz de usuario de búsqueda

> «Los patrones de búsqueda han surgido como soluciones repetibles a problemas comunes».  
> — **Peter Morville y Jeffery Callender** [142]

#### 1. La barra de búsqueda (*Search Bar*)
Compuesta por el cuadro de entrada de texto y el botón de acción (Figura 13.1: Etsy).

##### Patrones de visibilidad en dispositivos móviles (de mayor a menor prominencia):
- **Barra visible fija por defecto**: Ubicada permanentemente en la parte superior (Figura 13.2: Amazon).
- **Icono de búsqueda interactivo**: Al pulsar el icono de lupa se despliega el cuadro de búsqueda inmediatamente debajo (Figura 13.3: UXmatters; Figura 13.4: Apple.com).
- **Acceso mediante menú hamburguesa**: La búsqueda se oculta dentro del cajón de navegación (Figura 13.5: The New York Times; Figura 13.6: Baymard Institute). [143]

#### 2. El cuadro de búsqueda (*Search Box*)
- Anchura suficiente para albergar consultas multitérmino (el 40% son de 2 palabras; el 23% de 3 palabras; el 14% de 4 o más palabras).
- Texto de marcador de posición (*placeholder*) en cursiva (p. ej., *«Buscar productos, marcas...»*) que desaparece al escribir.
- Botón de borrado rápido (*Clear button / X*) en el extremo derecho del cuadro. [144-148]

#### 3. El botón de búsqueda (*Search Button*)
Ubicado a la derecha del cuadro de texto con el rótulo explícito `Buscar` o un icono de lupa con área de contacto táctil accesible. Debe activarse igualmente mediante la tecla `Enter` / `Return`. [149, 150]

#### 4. Autocompletado (*Autocomplete*)
Despliega una lista desplegable bajo el cuadro de búsqueda con hasta **10 sugerencias en escritorio y 6 en móviles** a medida que el usuario escribe (Figura 13.7: Amazon). Permite incorporar **sugerencias acotadas por categoría (*Scoped suggestions*)** con sangrías y estilos contrastados (Figura 13.8: The Home Depot). [151-154]

#### 5. Autosugerencia (*Autosuggest*)
Recomienda consultas populares o basadas en el historial del usuario que contienen los caracteres tecleados en cualquier posición (Figura 13.9: Eileen Fisher). [155-158]

##### Megamenús de autosugerencia con contenido ampliado (Figura 13.10: Best Buy)
Combinan sugerencias textuales con imágenes de productos destacados, búsquedas en tendencia y enlaces a categorías.
*Riesgos y directrices*: Suelen ignorarse si compiten visualmente con la intención del usuario o ralentizan la carga. Si se implementan, se debe dar máxima prioridad al texto simple, limitar el número de imágenes y estructurar los bloques con encabezados inequívocos (*«Búsquedas populares»*, *«Productos recomendados»*). [159, 160]

#### 6. Búsqueda con restricción de ámbito (*Scoped Search*)
Permite limitar la consulta a una categoría o sección específica antes de ejecutarla mediante un selector desplegable (Figura 13.11: eBay; Figura 13.12: Búsqueda acotada en pedidos de Amazon).
*Regla de diseño*: La opción `Todas las categorías` debe estar seleccionada por defecto. Al iniciar una nueva búsqueda, deben restablecerse las restricciones previas para no sobre-restringir la consulta. [161-165]

#### 7. Guardado de consultas (*Save Query*)
Permite almacenar búsquedas recurrentes en entornos de datos dinámicos. [166]

---

### Sección 8: Presentación de páginas de resultados de búsqueda (SERP)

> «Muestre menos información a los usuarios que saben lo que buscan y más información a los usuarios que no están seguros de lo que quieren».  
> — **Peter Morville y Lou Rosenfeld** [167-169]

#### Elementos de contenido por resultado:
- **Imagen en miniatura (*Thumbnail*)**: A la izquierda del texto en escritorio o superior en móvil y vista de cuadrícula.
- **Título de la página**: Enlace principal visible en azul (o color corporativo) y púrpura para enlaces visitados.
- **Dirección Web (URL)**: Contexto de procedencia para usuarios técnicos.
- **Fecha de publicación**: Relevante en contenidos temporales.
- **Fragmento textual (*Snippet*)**: Resumen o extracto con los términos de búsqueda resaltados en **negrita**.
- **Tipo de documento**: Identificador visual para archivos descargables (`[PDF]`, `[XLS]`).
- **Datos estructurados de comercio electrónico**: Fotografía, nombre del producto, valoración de estrellas, precio, disponibilidad, opciones de envío y botón directo `Añadir al carrito`. [170, 171]

#### Estructura de la página de resultados (Figura 13.13: NN/g):
- **Barra de búsqueda superior**: Conserva la consulta original en el cuadro de texto para facilitar el refinamiento sin reescribir.
- **Contador de resultados**: `Resultados [1-10] de aproximadamente [###,###] resultados`.
- **Listado principal**: De 10 a 25 elementos por pantalla.
- **Controles de interacción**: Paginación, ordenación y filtrado. [173-182]

#### Mecanismos de recuperación ante consultas sin éxito:
- **Sugerencias *«¿Quiso decir...?»***: Despliegue de enlaces con correcciones ortográficas alternativas.
- **Filtrado dinámico de resultados**: Selectores desplegables o casillas de verificación para acotar por facetas (Figura 13.14: Gartner).
- **Coincidencias parciales con quorum (*Quorum-level ranking*)**: Si una consulta sobre-restringida devuelve 0 resultados, tachar términos secundarios y mostrar resultados que coincidan con la mayoría de las palabras clave. [183-186]

#### Navegación por los resultados:

##### 1. Paginación tradicional (Figura 13.15: Amazon)
Controles numéricos con botones `< Anterior` y `Siguiente >`. Reduce los tiempos de carga inicial y permite compartir URLs de resultados específicas. [187-193]

##### 2. Carga incremental bajo demanda (Botón «Cargar más resultados»)
Añade bloques de 10 a 20 resultados al final de la página actual manteniendo el contexto espacial del usuario y permitiendo regresar fácilmente hacia arriba. [194, 195]

##### 3. Desplazamiento infinito (*Infinite Scrolling*)
Carga automática al alcanzar el final de la pantalla. Adecuado para flujos exploratorios de ocio o redes sociales; desaconsejado en búsqueda orientada a objetivos al impedir el acceso al pie de página (*footer*) y dificultar la reubicación de elementos previos. [196-201]

#### Páginas sin resultados (*No-Results Pages*)

> «El esfuerzo y el ingenio que un equipo de producto invierte en la página de sin resultados es indicativo de su dedicación general al éxito del cliente».  
> — **Greg Nudelman** [202]

Una página sin resultados debe conservar la barra de búsqueda con la consulta original, notificar la ausencia de coincidencias de forma constructiva (*«Su búsqueda de [término] no produjo resultados»*) y ofrecer pautas personalizadas:
- Probar con términos más generales o sinónimos.
- Reducir el número de palabras clave.
- Verificar la ortografía.
- Proponer búsquedas populares o productos destacados. [203-206]

#### Filtrado y ordenación de resultados:
- **Filtrado facetado interactivo**: Paneles colapsables en la barra lateral izquierda o superior con casillas, selectores y deslizadores de rango numérico (Figura 13.16: REI). [207-211]
- **Ordenación por criterios mutuamente excluyentes**: Menús desplegables o botones de alternancia (*Toggle buttons*, Figura 13.17: UXmatters) para ordenar por fecha, precio o valoración. [212-216]

---

### Sección 9: Sistemas de búsqueda especializados

#### 1. Búsqueda con IA Generativa (GenAI Search)

> «La IA generativa transformará la búsqueda, el descubrimiento y la exploración de contenidos empresariales, extrayendo información de diversas fuentes mediante una potente experiencia de usuario en lenguaje natural».  
> — **Annette Jump, Anthony Bradley, Eric Goodness y Radu Miclaus** [217]

Capacidad de sintetizar respuestas directas en lenguaje natural extrayendo y resumiendo información de múltiples fuentes estructuradas y no estructuradas. [218-225]

##### Riesgos y limitaciones actuales de la GenAI:
- **Opacidad de fuentes y citas incompletas**: Dificultad para verificar la procedencia documental (solo el 51.5% de las afirmaciones generadas cuentan con respaldo bibliográfico completo).
- **Alucinaciones**: Invención de datos plausibles debido a la naturaleza probabilística de los LLMs.
- **Falta de indicación de incertidumbre**: Respuestas categóricas ante vacíos de conocimiento.
- **Amplificación de sesgos**: Reproducción de sesgos socioculturales presentes en el corpus de entrenamiento.
- **Compromiso entre eficiencia y verificabilidad**: Pérdida de diversidad informativa frente a la exploración tradicional.

##### Modelos de interfaz en GenAI:
- *Sistemas puros de Preguntas y Respuestas (Q&A)*: Interfaz conversacional tipo chatbot (Figura 13.18: Perplexity).
- *Sistemas híbridos*: Integración de síntesis generativa con listados tradicionales de resultados web (Figura 13.19: Google). [226]

#### 2. Búsqueda personalizada

> «La personalización adapta los resultados de búsqueda a las preferencias, comportamientos y ubicación geográfica de un usuario individual, aumentando la probabilidad de ofrecer contenido relevante y significativo».  
> — **Elastic** [228]

##### Proceso de personalización en tres etapas:
1. **Recopilación de datos**: Registro de interacciones, clics, consultas previas, geolocalización, idioma y dispositivo.
2. **Análisis contextual**: Detección de patrones de comportamiento y clasificación de intenciones mediante algoritmos de vecinos más cercanos (*k-Nearest Neighbor / kNN*).
3. **Presentación adaptada**: Generación y ordenación de resultados optimizados para el perfil del usuario. [227-235]

*Gestión de consultas de cabeza corta (*Short head queries*)*: Consultas genéricas de alto volumen y rentabilidad que se benefician especialmente de la personalización, incluso cuando los usuarios no han iniciado sesión. [232, 233]

*Beneficios*: Mayor relevancia contextual, anticipación de necesidades mediante búsqueda predictiva, incremento de la fidelidad de marca y accesibilidad mediante interfaces de búsqueda por voz y visual. [236-240]

#### 3. Búsqueda semántica y búsqueda vectorial (*Vector Search*)

> «La búsqueda semántica es una tecnología de motor de búsqueda que interpreta el significado de palabras y frases. Los resultados devuelven contenido que coincide con el significado de una consulta, a diferencia del contenido que coincide literalmente con las palabras de la consulta».  
> — **Elastic** [241]

- **Modelos de espacio vectorial**: Transforman textos, imágenes y consultas en vectores numéricos (*Embeddings*).
- **Algoritmo k-Nearest Neighbor (kNN)**: Calcula la distancia matemática (similitud coseno) entre el vector de la consulta y los vectores del corpus documental.
- Permite responder preguntas complejas en lenguaje natural, gestionar ambigüedades semánticas y dar soporte a la búsqueda por voz (utilizada diariamente por el 50% de los usuarios de 25 a 34 años). [242-250]

#### 4. Búsqueda facetada (*Faceted Search*)

> «Las facetas ofrecen una alternativa a las jerarquías. [...] La organización jerárquica estricta es limitante: solo hay una forma de ubicar una pieza de información. [...] Con las facetas, las categorías determinan la ubicación de un elemento [...], proporcionando múltiples puntos de acceso y mayor flexibilidad».  
> — **Jim Kalbach** [251]

Integra la navegación facetada sobre metadatos estructurados con la búsqueda textual sobre contenido no estructurado (Figura 13.21: Rosenfeld Media; Figura 13.22: Amazon).

##### Estructura de datos e índice facetado:
- **Índice invertido**: Asigna valores de facetas y términos textuales a identificadores de documentos.
- **Tabla de documentos**: Mapea cada documento con sus atributos y facetas correspondientes.

##### Directrices de diseño para facetas (Raluca Budiu):
- Limitar el número de facetas y valores para evitar la sobrecarga cognitiva.
- Asegurar que los rótulos de las facetas sean mutuamente excluyentes y posean un fuerte rastro de información.
- Priorizar facetas aplicables a la mayoría de los resultados y con distribución homogénea de valores.
- Implementar divulgación progresiva en facetas con listados extensos de valores (agrupación alfabética `A-C`, `D-F` o selección múltiple conjuntiva `AND` y disyuntiva `OR`). [252-257]

#### 5. Búsqueda avanzada y búsqueda paramétrica (*Parametric Search*)
Formularios complejos multiparámetro con lógica booleana y selectores estructurados diseñados para usuarios expertos, documentalistas, investigadores médicos o analistas legales de patentes (Figura 13.23: Catálogo de la Biblioteca del Congreso). [258-260]

---

### Sección 10: Resumen

> «La búsqueda funciona como estrategia de usuario en muchos casos. [...] Si dispone de un sistema de búsqueda bien diseñado y los usuarios buscan un elemento específico con un nombre bien definido, probablemente tendrán éxito».  
> — **Jakob Nielsen** [261]

En este capítulo has aprendido a diseñar sistemas de búsqueda interna eficaces y escalables:
- Los **desafíos cognitivos y de interacción** inherentes a la búsqueda (recuerdo vs. reconocimiento).
- La **evaluación de la necesidad** y el **retorno de inversión empresarial** de la búsqueda interna.
- La **optimización algorítmica**: indexación semántica HTML5, zonas de búsqueda, indexación semántica latente (LSI), balance de precisión vs. exhaustividad (*recall*), TF-IDF, corrección ortográfica n-gram, *stemming*, lematización y vocabularios controlados.
- Las estrategias de **ordenación (*sorting*) y clasificación (*ranking*)** por relevancia, frescura, popularidad y factores de IA.
- Los **patrones de diseño de interfaz**: barras y cuadros de búsqueda, autocompletado, autosugerencia, búsqueda acotada y páginas SERP con fragmentos enriquecidos y paginación controlada.
- El diseño constructivo de **páginas sin resultados (*no-results pages*)**.
- Los **sistemas especializados de última generación**: búsqueda generativa (GenAI) y sus riesgos de alucinación, búsqueda personalizada (kNN), búsqueda semántica vectorial y sistemas de filtrado facetado.
