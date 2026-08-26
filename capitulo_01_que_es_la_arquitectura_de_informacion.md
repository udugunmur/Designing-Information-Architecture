# Parte I: Fundamentos de la Arquitectura de Información

## Capítulo 1: ¿Qué es la arquitectura de información?

Este capítulo introduce y proporciona una visión general de la práctica profesional de la **arquitectura de información (AI)**, una de las especialidades de diseño que conforman la práctica más amplia del diseño de **experiencia de usuario (UX)**. En este capítulo, presentaré algunos conocimientos fundamentales que te resultarán útiles tanto si estás aprendiendo sobre arquitectura de información porque planeas seguir una carrera como arquitecto de información, como si necesitas asumir actividades de AI debido a que no hay un arquitecto de información en tu equipo de diseño o proyecto, o si deseas comprender mejor el rol de los arquitectos de información en tu equipo.

Este capítulo transmite conocimientos básicos sobre el alcance de la arquitectura de información como práctica profesional y aborda los siguientes temas clave:

- Definición de la arquitectura de información
- Objetivos de la arquitectura de información
- Ecosistemas de información
- El valor de la arquitectura de información
- ¿Quién es responsable de la arquitectura de información?
- Habilidades esenciales de AI
- Visión general del proceso de AI
- Componentes clave de la arquitectura de información

Al leer este libro, construirás sobre esta base para obtener una comprensión más profunda de las múltiples facetas de la disciplina de la arquitectura de información.

---

### Sección 1: Definición de la arquitectura de información

Consideremos primero el significado de las palabras individuales **información** y **arquitectura**. La información es un término amplio que abarca desde los datos numéricos y fácticos sin procesar que las organizaciones almacenan en bases de datos relacionales y orientadas a objetos, hasta el contenido más significativo —a veces incluso revelador— en páginas web, en pantallas de aplicaciones móviles, en documentos de diversos tipos y en imágenes y otros medios.

En relación con una práctica profesional, el término arquitectura se refería originalmente a la planificación y el diseño de espacios físicos, especialmente edificios. Sin embargo, desde la llegada de las computadoras y el software, la arquitectura también se refiere al diseño y la organización de los componentes de los sistemas informáticos y de software.

¿Quién acuñó el término arquitectura de información? El prolífico autor y diseñador de información **Richard Saul Wurman** escribió lo siguiente en su libro de 2001, *Information Anxiety 2*:

> «Cuando se me ocurrió el concepto y el nombre de arquitectura de información en 1975, pensé que todo el mundo se sumaría y se llamaría a sí mismo arquitecto de información. Pero nadie lo hizo... hasta ahora. De repente, se ha convertido en un término omnipresente. (...) Los arquitectos de información eficaces hacen que lo complejo sea claro; hacen que la información sea comprensible para otros seres humanos. Si logran hacer eso, son buenos arquitectos de información.» [1]

En 2004, Dirk Knemeyer —emprendedor del diseño que ha cofundado empresas como GoInvo y Genius Games y que actualmente dirige SciStories— entrevistó a Wurman y le preguntó cómo había elegido el término arquitectura de información. Wurman respondió lo siguiente:

> «El término común en ese entonces era diseño de información... El diseño de información se resumía en qué mapa se veía mejor, no en cuál se ocupaba de un conjunto de partes sistémicas paralelas. Eso es lo que creía que hacía la arquitectura, y era una palabra más clara relacionada con sistemas que funcionaban y rendían. Consideré que la arquitectura era una mejor manera de describir lo que creía que era la dirección hacia la que más personas deberían mirar en busca de información, y pensé que la explosión de datos requería una arquitectura, requería una serie de sistemas, requería un diseño sistémico y una serie de criterios de rendimiento para medirlo.» [2]

No obstante, fueron **Lou Rosenfeld** y **Peter Morville** quienes, en 1998, definieron la arquitectura de información como una práctica en su obra fundamental *Information Architecture for the World Wide Web* —a la que la comunidad de AI se refiere cariñosamente como el «libro del oso polar» debido al oso en su portada. [3] Tanto Lou como Peter tienen experiencia en bibliotecología y ciencias de la información (LIS), lo que constituye la base de su pensamiento. Su visión de la arquitectura de información —centrada en la organización, el etiquetado claro, la navegación y la búsqueda— difiere fundamentalmente de la de Wurman y estableció los cimientos de la profesión sobre la cual todos los arquitectos de información han construido desde entonces.

¿Qué es exactamente la arquitectura de información? Aquí hay una breve definición del término tal como lo usaré en este libro:

> **La arquitectura de información** es una práctica de diseño que se enfoca en definir la estructura de los espacios de información digital —por ejemplo, sitios web, intranets, comunidades de redes sociales en la web y productos digitales ricos en información como aplicaciones web y móviles— mediante la organización de la información y el respaldo de la localizabilidad (*findability*) y la usabilidad a través de sistemas bien diseñados de etiquetado, navegación y búsqueda.

Aunque algunos arquitectos de información han ampliado su visión de la arquitectura de información para abarcar espacios físicos, el enfoque de este libro se centra en la arquitectura de información para espacios de información digital, con el fin de proporcionar una guía práctica para las personas que trabajan en productos y servicios digitales.

Hacia la época en que lancé UXmatters en 2005 —cuando reflexionaba profundamente sobre las distinciones entre arquitectura de información, diseño de interacción y diseño de UX— escribí una definición detallada de arquitectura de información para el glosario del sitio. Dicha definición anticipa el alcance de la información que abordaré en este libro:

> «Una disciplina de diseño de UX que define la estructura de los espacios de información digital —incluidos sitios web, intranets, publicaciones en línea, aplicaciones y otros productos digitales— con el objetivo de respaldar la localizabilidad y la usabilidad. La arquitectura de información abarca la creación de taxonomías de las relaciones jerárquicas y asociativas que existen entre los objetos de contenido; vocabularios controlados que comunican eficazmente la naturaleza y las relaciones entre los objetos de contenido; etiquetado para sistemas de navegación que hace que la información sea explorable (*browsable*); metadatos, algoritmos de recuperación y sintaxis de consultas que producen resultados de búsqueda útiles; y el contenido y formato tanto de resultados de búsqueda individuales como de conjuntos de resultados. Las buenas arquitecturas de información facilitan la navegación, la búsqueda y la gestión de la información digital; equilibran adecuadamente la amplitud y la profundidad; y permiten a los usuarios encontrar fácilmente la información que necesitan. Los entregables de arquitectura de información incluyen inventarios de contenido*, wireframes, mapas de sitio y diagramas de flujo.» [4]

> [!NOTE]
> Con los niveles actuales de especialización, un analista de contenido, gestor de contenido o estratega de contenido podría ser ahora el responsable de crear los inventarios de contenido.

Escribí esa definición detallada de la arquitectura de información para profesionales de UX familiarizados con sus prácticas. Comencemos a elevar tu comprensión al mismo nivel explorando los conceptos básicos y avanzados que la definición apenas destaca. Al leer este libro, aprenderás rápidamente todo lo necesario para crear una arquitectura de información eficaz.

---

### Sección 2: Objetivos de la arquitectura de información

Los objetivos de la arquitectura de información incluyen los siguientes:

- Facilitar la búsqueda de información
- Proporcionar rastro o aroma de información (*information scent*)
- Respaldar la exploración (*browsing*)
- Respaldar la búsqueda (*search*)
- Crear un sentido de lugar
- Facilitar el consumo del contenido
- Combatir la sobrecarga de información

#### Facilitar la búsqueda de información
La **localizabilidad** (*findability*) es la eficiencia y eficacia con la que los usuarios pueden encontrar contenido específico dentro de un espacio de información digital y es esencial para la usabilidad. ¿Cómo ayudan los profesionales de la arquitectura de información a las personas a encontrar la información que necesitan? Al estructurar, agrupar o categorizar y etiquetar la información, ayudan a las personas a dar sentido a los espacios de información. Organizar los objetos de información en grupos o categorías discretas que tengan significado para las personas y asignarles etiquetas claras es fundamental. El diseño de sistemas utilizables de etiquetado, navegación y búsqueda permite a las personas encontrar con facilidad la información requerida.

#### Proporcionar rastro o aroma de información (*information scent*)
A finales de la década de 1990, Peter Pirolli y Stuart Card de Xerox PARC (Centro de Investigación de Palo Alto) publicaron su «teoría del forrajeo de información» (*information foraging theory*), que enmarca las actividades humanas de recopilación de información en términos de las formas en que «las presiones adaptativas operan sobre los usuarios de información de manera análoga a las presiones ecológicas sobre el forrajeo de alimento en animales...». En su informe, escribieron: «Los problemas y restricciones de los entornos de [forrajeo de información] pueden concebirse como paisajes abstractos de valor y costos de la información, tales como los costos de acceder, procesar e interpretar documentos portadores de información». [5]

