# Parte II: Fundamentos de la Estrategia de Arquitectura de Información

## Capítulo 5: Métodos de investigación de UX para la arquitectura de información

Aunque muchos métodos de investigación de experiencia de usuario (UX) ampliamente aplicables resultan útiles en el diseño de arquitecturas de información para espacios y productos digitales, los investigadores de UX han ideado métodos específicos, tanto generativos como evaluativos, con el propósito expreso de optimizar la calidad de las arquitecturas de información. Durante la fase de **Descubrimiento** (*Discovery*) de un proyecto, antes de definir los requisitos, se lleva a cabo investigación generativa para comprender cómo los usuarios objetivo reales o potenciales organizarían y etiquetarían clases particulares de información. A lo largo del proceso de **Diseño**, se evalúa y refina iterativamente la estructura, el etiquetado y la localizabilidad (*findability*) resultante.

En este capítulo exploraremos los métodos de investigación de UX aplicados específicamente a la arquitectura de información, organizados en cuatro grandes categorías:

- Métodos de clasificación de tarjetas (*card sorting*) para comprender y evaluar jerarquías de información
- Otros métodos de investigación de UX para descubrir la estructura y el etiquetado óptimos
- Métodos de investigación de UX para evaluar la localizabilidad
- Analítica de datos para comprender y mejorar las arquitecturas de información

---

### Sección 1: Métodos de clasificación de tarjetas (*Card Sorting*)

#### Aspectos generales del *card sorting*
- **Propósito**: El objetivo primordial es comprender y aprovechar los modelos mentales de los usuarios objetivo para garantizar que encuentren la información necesaria. Permite descubrir qué categorías son significativas para ellos y qué términos resultan óptimos para nombrar secciones, categorías y enlaces de navegación primaria y secundaria.
- **Descripción**: Se crea un conjunto de entre 30 y 100 tarjetas que representan los objetos de contenido más importantes. Cada tarjeta contiene una palabra, frase o imagen descriptiva a un nivel homogéneo de granularidad. Se recomienda realizar una prueba piloto pensando en voz alta (*think-aloud*) y registrar sesiones en audio/video.
- **Cuándo**: En la etapa final de la fase de Descubrimiento o al incorporar nuevas secciones o categorías a un producto existente.
- **Dónde**: Presencial en laboratorio (genera datos cualitativos ricos) o remoto no moderado mediante software especializado (genera grandes volúmenes de datos cuantitativos).
- **Participantes**: Usuarios objetivo representativos. En sesiones individuales se recomiendan entre 6 y 12 participantes (o más de 15 si hay discrepancias); para estudios estadísticos generalizables, entre 30 y 50. En sesiones grupales, de 3 a 5 participantes por grupo.
- **Tipo de datos**: Datos cualitativos (observaciones, justificaciones verbales) y cuantitativos (porcentajes de coincidencia y frecuencias de agrupación).
- **Análisis de datos**: Hojas de cálculo para identificar patrones, matrices de similitud, diagramas de afinidad o software de análisis de conglomerados (*cluster analysis* / dendrogramas).
  - *Figura 5.1: Ejemplo de diagrama de análisis de conglomerados por Jim Ross.*
- **Nivel de esfuerzo**: Moderado en sesiones individuales presenciales; bajo en sesiones grupales; mínimo en pruebas automatizadas remotas.
- **Entregables**: Diagramas de árbol, dendrogramas y tablas con agrupaciones y términos propuestos.
- **Inversión**: Costo moderado a bajo con alto retorno de inversión.
- **Libro recomendado**: Donna Spencer, *Card Sorting: Designing Usable Categories* (Rosenfeld Media, 2009).

