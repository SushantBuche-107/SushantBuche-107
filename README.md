<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./first-pass-still.webp">
  <source media="(max-width: 767px)" srcset="./first-pass-mobile.gif">
  <img src="./first-pass.gif" alt="A young developer types as a dashboard preview builds on his laptop" width="864">
</picture>

# Sushant Buche

**Full-stack .NET developer · forecasting and AI automation**

I have 3+ years of experience building and supporting healthcare and insurance applications. As an Associate Software Developer Level II, I work on ASP.NET Core APIs, patient and caregiver workflows, and insurance claims integrations.

[Explore projects](#featured-projects) · [Technical writing](#writing) · [Portfolio](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/) · [Résumé](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/resume) · [LinkedIn](https://www.linkedin.com/in/sushant-buche/)

## Featured projects

### [PredictIQ](https://github.com/SushantBuche-107/PredictIQ)

A local Streamlit dashboard that forecasts next-day flower sales and suggests how much stock to order. It also demonstrates risk prioritization with fictional patient records.

**Try it** · [Windows setup](https://github.com/SushantBuche-107/PredictIQ#quick-start-on-windows) · [Sample-data walkthrough](https://github.com/SushantBuche-107/PredictIQ#demo-walkthrough)

<details>
<summary>How a forecast becomes an inventory recommendation</summary>

```mermaid
flowchart LR
    A["Sales history"] --> B["Next-day forecast"] --> C["Suggested order"]
    D["Usable stock and buffer"] --> C
```

In the walkthrough, pick **Rose**, compare the forecast with the weekly baseline, then change the safety stock to see how the order quantity responds. The dashboard also explains where a sales forecast can understate demand, such as during stockouts.

</details>

### [Modular eCommerce Platform](https://github.com/SushantBuche-107/modular-ecommerce-platform)

A .NET 8 and Angular storefront with a catalog, cart, checkout, and admin workspace. Redis backs carts and feature flags, and RabbitMQ carries order events.

**Explore it** · [Run locally with Docker](https://github.com/SushantBuche-107/modular-ecommerce-platform#local-run) · [Architecture case study](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/projects/modular-ecommerce-platform)

<details>
<summary>Follow a checkout request through the system</summary>

```mermaid
flowchart LR
    A["Angular storefront"] --> B["API gateway"] --> C["Order service"]
    C --> D["RabbitMQ"] --> E["Notification service"]
```

The Order Service publishes an event after checkout. A separate service consumes it and simulates sending a confirmation email.

</details>

### [AI Knowledge Base & Code Assistant](https://github.com/SushantBuche-107/ai-knowledge-base-code-assistant)

A React and Flask app that finds uploaded code and notes by meaning. The chat assistant uses the closest matching file as context for its answer.

**Explore it** · [Local setup](https://github.com/SushantBuche-107/ai-knowledge-base-code-assistant#getting-started) · [Architecture case study](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/projects/ai-knowledge-base-code-assistant)

<details>
<summary>See how a question retrieves its source</summary>

```mermaid
flowchart LR
    A["Question"] --> B["FAISS search"] --> C["Matching file"] --> D["Answer with source context"]
```

The same file retrieval supports both search and chat. Chat adds the matching file to the model’s context and returns its filename so readers can inspect the source.

</details>

## Also building

[**AgentFlow**](https://github.com/SushantBuche-107/agentflow) runs Python agents from YAML workflows. Its FastAPI service retries failed steps and publishes results to Kafka. [Read the case study](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/projects/agentflow).

## Experience and toolkit

| Area | Tools |
| --- | --- |
| Backend | C#, .NET, ASP.NET Core, Entity Framework, REST APIs |
| Frontend | Angular, TypeScript, React |
| Data and messaging | SQL Server, PostgreSQL, Redis, RabbitMQ |
| Forecasting and automation | Python, Streamlit, scikit-learn, FastAPI |

[Professional experience](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/experience) · [Full technical toolkit](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/skills)

## Writing

- [Designing a finance flow](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/blog/finance-flow-ledgers) follows a payment through retries, ledger entries, and reconciliation.
- [Inside an insurance claims flow](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/blog/ai-insurance-claims-flow) follows document intake through preparation for human review.
- [Build a first n8n agent workflow](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/blog/first-n8n-agent-workflow) covers inbox triage, retries, and handing decisions back to a person.

[All articles](https://sushant-buche-portfolio-mrbuche07-9789.vercel.app/blog)

## Selected contributions

- [Configured Vercel deployment tasks](https://github.com/SushantBuche-107/sushant-buche-portfolio/pull/1) for my portfolio.
- [Published the initial AI Knowledge Base implementation](https://github.com/SushantBuche-107/ai-knowledge-base-code-assistant/commit/8dbd9e0ed626574e43bb02c1d7774967d8330d24) with frontend and backend setup instructions.

## Collaborate

Try PredictIQ’s [Windows setup](https://github.com/SushantBuche-107/PredictIQ#quick-start-on-windows) from a fresh clone. If a step fails or needs clarification, [open an issue](https://github.com/SushantBuche-107/PredictIQ/issues/new) with your Python version and the step you tried. Documentation fixes are welcome.
