# Parte III: Diseño de arquitecturas de información para espacios digitales

## Capítulo 11: Fundamentos del diseño de navegación

> «La navegación proporciona acceso a la información, muestra la ubicación en un sitio, expone la temática central del sitio, refleja la marca, afecta a la credibilidad del sitio e impacta directamente en los resultados financieros».  
> — **Jim Kalbach** [1]

El sistema de navegación de cualquier espacio de información digital está constituido por hipervínculos que conectan el contenido de forma significativa, permitiendo a los usuarios explorar el entorno para localizar lo que necesitan.

Un sistema de navegación bien diseñado orienta a las personas transmitiendo el alcance temático del contenido, facilita el acceso ágil a todos los recursos e indica en todo momento la ubicación actual del usuario. Esto previene la desorientación en el ciberespacio y la frustración consiguiente que conduce a los usuarios a la competencia.

El diseño de un sistema de navegación exitoso equilibra la satisfacción de las necesidades de búsqueda del usuario con el cumplimiento de los objetivos estratégicos de la organización. [2]

En este capítulo abordaremos los siguientes temas clave:
- Consideraciones clave del diseño de navegación
- Objetivos esenciales de los sistemas de navegación
- Directrices universales de diseño de navegación
- Tipologías de navegación y patrones de interacción

---

### Sección 1: Consideraciones clave del diseño de navegación

> «El fundamento estratégico de una interfaz de usuario es una densa mezcla de requisitos y supuestos que abarcan un amplio espectro de intereses: desde objetivos de negocio y de usuario hasta contenido, bibliotecas de sistemas de diseño e infraestructura técnica».  
> — **Nathaniel Davis** [2]

Para asegurar la efectividad del sistema de navegación, el arquitecto de información debe abordar siete pilares fundamentales:

1. **Comprensión y satisfacción de las necesidades del usuario**: Descubrir los modelos mentales mediante investigación generativa (*card sorting* abierto, listado libre) y evaluativa (*tree testing*, analítica y pruebas A/B).
2. **Respaldo a diversos modos de búsqueda de información**: Dar soporte a la búsqueda de elementos conocidos, navegación exploratoria, investigación exhaustiva, monitorización recurrente y recuperación de información previamente vista.
3. **Comprensión y satisfacción de objetivos de negocio**: Alinear la jerarquía y el orden de los enlaces con las prioridades de conversión y rentabilidad de la organización.
4. **Creación de una arquitectura de información eficaz**: Estructurar los enlaces para que reflejen fielmente las categorías y niveles taxonómicos definidos en la AI.
5. **Rotulación clara de los enlaces**: Proporcionar un **rastro de información (*information scent*)** preciso y consistente que permita predecir el contenido de destino antes de hacer clic.
6. **Selección de elementos de navegación óptimos**: Escoger componentes de interfaz que soporten divulgación progresiva (*progressive disclosure*) y escalabilidad a largo plazo.
7. **Diseño de distribuciones (*layouts*) eficaces**: Disponer los controles de navegación de forma visible, ergonómica y consistente en interfaces de escritorio y móviles. [3-8]

---

### Sección 2: Objetivos esenciales en el diseño de sistemas de navegación

> «La navegación desempeña un papel fundamental en la configuración de nuestras experiencias en la Web. Proporciona acceso a la información de una manera que mejora la comprensión, refleja la marca y confiere credibilidad a un sitio».  
> — **Jim Kalbach** [3]

El diseño de navegación debe alcanzar cinco objetivos capitales:

1. **Servir a las necesidades reales de los usuarios**: Reflejar su lenguaje natural y adaptarse a sus flujos cognitivos.
2. **Transmitir el alcance global del contenido**: Comunicar la amplitud y profundidad de la oferta temática sin abrumar visualmente.
3. **Equilibrar la jerarquía de navegación estructural**: Mantener un balance óptimo entre la amplitud de opciones por nivel y la profundidad de clics necesarios para llegar al destino.
4. **Cumplir los requisitos de negocio**: Priorizar visualmente las áreas que generan valor (en comercio electrónico, si un producto no se encuentra, no se puede comprar; en intranets corporativas, una navegación deficiente destruye la productividad de los empleados).
5. **Construir la credibilidad de la marca y generar confianza**: Una navegación estructurada y predecible transmite profesionalidad y fideliza a los clientes. [4-7]