#### Clasificación de tarjetas abierta (*Open Card Sorting*)
- **Propósito**: Investigación generativa para descubrir cómo los usuarios agrupan contenidos de forma natural y qué nombres otorgan espontáneamente a dichas categorías.
- **Descripción**: Los participantes reciben tarjetas de contenido sin categorías predefinidas. Tras agruparlas, utilizan notas adhesivas (*Post-it*) para asignar un nombre a cada grupo creado y, opcionalmente, agrupar categorías en jerarquías mayores.
  - *Figura 5.2: Ejemplo de clasificación de tarjetas abierta por Jim Ross.*
- **Análisis de datos**: Requiere normalizar etiquetas sinónimas (por ejemplo, consolidar «Diseño UX», «Experiencia de usuario» y «Diseño de interfaz») antes de calcular porcentajes y frecuencias estadísticas.

#### Clasificación de tarjetas Delphi modificada (*Modified-Delphi Card Sorting*)
- **Propósito**: Técnica generativa basada en el método Delphi que busca construir un modelo estructural consensuado de forma iterativa y progresiva.
- **Descripción**: Ideada por Celeste Lyn Paul. Un participante semilla (*seed participant*) realiza una clasificación inicial completa. Los participantes subsecuentes revisan de manera individual el modelo heredado, modificándolo y refinándolo en voz alta hasta alcanzar un consenso grupal estable.
  - *Figura 5.3: Ejemplo de clasificación Delphi modificada por Jim Ross.*
- **Análisis de datos**: Genera un único modelo estructural consolidado, lo que agiliza y simplifica enormemente el análisis posterior.

#### Clasificación de tarjetas cerrada (*Closed Card Sorting*)
- **Propósito**: Investigación evaluativa para validar si una estructura de categorías existente o propuesta coincide con el modelo mental de los usuarios.
- **Descripción**: Los participantes reciben tarjetas de contenido junto con un conjunto de tarjetas de categorías preestablecidas y deben ubicar cada contenido bajo la categoría que consideren correcta.
  - *Figura 5.4: Ejemplo de clasificación de tarjetas cerrada por Jim Ross.*
- **Cuándo**: Fases avanzadas del diseño para validar propuestas preliminares o al incorporar nuevo contenido a una arquitectura ya consolidada.
- **Análisis de datos**: Medición directa de la frecuencia y tasa de acierto con la que los participantes asignan los contenidos a las categorías previstas.

---

### Sección 2: Métodos de investigación de UX que informan la estructura y el etiquetado

#### Listado libre (*Free-Listing*)
- **Propósito**: Técnica generativa descrita por Rashmi Sinha para explorar el dominio semántico de los usuarios, revelando el alcance, los límites y el vocabulario natural con el que conciben una categoría.
- **Descripción**: Se solicita a los participantes que listen espontáneamente todos los elementos que pertenezcan a una categoría determinada (por ejemplo: *«Mencione todos los tipos de productos que se le ocurran»*). La relevancia de los elementos se determina mediante dos métricas:
  1. **Distancia de rango promedio** (*Average rank distance*): Cuanto más arriba aparece un elemento en la lista, mayor es su saliencia cognitiva.
     - *Figura 5.5: Ejemplo de matriz de similitud por distancia de rango promedio (Rashmi Sinha).*
  2. **Coocurrencia** (*Co-occurrence*): Frecuencia con la que múltiples participantes mencionan los mismos pares de elementos.
     - *Figura 5.6: Ejemplo de matriz de coocurrencia (Rashmi Sinha).*
     - *Figura 5.7: Ejemplo de matriz de categorías por Marius Dønnestad.*
- **Cuándo y Dónde**: Al inicio de la fase de Descubrimiento, presencialmente o mediante encuestas en línea.
- **Participantes**: De 6 a 12 participantes (o hasta 30 si existe alta dispersión).
- **Tipo de datos**: Cualitativos (términos y categorías) y cuantitativos (rangos y frecuencias de aparición).
- **Análisis de datos**: Ordenación por frecuencia de mención y matrices de similitud procesadas con software de conglomerados.

---

