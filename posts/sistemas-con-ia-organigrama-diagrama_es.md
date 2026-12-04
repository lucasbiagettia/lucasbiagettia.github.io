# Sistemas con IA: del "organigrama" al "diagrama" de arquitectura

## Diagnóstico: la IA no es una persona

Muchas veces me parece que las discusiones sobre arquitectura de sistemas con IA (con agentes, basados en LLMs, con pipelines) se parecen más a discusiones de ingeniería industrial o de recursos humanos que de ingeniería de software.

Esto a mi entender se debe a que ya que la IA "habla" es intuitivo pensar en estos módulos como pensaríamos en humanos, se habla de agentes que se reparten tareas, se supervisan, se hacen comentarios como si fueran empleados. El resultado se parece más a un organigrama que a un diseño de software.

En este artículo quiero acercar una propuesta de arquitectura y algunos principios que uso para sostenerla. Son los lineamientos que estoy usando para desarrollar Optea (www.opteadata.com) y los que usé en la mayoría de los sistemas que diseñé o ayudé a diseñar.

Mi propuesta no tiene demasiado de novedoso y original, de hecho son centrales antecedentes que tienen más de 20 años. El primero es la arquitectura en capas que Eric Evans formuló para el Domain-Driven Design [1] y que Microsoft difundió en sus guías de arquitectura [2] [3] [4]. El segundo es una idea más reciente: que los datos deberían pensarse para ser consumidos por agentes, y que el agente pasa a ser el mediador entre los datos y el usuario [5] [6]. Haber descubierto este segundo antecedente fue una fuente de inspiración para este texto.

Voy a resumir brevemente qué me interesó de cada uno.

## Antecedente 1: arquitectura de n-layers

La idea central es dividir el software en capas lógicas en la que cada componente tiene permiso para interactuar con capas inferiores o de su mismo nivel, pero nunca con una capa superior. El esquema se ve así.

<figure>
<div class="dg" role="img" aria-label="Arquitectura en capas: presentación, aplicación, dominio e infraestructura; cada capa depende solo de las de abajo.">
  <div class="dg-stack">
    <div class="dg-layer"><span class="dg-idx">1</span><div><span class="dg-layer-name">Presentación</span><span class="dg-layer-desc">Interacción con el usuario</span></div></div>
    <div class="dg-layer"><span class="dg-idx">2</span><div><span class="dg-layer-name">Aplicación</span><span class="dg-layer-desc">Orquesta los casos de uso: qué se hace y en qué orden</span></div></div>
    <div class="dg-layer"><span class="dg-idx">3</span><div><span class="dg-layer-name">Dominio</span><span class="dg-layer-desc">Reglas y capacidades del negocio</span></div></div>
    <div class="dg-layer"><span class="dg-idx">4</span><div><span class="dg-layer-name">Infraestructura</span><span class="dg-layer-desc">Tecnologías concretas: datos, caché, logging, integraciones</span></div></div>
  </div>
</div>
<figcaption>Cada capa depende solo de las que están debajo. Arquitectura en capas de Evans (2003), en la versión de Esposito y Saltarello (2014).</figcaption>
</figure>

**Es importante entender que la división entre capas es lógica, no hace referencia a cómo están deployadas, si viven en distintos servidores, etc. No debe confundirse con la arquitectura de n-tiers que sí hace referencia a la división física**

Hay varias versiones pero a mí me resulta clara y fácil de entender la que tomo del libro de 2014 de Esposito y Saltarello[4]

| Capa | Responsabilidad | Ejemplos |
| --- | --- | --- |
| Presentación | Interacción con el usuario: recibe sus acciones y le muestra resultados | Frontend web, aplicaciones móviles, una API pública |
| Aplicación | Orquesta los casos de uso: qué se hace y en qué orden. No contiene reglas de negocio | Servicios de aplicación, workflows, procesamiento de solicitudes |
| Dominio | La lógica de negocio que no depende de un caso de uso particular | Entidades, reglas de negocio, servicios de dominio |
| Infraestructura | Todo lo que implica usar una tecnología concreta | Bases de datos, caché, logging, integraciones externas |

La distinción más útil y menos obvia está entre las dos capas del medio. La de aplicación decide qué operaciones hacer y cómo coordinarlas. La de dominio sabe cómo funciona cada capacidad del negocio. Esa distinción va a ser central para mi propuesta.