---

### Sección 3: Directrices universales para el diseño de navegación

> «Las pautas de usabilidad perduran porque dependen del comportamiento humano, que cambia muy lentamente, si es que lo hace. Lo que era difícil para los usuarios hace veinte años sigue siendo difícil hoy».  
> — **Jakob Nielsen** [8]

#### 1. Diseñar para una máxima flexibilidad y libertad de movimiento
Permitir el desplazamiento vertical bidireccional (profundizar y ascender por la jerarquía) y el movimiento lateral transversal entre secciones afines, sin saturar la interfaz de enlaces redundantes.

#### 2. Equilibrar la amplitud y profundidad de la jerarquía
- *Jerarquías amplias y poco profundas*: Mayor número de opciones visibles con rótulos específicos; maximizan la localizabilidad.
- *Jerarquías estrechas y profundas*: Menos opciones por nivel pero mayor número de clics; aumentan el riesgo de desorientación si los enlaces carecen de suficiente rastro de información.

#### 3. Priorizar los enlaces clave
Ubicar los enlaces de mayor relevancia en las zonas de máxima prominencia visual (en idiomas de lectura occidental, cerca de la esquina superior izquierda de la pantalla).

#### 4. Agrupar lógicamente enlaces similares
Aplicar el principio de **proximidad de la Gestalt** para agrupar enlaces por función, temática, tipo de navegación o nivel jerárquico, utilizando encabezados claros para cada bloque.

#### 5. Diferenciar nítidamente los enlaces dentro de cada grupo
Garantizar que cada rótulo sea mutuamente excluyente y reconocible de un vistazo, evitando la repetición de palabras introductorias comunes.

#### 6. Mantener la consistencia en la distribución entre páginas y plataformas
Conservar la misma ubicación física y jerarquía visual de los componentes de navegación en todo el sitio y asegurar la coherencia entre entornos de escritorio y móviles.

#### 7. Indicar la ubicación actual del usuario (*You are here*)
- **Resaltado visual**: Destacar de forma inequívoca el enlace activo en la barra de navegación o menú (Figura 11.1).
- **Rutas de migas de pan (*Location Breadcrumbs*)**: Mostrar la ruta jerárquica completa hasta la página actual.
- **Aportar contexto y profundidad**: Indicar al usuario en qué sección se encuentra y a qué nivel de especificidad corresponde la información.

#### 8. Emplear herramientas de navegación complementarias
Integrar mapas de sitio, directorios temáticos, índices alfabéticos y guías paso a paso para ofrecer vías de acceso alternativas adaptadas a diferentes perfiles de usuario. [9-16]

---

### Sección 4: Tipología de sistemas de navegación

> «Varios mecanismos se unen... para formar un sistema de navegación integral, en el que cada unidad del sistema desempeña un papel diferente».  
> — **Jim Kalbach** [17]

Un ecosistema de navegación completo integra diversas modalidades:
- **Navegación estructural**: Refleja la arquitectura jerárquica del espacio.
- **Páginas de navegación**: Nodos intermediarios cuyo fin primordial es encauzar el tráfico hacia páginas de destino.
- **Enlaces asociativos**: Conexiones contextuales no jerárquicas entre contenidos relacionados.
- **Navegación suplementaria (*Utility Navigation*)**: Accesos a herramientas operativas y tareas transversales.
- **Herramientas de navegación complementarias**: Mapas de sitio, índices A-Z, directorios y procesos secuenciales.
- **Capacidades nativas del navegador web**: Historial, marcadores, pestañas y botones Atrás/Adelante. [18, 19]

---

### Sección 5: Navegación estructural (*Structural Navigation*)