### Sección 3: Métodos de investigación de UX para evaluar la localizabilidad (*Findability*)

#### Clasificación inversa de tarjetas (*Reverse Card Sorting*)
- **Propósito**: Método evaluativo cuantitativo para validar la jerarquía de niveles superiores de una arquitectura de información.
- **Descripción**: Se presenta el nivel superior de la jerarquía (en tarjetas o mediante un diagrama estructural) y se pide a los participantes que indiquen en qué categoría principal esperarían encontrar un tema, enlace o tarea específica.
  - *Figura 5.8: Ejemplo de diagrama estructural para clasificación inversa por Chauncey Wilson.*
- **Cuándo**: Temprano en la definición estratégica o para auditar la línea base de un producto antes de su rediseño.
- **Tipo de datos y análisis**: Porcentaje medio de asignaciones correctas según la ruta prevista.

#### Evaluación de clasificación basada en tarjetas (*Card-Based Classification Evaluation*)
- **Propósito**: Creada por Donna Spencer para evaluar la taxonomía de forma aislada e independiente de la interfaz gráfica.
- **Descripción**: La jerarquía completa se numera con notación decimal (1.0, 1.1, 1.1.1...) en fichas individuales. Los participantes resuelven escenarios de tareas reales seleccionando sucesivamente las tarjetas que transmiten el mejor rastro de información (*information scent*) hasta alcanzar el nivel más profundo.
- **Análisis de datos**: Registro de rutas en una matriz de escenarios vs. categorías para detectar concentraciones de acierto o dispersiones por ambigüedad.
  - *Figura 5.9: Matriz de datos para evaluación de clasificación basada en tarjetas (Donna Spencer).*
- **Nivel de esfuerzo**: Breve (10 a 15 minutos por participante para 10-15 escenarios).

#### Pruebas de árbol (*Tree Testing*)
- **Propósito**: Evaluación cuantitativa remota de la estructura jerárquica y el etiquetado despojados de diseño visual.
- **Descripción**: Mediante herramientas en línea especializadas (*Treejack*), se presenta un árbol textual desplegable. El participante navega haciendo clic por las ramas hasta marcar el nodo donde cree que reside la respuesta a una tarea.
- **Métricas obtenidas**:
  - *Éxito directo*: Llegada al destino correcto por la ruta óptima sin retrocesos.
  - *Éxito indirecto*: Llegada al destino correcto tras retroceder o explorar rutas erróneas.
  - *Fracaso directo/indirecto*: Selección de un nodo incorrecto.
  - *Tiempo por tarea*: Mediana y rangos de duración.
  - *Impacto del primer clic*: Acertar en el primer nivel jerárquico eleva la tasa de éxito al 87%, mientras que un primer clic erróneo la reduce al 46%.

---

### Sección 4: Analítica de datos

Los registros automatizados de actividad ofrecen información cuantitativa sobre el comportamiento real de los usuarios en entornos en producción:
- Analítica de datos de uso
- Análisis de rutas (*Path analysis*)
- Analítica de registros de búsqueda (*Search-log analytics*)
- Datos complementarios: Análisis de sentimiento en redes sociales y métricas de soporte técnico / atención al cliente.

#### Analítica de datos de uso (*Usage-Data Analytics*)
- **Propósito**: Descubrir patrones reales de interacción a lo largo del tiempo, identificar páginas de alto tráfico y detectar puntos de fricción o abandono en la navegación.
- **Definición de KPIs**:
  - *Alcance*: Visitantes únicos, distribución geográfica, tráfico móvil vs. escritorio.
  - *Engagement*: Páginas vistas, tiempo en página, mapas de calor/desplazamiento, tasa de rebote (*bounce rate*) y tasa de salida (*exit rate*).
  - *Sentimiento*: Compartidos en redes sociales y valoraciones.
  - *Adquisición y Lealtad*: Nuevos registros, frecuencia de retorno y retención.
