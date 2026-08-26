# Parte II: Fundamentos de la Estrategia de Arquitectura de Información

## Capítulo 7: Clasificación de la información

> «No hay nada más básico que la categorización para nuestro pensamiento, percepción, acción y habla».  
> — **George Lakoff** [1]

Clasificar y organizar las cosas forma parte de la naturaleza humana. Esta cualidad nos ayuda a comprender nuestro entorno, así como a identificar y localizar lo que necesitamos.

La clasificación sistemática del contenido de un espacio o producto de información digital permite agrupar elementos afines en categorías lógicas y dotar al espacio de una estructura coherente. Al etiquetar con claridad las categorías que representan los conceptos, objetos y entidades del sistema, se facilita que los usuarios exploren y busquen la información requerida. La manera en que organizas y comunicas las relaciones entre los objetos de contenido influye de forma directa en cómo los usuarios comprenden el espacio de información, en su percepción del alcance del contenido y en la imagen de la marca.

En este capítulo abordaremos los conocimientos fundamentales para clasificar la información en entornos digitales:

- Principios, objetivos y desafíos de la clasificación de la información
- Funciones de los distintos tipos de metadatos y ejemplos de esquemas de metadatos
- Enfoques prácticos para la creación de vocabularios controlados: anillos de sinónimos, archivos de autoridad, taxonomías, tesauros, ontologías, redes semánticas y esquemas de clasificación facetada
- Procesos paso a paso para el desarrollo y gobierno de vocabularios controlados
- La clasificación social y las folcsonomías [2]

---

### Sección 1: Principios, objetivos y desafíos de la categorización de la información

#### Principios de categorización de la información
En su obra *Cognition and Categorization*, **Eleanor Rosch** formula dos principios fundamentales:

1. **Economía cognitiva (*Cognitive Economy*)**: El objetivo de cualquier sistema de categorización es «proporcionar la máxima información con el menor esfuerzo cognitivo». Al asignar un objeto a una categoría, se declara su similitud con los demás miembros de ese grupo y su diferencia respecto a los externos. Es preferible limitar las categorías a aquellas con atributos altamente relevantes y representativos en lugar de proliferar categorías hiperespecíficas.
2. **Estructura del mundo percibido (*Perceived World Structure*)**: Las personas perciben los objetos del mundo como información estructurada cuyas combinaciones de atributos no son arbitrarias ni impredecibles. Por ello, los usuarios esperan que el contenido digital posea una organización lógica y predecible. [3]

##### Niveles de categorización:
- **Categorías de nivel básico (*Basic-level categories*)**: Son las categorías primarias y tangibles que las personas aprenden y reconocen desde la infancia (por ejemplo, *perro* o *gato*). Representan el nivel más inclusivo en el que una única imagen mental abstracta puede ilustrar a todos sus miembros.
- **Categorías superordinadas (*Superordinate categories*)**: Niveles más abstractos y amplios que engloban categorías básicas (por ejemplo, *animal*).
- **Categorías subordinadas (*Subordinate categories*)**: Subtipos muy específicos dentro de una categoría básica (por ejemplo, *Golden Retriever*).

Para un espacio de información, el nivel básico de categorización debe ser el nivel más abstracto que conserve una correspondencia directa con la estructura del mundo real percibida por los usuarios. [4, 5]

---

#### Objetivos clave de la clasificación de la información
1. **Respaldar la localizabilidad (*findability*) y la navegación**: Estructurar y etiquetar el contenido para permitir que los usuarios naveguen intuitivamente por la jerarquía y reconozcan las rutas hacia su objetivo.
2. **Mejorar la recuperación de resultados de búsqueda**: El etiquetado consistente con metadatos permite a los motores de búsqueda identificar la pertenencia categórica y aprovechar relaciones semánticas (sinónimos y términos relacionados) para recuperar resultados pertinentes que no coincidan de forma literal con la consulta. [6]

---

#### Desafíos de la categorización de la información
En *Information Architecture for the World Wide Web*, Peter Morville y Lou Rosenfeld identifican cuatro obstáculos esenciales:

1. **Ambigüedad**: El lenguaje humano es intrínsecamente polisémico y dependiente del contexto. Las fronteras entre categorías abstractas suelen solaparse, existiendo siempre elementos centrales y periféricos.
2. **Heterogeneidad**: Los espacios digitales integran objetos dispares en granularidad, formatos y tipos de medios (documentos, tablas, vídeos, aplicaciones), dificultando la aplicación de un esquema único universal.
3. **Diferencias de perspectiva**: Los indexadores y los usuarios poseen conocimientos previos y modelos mentales variados, lo que genera discrepancias sobre la pertenencia de un objeto a una categoría o la idoneidad de una etiqueta.
4. **Política interna corporativa**: Las divisiones departamentales y las prioridades divergentes dentro de una organización suelen provocar fricciones al decidir cómo clasificar y rotular la información. [7-10]

---

### Sección 2: Metadatos y esquemas de metadatos

> «Los metadatos bien estructurados ayudan a los publicadores a identificar, organizar, utilizar y reutilizar el contenido de maneras significativas para sus audiencias clave».  
> — **Kristina Halvorson** [11]

Los metadatos son datos estructurados que describen los atributos de los objetos de contenido, definiendo sus características y sus relaciones lógicas. La adopción de un enfoque guiado por metadatos (*metadata-driven approach*) respaldado por un sistema de gestión de contenidos (CMS) permite automatizar la organización, la generación de enlaces contextuales y la presentación dinámica de la información. [12-15]

---

#### Tipos de metadatos

##### Según Peter Morville y Lou Rosenfeld:
- **Metadatos descriptivos**: Describen la naturaleza y temática del objeto (título, descripción, autor, tema, palabras clave, audiencia, tipo de contenido). Tienen el mayor impacto en la búsqueda y navegación.
- **Metadatos estructurales**: Definen la arquitectura interna del objeto (secciones, subsecciones, campos, bloques reutilizables), permitiendo la publicación multicanal.
- **Metadatos administrativos**: Gestionan el flujo de trabajo y el gobierno del contenido (unidad de negocio, creador, fechas de publicación y caducidad, estado del ciclo de vida: *borrador, en revisión, aprobado, publicado, archivado*). [16, 17]

##### Según Ann Rockley, Pamela Kostur y Steve Manning (*Unified Content Strategy*):
- **Metadatos de categorización**: Taxonomía formal aplicada para agrupar contenidos en clases homogéneas.
- **Metadatos de elementos**:
  - *Metadatos de reutilización*: Reglas de reutilización y canales válidos.
  - *Metadatos de recuperación*: Atributos para la búsqueda (título, tema, nivel de seguridad).
  - *Metadatos de seguimiento*: Estado del flujo editorial y aprobaciones. [18]

##### Según Bob Boiko (*Content Management Bible*):
- **Metadatos de estructura**: Elementos (títulos, párrafos), componentes, nodos (páginas), publicaciones y grupos de publicaciones.
- **Metadatos de formato**: Especificaciones de renderizado visual independientes del contenido.
- **Metadatos de acceso**: Estructuras jerárquicas y secuenciales de navegación.
- **Metadatos de gestión**: Control administrativo del ciclo de vida.
- **Metadatos de inclusión**: Especificaciones para embeber contenidos externos en recursos internos. [19]

##### Otros tipos de metadatos especializados:
- **Metadatos intrínsecos (Christina Wodtke)**: Formato técnico del archivo (HTML, PDF, JPG), peso y dimensiones. [20]
- **Metadatos sociales**: Identifican la procedencia de publicaciones en redes sociales, etiquetas libres (*hashtags*), autor, hora y respuestas en hilos. [21]
- **Metadatos embebidos (IPTC)**: Información incrustada directamente en archivos binarios (fotos, vídeos) que incluye titular, pie de foto, autor, derechos y geolocalización. [22]
- **Metadatos facetados**: Conjunto de dimensiones jerárquicas o planas ortogonales que describen aspectos complementarios de un objeto para posibilitar la búsqueda y navegación facetada. [23-25]

---

#### Esquemas de metadatos