La navegación estructural articula la jerarquía multinivel del espacio digital:

```
[ Navegación Universal: Subsitios Corporativos ]
       │
[ Navegación Global: Inicio | Productos | Servicios | Contacto ]
       │
[ Navegación Local: Categoría 1 | Categoría 2 | Categoría 3 ]
       │
[ Navegación Contextual: En esta página (#seccion1 | #seccion2) ]
```

#### 1. Navegación global (*Global Navigation*)

> «El diseño del sistema de navegación global obliga a tomar decisiones difíciles que deben fundamentarse en las necesidades de los usuarios y en los objetivos, contenido, tecnología y cultura de la organización. Una talla no sirve para todos».  
> — **Peter Morville y Lou Rosenfeld** [24]

- **Barras horizontales**: Ubicadas en la cabecera superior de cada página (Figuras 11.5 y 11.6).
- **Menús móviles (Hamburguesa / Cajón de navegación)**: Patrón compacto para pantallas reducidas (Figuras 11.7 y 11.8).
- **Accesibilidad y enlace de salto de navegación (*Skip-navigation link*)**: Permite a usuarios de lectores de pantalla y teclado saltar la cabecera y pasar directamente al contenido principal:
```html
<body>
  <a href="#maincontent" class="skip-link">Saltar al contenido principal</a>
  ...
  <main id="maincontent">
    <h1>[Título de la página]</h1>
    <p>[Primer párrafo de texto]</p>
  </main>
</body>
```
[25-28]

#### 2. Navegación local (*Local Navigation*)

> «La navegación local indica a los usuarios dónde están y qué otro contenido está cerca en una jerarquía de información».  
> — **Page Laubheimer** [29]

Proporciona acceso a las subcategorías y páginas interiores de una sección específica mediante menús laterales o barras secundarias. Debe subordinarse visualmente a la navegación global para no confundir al usuario sobre el alcance total del espacio. [30-32]

#### 3. Navegación universal (*Universal Navigation*)

> «Un subsitio es un entorno propio para una clase específica de usuarios... dentro de un sitio más grande y general. [...] Los subsitios son una forma de manejar la complejidad de sitios web grandes con miles o incluso cientos de miles de páginas».  
> — **Jakob Nielsen** [33]

Barra de nivel superior que enlaza los distintos subsitios independientes de una gran corporación con el portal corporativo matriz (Figura 11.9: Red de subsitios de Yahoo). [34-36]

#### 4. Navegación contextual (*Contextual Navigation*)
Bloque de navegación intra-página (típicamente situado en una barra lateral derecha bajo el rótulo «En esta página», Figura 11.10) que utiliza enlaces de anclaje semánticos:
```html
<!-- Encabezado de destino -->
<h2 id="mision">Nuestra Misión</h2>

<!-- Enlace contextual -->
<li><a href="#mision">Nuestra Misión</a></li>
```
[37-39]

---

### Sección 6: Páginas de navegación (*Navigation Pages*)

> «La mayoría de los sitios web contienen... dos tipos principales de páginas: páginas de navegación y páginas de destino. Las páginas de destino contienen la información real... Las páginas de navegación pueden incluir páginas principales, páginas de búsqueda y páginas que le ayudan a explorar el sitio. El propósito principal de las páginas de navegación de un sitio es llevarle a las páginas de destino».  
> — **Peter Morville y Lou Rosenfeld** [40]

#### 1. La página de inicio (*Home Page*)

> «Los usuarios rara vez van a una página de inicio para admirarla. Van allí porque quieren encontrar el camino hacia un destino en otra parte del sitio».  
> — **Jakob Nielsen** [41]

Ofrece una visión general del espacio mediante **notas de alcance (*scope notes*)** que clarifican el significado de las categorías de navegación (Figura 11.11). Se estructura habitualmente mediante:
- **Páginas de listado (*List pages*)**: Listas verticales escaneables de artículos o novedades (Figuras 11.12 y 11.13).
- **Páginas basadas en tarjetas (*Card-based pages*)**: Contenedores modulares con imagen, título y resumen que facilitan el descubrimiento visual (Figura 11.14: Portada de BBC.com). [42-44]

