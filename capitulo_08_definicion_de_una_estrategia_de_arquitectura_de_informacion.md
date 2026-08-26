# Parte II: Fundamentos de la Estrategia de Arquitectura de Información

## Capítulo 8: Definición de una estrategia de arquitectura de información

> «Una estrategia de arquitectura de información es un marco conceptual de alto nivel para estructurar y organizar un entorno de información. Proporciona el sentido firme de dirección y alcance necesario para avanzar con confianza hacia las fases de diseño e implementación. También facilita la discusión y ayuda a que todos se alineen antes de pasar a la fase de diseño, que resulta más costosa».  
> — **Peter Morville y Lou Rosenfeld** [1]

Una estrategia de arquitectura de información (AI) es una modalidad especializada de estrategia de diseño UX que define los resultados que te propones alcanzar a través de un programa o proyecto de AI cuyo propósito es crear o perfeccionar un espacio o producto digital. Al concebir una estrategia de AI, debes definir sus resultados a lo largo de cuatro dimensiones fundamentales:

1. El **valor de negocio** que debe generar.
2. Las **necesidades de los usuarios** que debe satisfacer.
3. El **alcance y la estructura** del contenido del espacio de información.
4. Las **tecnologías** que su implementación debe aprovechar.

A lo largo de la fase de Descubrimiento (*Discovery*), has obtenido información valiosa mediante entrevistas con partes interesadas (*stakeholders*), investigación competitiva, investigación con usuarios, inventarios, auditorías y clasificación del contenido. Ahora debes sintetizar todos estos aprendizajes para formular una estrategia de AI holística que establezca una dirección clara y prepare la transición fluida del Descubrimiento hacia el Diseño y la Implementación. [2, 3]

---

### Sección 1: Comprensión y alineación con la estrategia de negocio

> «La estrategia es la creación de una posición única y valiosa, que involucra un conjunto diferente de actividades. [...] La estrategia requiere hacer concesiones (*trade-offs*) al competir: elegir qué no hacer. [...] La estrategia implica crear un ajuste entre las formas en que las actividades de una empresa interactúan y se refuerzan mutuamente».  
> — **Michael E. Porter** [4]

> «Con una sólida comprensión de los objetivos del proyecto, podrás crear una AI que funcione tanto para el negocio como para las personas. También podrás comunicar y vender el borrador de la AI más fácilmente. Cuando puedes demostrar cómo se alcanzarán los objetivos del negocio, las partes interesadas lo aceptarán con mayor facilidad».  
> — **Donna Spencer** [5]

Para tener éxito, cada organización debe contar con una misión estratégica diferenciada, una visión y unos objetivos comerciales claros. La estrategia de AI debe estar estrechamente alineada con estos pilares.

Si la organización carece de una visión estratégica clara o presenta conceptos erróneos, el arquitecto de información debe colaborar con las partes interesadas del negocio para formularla, realizando análisis competitivos, revisiones heurísticas y pruebas comparativas (*benchmarking*) que fundamenten las decisiones.

#### Facilitación de talleres de estrategia (*Strategy Workshops*)
- **Formato**: Sesiones colaborativas de uno o dos días con grupos reducidos (de 3 a 7 participantes clave de diversas disciplinas).
- **Herramientas**: Análisis **DAFO / SWOT** (Fortalezas, Debilidades, Oportunidades y Amenazas) basado en datos de analítica, investigación de mercado y UX:
  - *Factores internos*: Fortalezas y Debilidades competitivas.
  - *Factores externos*: Oportunidades y Amenazas del entorno.

*Figura 8.1: Modelo DAFO/SWOT (Wikimedia Commons).* [11-13]

---

### Sección 2: Síntesis de los hallazgos de investigación de UX

> «Las personas [...] son arquetipos de usuarios... Cada persona representa un conjunto de patrones de comportamiento y objetivos».  
> — **Kim Goodwin** [14]

La síntesis de los datos cualitativos y cuantitativos recopilados durante el Descubrimiento permite modelar a los usuarios objetivo mediante la creación de **personas** y **escenarios de uso**, los cuales definen los requisitos de usuario que guiarán las soluciones de diseño arquitectónico. [15-17]

