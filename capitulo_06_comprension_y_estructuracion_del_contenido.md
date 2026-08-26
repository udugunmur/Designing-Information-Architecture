# Parte II: Fundamentos de la Estrategia de Arquitectura de Información

## Capítulo 6: Comprensión y estructuración del contenido

Aunque los espacios y productos de información digital existen en ubicaciones físicas o virtuales persistentes, es en realidad su contenido —la información en sí misma— lo que define un espacio de información y delimita sus fronteras dinámicas. Dado que el contenido evoluciona continuamente, su arquitectura de información debe ser lo suficientemente flexible y resiliente para preservar la coherencia del conjunto. Asimismo, los espacios de información suelen subdividirse en secciones discretas que requieren límites claramente delineados.

Antes de diseñar una arquitectura de información, es imprescindible familiarizarse a fondo con su contenido. ¿Qué abarca el término *contenido*? El contenido de un espacio o producto digital puede incluir:
- **Información textual**: Artículos, perfiles de personas, textos de marketing, descripciones de productos, material de soporte técnico, noticias, notas de prensa o calendarios de eventos.
- **Documentos**: Informes o artículos en PDF, libros electrónicos o presentaciones de diapositivas.
- **Datos numéricos**: Estadísticas, datos financieros, informes bursátiles, hojas de cálculo, gráficos o tablas.
- **Imágenes**: Fotografías, ilustraciones o mapas.
- **Medios audiovisuales**: Video, audio o animaciones.
- **Componentes dinámicos de contenido estructurado**.

Comprender el contenido existente y el planificado es un requisito indispensable para formular una estrategia de arquitectura de información efectiva. De igual modo, comprender la estrategia de contenidos de un nuevo producto digital fundamenta el diseño arquitectónico.

En este capítulo exploraremos los siguientes temas clave:

- **Heurísticas de análisis de contenido**: Las once heurísticas de Fred Leise para la evaluación cualitativa del contenido.
- **Métodos de análisis de contenido**: Entrevistas con propietarios de contenido, inventarios, auditorías, mapeo de contenido y análisis competitivo de contenidos.
- **Modelado de contenido (*Content Modeling*)**: Descomposición del contenido en componentes y elementos lógicos para soportar navegación contextual, fragmentación (*chunking*), personalización, filtrado, ordenación y reutilización multiplataforma.

---

### Sección 1: Heurísticas de análisis de contenido

En 2006, **Fred Leise** (Diseñador Principal de Taxonomías en Contextua) formuló once heurísticas para el análisis cualitativo del contenido de espacios y productos de información:

1. **Colocación (*Collocation*)**: Agrupar en un único lugar lógico los contenidos similares que los usuarios esperarían encontrar juntos (temas afines, mismo autor, misma fecha de publicación o mismo tipo de documento), ubicándolos en secciones claramente etiquetadas.
2. **Diferenciación (*Differentiation*)**: Crear colecciones de contenido discretas y distinguibles entre sí, evitando solapamientos temáticos y facilitando que el usuario identifique qué distingue a una sección de otra.
3. **Exhaustividad (*Completeness*)**: Identificar vacíos en el alcance del contenido respecto a las necesidades del usuario o la oferta de la competencia, asegurando que todo contenido referenciado exista realmente en el sistema.
4. **Rastro de información (*Information Scent*)**: Garantizar que las etiquetas de navegación, enlaces contextuales, títulos de página y encabezados transmitan pistas claras sobre su destino, empleando el vocabulario del usuario.
5. **Horizontes delimitados (*Bounded Horizons*)**: Definir una jerarquía y un sistema de navegación que delimiten con claridad la amplitud y profundidad del espacio de información.
6. **Accesibilidad (*Accessibility*)**: Asegurar que las personas con diversas capacidades físicas y cognitivas puedan percibir y utilizar el contenido, facilitando el acceso tanto por navegación jerárquica como por búsqueda interna.
7. **Múltiples rutas de acceso (*Multiple Access Paths*)**: Permitir que usuarios con distintos modelos mentales localicen el mismo contenido a través de diferentes caminos lógicos (mediante navegación facetada y búsqueda).
8. **Estructura apropiada (*Appropriate Structure*)**: Organizar el contenido reflejando los modelos mentales de los usuarios y dando soporte tanto a búsquedas de elementos conocidos (*known-item seeking*) como a comportamientos exploratorios (*exploratory browsing*).
9. **Consistencia (*Consistency*)**: Mantener una estructura, plantilla y formato uniformes para páginas del mismo tipo (fichas de producto, artículos, perfiles), respaldadas idealmente por un sistema de diseño (*design system*).
10. **Relevancia para la audiencia (*Audience-Relevance*)**: Equilibrar el contenido de interés general con contenidos específicos dirigidos a segmentos particulares de la audiencia, empleando su terminología propia.
11. **Actualidad y vigencia (*Currency*)**: Mantener la información actualizada y precisa mediante planes regulares de revisión, asignación de responsabilidades y criterios de actualización o archivado.