Un concepto clave del forrajeo de información es el **rastro de información** (*information scent*), que permite a las personas seguir instintivamente pistas ambientales para recopilar la información valiosa que necesitan, ignorando la información irrelevante. Estas pistas incluyen señales visuales y textuales que transmiten significado semántico a medida que las personas exploran información: pistas proximales que indican a quienes buscan si se están acercando o alejando de la información deseada, como en el juego de «frío o caliente». Naturalmente, las personas siguen las rutas que prometen ser más fructíferas.

Los entornos de forrajeo de información creados por arquitectos de información pueden potenciar la eficacia y eficiencia con la que los usuarios recopilan información. Brindar las pistas ambientales o señalizaciones adecuadas ayuda a los usuarios a alcanzar con éxito sus objetivos de búsqueda. Esto resulta crucial en espacios de información complejos. Al mismo tiempo, ofrecer un rastro de información adecuado permite a las organizaciones capturar el recurso más valioso: la atención de los usuarios.

#### Respaldar la exploración (*browsing*)
La arquitectura de información apoya la capacidad de exploración mediante las siguientes acciones:

- Crear estructuras lógicas para espacios de información que coincidan con los modelos mentales de los usuarios y, por lo tanto, fomenten la exploración.
- Dividir el contenido en las páginas (*chunking*) con un nivel óptimo de granularidad para evitar lo que Jared Spool denomina *pogo-sticking* —es decir, obligar a los usuarios a navegar innecesariamente hacia adelante y hacia atrás entre páginas debido a una descomposición excesivamente fragmentada del contenido. [6]
- Diseñar sistemas de navegación primaria y global utilizables, compuestos por enlaces con etiquetas claras, para permitir el acceso a la información necesaria y mostrar a los usuarios dónde están ahora y adónde pueden ir después.
- Proporcionar sistemas de navegación complementarios, globales o locales, como mapas de sitio e índices alfabéticos, para ofrecer vías alternativas de acceso a la información.
- Presentar enlaces contextuales en una ubicación consistente dentro de las páginas para respaldar la navegación interna.
- Ofrecer enlaces útiles a información relacionada como medio de navegación complementario, ya sea incrustándolos en el contenido o agrupándolos en una ubicación consistente.
- Mostrar títulos de página claros para garantizar que los usuarios sepan dónde se encuentran, utilizando un lenguaje similar al de los enlaces que conducen a dichas páginas.

#### Respaldar la búsqueda (*search*)
Un sistema de búsqueda es necesario para cualquier espacio de información digital lo suficientemente extenso como para que un sistema de navegación por sí solo no garantice la localizabilidad. La arquitectura de información desempeña un papel primordial para asegurar la utilidad y usabilidad de un sistema de búsqueda. Para respaldar mejor la búsqueda, los profesionales de la arquitectura de información pueden:

- **Definir metadatos descriptivos**: El uso de metadatos para describir cualquier tipo de contenido otorga significado semántico a dicho contenido y proporciona mayor precisión en las búsquedas, permitiendo que el sistema entregue resultados más pertinentes ante las consultas.
- **Implementar un vocabulario controlado y tesauro**: Admitir un vocabulario específico del dominio, incluidas variantes de términos y sinónimos de búsqueda, aumenta la probabilidad de entregar contenido relevante.
- **Ofrecer una interfaz de usuario de búsqueda utilizable**: Los usuarios deben poder escribir o modificar fácilmente una consulta de búsqueda. Para un espacio de información digital grande como un sitio de comercio electrónico, debe ser posible limitar el alcance de la búsqueda a una faceta específica.
- **Sugerir cadenas de búsqueda**: Recomendar automáticamente sugerencias de búsqueda que arrojen resultados útiles según lo que el usuario escribe facilita una búsqueda más eficiente.
- **Mostrar resultados de búsqueda significativos**: Presentar de manera eficaz la información más destacada en las páginas de resultados ayuda a los usuarios a identificar con precisión el contenido requerido.

#### Crear un sentido de lugar
Cada vez más, los usuarios perciben los entornos de información digital como lugares, y los diseñadores crean deliberadamente contextos que propician esa percepción. Como afirma Jorge Arango —arquitecto de espacios físicos de formación, pero arquitecto de información en la práctica— en *Living in Information*: «Con la creciente presencia de los sistemas de información en nuestra vida diaria, la creación de lugares (*placemaking*) ha comenzado a emerger como una preocupación primordial en el diseño de sistemas de información». [7]

Diseñar espacios de información digital navegables que emulen ciertas características de los lugares del mundo real genera un sentido de lugar, lo que aprovecha el conocimiento de los usuarios sobre lugares conocidos para facilitar el uso de los espacios digitales, comunicar qué se puede hacer allí, establecer expectativas correctas y propiciar los comportamientos deseados.