Un esquema de metadatos es un conjunto formal y normalizado de atributos definidos para describir objetos en un espacio de información.

##### 1. Conjunto de elementos de metadatos Dublin Core (Dublin Core Metadata Element Set)
Estándar internacional ampliamente adoptado para recursos digitales:
- `Title` (Título)
- `Subject` (Tema o materia)
- `Description` (Descripción)
- `Creator` (Creador / Autor)
- `Publisher` (Editor / Entidad publicadora)
- `Contributor` (Colaborador)
- `Date` (Fecha)
- `Type` (Tipo de contenido)
- `Format` (Formato o medio físico/digital)
- `Identifier` (Identificador único / URI)
- `Language` (Idioma)
- `Source` (Fuente de origen)
- `Relation` (Relación con otros recursos)
- `Coverage` (Cobertura geográfica o temporal)
- `Rights` (Derechos de autor y licencias) [27, 28]

##### 2. Esquema de metadatos embebidos IPTC (Embedded Metadata Manifesto)
- `Headline` (Titular del recurso)
- `Caption` (Pie de foto o descripción visual)
- `Creator and Web site` (Autor y sitio web)
- `Date created` (Fecha de captura/creación)
- `Credit line` (Línea de crédito)
- `Copyright owner` (Titular de los derechos)
- `Copyright notice` (Aviso legal de derechos reservados)
- `Location` (Ubicación geográfica representada) [32]

##### 3. Schema.org
Iniciativa comunitaria que proporciona vocabularios estructurados compartidos para optimizar el indexado semántico por motores de búsqueda comerciales.

---

### Sección 3: Vocabularios controlados

> «Es esencial utilizar el lenguaje de los usuarios y hacerlo de forma consistente. La herramienta que utilizamos para hacer cumplir esa consistencia se llama vocabulario controlado».  
> — **Jesse James Garrett** [33]

Un vocabulario controlado es un subconjunto restringido y normalizado de términos del lenguaje natural diseñado para eliminar la **ambigüedad** (homógrafos) y la **sinonimia**.

#### Tipos de términos y relaciones semánticas:
- **Términos preferidos (*Preferred Terms - PT*)**: Términos canónicos elegidos para representar unívocamente un concepto. Incluyen notas de alcance (*Scope Notes - SN*) para clarificar su uso.
  - Sintaxis: `[PT] USE FOR (o UF) [VT1, VT2...]`
- **Términos variantes (*Variant Terms - VT*)**: Sinónimos, cuasisinónimos, acrónimos y variantes ortográficas que remiten al término preferido (relación de equivalencia).
  - Sintaxis: `[VT] USE [PT]`
- **Términos más amplios (*Broader Terms - BT*)**: Conceptos superordinados en una jerarquía (relación jerárquica padre-hijo).
- **Términos más específicos (*Narrower Terms - NT*)**: Conceptos subordinados en una jerarquía (relación jerárquica hijo-padre).
- **Términos relacionados (*Related Terms - RT*)**: Conceptos afines vinculados por asociaciones horizontales no jerárquicas (relación asociativa).

#### Criterios de justificación (*Warrants*):
1. **Justificación literaria (*Literary warrant*)**: Frecuencia de uso del término en la literatura especializada, glosarios y diccionarios del sector.
2. **Justificación de usuario (*User warrant*)**: Lenguaje real utilizado por los usuarios objetivo en consultas de búsqueda y pruebas de UX.
3. **Justificación organizacional (*Organizational warrant*)**: Terminología interna estándar acordada por expertos de la empresa. [34-42]

---

#### Tipologías de vocabularios controlados

```
                        [ Complejidad y Rigor Semántico ]
   Baja                                                                Alta
  ──────┬────────────────┬──────────────┬─────────────┬──────────────┬──────►
     Anillos de      Archivos de   Taxonomías     Tesauros     Ontologías y
     sinónimos       autoridad                                Redes semánticas
```

#### 1. Anillos de sinónimos (*Synonym Rings*)
Listas planas de términos equivalentes (sinónimos, acrónimos, faltas ortográficas habituales) conectadas al motor de búsqueda para expandir automáticamente las consultas de los usuarios sin intervenir en la indización manual. Mejoran la exhaustividad (*recall*). [43-47]

