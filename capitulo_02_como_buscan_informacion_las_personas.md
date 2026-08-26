# Parte I: Fundamentos de la Arquitectura de Información

## Capítulo 2: Cómo buscan información las personas

Para diseñar una arquitectura de información eficaz para un espacio de información digital —así como sistemas de navegación y búsqueda que satisfagan las necesidades de tus usuarios objetivo— primero debes comprender los objetivos reales, las motivaciones y las necesidades y conductas específicas de búsqueda de información de esos usuarios.

El término **búsqueda de información** (*information seeking*) se refiere ampliamente a todas las actividades que las personas realizan cuando buscan información. Las personas que buscan información comparten algunas estrategias, tácticas y comportamientos comunes que eligen emplear en función de sus necesidades del momento: ¿Qué tipo de pregunta necesita responder el usuario? ¿Qué información respondería a esa pregunta? ¿Cómo procedería el usuario para encontrar esa información en línea? ¿Dónde buscaría respuestas a la pregunta? ¿Cómo determinaría si ha encontrado suficiente información para satisfacer sus necesidades? Al responder a estas preguntas, puedes construir un modelo de la estrategia, las tácticas y los comportamientos de búsqueda de información del usuario en un contexto determinado.

Para aprender cómo buscan información las personas, exploraremos los siguientes temas clave en este capítulo:

- Comprensión de las necesidades de búsqueda de información de los usuarios
- Modelos de búsqueda de información
- Estrategias y tácticas de búsqueda de información
- Comportamientos de búsqueda de información

---

### Sección 1: Comprensión de las necesidades de búsqueda de información de los usuarios

Todas las personas tienen diversas necesidades de búsqueda de información. En algunos casos, es posible que solo deseen una única respuesta correcta a una pregunta. En otros casos, estarían satisfechas con unos pocos datos básicos. En otros casos más, podrían necesitar información en profundidad que les ayude a cumplir sus objetivos de investigación o a tomar decisiones simples o complejas. Además, los usuarios a menudo necesitan encontrar la misma información más de una vez. Peter Morville y Lou Rosenfeld, autores de *Information Architecture for the World Wide Web* —la obra fundamental sobre la disciplina de la arquitectura de información— se refieren a estas necesidades comunes de búsqueda de información de la siguiente manera: [1]

- **Búsqueda de elementos conocidos** (*Known-item seeking*): Los usuarios buscan un dato o elemento de información específico, como *«¿Qué país de la Unión Europea tiene la mayor población?»*. Esta pregunta tiene una única respuesta correcta.
- **Búsqueda exploratoria** (*Exploratory seeking*): Los usuarios desean encontrar información que satisfaga adecuadamente una necesidad inmediata; por ejemplo, encontrar un lugar al que ir durante un fin de semana largo preguntando *«¿Adónde puedo viajar cerca para ver el follaje de otoño?»*.
- **Investigación exhaustiva** (*Exhaustive research*): Los usuarios realizan una investigación secundaria en profundidad, como la que realicé al escribir sobre los modelos de búsqueda de información para este capítulo.
- **Relocalización o re-búsqueda** (*Refinding*): Los usuarios necesitan volver a encontrar la misma información o información similar; por ejemplo, *«¿Dónde se registran incendios forestales actualmente en California?»*.

A veces, las necesidades de información de los usuarios son muy ambiguas al comenzar un proceso de búsqueda y luego evolucionan a medida que el usuario aprende sobre el tema y el vocabulario del dominio y se familiariza con el panorama informativo.

