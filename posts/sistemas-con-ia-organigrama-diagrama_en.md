# AI systems: from "org chart" to architecture "diagram"

## Diagnosis: AI is not a person

It often seems to me that discussions about the architecture of AI systems (with agents, built on LLMs, with pipelines) look more like discussions about industrial engineering or human resources than about software engineering.

In my view, this happens because AI "talks", so it feels intuitive to think about these modules the way we would think about humans. People talk about agents that split up tasks, supervise each other and give each other feedback, as if they were employees. The result looks more like an org chart than a software design.

In this article I want to share an architecture proposal and some principles I use to support it. They are the guidelines I'm using to build Optea (www.opteadata.com), and the ones I used in most of the systems I designed or helped design.

My proposal isn't particularly new or original; in fact, its core antecedents are more than 20 years old. The first one is the layered architecture that Eric Evans formulated for Domain-Driven Design [1] and that Microsoft spread through its architecture guides [2] [3] [4]. The second one is a more recent idea: that data should be designed to be consumed by agents, and that the agent becomes the mediator between the data and the user [5] [6]. Discovering this second antecedent was a source of inspiration for this text.

I'll briefly summarize what interested me about each one.

## Antecedent 1: n-layer architecture

The core idea is to divide software into logical layers, where each component is allowed to interact with lower layers or with its own level, but never with a higher layer. The scheme looks like this.

<figure>
<div class="dg" role="img" aria-label="Layered architecture: presentation, application, domain and infrastructure; each layer depends only on the layers below it.">
  <div class="dg-stack">
    <div class="dg-layer"><span class="dg-idx">1</span><div><span class="dg-layer-name">Presentation</span><span class="dg-layer-desc">User interaction</span></div></div>
    <div class="dg-layer"><span class="dg-idx">2</span><div><span class="dg-layer-name">Application</span><span class="dg-layer-desc">Orchestrates use cases: what gets done and in what order</span></div></div>
    <div class="dg-layer"><span class="dg-idx">3</span><div><span class="dg-layer-name">Domain</span><span class="dg-layer-desc">Business rules and capabilities</span></div></div>
    <div class="dg-layer"><span class="dg-idx">4</span><div><span class="dg-layer-name">Infrastructure</span><span class="dg-layer-desc">Concrete technologies: data, cache, logging, integrations</span></div></div>
  </div>
</div>
<figcaption>Each layer depends only on the layers below it. Evans's layered architecture (2003), as presented by Esposito and Saltarello (2014).</figcaption>
</figure>

**It's important to understand that the division into layers is logical; it says nothing about how they are deployed, whether they live on different servers, etc. It should not be confused with n-tier architecture, which does refer to the physical division**

There are several versions, but the one I find clearest and easiest to understand is the one I take from Esposito and Saltarello's 2014 book [4]

| Layer | Responsibility | Examples |
| --- | --- | --- |
| Presentation | User interaction: receives the user's actions and shows them results | Web frontend, mobile apps, a public API |
| Application | Orchestrates use cases: what gets done and in what order. Contains no business rules | Application services, workflows, request processing |
| Domain | Business logic that doesn't depend on a particular use case | Entities, business rules, domain services |
| Infrastructure | Everything that involves using a concrete technology | Databases, cache, logging, external integrations |

The most useful and least obvious distinction is between the two middle layers. The application layer decides which operations to perform and how to coordinate them. The domain layer knows how each business capability works. That distinction will be central to my proposal.

## Antecedent 2: the agent as mediator between data and user

The second proposal is very well illustrated in the original article [5], so I reproduce it below.

Until recently the frontend layer was absolutely necessary. Advances such as MCP Apps [8], or Vercel's Generative UI [9], show us that it's possible to talk directly to the backend from a language model. In the future the backend might not be necessary either. I find it a grandiloquent proposal, but not a far-fetched one.