## Antecedente 2: el agente como mediador entre datos y usuario

La segunda propuesta está muy bien graficada en el artículo original [5] así que la reproduzco aquí abajo.

Hasta hace poco tiempo la capa de frontend era absolutamente necesaria, avances como el de MCP Apps [8], o el GenerativeUI [9] de Vercel nos muestran que es posible hablar directamente con el backend desde un modelo de lenguaje. En el futuro podría no ser necesario el backend. Me parece una propuesta grandilocuente pero no descabellada.

<figure>
<div class="dg" role="img" aria-label="Tres etapas: ayer usuario, frontend, backend y datos; hoy usuario, agente, backend como herramientas y datos; mañana usuario, agente y datos, sin backend.">
  <div class="dg-eras">
    <div class="dg-era">
      <div class="dg-era-head"><span class="dg-era-name">Ayer</span><span class="dg-era-sub">Frontend y backend</span></div>
      <div class="dg-node" data-ic="user">Usuario</div>
      <div class="dg-conn"></div>
      <div class="dg-node" data-ic="front">Frontend</div>
      <div class="dg-conn"></div>
      <div class="dg-node" data-ic="back">Backend</div>
      <div class="dg-conn"></div>
      <div class="dg-node is-data" data-ic="data">Datos</div>
    </div>
    <div class="dg-era">
      <div class="dg-era-head"><span class="dg-era-name">Hoy</span><span class="dg-era-sub">El agente usa el backend</span></div>
      <div class="dg-node" data-ic="user">Usuario</div>
      <div class="dg-conn"></div>
      <div class="dg-node is-agent" data-ic="agent">Agente</div>
      <div class="dg-conn"></div>
      <div class="dg-node" data-ic="back"><span>Backend<small>herramientas*</small></span></div>
      <div class="dg-conn"></div>
      <div class="dg-node is-data" data-ic="data">Datos</div>
    </div>
    <div class="dg-era is-future">
      <div class="dg-era-head"><span class="dg-era-name">Mañana</span><span class="dg-era-sub">El agente habla con los datos</span></div>
      <div class="dg-node" data-ic="user">Usuario</div>
      <div class="dg-conn"></div>
      <div class="dg-node is-agent" data-ic="agent">Agente</div>
      <div class="dg-conn is-skip"><span class="dg-ghost">Backend</span></div>
      <div class="dg-node is-data" data-ic="data">Datos</div>
    </div>
  </div>
  <p class="dg-footnote">* Con MCP Apps, las herramientas también devuelven interfaz.</p>
</div>
<figcaption>Cada etapa saca un intermediario entre el usuario y los datos. Síntesis propia a partir de ISG (2025) y Nadella (2024).</figcaption>
</figure>

El informe sostiene que buena parte del valor de una aplicación está en que le da valor a los datos crudos (es algo difícil de discutir en herramientas gigantescas como CRMs y ERPs). Los agentes, en cambio, podrían construir ese contexto por su cuenta a partir de los datos.

Satya Nadella planteó una versión más radical a fines de 2024 [6]. Describió las aplicaciones de negocio como bases de datos con lógica de negocio encima, y anticipó que esa lógica va a pasar a una capa de IA y que después se van a reemplazar los backends.

En síntesis esta propuesta pone el foco en que los datos tienen que estar preparados para que los consuma un agente, y la interfaz deja de ser fija. Me parece simplificadora, y que mezcla dónde se ejecuta la lógica con si la lógica sigue existiendo. Si un agente calcula un indicador, valida una regla o arma un informe, esas responsabilidades simplemente cambiaron de contexto de ejecución.

## La propuesta: capas para sistemas con IA

Esta propuesta no es más que la de 2003 con ligeras adaptaciones. Conservo las cuatro capas y la regla de dependencia, pero establezco los LLMs como recurso de infraestructura y pongo algunas reglas sobre para qué se puede usar la IA en cada capa.

Dicho de otro modo, aunque en el software de hoy muchas cosas "las resuelva un modelo" sí me parece importantísimo establecer una división lógica con respecto a dónde y cómo lo resuelve.