#### Escala de evaluación Likert (Fred Leise)
Para evaluar cuantitativamente el cumplimiento de estas heurísticas en un espacio, sección o tipo de contenido:
1. *Se desvía fuertemente de la heurística*
2. *Se desvía de la heurística*
3. *Ni se desvía ni se ajusta a la heurística*
4. *Se ajusta a la heurística*
5. *Se ajusta fuertemente a la heurística* [1]

---

### Sección 2: Métodos de análisis de contenido

Peter Morville y Lou Rosenfeld definen el análisis de contenido como el pilar de un «enfoque ascendente (*bottom-up*) de la arquitectura de información». Permite descubrir patrones inductivos, frecuencias de términos y relaciones temáticas en el contenido no estructurado para definir metadatos, vocabularios y esquemas de navegación.

#### Tipos de metadatos requeridos:
- **Metadatos estructurales**: Describen la jerarquía interna de un objeto de contenido (título, secciones, subsecciones, componentes reutilizables).
- **Metadatos descriptivos**: Identifican el contenido en sí (tipo de medio, categoría, tema, texto alternativo `alt`, fuente, audiencia objetivo, idioma).
- **Metadatos administrativos**: Información de gestión empresarial (autor, propietario, fecha de publicación, fecha de caducidad, estado de derechos de autor). [2-6]

---

#### 1. Entrevistas con propietarios de contenido (*Content-Owner Interviews*)
- **Propósito**: Obtener una visión integral y rápida del contenido actual y planificado, su valor estratégico, el ciclo de vida editorial y las políticas de gestión.
- **Descripción**: Conversaciones abiertas e individuales o sesiones grupales con los responsables de la creación, revisión, aprobación y publicación del contenido.
  - *Preguntas sobre planificación*: Visión, audiencias, procesos de definición de requisitos, calendario editorial, contenido licenciado vs. interno.
  - *Preguntas sobre contenido existente*: Tipos y temas cubiertos, precisión, contenido obsoleto, páginas de alto/bajo rendimiento, brechas de información.
  - *Preguntas sobre creación*: Flujo editorial, herramientas de autoría, directrices de marca y estilo, acceso a expertos temáticos (*SMEs*), procesos de revisión, traducción y localización.
  - *Preguntas sobre gestión (CMS)*: Estructura del repositorio, soporte de vocabularios controlados y taxonomías, automatización de publicación, gestión de metadatos, capacidades del motor de búsqueda y analítica.