Llevar a cabo una investigación generativa de usuarios en profundidad es esencial para comprender los objetivos, motivaciones y necesidades de búsqueda de información de tus usuarios. Aunque un análisis detallado de la investigación generativa de usuarios excede el alcance de este libro, el [Capítulo 5](https://subscription.packtpub.com/book/business-and-other/9781838827199/5), *Métodos de investigación de UX para la arquitectura de información*, cubre la analítica de datos, que puede ayudarte a entender qué información buscan las personas en un espacio de información existente.

---

### Sección 2: Modelos de búsqueda de información

Durante las últimas cuatro décadas aproximadamente, investigadores académicos y del sector corporativo han identificado modelos de búsqueda de información y formulado teorías sobre las estrategias, tácticas y comportamientos que las personas emplean al buscar información. Aunque algunos de estos modelos son más útiles que otros, todos han contribuido a nuestra comprensión de cómo las personas buscan información, lo cual es fundamental para diseñar arquitecturas de información eficaces.

Para tu referencia, a continuación describiré brevemente, en orden cronológico, algunos de los modelos y teorías específicos de búsqueda de información desarrollados por los investigadores: [2, 3]

- **1981 — Thomas D. Wilson**: Profesor e investigador del Departamento de Estudios de la Información de la Universidad de Sheffield, y fundador del *International Journal of Information Management* e *Information Research*. Publicó por primera vez su modelo de comportamiento informativo y acuñó el término **conducta de búsqueda de información** (*information seeking behavior*). [4, 5, 6]
- **1983 — Brenda Dervin**: Profesora de comunicación e investigadora de la Universidad Estatal de Ohio y primera presidenta de la Asociación Internacional de Comunicación. Ideó su teoría de **construcción de sentido** (*sensemaking*), que complementa la investigación sobre la búsqueda de información. (Consulta la sección *«Construcción de sentido»* más adelante). [7, 8]
- **1987 — David Ellis**: Posteriormente profesor e investigador del Departamento de Estudios de la Información de la Universidad de Aberystwyth. Presentó su tesis doctoral en la Universidad de Sheffield sobre un modelo conductual para el diseño de sistemas de recuperación de información que aborda ocho actividades comunes de búsqueda de información. (Consulta la sección *«Patrones para actividades de búsqueda de información»*). [9, 10]
- **1989 — Marcia J. Bates**: Profesora e investigadora de la Escuela de Posgrado en Bibliotecología y Ciencias de la Información de la Universidad de California en Los Ángeles (UCLA). Propuso un modelo dinámico de búsqueda de información denominado **recolección de bayas** (*berrypicking*), basado en años de investigación sobre tácticas de búsqueda de información. (Consulta la sección *«Modelo de recolección de bayas»*). [11, 12]
- **1991 — Carol Kuhlthau**: Profesora e investigadora de la Escuela de Comunicación e Información de la Universidad de Rutgers. Desarrolló un modelo del **proceso de búsqueda de información (ISP)** de seis etapas, que ilustra cómo cambian las emociones de los usuarios en cada fase de la búsqueda. (Consulta la sección *«Modelo del proceso de búsqueda de información»*). [13, 14]
- **1992 — Vicki L. O’Day y Robin Jeffries**: Investigadoras del Laboratorio de Software y Tecnología de Hewlett-Packard. Publicaron investigaciones sobre orientación (*orienteering*), enfocándose en cómo los usuarios asimilan los resultados de una búsqueda de información y luego los utilizan para resolver el problema que motivó la búsqueda. [15]
- **1995 — Nicholas J. Belkin y colaboradores**: Belkin (profesor e investigador de la Escuela de Comunicación, Información y Estudios Bibliotecarios de la Universidad de Rutgers) junto a Colleen Cool, Adelheit Stein y Ulrich Thiel postularon una teoría sobre las estrategias de búsqueda de información. [16]
- **1995 — Peter Pirolli y Stuart K. Card**: Investigadores del Centro de Investigación de Xerox en Palo Alto (PARC). Presentaron su rigurosa **teoría del forrajeo de información** (*information foraging theory*), que incluye modelos para parcelas de información (*information patches*), rastro de información (*information scent*) y dietas de información (*information diets*). (Consulta la sección *«Forrajeo de información»*). [17]
- **1997 — Gary Marchionini**: Profesor e investigador de la Universidad de Carolina del Norte en Chapel Hill. Escribió *Information Seeking in Electronic Environments*, basado en sus investigaciones sobre estrategias de búsqueda de información. [18, 19]
- **1998 — Alistair G. Sutcliffe y Mark Ennis**: Sutcliffe (posteriormente profesor de Ingeniería de Sistemas en la Universidad de Mánchester) teorizó sobre la cognición y la recuperación de información. [20, 21]
- **1998 — Chun Wei Choo, Brian Detlor y Don Turnbull**: Docentes de Estudios de la Información en la Universidad de Toronto. Idearon un modelo integrado de navegación y búsqueda en la Web. (Consulta la sección *«Modelo integrado de navegación y búsqueda»*). [22, 34, 35]
- **2004 — Kalervo Järvelin y Peter Ingwersen**: Profesores e investigadores de la Universidad de Tampere y la Real Escuela de Bibliotecología y Ciencias de la Información de la Universidad de Copenhague, respectivamente. Estudiaron la búsqueda de información desde una perspectiva orientada a tareas. [23]
- **2005 — Allen Edward Foster**: En la Universidad de Aberystwyth, publicó su modelo no lineal del comportamiento de búsqueda de información. [24]
- **2005 — Anne Aula**: Presentó su disertación doctoral sobre estrategias de usuario para la búsqueda web en la Universidad de Tampere. [25]
- **2006 — Ralf Schlosser, Oliver Wendt, Suresh Bhavnani y Barbara Nail-Chiwetalu**: Schlosser (profesor e investigador en la Universidad Northeastern) y sus colegas exploraron el modelo de **crecimiento de perlas** (*pearl-growing*) en la búsqueda de información. (Consulta la sección *«Modelo de crecimiento de perlas»*). [26]

En las siguientes secciones profundizaremos en estas investigaciones académicas y corporativas para examinar los modelos y teorías más útiles para entender cómo los usuarios buscan información en espacios digitales.

#### Patrones para actividades de búsqueda de información
El modelo conductual de David Ellis para el diseño de sistemas de recuperación de información identifica ocho patrones de actividades de búsqueda de información útiles en diferentes situaciones:

- **Iniciación** (*Starting*): Realizar una búsqueda inicial de fuentes relevantes de información.
- **Encadenamiento** (*Chaining*): Seguir una serie de referencias enlazadas, tales como citas bibliográficas en libros o artículos, o hipervínculos en la Web.
- **Exploración** (*Browsing*): Buscar información sobre temas de interés potencial de forma semiestructurada.
- **Diferenciación** (*Differentiating*): Filtrar las fuentes de información en función de su tipo, autoridad y calidad.
- **Monitoreo** (*Monitoring*): Comprobar periódicamente fuentes específicas de información para mantenerse al día con los avances en un área de interés.
- **Extracción** (*Extracting*): Examinar metódicamente una fuente de información específica para extraer datos pertinentes.
- **Verificación** (*Verifying*): Validar y corroborar que la información obtenida sea precisa y fidedigna.
- **Finalización** (*Ending*): Realizar las actividades de búsqueda necesarias para concluir la investigación sobre un tema o cerrar un proyecto. [27]

#### Modelo de recolección de bayas (*Berrypicking model*)
En su artículo *«The Design of Browsing and Berrypicking Techniques for the Online Search Interface»*, Marcia Bates describe el comportamiento de las personas al realizar búsquedas reales:

> «Los usuarios pueden comenzar con una sola característica de un tema amplio o con una sola referencia relevante e ir avanzando a través de diversas fuentes. Cada nueva pieza de información que encuentran les aporta nuevas ideas y direcciones a seguir y, en consecuencia, una nueva concepción de la consulta. En cada etapa, no se limitan a modificar los términos de búsqueda para obtener una mejor coincidencia con una consulta estática; más bien, la consulta misma —así como los términos utilizados— cambia continuamente, en parte o en su totalidad. Este tipo de búsqueda se denomina... **búsqueda evolutiva**.
>
> Además, en cada etapa, con cada concepción diferente de la consulta, el usuario puede identificar información y referencias útiles. En otras palabras, la consulta no se satisface con un único conjunto final de resultados recuperados, sino mediante una serie de selecciones de referencias individuales y fragmentos de información en cada etapa de la búsqueda en constante modificación. Esta recuperación fragmento a fragmento se denomina... **recolección de bayas** (*berrypicking*).»

Bates eligió este término porque la actividad de recolectar arándanos o bayas en el bosque es análoga a esta recuperación de información: *«Las bayas están dispersas en los arbustos; no vienen en racimos compactos»*, por lo que quien las recolecta debe tomarlas una a una. La necesidad de búsqueda de un usuario puede evolucionar o no.

*Figura 2.1: Modelo de recolección de bayas (berrypicking) de Marcia Bates.*

El modelo de *berrypicking* de Bates reconoce que las necesidades y metas de búsqueda de información son dinámicas y evolucionan conforme las personas descubren nueva información y aprenden más sobre el dominio explorado. Demuestra que la búsqueda de información es un proceso altamente iterativo que a menudo se extiende a través de múltiples sesiones. [28]

#### Modelo del proceso de búsqueda de información (*Information-search process model*)
El modelo del proceso de búsqueda de información (ISP) de seis etapas de Carol Kuhlthau modela el proceso holístico de búsqueda, considerando las tareas del usuario así como los sentimientos, pensamientos y acciones específicos característicos de cada fase:

1. **Iniciación** (*Initiation*): El usuario toma conciencia por primera vez de una falta de conocimiento o comprensión; los sentimientos de incertidumbre y aprensión son comunes.
2. **Selección** (*Selection*): El usuario identifica un área, tema o problema general; la incertidumbre inicial suele dar paso a un breve optimismo y a la disposición para iniciar la búsqueda.
3. **Exploración** (*Exploration*): Al encontrar información inconsistente o incompatible, la frustración, la confusión y la duda aumentan con frecuencia, y las personas sienten que pierden confianza. Muchos usuarios no logran avanzar más allá de esta etapa.
4. **Formulación** (*Formulation*): Una vez que la necesidad de información se enfoca con claridad, la incertidumbre disminuye y la confianza comienza a aumentar.
5. **Recopilación** (*Collection*): Cuando el usuario recopila información pertinente a su enfoque definido, la incertidumbre desaparece, la confianza se consolida y el interés se profundiza.
6. **Presentación** (*Presentation*): Tras completar con éxito la búsqueda, el usuario alcanza una nueva comprensión, pudiendo explicar lo aprendido o ponerlo en práctica, experimentando satisfacción. Por el contrario, si no encontró la información requerida, experimenta decepción.

Kuhlthau postula un «principio de incertidumbre para la búsqueda de información» que abarca tanto la incertidumbre afectiva como la cognitiva. Los períodos de mayor incertidumbre representan puntos clave de oportunidad para asistir al usuario mediante el diseño de la interfaz y la AI. [29]

#### Forrajeo de información (*Information foraging*)
Peter Pirolli y Stuart Card formularon su teoría del forrajeo de información para comprender cómo las personas adaptan sus estrategias y tecnologías para buscar, recopilar y consumir información en función de las dinámicas del entorno. Al igual que los animales maximizan la tasa de energía ganada por unidad de tiempo al buscar alimento, los seres humanos optimizan la tasa de información valiosa obtenida respecto al costo (tiempo y esfuerzo) de procesarla.

La teoría del forrajeo de información se compone de tres modelos:

##### Modelo de parcelas de información (*Information-patch model*)
Una **parcela de información** (*information patch*) es una agrupación o cúmulo de información valiosa dentro de un espacio de información (por ejemplo, una colección de documentos o secciones dentro de un documento).

Los forrajeadores de información realizan dos tipos de actividades:
- **Actividades entre parcelas** (*Between-patch activities*): Tiempo dedicado a desplazarse de una parcela a otra tras agotar la información útil de la primera. Reducir las actividades entre parcelas —por ejemplo, eligiendo un espacio con mayor densidad de parcelas útiles— maximiza la ganancia de información.
- **Actividades dentro de la parcela** (*Within-patch activities*): Tiempo invertido dentro de una parcela concreta (por ejemplo, refinando términos de búsqueda). El usuario debe decidir cuándo abandonar una parcela: debe permanecer en ella solo mientras sea fructífera y desplazarse cuando el rendimiento comience a decaer. [31]

##### Modelo del rastro de información (*Information-scent model*)
El **rastro o aroma de información** (*information scent*) es la percepción imperfecta que los usuarios tienen sobre el valor, costo o ruta de acceso hacia fuentes de información a partir de pistas proximales (enlaces, encabezados, citas bibliográficas).

Los usuarios utilizan el rastro de información para evaluar la conveniencia de una ruta antes de recorrerla. Si el rastro es fuerte y claro, avanzan con confianza; si es débil o confuso, recurren a conjeturas o a una navegación errática (*random walk*). Los usuarios escanean títulos de página, encabezados de sección e hipervínculos buscando **palabras desencadenantes** (*trigger words*) que les transmitan un rastro semántico inequívoco. [32, 33]

##### Modelo de dieta de información (*Information-diet model*)
Las fuentes de información varían en su rentabilidad (el valor obtenido en relación con el costo de procesar su contenido). Pirolli y Card formulan dos principios:
- **Principio de la oportunidad perdida**: Quienes buscan información deben ignorar una clase de elementos si el rendimiento previsto es menor que la tasa de ganancia esperada de otras clases de información más valiosas.
- **Independencia de la inclusión respecto a la tasa de encuentro**: La decisión de incluir una fuente en la «dieta informativa» debe depender de su rentabilidad intrínseca y no de la frecuencia con la que se tropieza con ella en el entorno. A mayor disponibilidad de información altamente rentable, más selectiva y especializada se vuelve la dieta de información del usuario. [34]

#### Modelo integrado de navegación y búsqueda
Choo, Detlor y Turnbull integraron las modalidades de búsqueda y navegación en la Web en cuatro modos principales de búsqueda de información:

- **Visualización no dirigida** (*Undirected viewing*): Sin un objetivo de búsqueda específico. Se caracteriza por acciones de *iniciación* (visitar páginas de inicio predeterminadas o portales de noticias) y *encadenamiento* (seguir hipervínculos por curiosidad o azar).
- **Visualización condicionada** (*Conditioned viewing*): Orientada a temas de interés general. Involucra acciones de *exploración* (revisar tablas de contenido y mapas de sitio), *diferenciación* (guardar en marcadores o imprimir fuentes valoradas previamente) y *monitoreo* (revisitar periódicamente sitios seleccionados).
- **Búsqueda informal** (*Informal search*): Búsqueda activa pero no exhaustiva en un conjunto acotado de sitios diferenciados. Se emplean funciones de búsqueda local simple para extraer la información más relevante o reciente sin pretensión de exhaustividad.
- **Búsqueda formal** (*Formal search*): Búsqueda estructurada, profunda y sistemática orientada a la toma de decisiones. Se recurre a motores de búsqueda avanzados, consultas complejas, evaluación rigurosa de fuentes y herramientas de alerta o monitoreo continuo. [35]

#### Modelo de crecimiento de perlas (*Pearl-growing model*)
Sheryl Ramer define el crecimiento de perlas por citación como el proceso de tomar las características de un artículo o documento altamente relevante y autorizado (denominado «perla») para localizar otros materiales similares.

El proceso estructurado por Ralf Schlosser y colaboradores consta de:
1. Encontrar un artículo o documento relevante (la perla).
2. Identificar los términos e índices bajo los cuales está catalogado en una base de datos.
3. Buscar otros artículos relevantes en la misma base de datos utilizando dichos términos mediante consultas facetadas (combinando facetas con operadores `AND` y sinónimos con operadores `OR`).
4. Repetir los pasos 2 y 3 en otras bases de datos.
5. Repetir los pasos 1 a 4 para los nuevos artículos encontrados.
6. Detenerse cuando los resultados recuperados ofrezcan una relevancia decreciente. [36, 37]

#### Construcción de sentido (*Sensemaking*)
Como señalan Tony Russell-Rose y Tyler Tate en *Designing the Search Experience*, *«encontrar información es solo la mitad de la ecuación; los usuarios también deben darle sentido a lo que encuentran»*. El *sensemaking* es el proceso cognitivo mediante el cual las personas atribuyen significado a la información y asimilan nuevos conocimientos. [39]

Brenda Dervin concibe el *sensemaking* a través de tres componentes:
- **Situaciones**: El contexto espaciotemporal en el que las personas construyen sentido.
- **Brechas** (*Gaps*): Las lagunas informativas o interrogantes que deben salvarse para avanzar.
- **Usos**: La aplicación práctica que se da a la información una vez que ha cobrado sentido. [40]

Pirolli y Card describen un ciclo iterativo de dos grandes bucles:
1. **Bucle de forrajeo de información**: Búsqueda en fuentes externas, recopilación rápida de evidencia en una «caja de zapatos» metafórica (*shoebox*), y extracción de fragmentos clave hacia un archivo de evidencias.
2. **Bucle de construcción de sentido**: Desarrollo de un esquema mental o externo (mapas conceptuales, diagramas de afinidad), formulación y prueba de hipótesis, y elaboración del producto final de conocimiento (informe, presentación o diseño). [41, 42, 44]

---

### Sección 3: Estrategias y tácticas de búsqueda de información

Las estrategias y tácticas de los usuarios provienen de sus metas inmediatas, su motivación, el tiempo disponible y su experiencia previa.

Marcia Bates establece las siguientes distinciones conceptuales:
- **Estrategia de búsqueda**: El plan general para la totalidad del proceso de búsqueda.
- **Táctica de búsqueda**: Cada movimiento o maniobra individual que una persona realiza hacia el objetivo de encontrar la información deseada.
- **Conducta de búsqueda**: Las acciones observables y los procesos de pensamiento que las personas despliegan al buscar. [45]

#### Respaldo a las estrategias de búsqueda, exploración y formulación de preguntas
Una arquitectura de información óptima debe respaldar tres grandes estrategias:
1. **Exploración** (*Browsing*): Desplazamiento intuitivo a través de categorías y enlaces.
2. **Búsqueda** (*Searching*): Consulta directa mediante motores y filtros.
3. **Formulación directa de preguntas** (*Asking*): Impulsada por la adopción de asistentes de inteligencia artificial y chatbots conversacionales que entregan respuestas inmediatas a consultas en lenguaje natural. [46]

#### Perspectiva holística de las estrategias según el esfuerzo requerido
Siguiendo el principio del menor esfuerzo formulado por Bates (*Principle of Least Effort*), las personas tienden a preferir las vías que exigen menor energía cognitiva:

```
[Menor esfuerzo]                                                      [Mayor esfuerzo]
Conciencia contextual  -->  Monitoreo  -->  Búsqueda de conocidos  -->  Exploración / Investigación exhaustiva
```

- **Conciencia contextual** (*Context awareness*): Absorción pasiva de información del entorno físico o social sin esfuerzo consciente. [48]
- **Monitoreo** (*Monitoring*): Atención pasiva o semiactiva a flujos informativos periódicos (canales RSS, boletines por correo, notificaciones push, redes sociales). [49]
- **Búsqueda de elementos conocidos** (*Seeking known items*): Acción directa y orientada a un objetivo claro para obtener una respuesta fáctica precisa. [50]
- **Búsqueda exploratoria** (*Exploratory seeking*): Proceso abierto y de alto esfuerzo cognitivo. Barbara Kwasnik identifica seis conductas funcionales durante la exploración:
  1. *Orientación*: Comprender la estructura y el contenido del espacio.
  2. *Marcado de lugares*: Señalizar elementos para revisarlos posteriormente.
  3. *Identificación*: Juzgar la relevancia preliminar del contenido.
  4. *Resolución de anomalías*: Subsanar confusiones conceptuales o estructurales.
  5. *Comparación*: Cotejar elementos o estructuras para clarificar objetivos.
  6. *Transiciones*: Avanzar hacia información promisoria o alejarse de vías infructuosas. [52]
- **Investigación exhaustiva** (*Exhaustive research*): Búsqueda rigurosa donde no es aceptable conformarse (*satisficing*) con un resultado parcial.

#### Tácticas de búsqueda de información
Bates clasifica las tácticas de búsqueda en cuatro categorías:
- **Tácticas de monitoreo**: Acciones orientadas a mantener el seguimiento y la eficiencia en la búsqueda.
- **Tácticas de estructura de archivos**: Maniobras para desplazarse por la jerarquía estructural o carpetas del espacio de información.
- **Tácticas de formulación de búsqueda**: Técnicas para redactar, ampliar o restringir la consulta.
- **Tácticas terminológicas**: Selección y ajuste del vocabulario y sinónimos utilizados en la búsqueda. [54]

---

### Sección 4: Comportamientos de búsqueda de información

En el contexto de los espacios de información digital, los comportamientos de búsqueda se dividen en dos grandes clases:

#### 1. Búsqueda de elementos específicos y conocidos (*Known-Item Seeking*)
- **Búsqueda directa** (*Searching for known items*): El usuario introduce una consulta en la barra de búsqueda sabiendo que existe una respuesta unívoca. Si el ecosistema involucra múltiples aplicaciones, puede convertirse en un proceso iterativo multisitio.
  - *Figura 2.2: Búsqueda para encontrar un elemento de información conocido.*
  - *Figura 2.3: Búsqueda iterativa en múltiples fuentes.*
- **Exploración para encontrar elementos conocidos** (*Browsing to find known items*): Navegar por menús y directorios cuando se conoce de antemano la ubicación exacta de la información.
  - *Figura 2.4: Exploración para encontrar un elemento conocido.*
- **Regreso a elementos conocidos** (*Returning to known items*): Acceder nuevamente a un recurso previamente localizado.
- **Búsqueda de información actualizada** (*Seeking updated information*): Monitorear cambios mediante marcadores, listas de deseos, favoritos o notificaciones automáticas.

#### 2. Búsqueda de información exploratoria (*Exploratory Information Seeking*)
- **Navegación exploratoria** (*Exploratory browsing*): Navegar sin una definición rígida de la meta, guiándose por la curiosidad o el descubrimiento casual (*serendipity*).
  - *Figura 2.5: Navegación exploratoria.*
- **Búsqueda exploratoria** (*Exploratory searching*): Formulación no lineal y ensayo de múltiples consultas y filtros para adquirir comprensión sobre un tema nuevo.
  - *Figura 2.6: Búsqueda exploratoria.*
- **Integración de búsqueda y navegación** (*Integrating searching and browsing*): Alternancia fluida entre consultar el buscador, seguir hipervínculos contextuales y refinar términos.
  - *Figura 2.7: Búsqueda y exploración integradas.*

---

### Sección 5: Resumen

En este capítulo has aprendido la importancia crítica de comprender las necesidades de búsqueda de información de los usuarios antes de diseñar una arquitectura de información. Exploramos los modelos clásicos de búsqueda y construcción de sentido (*sensemaking*), las estrategias y tácticas ordenadas por nivel de esfuerzo, y los comportamientos concretos que los usuarios despliegan tanto en la búsqueda de elementos conocidos como en la exploración abierta.

En el **Capítulo 3, Principios de diseño**, continuaremos construyendo los conocimientos fundamentales para aprender a pensar como un diseñador. Conocerás principios de diseño de experiencia de usuario (UX) que aprovechan las capacidades cognitivas y visuales humanas, así como principios de orientación y navegación espacial (*wayfinding*) específicos para la arquitectura de información.

---

### Sección 6: Referencias

Para facilitar el acceso a los enlaces y referencias bibliográficas de este capítulo, se encuentran disponibles en la web en:
[https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter02](https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter02)

---

### Sección 7: Lecturas complementarias

#### Libros
- Andrea Resmini y Luca Rosati. *Pervasive Information Architecture: Designing Cross-Channel User Experiences*. Burlington, MA: Morgan Kaufmann, 2011.
- Bella Martin y Bruce Hanington. *Universal Methods of Design*. Beverly, MA: Rockport Publishers, 2012.
- Gary Marchionini. *Information Seeking in Electronic Environments*. Cambridge, Reino Unido: Cambridge University Press, 1997.
- James Kalbach. *Designing Web Navigation*. Sebastopol, CA: O’Reilly Media, Inc., 2007.
- Marti A. Hearst. *Search User Interfaces*. Cambridge, Reino Unido: Cambridge University Press, 2009.
- Peter Morville. *Ambient Findability*. Sebastopol, CA: O’Reilly Media, Inc., 2005.
- Peter Morville y Louis Rosenfeld. *Information Architecture for the World Wide Web* (2ª ed.). Sebastopol, CA: O’Reilly Media, Inc., 2002.
- Tony Russell-Rose y Tyler Tate. *Designing the Search Experience: The Information Architecture of Discovery*. Waltham, MA: Morgan Kaufmann, 2013.

#### Artículos y publicaciones científicas
- Brenda Dervin. «From the Mind’s Eye of the User: The Sense-making Qualitative-Quantitative Methodology». En Jack D. Glazier y Ronald R. Powell, *Qualitative Research in Information Management*. Santa Barbara, CA: Libraries Unlimited, 1992. [[Enlace](https://www.semanticscholar.org/paper/From-the-mind%E2%80%99s-eye-of-the-user%3A-The-sense-making-Dervin/117927016793d5d79305c0ed04f5655a0c4c9558)]
- Carol C. Kuhlthau. «The Role of Experience in the Information Search Process of an Early Career Information Worker: Perceptions of Uncertainty, Complexity, Construction, and Sources». (PDF) *Journal of the American Society for Information Science*, Vol. 50, Nº 5, 1999. [[Enlace](https://asistdl.onlinelibrary.wiley.com/doi/10.1002/%28SICI%291097-4571%281999%2950%3A5%3C399%3A%3AAID-ASI3%3E3.0.CO%3B2-L)]
- Chun Wei Choo, Brian Detlor y Don Turnbull. «A Behavioral Model of Information Seeking on the Web: Preliminary Results of a Study of How Managers and IT Specialists Use the Web». (PDF) *ASIS Annual Meeting*, 1998. [[Enlace](https://files.eric.ed.gov/fulltext/ED438799.pdf)]
- David Ellis, Deborah Cox y Katherine Hall. «A Comparison of the Information Seeking Patterns of Researchers in the Physical and Social Sciences». (PDF) *Journal of Documentation*, 1993. [[Enlace](https://www.researchgate.net/publication/235802762_A_Comparison_of_the_Information_Seeking_Patterns_of_Researchers_in_the_Physical_and_Social_Sciences)]
- Gary Marchionini. «Exploratory Search: From Finding to Understanding». (PDF) *Communications of the ACM*, 2006. [[Enlace](https://www.researchgate.net/profile/Gary-Marchionini/publication/220422328_Marchionini_G_Exploratory_search_from_finding_to_understanding_Comm_ACM_494_41-46/links/00463526ec57f5f6b2000000/Marchionini-G-Exploratory-search-from-finding-to-understanding-Comm-ACM-494-41-46.pdf)]
- Marcia J. Bates. «Information Behavior». En *Encyclopedia of Library and Information Sciences*, 3ª ed. CRC Press, Vol. 3, 2010. [[Enlace](https://pages.gseis.ucla.edu/faculty/bates/articles/information-behavior.html)]
- Peter Pirolli. «The Use of Proximal Information Scent to Forage for Distal Content on the World Wide Web». (PDF) 2006. [[Enlace](https://www.researchgate.net/publication/244515739_The_Use_of_Proximal_Information_Scent_to_Forage_for_Distal_Content_on_the_World_Wide_Web)]
- Peter Pirolli y Stuart Card. «Information Foraging in Information Access Environments». (PDF) *Proceedings of the ACM CHI Conference*, 1995. [[Enlace](https://www.researchgate.net/profile/Peter-Pirolli/publication/221515012_Information_Foraging_in_Information_Access_Environments/links/0912f50d23f4080f7e000000/Information-Foraging-in-Information-Access-Environments.pdf)]
- T.D. Wilson. «Evolution in Information Behavior Modeling: Wilson’s Model». En *Theories of Information Behavior*, 2005. [[Enlace](https://www.semanticscholar.org/paper/Evolution-in-information-behavior-modeling-%3A-Wilson-Wilson/4d695d5eb58f5f269b9b0474b93a119cadfe1aab?p2df)]
- T.D. Wilson. «Human Information Behavior». (PDF) *Informing Science*, Vol. 3, Nº 2, 2000. [[Enlace](https://www.semanticscholar.org/paper/Evolution-in-information-behavior-modeling-%3A-Wilson-Wilson/4d695d5eb58f5f269b9b0474b93a119cadfe1aab?p2df)]
- T.D. Wilson. «The Cognitive Approach to Information-Seeking Behaviour and Information Use». (PDF) *Social Science Information Studies*, 1984/2018. [[Enlace](https://www.researchgate.net/profile/Tom_Wilson25/publication/329611261_THE_COGNITIVE_APPROACH_TO_INFORMATION-SEEKING_BEHAVIOUR_AND_INFORMATION_USE/links/5c123165299bf139c75500eb/THE-COGNITIVE-APPROACH-TO-INFORMATION-SEEKING-BEHAVIOUR-AND-INFORMATION-USE.pdf)]