<figure>
<div class="dg" role="img" aria-label="Propuesta de capas para sistemas con IA: presentación, aplicación, dominio e infraestructura. Aplicación y dominio forman la inteligencia del producto; los LLMs son infraestructura.">
<div class="dg-arch">
  <div class="dg-band">
    <div class="dg-band-head"><span class="dg-band-name">Presentación</span></div>
    <div class="dg-chips is-4">
      <div class="dg-chip">Dashboard</div>
      <div class="dg-chip">Chat</div>
      <div class="dg-chip">UI generativa</div>
      <div class="dg-chip">API</div>
    </div>
  </div>
  <div class="dg-arrow"></div>
  <div class="dg-band is-core">
    <div class="dg-band-head"><span class="dg-band-name">Aplicación</span><span class="dg-band-role">orquesta y decide</span></div>
    <div class="dg-chips">
      <div class="dg-chip is-ai">Agentes</div>
      <div class="dg-chip">Flujos deterministas</div>
      <div class="dg-chip">Pipelines</div>
    </div>
  </div>
  <div class="dg-fan"><span></span><span></span><span></span></div>
  <div class="dg-band is-core">
    <div class="dg-band-head"><span class="dg-band-name">Dominio</span><span class="dg-band-role">herramientas</span></div>
    <div class="dg-chips is-isolated">
      <div class="dg-chip">Buscador de videos<span class="dg-no" aria-hidden="true">×</span></div>
      <div class="dg-chip is-ai">Transcriptor<span class="dg-no" aria-hidden="true">×</span></div>
      <div class="dg-chip">Clasificador</div>
    </div>
    <p class="dg-band-note">Pueden usar IA, pero cada una hace algo acotado y no se llaman entre sí.</p>
  </div>
  <div class="dg-arrow"></div>
  <div class="dg-band">
    <div class="dg-band-head"><span class="dg-band-name">Infraestructura</span><span class="dg-band-role">recursos</span></div>
    <div class="dg-chips is-4">
      <div class="dg-chip">Base de datos</div>
      <div class="dg-chip">APIs externas</div>
      <div class="dg-chip is-ai">LLMs</div>
      <div class="dg-chip">Modelos de ML</div>
    </div>
  </div>
  <div class="dg-bracket"><span>Inteligencia del producto</span></div>
</div>
<div class="dg-legend"><span class="dg-legend-ai">usa un modelo</span><span class="dg-legend-no">no se llaman entre sí</span></div>
</div>
<figcaption>El modelo es infraestructura; la inteligencia vive en el medio. No incluye autenticación ni seguridad: atraviesan todas las capas.</figcaption>
</figure>

| Capa | Responsabilidad | Ejemplos en un sistema con IA |
| --- | --- | --- |
| Presentación | Cómo interactúa el usuario | Dashboard, chat, interfaz generativa, una API |
| Aplicación | Qué se hace y en qué orden | Agentes, workflows deterministas, pipelines, generación de informes |
| Dominio | Qué sabe hacer el sistema | Herramientas: un buscador de videos, un transcriptor, clasificadores, cálculos de indicadores |
| Infraestructura | Con qué recursos se hace | Bases de datos, almacenamiento, APIs externas, LLMs, modelos de visión, modelos de ML |

La capa de dominio es una caja de herramientas (incluso en mi propuesta ahí viven lógicamente lo que llamamos tools, skills, etc). Cada herramienta encapsula una capacidad del negocio y se puede usar de distintas maneras desde arriba: la puede invocar un agente, un workflow determinista o un endpoint.

Todo lo que está en esta capa no se llama ni se conoce entre sí (esa regla la agrego yo) porque eso empezaría a repartir la capacidad de orquestación en todo el sistema, que es justamente lo que quiero evitar porque allí es donde el código deja de escalar.

Dos ejemplos de Optea, una plataforma que monitorea cómo se habla de candidatos y temas en televisión y streaming. Tiene un buscador de videos y un transcriptor, y los dos son herramientas de dominio. El transcriptor usa IA, pero eso no lo convierte en un agente: hace algo muy chico y bien definido. Las decisiones sobre qué herramienta usar, en qué orden y con qué parámetros se toman en la capa de aplicación, y en el caso de Optea, no las toma un agente.