- **Cuándo y Dónde**: Durante la fase de Descubrimiento, presencialmente en el entorno de trabajo del entrevistado o mediante videoconferencia.
- **Roles de propiedad del contenido**:
  - *Líderes de negocio*: Definen la estrategia corporativa y el valor de negocio.
  - *Analistas de negocio de CMS*: Traducen objetivos de negocio en requisitos funcionales del CMS.
  - *Gestores de contenido (*Content Managers*)*: Supervisan políticas, estándares de metadatos y gobierno del repositorio.
  - *Diseñadores de publicaciones*: Diseñan plantillas y estilos para una presentación visual homogénea.
  - *Estrategas de contenido*: Planifican la creación, entrega y gobernanza del contenido a lo largo de su ciclo de vida.
  - *Arquitectos de información*: Diseñan estructuras, taxonomías, metadatos, modelos de contenido y sistemas de navegación/búsqueda.
  - *Proveedores de información (*SMEs*)*: Expertos temáticos que aportan la materia prima conceptual.
  - *Creadores de contenido*: Redactores, diseñadores gráficos, creadores audiovisuales y redactores técnicos.
  - *Editores*: Responsables de la edición de desarrollo, edición de contenido, corrección de estilo (*copyediting*) y corrección de pruebas (*proofreading*).
  - *Procesadores de contenido*: Automatizan y validan la conversión e ingesta de contenidos externos hacia el CMS.
  - *Gestores de producción*: Coordinan los flujos de publicación multicanal.
  - *Community managers*: Gestionan la interacción con usuarios, redes sociales y contenido generado por usuarios (UGC).
  - *Analistas SEO*: Optimizan la visibilidad y relevancia del contenido en motores de búsqueda.
- **Tipo de datos y análisis**: Datos cualitativos extensos procesados mediante diagramas de afinidad (*affinity diagramming*) para identificar temas y modelos compartidos. [7-14]

---

#### 2. Inventarios de contenido (*Content Inventories*)
- **Propósito**: Catalogar de forma exhaustiva todos los objetos de contenido existentes en un espacio de información, identificando su ubicación en la jerarquía, formato y atributos clave.
- **Descripción**: Construcción de una hoja de cálculo estructurada según la jerarquía de navegación. Puede recopilarse manualmente o asistida por rastreadores web (*web crawlers*) y exportaciones del CMS.

##### Atributos descriptivos de páginas o documentos:
- `ID de página`: Identificador numérico jerárquico.
- `Título de página`: Nombre textual identificativo.
- `Propósito`: Objetivo de usuario y de negocio que cumple la página.
- `Tipo de contenido`: Plantilla o formato (artículo, perfil, formulario, PDF, landing page).
- `Componentes`: Módulos que integran la plantilla.
- `Temas o categorías`: Clasificación temática asignada.
- `Sección`: Ubicación en la arquitectura de navegación.
- `Ubicación (URL)`: Dirección web o ruta de origen.
- `Contenido enlazado / embebido`: Archivos descargables o recursos multimedia incrustados.
- `Enlaces cruzados (*Crosslinks*)`: Vínculos internos bidireccionales.
- `Notas`: Observaciones estratégicas o acciones pendientes.

##### Atributos descriptivos de componentes de contenido:
- `ID de contenido`, `Encabezado o nombre de archivo`, `Propósito`, `Tipo de contenido`, `Fuente de datos` y `Ubicaciones de reutilización`.

##### Atributos de gobernanza y migración:
- `Autor`, `Editor`, `Propietario`, `Metadatos existentes`, `Fecha de publicación`, `Fecha de revisión`, `Derechos de autor/marcas` y `Estado` (*Activo, Obsoleto, En revisión, Por eliminar*). En migraciones: `Ubicación actual` vs. `Ubicación proyectada`.

##### Esquema formal de identificación jerárquica:
- Página de inicio: `0.0`
- Páginas de aterrizaje de sección principal: `1.0`, `2.0`, `3.0`, etc.
- Páginas subordinadas: `1.1`, `1.2`, `1.3`, `1.3.1`, `1.3.2`, etc.
- Contenidos enlazados: `1.3.3-PDF1`, `1.3.3-Spreadsheet1`.
- Medios embebidos: `1.3.3-Image1`, `1.3.3-Video1`.
- Componentes de página: `1.3.3-C1`, `1.3.3-C2`.

- **Enfoque de inventario continuo (*Rolling Content Inventory*)**: Propuesto por Lou Rosenfeld para espacios masivos: auditar secciones de forma rotativa y periódica en lugar de intentar capturas globales estáticas inabarcables.
- **Libro recomendado**: Paula Ladenburg Land, *Content Audits and Inventories: A Handbook* (XML Press, 2014). [15-28]

---

