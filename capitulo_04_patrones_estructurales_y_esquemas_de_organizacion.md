# Parte I: Fundamentos de la Arquitectura de Información

## Capítulo 4: Patrones estructurales y esquemas de organización

Este capítulo proporciona conocimientos fundamentales adicionales que son esenciales para diseñar arquitecturas de información eficaces para espacios digitales, centrándose en las formas comunes en que puedes estructurar y organizar dichos espacios.

La página electrónica es la unidad básica de contenido en cualquier espacio de información digital. Dado que el software actual permite a las organizaciones crear contenido digital independientemente de su presentación, las empresas pueden publicar el mismo contenido a través de diversos medios, como páginas web, pantallas de aplicaciones móviles, páginas de libros electrónicos o documentos PDF. Estas páginas u objetos de contenido son los bloques de construcción fundamentales de cualquier espacio de información digital.

Para facilitar que las personas encuentren las páginas que necesitan, los arquitectos de información emplean patrones estructurales comunes que otorgan a los espacios una estructura coherente y navegable, así como esquemas conocidos para organizar la información de manera lógica y fácilmente comprensible.

El **modelo organizacional** de un espacio de información se compone de su patrón estructural y su esquema de organización, además de cualquier esquema de clasificación que utilice el patrón estructural, como veremos en el [Capítulo 7](https://subscription.packtpub.com/book/business-and-other/9781838827199/7), *Clasificación de la información*. Este modelo determina cómo las personas perciben y comprenden el espacio de información, establece el contexto en el que reside su información y define las expectativas sobre lo que es probable encontrar allí. [1]

En este capítulo exploraremos los siguientes temas clave:

- **Patrones estructurales**: Definen los tipos de relaciones estructurales que pueden existir entre grupos de objetos de contenido relacionados. Puedes emplear patrones comunes —solos o combinados— para dotar a las páginas de un marco inteligible.
- **Esquemas de organización**: Emplean características compartidas y abstractas de los objetos de contenido para crear agrupaciones lógicas mediante esquemas exactos, ambiguos o híbridos. [2]
- **LATCH (Los cinco percheros)**: Modelo de Richard Saul Wurman para organizar la información según Ubicación (*Location*), Alfabeto (*Alphabet*), Tiempo (*Time*), Categoría (*Category*) y Jerarquía (*Hierarchy*). [3]

---

### Sección 1: Patrones estructurales

¿Qué es un **patrón estructural**? Es una solución que los arquitectos de información pueden aplicar a un problema de diseño recurrente al definir una arquitectura de información coherente y navegable para las páginas de un espacio digital.

Los patrones estructurales proporcionan la base de la arquitectura de información. Al diseñar, debes seleccionar el patrón o combinación de patrones más adecuado para el contenido y las necesidades de los usuarios. El impacto primordial de los patrones estructurales elegidos es que determinan directamente cómo los usuarios pueden navegar.

A continuación, examinaremos los siguientes patrones estructurales:

1. Jerarquía o taxonomía
2. Base de datos relacional (Metadatos y Metadatos facetados)
3. Hipertexto
4. Secuencia lineal
5. Centro y radios (*Hub and spoke*)
6. Matriz
7. Estructuras híbridas

#### Jerarquía o taxonomía
Una jerarquía o taxonomía es una arquitectura de información descendente (*top-down*) —con la página de inicio en la cúspide— compuesta por objetos de contenido que pertenecen a categorías con relaciones lógicas de padre-hijo. Las categorías de nivel superior son los elementos padre de categorías secundarias más específicas.

El patrón jerárquico es el más común tanto en espacios digitales como en sistemas organizacionales del mundo real, por lo que resulta familiar e intuitivo. Cuando una jerarquía está bien diseñada, transmite con claridad la ubicación actual del usuario dentro del espacio y resulta fácil de aprender y navegar, incluso cuando no se busca un elemento concreto.

Al crear una jerarquía para todo un espacio digital, conviene limitar el número de categorías por nivel a menos de cincuenta. Si una categoría es demasiado extensa, debe subdividirse en subcategorías; si hay demasiadas categorías dispersas, deben combinarse las similares.

##### Jerarquías estrictas
En una jerarquía estricta, el objetivo es crear categorías de contenido mutuamente excluyentes que no se superpongan. Cada categoría de información existe en un único lugar dentro de la jerarquía, y cada página de contenido pertenece a una sola categoría.

*Figura 4.1: Una jerarquía estricta.*

##### Polijerarquías
La ambigüedad inherente al lenguaje a menudo hace necesario situar el contenido en más de una categoría. En una taxonomía polijerárquica, una página de contenido puede pertenecer a múltiples categorías y, por lo tanto, tener múltiples páginas padre.

*Figura 4.2: Una polijerarquía.*

Esto facilita que los usuarios encuentren la información dondequiera que esperen localizarla. Por ejemplo, en la revista web *UXmatters*, un artículo puede clasificarse bajo varios temas simultáneamente.

*Figura 4.3: La página de temas (Topics) en UXmatters.*

##### Equilibrio entre amplitud y profundidad
Es fundamental equilibrar la **amplitud** (número de elementos por nivel) y la **profundidad** (número de niveles jerárquicos):
- Una jerarquía **demasiado amplia y superficial** presenta demasiadas opciones visuales a la vez, abrumando al usuario.
  - *Figura 4.4: Una jerarquía amplia y superficial.*
- Una jerarquía **demasiado estrecha y profunda** exige demasiados clics sucesivos para alcanzar el contenido. Sin embargo, si existe un buen rastro de información (*information scent*) en cada paso, los usuarios suelen perseverar.
  - *Figura 4.5: Una jerarquía estrecha y profunda.*

Si diseñas un espacio nuevo que crecerá sustancialmente con el tiempo, es recomendable inclinarse inicialmente por la amplitud para evitar reestructuraciones tempranas.

#### Base de datos relacional
Los sistemas de gestión de bases de datos relacionales (RDBMS) constituyen el motor de la mayoría de los sistemas de gestión de contenidos (CMS) para espacios digitales homogéneos a gran escala. Cada registro en la base de datos representa un objeto de contenido cuyos campos almacenan fragmentos de contenido o metadatos.

El modelo de contenido o esquema define las entidades (tablas) y sus relaciones a través de claves primarias y foráneas. [4, 5] Este patrón es idóneo para espacios escalables con contenido estructurado que requiere mostrar los mismos elementos de información en distintos formatos y vistas (por ejemplo, resultados de búsqueda y fichas de producto en comercio electrónico).

*Figura 4.6: Ejemplo del patrón estructural de base de datos.*

##### Metadatos
Los metadatos son información sobre los datos. En un CMS se distinguen tres tipos:
- **Metadatos estructurales**: Definen los componentes discretos que conforman un objeto de contenido (por ejemplo, título, extracto, cuerpo).
- **Metadatos descriptivos**: Describen el objeto para facilitar la generación de listas relacionadas, navegación, búsqueda y filtrado (por ejemplo, categorías temáticas).
- **Metadatos administrativos**: Proporcionan el contexto empresarial y de gestión (por ejemplo, estado de publicación, autor, fecha). [6]

##### Metadatos facetados
Las facetas son conjuntos independientes de categorías planas o jerárquicas que describen un objeto desde diferentes perspectivas simultáneas. Un sitio web de recetas representa el uso típico de metadatos facetados:
- Tipo de comida (*Meal*)
- Plato (*Course*)
- Método de cocción
- Ingrediente principal
- Restricción dietética
- Tipo de cocina
- Festividad

#### Hipertexto
Un espacio de información en hipertexto carece de una estructura jerárquica global predefinida; las relaciones entre páginas se establecen exclusivamente mediante enlaces asociativos cruzados, formando una red o malla.

*Figura 4.7: Una estructura de hipertexto.*

Su principal fortaleza y debilidad es la máxima flexibilidad y escalabilidad. Resulta útil cuando no se puede predecir la evolución del contenido (como en wikis o bases de conocimiento colaborativas). Sin embargo, sin una estructura base clara, los usuarios pueden desorientarse y perderse en el hiperespacio. Por ello, el hipertexto se utiliza habitualmente como complemento asociativo de otros patrones estructurales principales.

#### Secuencia lineal
Una secuencia lineal es un camino ordenado de pasos secuenciales o páginas que los usuarios deben recorrer en un orden predeterminado.

*Figura 4.8: Una secuencia lineal.*

Debe utilizarse únicamente cuando existe una necesidad estricta de completar tareas ordenadas (asistentes de configuración, encuestas en línea, pruebas de evaluación, procesos de compra o recorridos guiados).

Según Mark Foltz, un camino bien estructurado tiene direccionalidad, con un principio, desarrollo y final claros, permitiendo al usuario evaluar su avance y la distancia restante hasta el destino. [7]

##### Pautas de diseño para secuencias lineales:
- Incluir un título general constante que identifique la secuencia completa.
- Incluir subtítulos específicos en cada página que describan el paso actual.
- Mostrar una lista o indicador de progreso con todos los pasos (indicando pasos completados, paso actual y pasos restantes).
- Proporcionar botones claros de navegación (`Siguiente`, `Anterior`, `Cancelar`, `Finalizar`).
- Incluir páginas de introducción y de resumen final cuando la complejidad lo amerite. [8]

##### Variantes de la secuencia lineal:
- **Con rutas alternativas**: Ofrece ramificaciones según elecciones previas antes de regresar al flujo principal.
  - *Figura 4.9: Secuencia lineal con rutas alternativas.*
- **Con opciones secundarias**: Permite consultar información opcional y retomar el paso.
  - *Figura 4.10: Secuencia lineal con opciones.*
- **Con retroceso (*backtracking*)**: Permite repetir o revisar una sección.
  - *Figura 4.11: Secuencia lineal con retroceso.*
- **Con atajos (*shortcuts*)**: Permite a usuarios avanzados saltar pasos no obligatorios.
  - *Figura 4.12: Secuencia lineal con atajos.*
- **Circular**: Ciclo continuo sin principio ni fin rígidos.
  - *Figura 4.13: Secuencia lineal circular.*

#### Centro y radios (*Hub and Spoke*)
En este patrón, un nodo central (*hub* o página de aterrizaje) actúa como punto de partida único hacia páginas secundarias (*spokes* o radios), desde las cuales el usuario siempre debe regresar al centro antes de continuar hacia otro destino.

*Figura 4.14: Estructura simple de centro y radios.*

Es muy común en aplicaciones móviles y secciones temáticas donde el *hub* presenta un índice o lista y los radios muestran artículos o fichas detalladas.

*Figura 4.15: Estructura compleja de centro y radios con múltiples núcleos.*  
*Figura 4.16: Espacio de información compuesto por una serie de centros.*

#### Matriz
Descrito por Jesse James Garrett en *The Elements of User Experience*, el patrón en matriz permite al usuario desplazarse a lo largo de dos o más dimensiones espaciales o conceptuales.

*Figura 4.17: Patrón estructural de matriz tridimensional.*

En una matriz 3D, el movimiento puede ser:
- Horizontal (de lado a lado)
- Vertical (arriba y abajo)
- Lateral (adelante y atrás)

Permite examinar el mismo conjunto de datos bajo distintas perspectivas y necesidades de usuario (análogo al filtrado facetado). Garrett advierte que usar matrices de más de tres dimensiones en la navegación primaria genera una complejidad excesiva para el usuario. [12]

#### Estructuras híbridas
Integran múltiples patrones estructurales complementarios para satisfacer diversas necesidades en un mismo ecosistema digital. Por ejemplo, una jerarquía global combinada con bases de datos relacionales en secciones de producto, enlaces hipertextuales asociativos y secuencias lineales en asistentes de compra.

*Figura 4.18: Ejemplo de estructura híbrida (secuencia lineal combinada con centro y radios).*

---

### Sección 2: Esquemas de organización

Los esquemas de organización permiten agrupar objetos de contenido compartiendo características lógicas. Peter Morville y Lou Rosenfeld los clasifican en tres tipos principales: [13]

1. Esquemas exactos (u objetivos)
2. Esquemas ambiguos (o subjetivos)
3. Esquemas híbridos

#### 1. Esquemas exactos
Dividen la información en categorías discretas y mutuamente excluyentes, de límites claros y objetivos. Resultan fáciles de diseñar y usar, pero exigen que el usuario conozca de antemano el término exacto que busca (*known-item seeking*).

- **Alfabético**: Estructura de la A a la Z. Ideal para directorios, glosarios y diccionarios cuando se conoce el nombre exacto del elemento.
  - *Figura 4.19: Esquema de organización alfabético.*
- **Numérico**: Basado en números cardinales u ordinales (clasificaciones por valoración, rangos de precio, códigos postales).
  - *Figura 4.20: Esquema de organización numérico.*
- **Cronológico**: Estructurado por fechas, horas o periodos temporales (noticias, blogs, líneas de tiempo históricas, calendarios de eventos).
  - *Figura 4.21: Esquema de organización cronológico.*
- **Geográfico**: Basado en ubicaciones espaciales, mapas, países, ciudades o regiones (turismo, inmobiliarias, portales meteorológicos).
  - *Figura 4.22: Zillow utiliza un esquema de organización geográfico.*
- **Espacial**: Basado en la distribución física de entornos construidos (por ejemplo, salas de un museo o secciones por estancias del hogar en tiendas de muebles como IKEA).
  - *Figura 4.23: IKEA utiliza un esquema de organización espacial.*
- **Organizacional**: Replica el organigrama interno de una empresa o institución. Resulta útil en intranets, pero desaconsejado en sitios públicos porque los usuarios externos desconocen las estructuras corporativas internas.
  - *Figura 4.24: Esquema que refleja la estructura interna de una organización.*
- **Por tipo de medio o formato**: Agrupa según el formato del archivo (video, audio, documentos PDF, imágenes) en sistemas de gestión de activos digitales (DAM).
  - *Figura 4.25: Esquema basado en medios en Adobe Experience Manager Assets.*

#### 2. Esquemas ambiguos
Abordan agrupaciones donde los límites no son absolutos y requieren decisiones subjetivas basadas en el contexto y el significado. Son los esquemas más valiosos y utilizados porque respaldan la exploración y el descubrimiento asociativo (*browsing* y *serendipity*) sin exigir que el usuario sepa de antemano el término exacto.

- **Temático (*Topical*)**: Agrupa por materia o disciplina. Es el esquema más común en la Web (sitios corporativos, revistas digitales, periódicos).
  - *Figura 4.26: Esquema temático en UXmatters.*
- **Por categorías (*Categorical*)**: Agrupaciones más amplias y específicas de un dominio (departamentos en tiendas en línea, géneros musicales o cinematográficos).
  - *Figura 4.27: Esquema por categorías en Wayfair.*
- **Por audiencia específica (*Audience-specific*)**: Segmenta el espacio según los perfiles de usuario que lo visitan (por ejemplo: «Para empresas», «Para particulares», «Para proveedores»). Pueden ser abiertos a todo público o cerrados mediante autenticación/suscripción.
  - *Figura 4.28: Anthem utiliza un esquema por audiencia específica.*
- **Orientado a tareas (*Task-oriented*)**: Organiza el contenido en torno a las acciones o procedimientos que los usuarios desean realizar (secciones de soporte, guías paso a paso, tutoriales).
  - *Figura 4.29: Temas de ayuda en la página de soporte de Outreach.*  
  - *Figura 4.30: Soporte de Apple organizado por producto (temático).*  
  - *Figura 4.31: Soporte de iPhone de Apple organizado por tareas.*
- **Metafórico (*Metaphorical*)**: Utiliza una metáfora del mundo real como principio rector. Su uso es poco aconsejable en sistemas extensos debido a la dificultad de mantener la coherencia conceptual.

#### 3. Esquemas híbridos
Combinan múltiples esquemas en diferentes niveles jerárquicos o para distintos tipos de contenido (por ejemplo, navegación primaria temática y secundaria por tareas, o directorios con ordenación geográfica y alfabética simultánea).

- *Figura 4.32: Combinación de esquemas temáticos y orientados a tareas en LinkedIn.*
- *Figura 4.33: Directorio de Representantes de la Cámara de EE. UU. (combinación geográfica, numérica y temática).*

---

### Sección 3: El modelo LATCH (Los cinco percheros)

En *Information Anxiety 2*, **Richard Saul Wurman** planteó que existen únicamente cinco formas universales de organizar la información, a las que denominó los «cinco percheros» bajo el acrónimo **LATCH**:

1. **Ubicación (*Location*)**: Información organizada por criterios geográficos o espaciales (mapas, atlas, sitios turísticos).
2. **Alfabeto (*Alphabet*)**: Información clasificada por orden alfabético cuando el volumen es masivo y no existe otro orden natural evidente (diccionarios, índices, directorios telefónicos).
3. **Tiempo (*Time*)**: Información estructurada cronológicamente (noticias, eventos, líneas de tiempo, programaciones).
4. **Categoría (*Category*)**: Elementos clasificados por similitud o tipología en grupos de igual relevancia (géneros artísticos, tipos de productos).
5. **Jerarquía (*Hierarchy*)**: Elementos ordenados por magnitud, valor, importancia o escala cuantitativa/cualitativa (de mayor a menor precio, por relevancia de búsqueda, valoraciones). [14]

> [!NOTE]
> Aunque LATCH es un marco didáctico popular, resulta excesivamente prescriptivo. Wurman originalmente utilizó el término *continuo* para el quinto elemento y lo sustituyó por *jerarquía* para encajar el acrónimo LATCH. En arquitectura de información, el término jerarquía describe un patrón estructural de relaciones padre-hijo, por lo que su uso en LATCH para denotar una ordenación cuantitativa ordinal puede prestarse a confusión. [15]

---

### Sección 4: Resumen

En este capítulo has aprendido los dos pilares del modelo organizacional de los espacios de información digital:
1. **Los patrones estructurales**: Modelos jerárquicos (estrictos y polijerárquicos), bases de datos relacionales, hipertexto, secuencias lineales, centro y radios, matrices y combinaciones híbridas.
2. **Los esquemas de organización**: Enfoques exactos (alfabético, numérico, cronológico, geográfico, espacial, organizacional y por formato) y esquemas ambiguos (temático, por categorías, por audiencia, orientado a tareas y metafórico), así como el modelo LATCH.

En la **Parte II: Fundamentos de la estrategia de arquitectura de información** y en el **Capítulo 5, Métodos de investigación de UX para la arquitectura de información**, exploraremos los métodos de investigación con usuarios y analítica de datos esenciales para fundamentar una arquitectura de información estratégica.

---

### Sección 5: Referencias

Para facilitar el acceso a los enlaces y referencias bibliográficas de este capítulo, se encuentran disponibles en la web en:
[https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter04](https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter04)

---

### Sección 6: Lecturas complementarias: Libros

- Avi Parush. *Conceptual Design for Interactive Systems: Designing for Performance and User Experience*. Waltham, MA: Morgan Kaufmann, 2015.
- Bob Baxley. *Making the Web Work: Designing Effective Web Applications*. San Francisco: New Riders Publishing, 2002.
- James Kalbach. *Designing Web Navigation*. Sebastopol, CA: O’Reilly Media, Inc., 2007.
- Peter Morville y Louis Rosenfeld. *Information Architecture for the World Wide Web* (3ª ed.). Sebastopol, CA: O’Reilly Media, Inc., 2007.
- Douglas K. Van Duyne, James A. Landay y Jason I. Hong. *The Design of Sites: Patterns for Creating Winning Web Sites* (2ª ed.). Upper Saddle River, NJ: Prentice Hall, 2007.