#### 2. Páginas principales de sección
Introducen las subtemáticas de una división mediante resúmenes y enlaces asociativos (Figura 11.15).

#### 3. Páginas de listado de productos (*Product-Listing Pages - PLP*)
Rejillas de tarjetas con imágenes, precios y opciones de filtrado en comercio electrónico (Figura 11.16).

#### 4. Páginas de resultados de búsqueda (*Search-Results Pages - SERP*)
Listados dinámicos ordenados por relevancia que incorporan fragmentos (*snippets*) de texto o fichas visuales (Figuras 11.17 y 11.18). [45-47]

---

### Sección 7: Enlaces asociativos (*Associative Links*)

Enlaces integrados en el texto o imágenes que conectan conceptos afines a través de fronteras estructurales:
- Enlaces de venta cruzada (*«Comprados frecuentemente juntos»* en Amazon, Figura 11.19).
- Enlaces de acción complementaria (*«Leer más»*, *«Ver más»*, Figura 11.20).
- Bloques de contenido relacionado en barras laterales (*«Otros artículos de este autor»*, Figura 11.21).
- **Accesibilidad**: Se debe evitar el texto opaco *«Haz clic aquí»*; los hipervínculos deben describir explícitamente su destino e indicar entre paréntesis si apuntan a documentos binarios como `(PDF)`. [48, 49]

---

### Sección 8: Navegación suplementaria o de utilidades (*Utility Navigation*)

> «La navegación de utilidades consta de acciones y herramientas secundarias [que] afectan a la satisfacción, la experiencia del usuario y el compromiso. Coloque las utilidades donde la gente las espera y las necesita».  
> — **Susan Farrell** [50]

- **Acciones secundarias**: Registro de cuenta, Inicio/Cierre de sesión con estado dinámico (*Sign In / Sign Out*), Mi cuenta y suscripción a boletines (Figura 11.22).
- **Herramientas**: Motor de búsqueda, selector de idioma/país, carrito de compras, descarga e impresión.
- **Redes sociales y Ayuda**: Enlaces a perfiles corporativos e icono de soporte (`?`).
- **Distribución**: Cabecera superior derecha (*Header Navigation*, Figura 11.23) y pie de página (*Footer Navigation*, Figura 11.24). [51-53]

---

### Sección 9: Herramientas de navegación complementarias

#### 1. Mapas del sitio (*Site Maps*)

> «Un mapa del sitio es tan bueno como la arquitectura de información del sitio».  
> — **Donna Tedesco, Amy Schade, Kara Pernice y Jakob Nielsen** [57]

- **Mapas HTML**: Directorios estructurados en varias columnas para orientación del usuario (Figuras 11.25 y 11.26).
- **Mapas XML**: Archivos de indexación técnica para rastreadores de motores de búsqueda. [58-63]

#### 2. Directorios y listados temáticos
Estructuras alfabéticas o jerárquicas para explorar temas amplios y subtemas (Figura 11.27: Directorio temático de UXmatters). [64-67]

#### 3. Índices de la A a la Z (*A-to-Z Indexes*)
Listados alfabéticos planos para búsqueda de elementos conocidos (Figura 11.28: Directorio de autores en UXmatters).

##### Mejores prácticas para la indización digital:
- **Automatización mediante CMS**: Asignación de metadatos desde un vocabulario controlado.
- **Granularidad y profundidad**: De 3 a 5 entradas principales por pantalla; máximo 12 subentradas por concepto.
- **Reglas de alfabetización**:
  - *Letra a letra*: Ignora espacios intermedios y guiones.
  - *Palabra a palabra*: Ordena considerando los espacios como separadores prioritarios.
- **Rotación de términos (*Permutación*)**: Entradas invertidas para acceder al concepto por diferentes palabras clave.
- **Referencias cruzadas**: Uso estandarizado de *Véase* (*See*) para términos preferidos y *Véase además* (*See also*) para términos relacionados (ambas en cursiva). [68-75]