<figure>
<div class="dg" role="img" aria-label="Three stages: yesterday user, frontend, backend and data; today user, agent, backend as tools and data; tomorrow user, agent and data, with no backend.">
  <div class="dg-eras">
    <div class="dg-era">
      <div class="dg-era-head"><span class="dg-era-name">Yesterday</span><span class="dg-era-sub">Frontend and backend</span></div>
      <div class="dg-node" data-ic="user">User</div>
      <div class="dg-conn"></div>
      <div class="dg-node" data-ic="front">Frontend</div>
      <div class="dg-conn"></div>
      <div class="dg-node" data-ic="back">Backend</div>
      <div class="dg-conn"></div>
      <div class="dg-node is-data" data-ic="data">Data</div>
    </div>
    <div class="dg-era">
      <div class="dg-era-head"><span class="dg-era-name">Today</span><span class="dg-era-sub">The agent uses the backend</span></div>
      <div class="dg-node" data-ic="user">User</div>
      <div class="dg-conn"></div>
      <div class="dg-node is-agent" data-ic="agent">Agent</div>
      <div class="dg-conn"></div>
      <div class="dg-node" data-ic="back"><span>Backend<small>tools*</small></span></div>
      <div class="dg-conn"></div>
      <div class="dg-node is-data" data-ic="data">Data</div>
    </div>
    <div class="dg-era is-future">
      <div class="dg-era-head"><span class="dg-era-name">Tomorrow</span><span class="dg-era-sub">The agent talks to the data</span></div>
      <div class="dg-node" data-ic="user">User</div>
      <div class="dg-conn"></div>
      <div class="dg-node is-agent" data-ic="agent">Agent</div>
      <div class="dg-conn is-skip"><span class="dg-ghost">Backend</span></div>
      <div class="dg-node is-data" data-ic="data">Data</div>
    </div>
  </div>
  <p class="dg-footnote">* With MCP Apps, tools can also return an interface.</p>
</div>
<figcaption>Each stage removes an intermediary between the user and the data. My own synthesis based on ISG (2025) and Nadella (2024).</figcaption>
</figure>

The report argues that much of an application's value lies in the value it adds to raw data (which is hard to dispute for massive tools like CRMs and ERPs). Agents, on the other hand, could build that context on their own from the data.

Satya Nadella put forward a more radical version at the end of 2024 [6]. He described business applications as databases with business logic on top, and predicted that this logic will move to an AI layer and that backends will then be replaced.

In short, this proposal focuses on data being ready to be consumed by an agent, and on the interface no longer being fixed. I find it simplistic, and it mixes up where the logic runs with whether the logic still exists. If an agent calculates a metric, validates a rule or puts together a report, those responsibilities simply changed their execution context.

## The proposal: layers for AI systems

This proposal is nothing more than the 2003 one with slight adaptations. I keep the four layers and the dependency rule, but I set LLMs as an infrastructure resource and add some rules about what AI can be used for in each layer.

In other words, even if in today's software many things "are solved by a model", I think it's extremely important to establish a logical division regarding where and how they are solved.

<figure>
<div class="dg" role="img" aria-label="Proposed layers for AI systems: presentation, application, domain and infrastructure. Application and domain make up the product's intelligence; LLMs are infrastructure.">
<div class="dg-arch">
  <div class="dg-band">
    <div class="dg-band-head"><span class="dg-band-name">Presentation</span></div>
    <div class="dg-chips is-4">
      <div class="dg-chip">Dashboard</div>
      <div class="dg-chip">Chat</div>
      <div class="dg-chip">Generative UI</div>
      <div class="dg-chip">API</div>
    </div>
  </div>
  <div class="dg-arrow"></div>
  <div class="dg-band is-core">
    <div class="dg-band-head"><span class="dg-band-name">Application</span><span class="dg-band-role">orchestrates and decides</span></div>
    <div class="dg-chips">
      <div class="dg-chip is-ai">Agents</div>
      <div class="dg-chip">Deterministic flows</div>
      <div class="dg-chip">Pipelines</div>
    </div>
  </div>
  <div class="dg-fan"><span></span><span></span><span></span></div>
  <div class="dg-band is-core">
    <div class="dg-band-head"><span class="dg-band-name">Domain</span><span class="dg-band-role">tools</span></div>
    <div class="dg-chips is-isolated">
      <div class="dg-chip">Video search<span class="dg-no" aria-hidden="true">×</span></div>
      <div class="dg-chip is-ai">Transcriber<span class="dg-no" aria-hidden="true">×</span></div>
      <div class="dg-chip">Classifier</div>
    </div>
    <p class="dg-band-note">They can use AI, but each one does something narrow, and they never call each other.</p>
  </div>
  <div class="dg-arrow"></div>
  <div class="dg-band">
    <div class="dg-band-head"><span class="dg-band-name">Infrastructure</span><span class="dg-band-role">resources</span></div>
    <div class="dg-chips is-4">
      <div class="dg-chip">Database</div>
      <div class="dg-chip">External APIs</div>
      <div class="dg-chip is-ai">LLMs</div>
      <div class="dg-chip">ML models</div>
    </div>
  </div>
  <div class="dg-bracket"><span>Product intelligence</span></div>