#### Facilitar el consumo del contenido
La arquitectura de información tiene como propósito hacer más sencillo el consumo de contenido. Además de respaldar la navegación y la búsqueda, las siguientes prácticas facilitan el consumo de información:

- Aplicar una estructura organizacional coherente que refleje el modelo mental del usuario sobre el contenido en el espacio digital.
- Orientar a los usuarios para garantizar que sepan dónde están y evitar que se pierdan en el hiperespacio.
- Crear etiquetas claras para los enlaces de navegación y los títulos de las páginas que confirmen inequívocamente su llegada al destino deseado.
- Descomponer adecuadamente el contenido en bloques (*chunks*) para que no haya ni muy poco ni demasiado contenido en una página.
- Personalizar y priorizar el contenido que satisfaga las necesidades del usuario, reduciendo el volumen de información que deben examinar.
- Proporcionar enlaces convenientes a información relacionada.

#### Combatir la sobrecarga de información
Bertram Gross, en su libro de 1964 *The Managing of Organizations*, fue el primero en utilizar el término **sobrecarga de información** (*information overload*), popularizado posteriormente por Alvin Toffler en su libro de 1970 *Future Shock*. Este término describe un estado mental que surge cuando las personas reciben más información en un período breve de la que son capaces de procesar para tomar decisiones. [8]

Los datos en la web aumentan a un ritmo asombroso. Según un artículo de Bernard Marr en Forbes, «*How Much Data Do We Create Every Day? The Mind-Blowing Stats Everyone Should Read*», las personas generaban 2.5 trillones de bytes de datos diarios en 2019. En solo dos años se generó el 90 por ciento de los datos existentes en el mundo, y el ritmo se acelera con el crecimiento del Internet de las Cosas (IoT). [9] Esta cantidad supera lo que cualquier ser humano puede asimilar y, como escribe Daniel Tunkelang en su libro *Faceted Search*, genera una «escasez del recurso más valioso de todos: la atención del usuario». [10]

Ante este volumen creciente, los espacios de información digital se han vuelto cada vez más complejos, con el riesgo latente de volverse inutilizables. Sin embargo, al estructurar y categorizar eficazmente la información mejorando la localizabilidad, la arquitectura de información actúa como un baluarte contra la sobrecarga informativa. Los usuarios pueden encontrar lo que realmente necesitan sin tener que vadear en un mar de datos irrelevantes. Esto mitiga la **ansiedad por la información** (*information anxiety*) —otro término acuñado por Richard Saul Wurman [11]— y la frustración derivada de procesar demasiada información a través de múltiples dispositivos, fuentes y servicios.

Según un informe del Pew Research Center de 2016, la sobrecarga de información afecta a menos personas que una década atrás. Solo el 20% se sentía sobrecargado, frente al 27% en 2006: «La gran mayoría de los estadounidenses no siente que la sobrecarga de información sea un problema... El 77% afirma que le gusta tener tanta información al alcance de la mano. Dos tercios (67%) indican que tener más información a su disposición ayuda a simplificar sus vidas». [12]

---

### Sección 3: Ecosistemas de información

El ecólogo británico Arthur Tansley introdujo el concepto de ecosistema en sus escritos en 1935, empleando el término para describir «el sistema completo, ... que incluye no solo el complejo de organismos, sino también todo el complejo de factores físicos que forman lo que llamamos entorno». [13] Aunque el término surgió en las ciencias biológicas, algunos autores lo han adaptado a las ciencias de la información. Otros, incluidos Morville y Rosenfeld en *Information Architecture for the World Wide Web*, adoptaron el concepto de **ecología de la información**. [14]

Las personas prosperan en entornos ricos en información. Existimos dentro de ecosistemas de información superpuestos en diversos niveles de granularidad, desde el ámbito personal hasta la Web, un ecosistema de información masivo a escala mundial. Según el contexto actual de los usuarios, su ecosistema más amplio puede componerse de ecosistemas más específicos. Por ejemplo, el ecosistema de información de una empresa puede abarcar subsistemas departamentales, corporativos, organizacionales, comerciales y gubernamentales.

A pesar de que un ecosistema de información puede tener un alcance mucho mayor que un sitio web o aplicación móvil convencional, se aplican muchos de los mismos enfoques para organizar la información y diseñar arquitecturas. Algunos ecosistemas surgen orgánicamente, mientras que otros se diseñan conscientemente; no obstante, a medida que evolucionan, el desorden del crecimiento orgánico o el orden del diseño pueden predominar si el ecosistema no se mantiene sistemáticamente con disciplina.