- **Configuración técnica**: Etiquetado consistente, filtrado de bots, agrupación de contenidos por tipología, segmentación demográfica y seguimiento de eventos personalizados (descargas, reproducciones, clics en menús).
- **Métricas clave para el arquitecto de información**:
  - *Páginas vistas y vistas únicas*: Identificación de categorías populares o subutilizadas.
  - *Conversiones*: Cumplimiento de objetivos comerciales estratégicos.
  - *Tasas de rebote y abandono*: Señal de etiquetado deficiente o expectativas no satisfechas.
  - *Tasas de entrada*: Páginas de aterrizaje clave que actúan como puertas de acceso principales.
  - *Volumen de búsquedas internas*: Indicador de dificultades para localizar contenido mediante la navegación.
- **Triangulación cualitativa**: Complementar los datos de analítica cuantitativa con entrevistas, pruebas de usabilidad o pruebas A/B para descifrar el «por qué» detrás de las cifras.
- **Libro recomendado**: Luke Hay, *Researching UX: Analytics* (SitePoint, 2017).

#### Análisis de rutas (*Path Analysis / Clickstream*)
- **Propósito**: Rastrear los flujos de navegación (*user flows*) para identificar rutas habituales, desviaciones y pasos críticos donde los usuarios abandonan procesos escalonados.
- **Descripción**: Configuración de embudos de conversión (*goal funnels*) para calcular el porcentaje de abandono en cada etapa sucesiva.
- **Análisis**: Identificar pantallas con caídas pronunciadas para corregir la señalización, enlaces rotos o inconsistencias contextuales.

#### Analítica de registros de búsqueda (*Search-Log Analytics*)
- **Propósito**: Revelar la intención explícita y el vocabulario real de los usuarios a través de las consultas ingresadas en el buscador interno.
- **Métricas y KPIs del sistema de búsqueda (Marko Hurst)**:
  - *Porcentaje de búsquedas con clics en resultados*: Mide la relevancia de los resultados ofrecidos.
  - *Porcentaje de búsquedas sin clics*: Alerta sobre falta de relevancia o títulos poco descriptivos.
  - *Porcentaje de consultas con cero resultados*: Detecta vacíos de contenido o fallos en sinónimos/lematización.
  - *Tasa de salida desde la página de resultados*: Usuarios que abandonan el sitio insatisfechos tras buscar.
  - *Porcentaje de sesiones con búsqueda*: Nivel de dependencia del buscador frente al menú de navegación.
  - *Promedio de búsquedas por sesión y tasa de refinamiento*: Refleja la necesidad de reformular términos ante resultados imprecisos.
  - *Tiempo y páginas vistas antes/después de buscar*: Indica si la búsqueda fue el primer recurso o el último tras frustrarse navegando.
  - *Consultas más frecuentes y su tasa de conversión*: Términos críticos que generan mayor valor de negocio.
  - *Términos descompuestos y agrupaciones de palabras clave*: Patrones semánticos para enriquecer el vocabulario controlado.
  - *Páginas de origen de la búsqueda*: Pantallas donde la navegación falla y empuja al usuario a buscar.
- **Los 5 enfoques de análisis de registros de búsqueda (Lou Rosenfeld)**:
  1. *Análisis de patrones*: Identificación de tendencias estacionales y términos más utilizados.
  2. *Análisis de fallos*: Estudio exhaustivo de consultas con cero resultados o alta tasa de salida.
  3. *Análisis de sesiones*: Reconstrucción de la secuencia completa de consultas de un usuario individual.
  4. *Análisis de audiencias*: Segmentación del comportamiento de búsqueda según perfiles o procedencia.
  5. *Análisis basado en objetivos*: Evaluación del impacto directo de la búsqueda en las conversiones y KPIs.