#### Metodología para la creación de *Personas*:
1. **Determinar los roles de usuario**: Identificar los roles principales según las tareas y responsabilidades de los usuarios.
2. **Identificar las características de cada rol**: Listar una veintena de variables conductuales, actitudes y motivaciones.
3. **Mapear los participantes a las características**: Distribuir a los participantes de la investigación a lo largo de espectros de comportamiento y matrices de motivación compartida.
   - *Figura 8.2: Mapeo de participantes a lo largo de un espectro de comportamientos (inspirado en Kim Goodwin).*
   - *Figura 8.3: Mapeo de motivaciones compartidas tras los comportamientos (inspirado en Kim Goodwin).*
4. **Identificar patrones conductuales**: Detectar grupos de participantes que coincidan en más de un tercio de las variables para definir arquetipos estables.
5. **Identificar los objetivos de las personas**:
   - *Objetivos de logro (*Accomplishment goals*)*: Tareas prácticas que el sistema ayuda a cumplir.
   - *Objetivos de experiencia (*Experience goals*)*: Cómo desea sentirse el usuario durante la interacción.
6. **Diferenciar y humanizar las personas**: Añadir nombres representativos, contextos, puntos de dolor (*painpoints*) y citas textuales reales.
7. **Garantizar la exhaustividad del conjunto**: Incluir personas de cliente (compradores que no usan el producto), personas atendidas (usuarios a los que asiste el personal de soporte) y **personas negativas** (perfiles que deliberadamente no se atenderán para no desviar el diseño).
8. **Priorizar las personas**: Definir la *persona primaria* para cada rol (cuyas necesidades determinan la estructura principal), *personas secundarias* (cuyos requisitos adicionales se incorporan sin perjudicar a la primaria) y *personas complementarias*.
9. **Desarrollar la ficha de persona**: Documento narrativo de 1 a 2 páginas con fotografía, variables diferenciadoras, objetivos y escenarios clave. [18, 19]

---

#### Redacción de escenarios de uso (*Usage Scenarios*)

> «Los escenarios ponen a las personas en movimiento. Son las historias de cómo una persona interactúa con un sitio web... La persona es el personaje y el escenario es la trama».  
> — **Steve Mulder y Ziv Yaar** [20]

> «Un escenario describe el futuro, no el presente».  
> — **Kim Goodwin** [21]

Los escenarios son relatos paso a paso que describen cómo las personas clave alcanzarán sus metas en un espacio de información aún no construido, centrándose en el comportamiento y la lógica del flujo antes de definir la interfaz gráfica:

1. **Establecer el contexto**: Qué evento o necesidad desencadena la interacción.
2. **Describir objetivos y motivaciones**: Qué desea lograr la persona y por qué.
3. **Analizar las tareas**: Secuencia de pasos necesarios a nivel conceptual.
4. **Identificar el camino feliz (*Happy-path scenario*)**: Flujo ideal sin fricciones de principio a fin.
5. **Explorar obstáculos y restricciones**: Posibles barreras técnicas o de negocio y cómo superarlas.
6. **Explorar variantes complejas**: Caminos alternativos derivados de decisiones intermedias.
7. **Determinar qué constituye el éxito**: Impacto y estado final tras completar la tarea. [22-25]

---

### Sección 3: Comprensión del contenido de la organización

> «Los objetivos organizacionales, los recursos del mundo real, quiénes son sus usuarios, qué desean sus usuarios, las actividades de los competidores y muchos otros factores afectan si [...] su contenido web tendrá éxito».  
> — **Kristina Halvorson** [26]

La estrategia de AI debe fundamentarse en los resultados del inventario de contenidos, las auditorías cualitativas y cuantitativas, el mapeo de contenidos y el análisis competitivo desarrollados en la fase previa.

El arquitecto de información colabora con el estratega de contenidos para estructurar las plantillas mediante el **modelado de contenido**, definiendo tipos de contenido, componentes modulares y estructuras de acceso reutilizables. La estrategia de negocio, la estrategia de contenidos y la estrategia de AI deben evolucionar de forma paralela y sincronizada. [27-29]

---

### Sección 4: Conocimiento y evaluación de la tecnología de implementación

El diseño de la arquitectura de información debe evaluar las plataformas de destino (web, móvil, aplicaciones nativas, asistentes de voz) y los sistemas tecnológicos subyacentes, especialmente el sistema de gestión de contenidos (CMS) y los motores de base de datos.