#### 3. Auditorías de contenido (*Content Audits*)
- **Propósito**: Evaluación cualitativa y cuantitativa del rendimiento, calidad, precisión, valor de negocio y utilidad del contenido para guiar decisiones de rediseño, eliminación o creación.
- **Descripción**: Extensión analítica del inventario de contenido en la que se evalúan métricas clave.

##### Auditorías cuantitativas
Mapean volúmenes y distribuciones:
- Conteo total de páginas por sección y tipo de contenido.
- Páginas por audiencia objetivo y por plantilla.
- Conteo de enlaces entrantes y salientes.
- Páginas por antigüedad de última revisión.
- Métricas de tráfico integrado (páginas vistas, visitas únicas, rebote).

##### Auditorías cualitativas
Califican atributos en escala del 1 al 5:
- **Calidad**: Redacción, claridad, tono de voz, ortografía y consistencia visual.
- **Actualidad (*Currency*)**: Vigencia temporal de los datos.
- **Precisión**: Veracidad de la información y funcionalidad de enlaces.
- **Credibilidad**: Capacidad de generar confianza en el usuario.
- **Alineación con objetivos de negocio**: Contribución directa a conversiones y metas.
- **Utilidad para el usuario**: Capacidad de resolver tareas informativas reales.
- **Accesibilidad**: Facilidad de lectura y compatibilidad técnica.
- **Calidad de metadatos y SEO**: Efectividad de palabras clave en títulos, descripciones y encabezados. [29-46]

---

#### 4. Mapeo de contenido (*Content Mapping*)
- **Propósito**: Representación visual de la arquitectura de información, las interrelaciones entre páginas o los componentes estructurales de una plantilla para optimizar la localizabilidad y la reutilización.
- **Modalidades de mapas**:
  - *Mapas jerárquicos*: Diagramas de cajas y flechas o capturas de pantalla organizadas en paneles murales.
    - *Figura 6.1: Ejemplo de mapa de contenido que representa una jerarquía de información (UXmatters).*
  - *Tablas de mapeo de componentes*: Asocian fragmentos modulares desvinculados de su formato original a sus múltiples páginas de destino.
    - *Figura 6.2: Ejemplo de tabla de mapeo de contenido en HTML.*
    - *Figura 6.3: Ejemplo de mapa de contenido de componentes en una ficha de producto.*
  - *Mapas de reutilización (*Content-Reuse Maps*)*: Documentan la lógica de reutilización de componentes en diferentes canales y audiencias.
    - *Figura 6.4: Mapa de reutilización de contenidos en UXmatters.* [47-51]

---

#### 5. Análisis competitivo de contenido (*Competitive Content Analysis*)
- **Propósito**: Evaluar el contenido de competidores directos e indirectos para identificar brechas de información propias, oportunidades de diferenciación estratégica y estándares del sector.
- **Proceso de ejecución**:
  1. *Identificar competidores clave*: Seleccionar hasta cinco competidores directos prioritarios.
  2. *Realizar inventario competitivo*: Explorar la amplitud temática, volumen y formatos empleados.
  3. *Auditar la calidad competitiva*: Evaluar calidad percibida, tono, estrategia SEO y tráfico orgánico.
  4. *Analizar temas de contenido*: Etiquetar páginas de competidores para detectar vacíos de mercado (*content gaps*).
  5. *Analizar tendencias*: Identificar patrones comunes de la industria y definir la propuesta de valor diferencial.
- **Periodicidad recomendada**: Trimestral o al menos anual. [52-56]

---

### Sección 3: Modelado de contenido (*Content Modeling*)

El modelado de contenido define la estructura intrínseca de los tipos de contenido y sus relaciones lógicas, independientemente del diseño visual o dispositivo de presentación.

#### Tipos de páginas:
- **Páginas estáticas**: Contenido no estructurado, redactado manualmente de forma exclusiva para una única URL.
- **Páginas dinámicas**: Contenido estructurado generado automáticamente por el CMS mediante plantillas compuestas por módulos predefinidos.
- **Páginas híbridas**: Combinación de elementos estáticos con componentes dinámicos modulares.