- **Aplicación práctica de los hallazgos**:
  - Incorporar sinónimos y variantes ortográficas al tesauro y vocabulario controlado.
  - Ajustar algoritmos de autocompletado y lematización (*stemming*).
  - Promover a la navegación principal aquellos temas intensamente buscados.
  - Crear nuevo contenido para satisfacer demandas no cubiertas.
  - Optimizar la presentación y fragmentos (*snippets*) de las páginas de resultados.
- **Libro recomendado**: Louis Rosenfeld, *Search Analytics for Your Site: Conversations with Your Customers* (Rosenfeld Media, 2011).

---

### Sección 5: Resumen

En este capítulo hemos explorado los métodos de investigación de UX concebidos para perfeccionar la arquitectura de información:
- Las modalidades de **clasificación de tarjetas** (abierta, Delphi modificada y cerrada) para diseñar y validar jerarquías.
- El **listado libre** para definir categorías y vocabularios.
- Los métodos de evaluación de **localizabilidad** (clasificación inversa, evaluación basada en tarjetas y pruebas de árbol).
- El aprovechamiento de la **analítica de datos** (datos de uso, flujos de navegación y registros de búsqueda) para fundamentar decisiones estratégicas basadas en el comportamiento real del usuario.

En el **Capítulo 6, Comprensión y estructuración del contenido**, abordaremos las heurísticas y métodos de análisis de contenido y el modelado conceptual del contenido.

---

### Sección 6: Referencias

Para facilitar el acceso a los enlaces y referencias bibliográficas de este capítulo, se encuentran disponibles en la web en:
[https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter05](https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter05)

---

### Sección 7: Lecturas complementarias: Libros

- Austina De Bonte y Drew Fletcher. *Scenario-Focused Engineering: A Toolbox for Innovation and Customer-Centricity*. Microsoft Press, 2014.
- Avinash Kaushik. *Web Analytics: An Hour a Day*. Wiley Publishing, Inc., 2007.
- Avinash Kaushik. *Web Analytics 2.0: The Art of Online Accountability and Science of Customer Centricity*. Wiley Publishing, Inc., 2009.
- Bella Martin y Bruce Hanington. *Universal Methods of Design: 100 Ways to Research Complex Problems, Develop Innovative Ideas, and Design Effective Solutions*. Rockport Publishers, 2012.
- Brad Nunnally y David Farkas. *UX Research: Practical Techniques for Designing Better Products*. O’Reilly Media, Inc., 2017.
- Catherine Courage y Kathy Baxter. *Understanding Your Users: A Practical Guide to User Requirements Methods, Tools, and Techniques*. Morgan Kaufmann Publishers, 2005.
- Donna Spencer. *A Practical Guide to Information Architecture* (2ª ed.). UX Mastery, 2014.
- Donna Spencer. *Card Sorting: Designing Usable Categories*. Rosenfeld Media, 2009.
- Elizabeth Goodman, Mike Kuniavsky y Andrea Moed. *Observing the User Experience: A Practitioner’s Guide to User Research* (2ª ed.). Morgan Kaufmann Publishers, 2012.
- Eric T. Peterson. *The Big Book of Key Performance Indicators*. 2006.
- James Lang y Emma Howell. *Researching UX: User Research*. SitePoint, 2017.
- Louis Rosenfeld. *Search Analytics for Your Site: Conversations with Your Customers*. Rosenfeld Media, LLC, 2011.
- Luke Hay. *Researching UX: Analytics*. SitePoint, 2017.
- Mike Kuniavsky. *Observing the User Experience: A Practitioner’s Guide to User Research*. Morgan Kaufmann Publishers, 2003.
- Peter Morville y Louis Rosenfeld. *Information Architecture for the World Wide Web* (3ª ed.). O’Reilly Media, Inc., 2007.
- Rochelle King, Elizabeth F. Churchill y Caitlin Tan. *Designing with Data: Improving the User Experience with A/B Testing*. O’Reilly Media, Inc., 2017.