Otra diferencia con la versión de Microsoft es que en mi propuesta, la capa de infraestructura son los recursos crudos: datos, modelos, servicios externos. Cuando alguno de esos recursos se envuelve para ofrecer una capacidad concreta del producto, por ejemplo un acceso a datos con reglas propias o una caché pensada para un caso del negocio, ese envoltorio pasa a ser una herramienta de dominio.

### Algunas cosas críticas que estoy dejando afuera

No estoy incluyendo ningún comentario sobre autenticación o seguridad. Es importante destacar que la guía de Microsoft los trata como aspectos transversales, igual que el logging o el manejo de errores.

Yo creo que tener un sistema más ordenado lo hace más gobernable y por ende más seguro, pero que vale la pena pensar un poco más cómo proteger un sistema de este tipo.

### Algunas dudas que quiero compartir

En algún momento en mi mapa mental la Application Layer se llamó Intelligence Layer, y en otros momentos lo pensé como una capa encima de la de aplicación, aunque no es lo que sostengo hoy comparto mis dudas:

- **Una capa de inteligencia por encima de la de aplicación.** Los agentes consumen los casos de uso como herramientas. Tiene la ventaja de aislar lo no determinista, pero agrega una capa más y vuelve borrosa esa frontera.
- **La inteligencia dentro de la capa de aplicación.** Orquestar es la responsabilidad de esa capa, y un agente es una forma más de orquestar. En esa capa no todo tiene que ser un agente: conviven workflows deterministas, pipelines y agentes, según qué tan predecible sea el caso de uso.

## Dónde veo los trade-off de esta propuesta

Esta arquitectura optimiza la velocidad de las iteraciones sucesivas, pero castiga la velocidad de la primera versión.

| Prioriza | Qué significa |
| --- | --- |
| Maintainability | El producto puede crecer en tamaño y complejidad sin que el código se vuelva inmanejable |
| Evolvability | El producto puede cambiar de dirección y adaptarse a requisitos que todavía no conocemos |
| Extensibility | Se pueden agregar funcionalidades sin alterar demasiado las existentes |
| Modifiability | Cada cambio concreto es barato y acotado |

Para una aplicación chica, o para un prototipo que se va a tirar, separar responsabilidades desde el primer día puede ser más costo que beneficio.

### La veo útil para muchas startups

Si todavía no está validado su product-market fit y no sabe exactamente qué producto va a ser dentro de seis meses. La necesidad de cambiar de dirección aunque sea poquito tiene que ser manejada por el software si es el producto principal. A mí me parece que vale la pena sacrificar algo de velocidad inicial hoy para poder moverse rápido mañana.

Las capas ayudan a eso porque cada tipo de cambio queda contenido en un lugar que con suerte es muy pequeño:

- Si cambia cómo el usuario quiere consumir el producto (un dashboard, un chat, un informe por mail), cambia la presentación.
- Si cambia qué poquito problema resolvemos o para quién, cambia la orquestación de la capa de aplicación.
- Las herramientas del dominio sobreviven a los pivots. En mi cabeza esas herramientas son muy chiquititas y casi que se desarrollan con un único prompt hoy en día. Se pueden combinar de maneras no previstas.
- Cambiar de proveedor de LLM, de base de datos o de servicio externo afecta solo a la infraestructura.

Como esta propuesta refiere a capas lógicas nada de esto exige complejidad en el deploy, es decir, microservicios. Estoy a favor de empezar con un monolito, como propone Martin Fowler [7]. Si algún día hace falta separar el despliegue, las fronteras ya están trazadas y hacerlo es fácil, más con LLMs.

## Principios

Los dos primeros son reglas duras. Los otros tres son reglas que sigo para que las capas no se degraden con el tiempo.

1. **Toda lógica que pueda expresarse en programación tradicional se expresa así, o se registra como deuda técnica.** El código determinista es más barato, más rápido, más fácil de testear y en muchos casos es idempotente. Un LLM se justifica donde hay lenguaje, ambigüedad, criterio o demasiada complejidad para expresar la lógica. Si por velocidad resolvemos con un LLM algo que podría ser código, tiene que quedar registrado como deuda técnica.
2. **Los agentes viven solo en la capa de aplicación.** Los LLMs son infraestructura. Las herramientas del dominio también pueden usar IA: el transcriptor de Optea usa un modelo, pero hace algo muy acotado. Hay que tener claro que la herramienta hace una cosa definida, y el agente decide qué hacer.
3. **Las dependencias van solo hacia abajo.** Una capa nunca consume una capa superior. Queda por decidir en cada sistema si se permite saltar capas (prefiero que no).
4. **Las herramientas no se llaman entre sí.** Pueden compartir componentes auxiliares, pero los flujos los compone la capa de aplicación. El transcriptor no puede saber que existe el buscador de video.
5. **Las capas son lógicas, no físicas.** Se empieza con un monolito y se separa el despliegue solo cuando hay una razón concreta.