---

#### 4. Navegación secuencial (*Sequential Navigation*)

##### Embudos de proceso (*Process Funnels*)
Flujos lineales aislados sin elementos de distracción (compras, suscripciones).
- Regla de oro de Van Duyne, Landay y Hong (*The Design of Sites*): **Mínimo 2 pasos, máximo 6 pasos** (Figura 11.30).
- Incorporación de **barras de progreso** visibles que informen del estado de avance (Figura 11.31). [76, 77]

##### Asistentes (*Wizards*)
Flujos guiados para tareas complejas o infrecuentes (Figura 11.32: Configurador de MINI Cooper):
- *Panel izquierdo*: Lista de pasos numerados.
- *Panel derecho*: Formularios de entrada de datos con instrucciones claras.
- *Barra de botones inferior*: Controles `< Anterior`, `Siguiente >`, `Finalizar`, `Cancelar` y `Ayuda`. [78, 79]

##### Tutoriales y visitas guiadas (*Guided Tours / Onboarding*)
- **Tutoriales independientes o en la aplicación (*In-app tutorials*)**: Lecciones paso a paso con cuadros de diálogo superpuestos (Figuras 11.33 y 11.34).
- **Visitas guiadas (*Guided tours*)**: Recorridos destacados de incorporación para nuevos usuarios con control de cierre inmediato (Figura 11.35). [80-91]

##### Controles de paginación
Paginación tradicional (`Página 3 de 18`, `< Anterior` / `Siguiente >`) frente al desplazamiento continuo o carga diferida (*lazy loading*). [92]

---

#### 5. Rutas de migas de pan de ubicación (*Location Breadcrumbs*)
Cadena horizontal de enlaces que refleja la ruta jerárquica desde el inicio hasta la página actual (Figura 11.36: UNICEF):
- Separadores recomendados: corchete angular (`>`).
- El último elemento representa la página actual y **no debe ser un enlace interactivo**.
- Etiqueta contextual accesible opcional: `Estás aquí:`. [93-99]

---

### Sección 10: Capacidades de navegación de los navegadores web

El diseño de un espacio digital debe integrarse armónicamente con las funciones nativas del navegador:
1. **Apertura directa de URL**: Acceso a páginas profundas que exige mantener el contexto y la marca en cada pantalla.
2. **Botones Atrás y Adelante (*Back / Forward*)**: Soporte estricto del historial sin romper estados de sesión.
3. **Pestañas múltiples**: Gestión de navegación concurrente.
4. **Menú de historial y Marcadores (*Bookmarks / Favorites*)**: Títulos de página (`<title>`) descriptivos para facilitar su reconocimiento.
5. **Previsualización de enlaces (*Link Previews*)**: Visualización de la URL de destino en la barra de estado inferior al pasar el cursor. [100, 101]

---

### Sección 11: Resumen

En este capítulo has aprendido los fundamentos teóricos y estructurales del diseño de navegación:
- Las **consideraciones clave y objetivos esenciales** que guían el diseño centrado en el usuario y alineado con el negocio.
- Las **directrices universales de usabilidad**, balance de jerarquías y orientación espacial (*You are here*).
- La **navegación estructural** (global, local, universal y contextual) y el marcado accesible mediante enlaces de salto.
- Las **páginas de navegación** (portadas en lista o tarjetas, listados de productos y resultados de búsqueda).
- Los **enlaces asociativos**, la **navegación suplementaria o de utilidades** y las **herramientas complementarias** (mapas de sitio HTML/XML, directorios, índices A-Z, embudos lineales, asistentes, tutoriales y migas de pan).
- La integración con las **capacidades nativas del navegador web**.

En el **Capítulo 12, Diseño de la navegación**, aplicaremos estos fundamentos explorando los patrones de diseño de navegación más avanzados para entornos de escritorio y móviles, la diagramación de especificaciones y la evaluación de prototipos con usuarios.