#### 2. Archivos de autoridad (*Authority Files*)
Índices que determinan la forma canónica de un nombre o concepto mediante referencias cruzadas:
- *Archivos de autoridad de nombres*: Personas, organizaciones, lugares, productos.
- *Archivos de encabezamientos de materia*: Temas formalizados (por ejemplo, *LCSH*, *MeSH*, *VIAF*). [48-56]

#### 3. Taxonomías
Estructuras jerárquicas descendentes basadas en relaciones padre-hijo con principio de herencia:
- *Relación género/especie* (*Broader/Narrower*): «Un roble es un tipo de árbol».
- *Relación de instancia* (*Instance-of*): «Bangalore es una instancia de ciudad».
- *Relación todo/parte* (*Whole/Part*): «California es parte de Estados Unidos».
- *Polijerarquías*: Permiten que un mismo término posea múltiples padres cuando su clasificación conceptual lo exige (por ejemplo, «Piano» bajo instrumentos de cuerda y de percusión). [57-66]

#### 4. Tesauros
Redes semánticas integradas en bases de datos que gestionan sinónimos, jerarquías (BT/NT) y relaciones asociativas (RT) recíprocas (simétricas o asimétricas), acompañadas de notas de alcance (SN):
- *Tesauros clásicos*: Soportan indización manual, navegación jerárquica y búsqueda semántica.
- *Tesauros de indización*: Orientados a guiar la asignación homogénea de metadatos por los documentalistas.
- *Tesauros de búsqueda*: Orientados a expandir consultas en bases de datos de texto libre. [67-70]

#### 5. Ontologías
Especificaciones formales y legibles por máquina que modelan dominios complejos mediante clases, propiedades, axiomas y reglas de inferencia. Utilizan estándares como RDF, RDF-S y OWL mediante tripletas sujeto-predicado-objeto:

| Relación | Sujeto | Predicado | Objeto |
| :--- | :--- | :--- | :--- |
| **Equivalencia** | Felino | Es sinónimo de | Gato |
| **Jerárquica** | Gato | Es un tipo de | Mascota |
| **Asociativa** | Perro | Es otro tipo de | Mascota |

*Tabla 7.1: Ejemplos de tripletas sujeto-predicado-objeto.* [71-76]

#### 6. Redes semánticas (*Semantic Networks / Knowledge Graphs*)
Grafos dirigidos compuestos por **nodos** (conceptos o entidades) y **arcos** etiquetados (relaciones lógicas como *Is-a*, *Has-a*, *Inst*, *Part-of*):

*Figura 7.1: Representación gráfica de una red semántica (Wikimedia Commons).* [78-84]

#### 7. Clasificación facetada (*Faceted Classification*)
Sistema multidimensional donde los objetos se describen mediante propiedades independientes pertenecientes a facetas ortogonales (temas, autores, formatos, precios, fechas). Permite al usuario filtrar la información en cualquier orden arbitrario.

##### El proceso de 8 pasos para el análisis de facetas:
1. Recopilar una muestra representativa de objetos de contenido.
2. Redactar descripciones textuales breves y homogéneas de cada objeto.
3. Extraer una lista preliminar de conceptos indizables.
4. Descomponer conceptos compuestos en partes elementales.
5. Crear y refinar las categorías o facetas principales mutuamente excluyentes.
6. Organizar listas de términos preferidos bajo cada faceta.
7. Estructurar el esquema taxonómico o facetado final.
8. Revisar y clasificar el corpus de contenidos conforme al esquema. [85-94]

---

### Sección 4: Proceso de desarrollo de un vocabulario controlado

El diseño de un vocabulario controlado sigue un proceso iterativo en 12 pasos:

1. **Investigación y análisis de usuarios**: Descubrir la terminología del usuario mediante entrevistas y pruebas de *card sorting*.
2. **Aprendizaje a partir de analítica de datos**: Analizar los términos reales tecleados en los registros de búsqueda interna (*search logs*).
3. **Análisis de contenido**: Extraer los conceptos nucleares mediante inventarios y entrevistas con propietarios de contenido.
4. **Definición de la estrategia del vocabulario controlado**: Determinar el nivel de rigor requerido y construir una **Matriz de metadatos** (vocabulario, descripción, términos de ejemplo, alcance, prioridad, costo, restricciones temporales y mantenimiento).
5. **Recopilación de términos en una Matriz de terminología**: Registrar términos candidatos con su significado, fuente, condición de término preferido, variantes, términos jerárquicos y notas de alcance.
6. **Elección del tipo de vocabulario controlado**: Seleccionar entre anillos de sinónimos, taxonomías, tesauros o esquemas facetados según la complejidad del dominio.
7. **Definición y agrupación de términos preferidos**: Normalizar términos según la norma **ANSI/NISO Z39.19-2005**:
   - *Categoría gramatical*: Preferir sustantivos frente a verbos o adjetivos.
   - *Número*: Plural para sustantivos contables (*libros, bibliotecas*) y singular para sustantivos conceptuales (*diseño, verdad*).
   - *Ortografía y mayúsculas*: Reglas estrictas y consistentes.
   - *Desambiguación*: Uso de calificadores entre paréntesis: `plomo (metal)`, `plomo (verbo)`.
8. **Identificación de términos variantes**: Incorporar sinónimos, cuasisinónimos, acrónimos y erratas frecuentes.
9. **Identificación de términos más amplios (BT) y más específicos (NT)**: Modelar la jerarquía taxonómica o polijerarquía.
10. **Identificación de términos relacionados (RT)**: Establecer vínculos asociativos no jerárquicos que enriquezcan la navegación contextual.
11. **Implementación, evaluación y refinamiento**: Integrar el vocabulario en el CMS y en el buscador; realizar pruebas de usabilidad y evaluar la precisión y exhaustividad (*recall/precision*).
12. **Documentación del vocabulario controlado**: Documentar las directrices de indización, reglas de inclusión/exclusión y decisiones semánticas para garantizar la sostenibilidad y el relevo del equipo. [95-98]

---

### Sección 5: Clasificación social (*Folcsonomías*)

> «La ventaja de las folcsonomías no es que sean mejores que los vocabularios controlados, sino que son mejores que nada...».  
> — **Clay Shirky** [99]

Acuñado por **Thomas Vander Wal**, el término **folcsonomía** alude a la clasificación social abierta y descentralizada generada por los propios usuarios al etiquetar contenidos mediante *tags* o *hashtags* (como en Flickr, Delicious o redes sociales).

- **Ventajas**: Flexibilidad, bajo costo de mantenimiento, visibilidad de tendencias emergentes y múltiples rutas de descubrimiento.
- **Limitaciones**: Ausencia de control de vocabulario, proliferación de erratas, ambigüedad semántica e incapacidad de expresar relaciones jerárquicas formales.
- **Hibridación**: Su mayor valor se alcanza al utilizar las etiquetas sociales como insumo analítico para descubrir nuevos términos que posteriormente se formalizan dentro de taxonomías y vocabularios controlados institucionales. [100-103]

---

### Sección 6: Resumen

En este capítulo has aprendido los fundamentos de la clasificación de la información:
- Los **principios cognitivos de Eleanor Rosch** (economía cognitiva y estructura del mundo percibido), los niveles de categorización y los retos de la ambigüedad y la heterogeneidad.
- Los **tipos de metadatos** (descriptivos, estructurales, administrativos, intrínsecos y facetados) y esquemas estándar como Dublin Core e IPTC.
- El espectro de **vocabularios controlados**: anillos de sinónimos, archivos de autoridad, taxonomías, tesauros, ontologías con tripletas RDF, redes semánticas y clasificación facetada.
- El **método de 12 pasos para diseñar y gobernar un vocabulario controlado**, así como el papel complementario de las folcsonomías.

En el **Capítulo 8, Definición de una estrategia de arquitectura de información**, integraremos los aprendizajes de la investigación de usuarios, el análisis de contenido y la clasificación formal para sintetizar una estrategia integral de arquitectura de información alineada con los objetivos del negocio.