#### Ventajas del contenido estructurado y dinámico:
- **Navegación contextual**: Enlaces profundos automatizados entre contenidos afines mediante metadatos compartidos.
- **Contenido fragmentado (*Chunking*)**: División de textos densos en bloques semánticos con significado propio, mejorando la escaneabilidad visual.
- **Personalización**: Reglas de visualización condicional de componentes según atributos o comportamientos del usuario.
- **Accesibilidad**: Separación estricta entre contenido y formato para adaptar la presentación visual (por ejemplo, tamaño de tipografía o lectores de pantalla).
- **Contenido filtrable y ordenable**: Campos discretos de datos (precio, fecha, autor, tema) que alimentan controles de búsqueda facetada.
- **Contenido reutilizable (*Content Reuse*)**: Un único origen de datos publicado simultáneamente en múltiples canales (web, app móvil, boletines) con adaptaciones contextuales.

---

#### Elementos clave de un modelo de contenido:
1. **Tipos de contenido (*Content Types*)**: Entidades lógicas discretas (artículo, ficha de producto, perfil de autor, comunicado de prensa).
2. **Componentes de contenido (*Content Components*)**: Unidades semánticas que integran una plantilla (extracto, biografía, cuerpo del artículo, bloque de comentarios).
3. **Estructuras de acceso (*Access Structures*)**: Metadatos estructurales que definen cómo se conectan los componentes internamente y cómo se navega externamente entre tipos de contenido.

*Figura 6.5: Modelo de contenido para un perfil de autor en UXmatters.*  
*Figura 6.6: Modelo de contenido integral de páginas clave del sitio UXmatters.*

---

#### Estructura formal de documentación del modelo de contenido:
- `Objeto de contenido`: Identificador descriptivo único (tipo de página o componente).
- `Tipo de objeto`: Página, componente o ambos.
- `Descripción`: Propósito y valor que aporta al usuario y al negocio.
- `Elementos de contenido`: Unidades mínimas de datos que lo componen (título, fecha, autor, cuerpo).
- `Objetos de contenido enlazados`: Tipos de contenido con los que se relaciona (embebidos o como destino).
- `Metadatos estructurales`: Reglas de relación, jerarquía interna y navegación contextual.

---

#### Ejemplos de modelos de contenido en UXmatters

##### Modelo de contenido para página de artículo
*Figura 6.7: Página de artículo en UXmatters.*

Componentes y elementos estructurados:
1. **Componente de extracto (*Excerpt*)**:
   - Etiquetas temáticas primarias (enlazadas a la página de temas).
   - Título del artículo.
   - Firma del autor (*Byline*, enlazada al perfil del autor).
   - Fecha de publicación.
   - Enlace a comentarios.
   - Introducción del artículo (*Article intro*).
2. **Componente de publicidad 1** (reutilizable).
3. **Componente de cuerpo de contenido 1**.
4. **Componente de publicidad 2** (reutilizable).
5. **Componente de cuerpo de contenido 2**.
6. **Elemento de enlaces a subtemas**.
7. **Componente de comentarios**:
   - Contador de comentarios.
   - Listado de comentarios (nombre, fecha/hora, texto, enlace de respuesta).
   - Formulario para unirse a la discusión.
8. **Componente de perfil de autor** (reutiliza el perfil principal del autor).
9. **Componentes de enlaces contextuales**:
   - Columnas recientes del autor.
   - Artículos recientes del autor.
   - Artículos recientes sobre el mismo tema.
   - Cinco artículos más recientes de *UXmatters*.

##### Modelo de contenido para página de perfil de autor
*Figura 6.8: Página de perfil de autor en UXmatters.*

Componentes y elementos estructurados:
1. **Componente de perfil de autor**:
   - Nombre del autor.
   - Cargo y empresa.
   - Ubicación geográfica.
   - Biografía / semblanza.
   - Enlaces a redes sociales profesionales.
2. **Listado contextual de todas las columnas del autor**.
3. **Listado contextual de todos los artículos del autor**.
4. **Listado contextual de contribuciones a la sección *Ask UXmatters***.
5. **Componente de los cinco artículos más recientes del sitio**. [57-63]