</div>
<div class="dg-legend"><span class="dg-legend-ai">uses a model</span><span class="dg-legend-no">never call each other</span></div>
</div>
<figcaption>The model is infrastructure; the intelligence lives in the middle. Authentication and security are left out: they cut across every layer.</figcaption>
</figure>

| Layer | Responsibility | Examples in an AI system |
| --- | --- | --- |
| Presentation | How the user interacts | Dashboard, chat, generative interface, an API |
| Application | What gets done and in what order | Agents, deterministic workflows, pipelines, report generation |
| Domain | What the system knows how to do | Tools: a video search engine, a transcriber, classifiers, metric calculations |
| Infrastructure | What resources it's done with | Databases, storage, external APIs, LLMs, vision models, ML models |

The domain layer is a toolbox (in my proposal, this is even where what we call tools, skills, etc. logically live). Each tool encapsulates a business capability and can be used in different ways from above: an agent, a deterministic workflow or an endpoint can invoke it.

Nothing in this layer calls or knows about anything else in it (that rule is my addition), because that would start spreading orchestration across the whole system, which is exactly what I want to avoid, since that's where code stops scaling.

Two examples from Optea, a platform that monitors how candidates and topics are discussed on television and streaming. It has a video search engine and a transcriber, and both are domain tools. The transcriber uses AI, but that doesn't make it an agent: it does something very small and well defined. Decisions about which tool to use, in what order and with what parameters are made in the application layer, and in Optea's case, they aren't made by an agent.

Another difference from Microsoft's version is that in my proposal the infrastructure layer is the raw resources: data, models, external services. When one of those resources is wrapped to offer a concrete product capability, for example data access with its own rules or a cache designed for a business case, that wrapper becomes a domain tool.

### Some critical things I'm leaving out

I'm not including any comments on authentication or security. It's worth pointing out that Microsoft's guide treats them as cross-cutting concerns, just like logging or error handling.

I believe a more orderly system is more governable and therefore more secure, but it's worth thinking a bit more about how to protect a system of this kind.

### Some doubts I want to share

At some point in my mental map the Application Layer was called the Intelligence Layer, and at other times I thought of it as a layer on top of the application layer. Although that's not what I hold today, I'm sharing my doubts:

- **An intelligence layer on top of the application layer.** Agents consume use cases as tools. It has the advantage of isolating what is non-deterministic, but it adds one more layer and blurs that boundary.
- **Intelligence inside the application layer.** Orchestrating is that layer's responsibility, and an agent is one more way of orchestrating. Not everything in that layer has to be an agent: deterministic workflows, pipelines and agents coexist, depending on how predictable the use case is.

## Where I see the trade-offs of this proposal

This architecture optimizes the speed of successive iterations, but penalizes the speed of the first version.

| Prioritizes | What it means |
| --- | --- |
| Maintainability | The product can grow in size and complexity without the code becoming unmanageable |
| Evolvability | The product can change direction and adapt to requirements we don't know yet |
| Extensibility | Features can be added without significantly altering existing ones |
| Modifiability | Each specific change is cheap and contained |

For a small application, or for a prototype that will be thrown away, separating responsibilities from day one can cost more than it's worth.

### I find it useful for many startups

Especially if their product-market fit isn't validated yet and they don't know exactly what product they'll be in six months. The need to change direction, even slightly, has to be handled by the software if it's the main product. I think it's worth sacrificing some initial speed today in order to move fast tomorrow.

Layers help with that because each type of change is contained in one place that, with luck, is very small:

- If the way the user wants to consume the product changes (a dashboard, a chat, an email report), the presentation changes.
- If the problem we solve changes slightly, or who we solve it for, the orchestration in the application layer changes.
- Domain tools survive pivots. In my head these tools are tiny, and these days they can almost be built with a single prompt. They can be combined in unforeseen ways.
- Switching LLM provider, database or external service only affects infrastructure.

Since this proposal refers to logical layers, none of this requires complexity in deployment, that is, microservices. I'm in favor of starting with a monolith, as Martin Fowler proposes [7]. If someday the deployment needs to be split, the boundaries are already drawn and doing it is easy, even more so with LLMs.