Un ecosistema de información diseñado holísticamente comprende por lo general usuarios de varios tipos, una empresa u organización que atiende sus necesidades, y el contenido creado por la empresa o los propios usuarios. Todas las soluciones de arquitectura de información deben satisfacer las necesidades específicas tanto de los usuarios como de la entidad patrocinadora. Asimismo, todo ecosistema diseñado existe dentro del contexto general de un mercado o comunidad.

*Figura 1.1: Elementos de un ecosistema de información y arquitectura de información.*

#### Usuarios
Los profesionales de la arquitectura de información siguen un proceso de **diseño centrado en el usuario (UCD)** para garantizar que las soluciones de AI satisfagan las necesidades de quienes interactúan con ellas. Realizan investigación de usuarios para comprender sus necesidades de información, tareas y conductas de búsqueda, creando luego *arquetipos o personas* que representan a los grupos de usuarios clave. Según sus objetivos, los usuarios pueden limitarse a consumir contenido o contribuir activamente creando **contenido generado por el usuario (UGC)**, etiquetando, votando, compartiendo o enlazando información.

Cada audiencia posee un modelo mental particular del espacio de información basado en su conocimiento previo, y emplea un vocabulario específico que debe incorporarse al diseño de la arquitectura de información.

#### Contenido
Los espacios de información digital son dinámicos y su contenido evoluciona constantemente. Existen interrelaciones y dependencias complejas entre los elementos de contenido. El arquitecto de información debe entender la estructura existente, así como el alcance y los tipos de contenido presentes y planificados, para crear una arquitectura sostenible. Estos pueden incluir páginas web o móviles, documentos en diversos formatos, medios digitales (imágenes, audio, video), otros activos digitales, bases de datos e incluso los metadatos que permiten localizar el contenido (título, formato, propietario, creador, proveedor, categorías asociadas).

#### El negocio
Los sitios web comerciales, las intranets y las extranets son espacios de información diseñados dentro del contexto de una empresa u organización con el fin de alcanzar objetivos comerciales estratégicos. Según David A. Aaker, la estrategia empresarial comprende:

- Una decisión de inversión producto/mercado
- El mercado en el que compite la empresa
- Nivel de inversión
- Asignación de recursos entre unidades de negocio
- Estrategias funcionales, incluidas estrategia de producto, precios y segmentación de mercado
- Una base para una ventaja competitiva sostenible
- Activos y competencias estratégicas
- Sinergia entre unidades de negocio [15]

El arquitecto de información debe comprender la estrategia comercial —en particular la visión del espacio de información, los recursos disponibles y las restricciones técnicas— y trabajar en pos de los objetivos estratégicos. Para lograrlo eficazmente, debe entender la cultura empresarial y forjar relaciones sólidas con los interesados (*stakeholders*) y con todo el equipo multidisciplinario de diseño y desarrollo.

La arquitectura de información es una manifestación tangible de la estrategia organizacional que transmite significado a su público objetivo y diferencia a la organización en el mercado.

#### Contexto
El contexto de un espacio de información digital abarca sus intersecciones con otros espacios digitales: sitios web, intranets, extranets, portales de comercio electrónico y aplicaciones móviles. En conjunto, conforman el ecosistema de información empresarial, el cual coexiste dentro de un ecosistema más amplio que involucra competidores, canales de venta, clientes, redes sociales, prensa y el mercado en general.

#### Creación de ecosistemas de información holísticos y multicanal
A medida que proliferan las fuentes de información y los dispositivos, los arquitectos de información deben crear ecosistemas multicanal integrados e interoperables. Si un usuario busca información en su teléfono móvil y luego continúa en su ordenador, debe poder retomar su tarea sin fricciones. La experiencia entre dispositivos debe ser continua e impecable.

Toda información disponible en un dispositivo debe estarlo en los demás. Si bien la presentación puede variar según las características y dimensiones de la pantalla (o la ausencia de ella), el lenguaje y la organización de la información deben mantenerse coherentes a través de todos los canales.

---

### Sección 4: El valor de la arquitectura de información

La arquitectura de información aporta valor tangible tanto a las personas que utilizan el espacio digital como a la empresa patrocinadora.

#### El valor de la arquitectura de información para los usuarios
Una arquitectura de información eficaz beneficia a los usuarios de las siguientes maneras:

- Mejora la experiencia de usuario (UX).
- Ayuda a dar sentido a los espacios de información.
- Facilita la localización de información.
- Reduce la frustración derivada de no encontrar contenido.
- Incrementa la calidad de la información obtenida.
- Minimiza la posibilidad de encontrar información errónea o no encontrar nada.
- Mejora la toma de decisiones.
- Facilita la exploración (*browsing*).
- Facilita la búsqueda (*search*).
- Ahorra tiempo a los usuarios.
- Facilita la identificación del contenido.
- Hace que el contenido sea más fácil de asimilar y consumir.
- Facilita la gestión de la información.
- Previene la sobrecarga de información.
- Reduce la necesidad de documentación, capacitación y soporte.

#### El valor de la arquitectura de información para el negocio
Una arquitectura de información bien diseñada genera grandes beneficios organizacionales:

- Mejora la facilidad de uso.
- Aumenta la productividad de los empleados.
- Optimiza el servicio al cliente.
- Incrementa la satisfacción del cliente.
- Aumenta la adopción de productos y servicios.
- Mejora la comprensión que la empresa tiene de sus clientes.
- Incrementa las ventas en comercio electrónico asegurando que los clientes encuentren los productos deseados y facilitando la venta cruzada (*upselling*).
- Reduce los costos generales de búsqueda de información para la organización.
- Minimiza impactos comerciales negativos derivados de la falta de información precisa.
- Mejora la toma de decisiones estratégicas.
- Reduce la duplicación de esfuerzos.
- Comunica y facilita la alineación con la estrategia empresarial.
- Genera diferenciación competitiva.
- Inspira confianza.
- Fomenta la lealtad hacia la marca.
- Minimiza las necesidades de capacitación, soporte y documentación interna.
- Reduce la dependencia de los clientes respecto al soporte técnico y guías de ayuda.
- Disminuye los costos globales de documentación y soporte.
- Evita gastos innecesarios de rediseño e implementación.
- Hace que los espacios de información sean más fáciles de administrar y mantener.
- Reduce los costos de mantenimiento. [16]

---

### Sección 5: ¿Quién es responsable de la arquitectura de información?

Lo ideal es que un arquitecto de información con amplia formación y experiencia sea el responsable de la arquitectura de información del espacio digital. Una organización grande con alta madurez de diseño y un ecosistema complejo habitualmente contará con un equipo dedicado de arquitectos de información. Incluso una empresa pequeña con alta madurez puede emplear a un especialista o contratar consultoría especializada.

Sin embargo, en organizaciones muy pequeñas o con baja madurez de diseño, otro perfil profesional suele asumir esta responsabilidad. En tales circunstancias, resulta imprescindible que la persona a cargo posea la mentalidad adecuada, conocimientos sólidos de AI y suficiente experiencia práctica.

Los roles que comúnmente asumen estas responsabilidades incluyen: diseñadores de UX, estrategas de contenido, profesionales de usabilidad, diseñadores de información, bibliotecólogos/documentalistas, analistas de negocio, gerentes de producto (*product managers*), desarrolladores, especialistas en marketing y redactores técnicos.

En grandes organizaciones, perfiles especializados pueden encargarse de tareas específicas (por ejemplo, analistas de contenido), mientras que en empresas pequeñas un arquitecto de información puede abarcar también la estrategia integral de contenido.

---

### Sección 6: Habilidades esenciales en arquitectura de información

> «Los arquitectos de información eficaces hacen que lo complejo sea claro; hacen que la información sea comprensible para otros seres humanos.» — *Richard Saul Wurman* [17]

Los profesionales de la disciplina deben comprender a fondo a la audiencia objetivo (su vocabulario y modelos mentales), los objetivos estratégicos de la empresa y la totalidad del contenido disponible. Además, deben ser capaces de sintetizar todos estos elementos en una solución holística.

Las habilidades y competencias clave incluyen:

#### Pensamiento sistémico
Según *The Fifth Discipline Fieldbook* de Peter M. Senge y colaboradores, el pensamiento sistémico es «una forma de pensar y un lenguaje para describir y comprender las fuerzas e interrelaciones que modelan el comportamiento de los sistemas... es una herramienta poderosa que transforma la manera habitual en que abordamos y debatimos cuestiones complejas». [18]

Los pensadores sistémicos son capaces de razonar de forma abstracta, abordar problemas complejos, apreciar las relaciones entre elementos diversos y formular soluciones holísticas. Esto es vital para diseñar ecosistemas multicanal.

#### Investigación de UX y diseño centrado en el usuario (UCD)
La práctica de la arquitectura de información se fundamenta en las siguientes actividades de investigación de UX:

- Análisis de contenido
- Investigación con interesados (*stakeholders*)
- Investigación de usuarios
- Desarrollo de arquetipos (*personas*)
- Construcción de modelos mentales
- Clasificación de tarjetas (*card sorting*)
- Pruebas de árbol (*tree testing*)

#### Empatía por los usuarios
La empatía permite percibir con precisión las motivaciones, emociones y necesidades de los usuarios para proyectar mejores soluciones, observando los problemas desde múltiples perspectivas. [19]

#### Organización de la información
Capacidad para descifrar y estructurar las relaciones entre los elementos informativos, agrupándolos de manera intuitiva para los usuarios y concibiendo arquitecturas completas y coherentes.

#### Habilidades de diseño de AI
- Dominio de los principios fundamentales de diseño de información
- Diseño de sistemas de etiquetado
- Mapeo y modelado de arquitecturas de información
- Diseño de sistemas de navegación
- Diseño de sistemas de búsqueda

#### Sólidas habilidades lingüísticas
Dominio riguroso del lenguaje de la audiencia objetivo. Tanto la estructura subyacente como los elementos visibles (categorías, metadatos, etiquetas de navegación y mecanismos de búsqueda) dependen directamente del uso preciso del lenguaje.

---

### Sección 7: Visión general del proceso de arquitectura de información

El diseño de la arquitectura de información se integra dentro del proceso general de diseño de UX. [21] A continuación se destacan las etapas fundamentales:

#### Investigación de partes interesadas (*stakeholders*) y usuarios
La investigación de interesados implica entrevistar a líderes empresariales, miembros del equipo de implementación y clientes para clarificar los objetivos de negocio y resultados esperados.

La investigación de usuarios recurre a técnicas generativas (entrevistas, indagación contextual, observaciones de campo, *card sorting*, *tree testing* y encuestas) para revelar necesidades, modelos mentales y comportamientos de búsqueda. [20] A partir de estos hallazgos se definen los *personas*. Esta fase se desarrolla durante la etapa de **Descubrimiento** (*Discovery*).

#### Estrategia de arquitectura de información
Surge como resultado de alinear la estrategia comercial con los hallazgos de la investigación. Louis Rosenfeld, Peter Morville y Jorge Arango la definen así:

> «Una estrategia de arquitectura de información es un marco conceptual de alto nivel para estructurar y organizar un entorno de información. Proporciona el sentido firme de dirección y alcance necesarios para avanzar con confianza hacia las fases de diseño e implementación. También facilita el debate y ayuda a alinear a todos los involucrados antes de pasar a la fase de diseño, que resulta más costosa.» [22]

Establece pautas preliminares sobre taxonomías, metadatos, escalabilidad estructural, etiquetado, navegación, búsqueda e implementación técnica.

#### Diseño y pruebas de usabilidad
El objetivo de la fase de **Diseño** es materializar la estrategia mediante un proceso iterativo de diseño, evaluación y entrega:
- Estructura y organización del contenido
- Definición de taxonomías y metadatos
- Diseño de sistemas de etiquetado
- Diagramación y mapeo de la arquitectura
- Diseño de sistemas de navegación y búsqueda

Las pruebas de usabilidad permiten evaluar la calidad de la arquitectura diseñada, identificar mejoras y validar la solución definitiva.

#### Implementación y administración
Abarca el trabajo junto con el equipo de gestión de contenidos (*Content Management* - CM). Según Bob Boiko, el fin fundamental de la gestión de contenidos es «separar la información de su presentación y centrarse en su estructura...». [23]

| Rol | Responsabilidades de implementación | Responsabilidades de mantenimiento |
| :--- | :--- | :--- |
| **Gestor de contenido** (*Content manager*) | Gestión de contenido, incluida la planificación e implementación de iniciativas de CM y adquisiciones tecnológicas. | Gestión de contenido, incluida la gobernanza. |
| **Analistas de negocio** (*Business analysts*) | Crear una estrategia de negocio o alinear iniciativas de CM con la estrategia; fomentar el apoyo a iniciativas de CM, fijar objetivos y diseñar una estrategia de CM. | Establecer un órgano de gobierno y asegurar que el equipo de CM permanezca alineado con la estrategia comercial. |
| **Arquitectos de información** (*Information architects*) | Análisis de contenido (requisitos de contenido, diseño de estructura lógica/modelo de contenido, marco categorial/metatorial, definición y aplicación de metadatos). | Gobernar la aplicación del marco metatorial; asegurar la correcta identificación, fragmentación (*chunking*) y etiquetado en conversiones; mantener la guía metatorial y capacitar en su uso. |
| **Desarrolladores de software** (*Software developers*) | Desarrollo de plantillas, sistemas de gestión de contenido (CMS) y aplicaciones. | Desarrollo y mantenimiento de plantillas y CMS. |
| **Creadores de contenido** (*Content creators*) | Redacción, diseño gráfico, producción de medios y edición. | Gestión de adquisiciones, redacción, diseño gráfico, producción de medios y edición. |