#### Aspectos técnicos a evaluar (Jim Kalbach):
- Compatibilidad multiplataforma y adaptabilidad multidispositivo (*responsive design*).
- Capacidades del CMS para soportar jerarquías complejas, contenidos estructurados en base de datos, personalización y reutilización modular.
- Soporte para vocabularios controlados, indización facetada y metadatos dinámicos.
- Integración de motores de búsqueda avanzados (autocompletado, lematización, filtros).
- Impacto de la arquitectura de URLs y el marcado semántico en el posicionamiento en motores de búsqueda (SEO).

Es indispensable distinguir entre las limitaciones insalvables del sistema existente y las oportunidades para proponer nuevas herramientas que generen ventajas competitivas. [30-33]

---

### Sección 5: Visión panorámica global (*The Big Picture*)

La estrategia de AI varía en función de la escala del encargo:
- **Proyectos de AI**: Diseño o rediseño puntual de un sitio web o aplicación concreta (duración típica de 6 semanas a 18 meses).
- **Programas de AI**: Iniciativas estratégicas continuas de gran alcance (varios años de duración), tales como:
  - Establecimiento de una práctica interna formal de arquitectura de información.
  - Creación y gobernanza de sistemas de diseño (*design systems*) transversales.
  - Definición de estándares globales de taxonomía y navegación para ecosistemas multicanal y familias de productos. [34, 35]

---

### Sección 6: Otras consideraciones estratégicas de la arquitectura de información

#### 1. Equilibrio entre AI descendente (*Top-Down*) y ascendente (*Bottom-Up*)

##### AI descendente (*Top-Down*)
Se centra en la estructura global, la página de inicio, las páginas de aterrizaje principales y la navegación primaria y secundaria. Diseñada para responder a las preguntas inmediatas que formula el usuario al llegar:
- *¿Dónde estoy y qué puedo hacer aquí?*
- *¿Cómo está organizado este espacio?*
- *¿Debo buscar o navegar para encontrar lo que necesito?*
*(Ejemplo: Las páginas de categoría de producto de Apple: Mac, iPad, iPhone, Watch).*

##### AI ascendente (*Bottom-Up*)
Se centra en la arquitectura interna de las páginas y el modelado granular de los objetos de contenido (*chunks*), asegurando que un usuario que llega directamente a una página profunda (a través de un buscador externo o enlace directo) comprenda su ubicación, reconozca la información clave y disponga de enlaces contextuales para continuar navegando.  
*(Ejemplo: La estructura homogénea de las recetas en Allrecipes: título, valoración, entradilla, autor, fotos, ingredientes, preparación, notas del cocinero, información nutricional y opiniones).*

---

#### 2. Integración del SEO en la estrategia de AI

> «La optimización para motores de búsqueda es el proceso de crear, editar, organizar y entregar contenido —incluidos los metadatos— para aumentar su relevancia potencial para palabras clave específicas en los motores de búsqueda de la web y del sitio».  
> — **Kristina Halvorson** [38]

> «Una arquitectura de información sólida para un sitio web proporciona la base esencial para la optimización en motores de búsqueda».  
> — **Nate Davis** [39]

##### Los tres pilares de Nate Davis para un SEO eficaz:
1. **Contenido amigable para SEO (*SEO-friendly content*)**: Incorporación de términos clave naturales en títulos, encabezados y textos alternativos (`alt`) sin recurrir a técnicas abusivas (*keyword stuffing*).
2. **Programación amigable para SEO (*SEO-friendly programming*)**: Marcado semántico riguroso (`<h1>`, `<h2>`, `<h3>`), datos estructurados y URLs descriptivas y legibles.
3. **Arquitectura de sitio amigable para SEO (*SEO-friendly site architecture*)**: Estructura de enlaces internos y navegación contextual que distribuya coherentemente la relevancia temática entre páginas. [40-43]

---

#### 3. Implementación y mantenimiento de la arquitectura de información
La sostenibilidad de una AI depende del gobierno del CMS y del mantenimiento de los vocabularios controlados. Con el tiempo, la consistencia del etiquetado tiende a degradarse debido a la rotación de autores y documentalistas; por ello, el plan de AI debe establecer auditorías periódicas de metadatos, directrices claras y flujos de revisión editorial. [44-47]

---

### Sección 7: Conceptualización, comunicación y validación de modelos conceptuales

Expresar los modelos conceptuales en artefactos tangibles permite iterar, comunicar y contrastar las decisiones de diseño:

- **Escenarios de uso**: Narraciones del flujo de tareas desde la perspectiva de las personas.
- **Guiones gráficos (*Storyboards*)**: Secuencias visuales de pantallas conectadas que ilustran flujos de interacción clave.
  - *Figura 8.4: Extracto de un guion gráfico de UXmatters.*
- **Metáforas**: Recursos analógicos (organizacionales, funcionales o visuales) que facilitan la adopción de nuevos conceptos digitales mediante modelos familiares del mundo físico.
- **Diagramas conceptuales y mapas temáticos (*Topic Maps*)**: Representaciones gráficas de los límites y relaciones de un dominio.
  - *Figura 8.5: Ejemplo de mapa temático (inspirado en Christina Wodtke).*
- **Mapas del sitio (*Site Maps / Blueprints*)**: Diagramas que detallan la jerarquía global, las rutas de navegación y las relaciones entre nodos de contenido.
- **Esquemas de página / Wireframes (*Page Schematics*)**: Representaciones estructurales en dos dimensiones de la distribución y jerarquía de componentes en una plantilla, sin diseño visual final.

#### Validación de modelos conceptuales
Evaluación temprana de sitemaps y wireframes mediante pruebas de usabilidad, pruebas de árbol (*tree testing*) y prototipos interactivos para comprobar si las etiquetas y la jerarquía ofrecen suficiente rastro de información (*information scent*) antes de iniciar el desarrollo técnico. [48-51]

---

### Sección 8: Documentación y presentación de la estrategia de AI

#### Estructura formal del Documento de Estrategia de AI (*IA Strategy Document*):
1. **Resumen ejecutivo (*Overview*)**: Síntesis de alto nivel para la dirección ejecutiva con los problemas clave, recomendaciones estratégicas y beneficios de negocio proyectados.
2. **Misión**: Declaración del propósito estratégico del espacio o producto.
3. **Visión**: Metas futuras y evolución proyectada de la arquitectura de información.
4. **Investigación de UX**: Métodos de investigación realizados y planificados.
5. **Audiencias objetivo**: Fichas de personas primarias y secundarias con sus respectivos escenarios de uso.
6. **Aprendizajes de la investigación**: Matriz de requisitos derivados de la investigación:
   - *Columnas*: Fuente | Problema identificado | Análisis | Estrategia de AI | Requisitos de usuario.
7. **Recomendaciones estratégicas de AI**: Soluciones detalladas de organización, taxonomía, vocabularios controlados, etiquetado, navegación global/local, motor de búsqueda, modelos de contenido y personalización, acompañadas de sitemaps y wireframes.
8. **Gestión del contenido (*Content Management*)**: Impacto en flujos editoriales, gobernanza de metadatos, plantillas del CMS y capacitación.
9. **Plan del proyecto de AI (*IA Project Plan*)**: Fases, cronograma, hitos, asignación de responsabilidades, dependencias técnicas y estimación presupuestaria a corto y largo plazo. [52]

#### Presentación de la estrategia de AI
La presentación presencial o remota ante líderes ejecutivos y equipos multidisciplinarios es fundamental para transmitir la visión, resolver dudas técnicas y asegurar el respaldo organizativo e inversor necesario para ejecutar el proyecto. [53]

---

### Sección 9: Resumen

En este capítulo has aprendido a formular una estrategia integral de arquitectura de información:
- La **alineación con la estrategia del negocio** mediante talleres de estrategia y análisis DAFO/SWOT.
- La **síntesis de la investigación de UX** en arquetipos de *Personas* diferenciadas y *Escenarios de uso* accionables.
- La comprensión integral del **contenido** y de las **tecnologías de implementación** (CMS, bases de datos y motores de búsqueda).
- El equilibrio indispensable entre la **AI descendente (*Top-Down*)** y la **AI ascendente (*Bottom-Up*)**, así como la integración estratégica del **SEO**.
- Los medios de **conceptualización, modelado y validación** (sitemaps, wireframes, storyboards y prototipos).
- La redacción y presentación ejecutiva del **Documento de Estrategia de AI** y el plan de proyecto.

En la **Parte III: Diseño de arquitecturas de información para espacios digitales**, comenzaremos con el **Capítulo 9, Etiquetado de la información**, donde exploraremos el diseño de sistemas de rotulación y etiquetado eficaces, la optimización de URLs y las técnicas de evaluación de etiquetas con usuarios.