## Principles

The first two are hard rules. The other three are rules I follow so that the layers don't degrade over time.

1. **Any logic that can be expressed in traditional programming is expressed that way, or recorded as technical debt.** Deterministic code is cheaper, faster, easier to test and in many cases idempotent. An LLM is justified where there is language, ambiguity, judgment or too much complexity to express the logic. If, for speed, we solve with an LLM something that could be code, it has to be recorded as technical debt.
2. **Agents live only in the application layer.** LLMs are infrastructure. Domain tools can also use AI: Optea's transcriber uses a model, but it does something very narrow. It has to be clear that the tool does one defined thing, and the agent decides what to do.
3. **Dependencies only point downward.** A layer never consumes a higher layer. Whether skipping layers is allowed is decided per system (I prefer not).
4. **Tools don't call each other.** They can share auxiliary components, but flows are composed by the application layer. The transcriber cannot know that the video search engine exists.
5. **Layers are logical, not physical.** You start with a monolith and split the deployment only when there is a concrete reason.

## Final note: languages and stack

This architecture has no language limitations, but separating layers lets you choose a different one for each. These are my suggestions:

- **Presentation.** Even if there are several different presentation modules, a web application is still almost always needed, and for that JavaScript (or TypeScript) is the natural choice.
- **Application.** If this is the layer that will use agents the most, Python is the most obvious choice: its libraries for working with LLMs and agents are the most up to date. TypeScript is another good alternative: it reduces friction with the frontend and gives more deployment flexibility, for example if you want to deploy everything on Vercel.
- **Domain.** Python works well. Lower-level languages such as Rust or C++ solve low-level problems, and most applications don't deal with them. In the domain layer they can be justified.
- **Infrastructure.** For data, my suggestion is PostgreSQL, for its versatility and how well it works.

If you decide to put everything below the presentation layer in a single repository, Java and C# are options that work very well with this architecture, because they are strict about certain things and handle very large applications well.

## References

1. Evans, E. (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley. Ch. 4, "Isolating the Domain".
2. Meier, J. D., Hill, D., Homer, A., et al. (2009). [*Microsoft Application Architecture Guide, 2nd Edition*](https://www.microsoft.com/architectureguide). Microsoft patterns & practices.
3. De la Torre, C., Zorrilla, U., Calvarro, J. and Ramos, M. Á. (2010). [*Guía de Arquitectura N-Capas orientada al Dominio con .NET 4.0*](https://devblogs.microsoft.com/cesardelatorre/nuestro-nuevo-libro-guia-de-arquitectura-n-capas-ddd-net-4-0-y-aplicacion-ejemplo-en-disponibles-para-download-en-msdn-y-codeplex/). Microsoft Spain. English version: 2011.
4. Esposito, D. and Saltarello, A. (2014). [*Microsoft .NET: Architecting Applications for the Enterprise*](https://www.microsoftpressstore.com/store/microsoft-.net-architecting-applications-for-the-enterprise-9780735685352), 2nd ed. Microsoft Press. Ch. 5, "The layered architecture", pp. 129-135. [Sample chapter (PDF)](https://ptgmedia.pearsoncmg.com/images/9780735685352/samplepages/9780735685352.pdf).
5. Absher, L. and Kupriyanova, O. (2025). [*State of the Agentic AI Market Report*](https://isg-one.com/hubfs/sitefinity/docs/default-source/default-document-library/state-of-the-agentic-ai-market-report-2025.pdf). Information Services Group (ISG), June 2025.
6. Nadella, S. (2024). Interview on the BG2 podcast with Bill Gurley and Brad Gerstner, December 2024. Summary in [CX Today](https://www.cxtoday.com/customer-analytics-intelligence/microsoft-ceo-ai-agents-will-transform-saas-as-we-know-it/).
7. Fowler, M. (2015). [*MonolithFirst*](https://martinfowler.com/bliki/MonolithFirst.html). martinfowler.com, June 3, 2015.
8. MCP Core Maintainers (2026). [*MCP Apps: Bringing UI Capabilities to MCP Clients*](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/). Model Context Protocol Blog, January 26, 2026.
9. Vercel (2024). [*Introducing AI SDK 3.0 with Generative UI support*](https://vercel.com/blog/ai-sdk-3-generative-ui). Vercel Blog.