*Tabla 1.1: Roles clave en un equipo de gestión de contenidos (Fuente: Bob Boiko, Content Management Bible, Cap. 11).* [24]

---

### Sección 8: Componentes clave de la arquitectura de información

Los componentes esenciales de la arquitectura de información incluyen:

1. **Taxonomías**: Clasificación sistemática del contenido que permite organizarlo en una jerarquía de categorías o clases de información predefinidas y evolutivas.
2. **Metadatos**: Datos que describen otros datos (páginas, documentos, componentes o activos digitales), facilitando su identificación y recuperación precisa.
3. **Sistemas de etiquetado**: Selección y aplicación coherente de términos y lenguaje específico del dominio para representar categorías, enlaces y opciones.
4. **Estructura organizacional**: Modelos y esquemas estructurales que determinan la lógica y agrupación del espacio de información.
5. **Sistemas de navegación**: Manifestación interactiva de la arquitectura que permite al usuario desplazarse y explorar el espacio digital.
6. **Sistemas de búsqueda**: Mecanismos que permiten consultar, filtrar y recuperar instancias específicas de información mediante índices, metadatos y algoritmos.

---

### Sección 9: Resumen

Este capítulo definió la práctica de la arquitectura de información, explicó sus objetivos principales, abordó el concepto integrador de ecosistemas de información y comunicó el valor que aporta tanto a los usuarios como al negocio. Asimismo, ofreció una panorámica del proceso de AI en el marco del diseño de UX, describió los perfiles responsables y las habilidades esenciales necesarias, y presentó los componentes fundamentales de la disciplina.

En el **Capítulo 2, Cómo buscan información las personas**, aprenderás sobre las necesidades y conductas habituales de búsqueda de información. Comprender estas necesidades y comportamientos es fundamental para construir una arquitectura de información eficaz.

---

### Sección 10: Referencias

Para facilitar el acceso a los enlaces y referencias bibliográficas de este capítulo, se encuentran disponibles en la web en:
[https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter01](https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter01)

---

### Sección 11: Lecturas complementarias

#### Libros
- **Obra clásica y definitiva**: *Information Architecture: For the Web and Beyond* (4ª edición del «libro del oso polar»), por Louis Rosenfeld, Peter Morville y Jorge Arango.
- **Enfoque práctico inicial**: *Information Architecture: Blueprints for the Web* (2ª edición), por Christina Wodtke y Austin Govella.
- **Enfoque conceptual y reflexivo**:
  - *Ambient Findability* e *Intertwingled*, por Peter Morville.
  - *Pervasive Information Architecture: Designing Cross-Channel User Experiences*, por Andrea Resmini y Luca Rosati.
  - *Understanding Context: Environment, Language, and Information Architecture*, por Andrew Hinton.
  - *Living in Information: Responsible Design for Digital Places*, por Jorge Arango.
- **Guías breves y esenciales**:
  - *A Practical Guide to Information Architecture* (2ª edición), por Donna Spencer.
  - *Everyday Information Architecture*, por Lisa Maria Martin.
- **Especialización en navegación y búsqueda**:
  - *Designing Web Navigation*, por James Kalbach.
  - *Designing the Search Experience: The Information Architecture of Discovery*, por Tony Russell-Rose y Tyler Tate.
  - *Designing Search: UX Strategies for eCommerce Success*, por Greg Nudelman (editado por Pabini Gabriel-Petit).

#### Artículos y publicaciones periódicas
- **UXmatters**: Revista digital con publicaciones sobre experiencia de usuario y arquitectura de información desde 2005. [[https://www.uxmatters.com/topics/design/information-architecture/](https://www.uxmatters.com/topics/design/information-architecture/)]
  - Columna destacada: *Finding Our Way*, por Nate Davis (2011-2017). [[https://www.uxmatters.com/columns/finding-our-way/](https://www.uxmatters.com/columns/finding-our-way/)]
- **Boxes and Arrows**: Primera revista digital enfocada exclusivamente en arquitectura de información, fundada por Christina Wodtke en 2002. [[http://boxesandarrows.com/](http://boxesandarrows.com/)]