## Comentario final: lenguajes y stack

Esta arquitectura no tiene limitaciones de lenguaje, pero separar capas permite elegir uno distinto para cada una. Estas son mis sugerencias:

- **Presentación.** Más allá de que haya varios módulos distintos de presentación, aún casi siempre hace falta una aplicación web, y para eso JavaScript (o TypeScript) es la opción natural.
- **Aplicación.** Si es la capa que más agentes va a usar, Python es la elección más obvia: sus librerías para trabajar con LLMs y agentes son las más actualizadas. TypeScript también es otra buena alternativa, reduce la fricción con el frontend y da más flexibilidad para el despliegue, por ejemplo si se quiere desplegar todo en Vercel.
- **Dominio.** Python funciona bien. Los lenguajes de más bajo nivel, como Rust o C++, resuelven problemas de bajo nivel, y la mayoría de las aplicaciones no lidia con ellos. En la capa de dominio puede justificarse.
- **Infraestructura.** A nivel datos mi sugerencia es PostgreSQL, por su versatilidad y lo bien que funciona.

Si se decide juntar en un solo repositorio todo lo que está debajo de la presentación, Java y C# son opciones que funcionan muy bien con esta arquitectura, por ser estrictas en algunas cosas y por manejar bien aplicaciones muy grandes.

## Referencias

1. Evans, E. (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley. Cap. 4, "Isolating the Domain".
2. Meier, J. D., Hill, D., Homer, A., et al. (2009). [*Microsoft Application Architecture Guide, 2nd Edition*](https://www.microsoft.com/architectureguide). Microsoft patterns & practices.
3. De la Torre, C., Zorrilla, U., Calvarro, J. y Ramos, M. Á. (2010). [*Guía de Arquitectura N-Capas orientada al Dominio con .NET 4.0*](https://devblogs.microsoft.com/cesardelatorre/nuestro-nuevo-libro-guia-de-arquitectura-n-capas-ddd-net-4-0-y-aplicacion-ejemplo-en-disponibles-para-download-en-msdn-y-codeplex/). Microsoft España. Versión en inglés: 2011.
4. Esposito, D. y Saltarello, A. (2014). [*Microsoft .NET: Architecting Applications for the Enterprise*](https://www.microsoftpressstore.com/store/microsoft-.net-architecting-applications-for-the-enterprise-9780735685352), 2.ª ed. Microsoft Press. Cap. 5, "The layered architecture", pp. 129-135. [Capítulo de muestra (PDF)](https://ptgmedia.pearsoncmg.com/images/9780735685352/samplepages/9780735685352.pdf).
5. Absher, L. y Kupriyanova, O. (2025). [*State of the Agentic AI Market Report*](https://isg-one.com/hubfs/sitefinity/docs/default-source/default-document-library/state-of-the-agentic-ai-market-report-2025.pdf). Information Services Group (ISG), junio de 2025.
6. Nadella, S. (2024). Entrevista en el podcast BG2 con Bill Gurley y Brad Gerstner, diciembre de 2024. Resumen en [CX Today](https://www.cxtoday.com/customer-analytics-intelligence/microsoft-ceo-ai-agents-will-transform-saas-as-we-know-it/).
7. Fowler, M. (2015). [*MonolithFirst*](https://martinfowler.com/bliki/MonolithFirst.html). martinfowler.com, 3 de junio de 2015.
8. MCP Core Maintainers (2026). [*MCP Apps: Bringing UI Capabilities to MCP Clients*](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/). Model Context Protocol Blog, 26 de enero de 2026.
9. Vercel (2024). [*Introducing AI SDK 3.0 with Generative UI support*](https://vercel.com/blog/ai-sdk-3-generative-ui). Vercel Blog.