---

### Sección 4: Resumen

En este capítulo has aprendido a comprender y estructurar el contenido de los espacios de información digital:
- Las **once heurísticas de análisis de contenido de Fred Leise** y su escala de calificación para diagnosticar la calidad y estructura del contenido.
- Los **métodos de análisis de contenido**: Entrevistas con propietarios de contenido, inventarios de contenido (detallando atributos de página, componentes y gobernanza), auditorías cuantitativas y cualitativas, técnicas de mapeo de contenido y análisis competitivo.
- El **modelado de contenido (*Content Modeling*)**: La descomposición modular de páginas y componentes para posibilitar navegación contextual, fragmentación (*chunking*), personalización, filtrado facetado y reutilización multicanal.

En el **Capítulo 7, Clasificación de la información**, analizaremos los retos y principios de la clasificación, el diseño de vocabularios controlados, tesauros y la estructuración avanzada de metadatos.

---

### Sección 5: Referencias

Para facilitar el acceso a los enlaces y referencias bibliográficas de este capítulo, se encuentran disponibles en la web en:
[https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter06](https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter06)

---

### Sección 6: Lecturas complementarias

#### Libros
- Margot Bloomstein. *Content Strategy at Work: Real-World Stories to Strengthen Every Interactive Project*. Morgan Kaufmann, 2012.
- Bob Boiko. *Content Management Bible*. Wiley Publishing, Inc., 2002.
- Kristina Halvorson. *Content Strategy for the Web*. New Riders, 2010.
- Ahava Leibtag. *The Digital Crown: Winning at Content on the Web*. Morgan Kaufmann, 2014.
- Bella Martin y Bruce Hanington. *Universal Methods of Design: 100 Ways to Research Complex Problems, Develop Innovative Ideas, and Design Effective Solutions*. Rockport Publishers, 2012.
- Lisa Maria Martin. *Everyday Information Architecture*. A Book Apart, 2019.
- Peter Morville y Louis Rosenfeld. *Information Architecture for the World Wide Web* (3ª ed.). O’Reilly Media, Inc., 2007.
- Ann Rockley, Pamela Kostur y Steve Manning. *Managing Enterprise Content: A Unified Content Strategy*. New Riders, 2003.
- Donna Spencer. *A Practical Guide to Information Architecture* (2ª ed.). UX Mastery, 2014.
- Sara Wachter-Boettcher. *Content Everywhere: Strategy and Structure for Future-Ready Content*. Rosenfeld Media, LLC, 2012.
- Christina Wodtke. *Information Architecture: Blueprints for the Web*. New Riders, 2003.

#### Artículos y ponencias
- Garenne Bigby. «Why You Need to Map Your Web Site’s Information Architecture». *DYNO Mapper*, 2018.
- Colleen Jones. «Content Analysis: A Practical Approach». *UXmatters*, 2009.
- Colleen Jones. «Conversing Well Across Channels». *UXmatters*, 2009.
- Colleen Jones. «Testing Content Concepts». *UXmatters*, 2009.
- Colleen Jones. «Toward Content Quality». *UXmatters*, 2009.
- Anna Kaley. «Content Inventory and Auditing 101». *Nielsen Norman Group*, 2020.
- Fred Leise. «Content Analysis Heuristics». *Boxes and Arrows*, 2007.
- Margarita Loktionova. «The Ultimate Guide to a Competitive Content Analysis». *Semrush*, 2021.
- Rachel Lovinger. «Content Modelling: A Master Skill». *A List Apart*, 2012.
- Robert Mills. «Creating Good User Experiences by Focusing on Content». *UXmatters*, 2015.
- Ellie Mirman. «How to Do a Competitive Content Marketing Analysis». *Content Marketing Institute*, 2017.
- Nielsen Norman Group. «Content Inventory and Audit Template». *Nielsen Norman Group*.
- Corey Wainwright. «How to Conduct Competitive Analysis to Step Up Your Content Strategy». *HubSpot*, 2012.
- Patrick C. Walsh. «A Map-Based Approach to a Content Inventory». *Boxes and Arrows*, 2007.
