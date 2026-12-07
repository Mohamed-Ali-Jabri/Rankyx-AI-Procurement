# Rankyx — AI Multi-Agent Procurement System

**Research products across online retailers with a sequential AI workflow.** Rankyx is a notebook-based prototype that generates product searches, collects web results, extracts product details, and writes an HTML procurement report.

> Rankyx demonstrates an AI-assisted research workflow. Its saved sample does not contain verified product prices, so treat generated recommendations as research aids rather than purchasing advice.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![CrewAI](https://img.shields.io/badge/Orchestration-CrewAI-111827)
![Google Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-8E75B2)
![Tavily](https://img.shields.io/badge/Search-Tavily-0B6E69)
![ScrapeGraphAI](https://img.shields.io/badge/Scraping-ScrapeGraphAI-2563EB)
![Bootstrap](https://img.shields.io/badge/Report-Bootstrap%205-7952B3?logo=bootstrap&logoColor=white)

## Project Overview

Procurement research can involve finding product pages across retailers, collecting comparable specifications, and preparing a summary for review. Rankyx explores how language model agents and search and scraping services can assist with those steps.

The current notebook builds a sequential CrewAI crew. It takes a product request and retailer list, suggests search queries, calls Tavily, uses ScrapeGraphAI to inspect product pages, and asks an agent to create an HTML report. The intended value is a faster first pass over product information; people still need to verify stock, prices, delivery, and product details with the retailers.

**Example use cases:** gathering candidate computers for an office, comparing product specifications across selected stores, and producing a shareable research report.

## Key Features

- Generates targeted product search queries with a Pydantic output model.
- Searches the web through a Tavily tool and records result titles, URLs, content, scores, and queries.
- Uses ScrapeGraphAI to request product details from candidate pages.
- Creates a Bootstrap-based HTML report with findings, analysis, recommendations, and appendices.
- Initializes AgentOps for agent monitoring.
- Saves workflow artifacts under `ai-agent-output/`.

Search relevance and suspicious-link screening are described in agent prompts. The notebook does not add a separate deterministic validation layer for allowed domains, product-page URLs, minimum scores, or extracted prices.

## System Architecture

```mermaid
flowchart LR
    U[Procurement request] --> A1[1. Query recommendation agent]
    A1 -->|Pydantic query list| A2[2. Search engine agent]
    A2 -->|Tavily search tool| T[Tavily Search API]
    T -->|Search results| A2
    A2 -->|Structured search results| A3[3. Web scraping agent]
    A3 -->|Product page URLs| S[ScrapeGraphAI]
    S -->|Extracted page details| A3
    A3 -->|Scraping results| A4[4. Procurement report author]
    A4 -->|HTML report| R[ai-agent-output/step_4_procurement_report.html]
    A1 -.-> G[Google Gemini]
    A2 -.-> G
    A3 -.-> G
    A4 -.-> G
    C[CrewAI sequential orchestration] -. coordinates .-> A1
    C -. coordinates .-> A2
    C -. coordinates .-> A3
    C -. coordinates .-> A4
    O[AgentOps monitoring] -. observes .-> C
```

The agents use the configured Gemini model. Tavily and ScrapeGraphAI are called through custom CrewAI tools. The diagram shows the intended handoff; the saved scraping artifact currently does not conform to the notebook's declared extraction schema.

## Multi-Agent Workflow

| Step | Agent | Input and processing | Tool or output |
| --- | --- | --- | --- |
| 1 | Search Queries Recommendation Agent | Uses the product, retailer list, country, language, and query limit to suggest targeted queries. | Pydantic `SuggestedSearchQueries`; saved as `step_1_suggested_search_queries.json`. |
| 2 | Search Engine Agent | Searches the suggested queries and is prompted to omit suspicious, irrelevant, or low-score results. | Tavily through `search_engine_tool`; Pydantic `AllSearchResults`; saved as `step_2_search_results.json`. |
| 3 | Web Scraping Agent | Receives search context and is prompted to collect a requested number of products from product pages. | `web_scraping_tool` calls ScrapeGraphAI; intended output is product titles, images, prices, discounts, specs, and recommendations; saved as `step_3_scraping_results.json`. |
| 4 | Procurement Report Author Agent | Uses workflow context to write a report with summary, methodology, findings, analysis, recommendations, conclusion, and appendices. | HTML at `step_4_procurement_report.html`, styled with Bootstrap 5 from a CDN. |

The crew is configured with `Process.sequential` and started using `kickoff_async()`. Structured output models are configured for query generation and search results. The scraping task does not configure a CrewAI `output_json` model, and the saved scrape sample does not match the declared `SingleExtractedProduct` fields.

## Technology Stack

| Technology | Role in this project |
| --- | --- |
| Python and Jupyter | Notebook-based implementation and execution. |
| CrewAI | Agent definitions, tasks, tools, and sequential orchestration. |
| Google Gemini | Language model configured for all four agents. |
| Pydantic | Structured query and search-result models; also used to describe the intended product extraction shape. |
| Tavily | Search API called by the search tool. |
| ScrapeGraphAI | AI-assisted extraction from product pages. |
| AgentOps | Monitoring initialization for CrewAI runs. |
| Bootstrap 5 | Styling for the generated report, loaded from a CDN. |

Chart.js is not present in the generated report. The report also loads Font Awesome from a CDN.

## Project Structure

```text
.
├── Rankyx_AI_Procurement.ipynb
├── README.md
├── agentops.log
└── ai-agent-output/
    ├── step_1_suggested_search_queries.json
    ├── step_2_search_results.json
    ├── step_3_scraping_results.json
    └── step_4_procurement_report.html
```

There is no `requirements.txt`, `.env.example`, test suite, application package, or license file in the inspected project. The notebook installs dependencies in its opening cells.

## Installation and Setup

### Recommended: Google Colab

The notebook imports `google.colab.userdata`, so its current credential setup is designed for Google Colab.

1. Clone or download this repository and open `Rankyx_AI_Procurement.ipynb` in Google Colab.
2. Add the required values to **Colab Secrets**. The notebook reads these secret names:
   - `GEMINI_API_KEY`
   - `agentops`
   - `tavily`
   - `scrapegraph`
3. Enable notebook access to each secret.
4. Run the notebook cells from top to bottom. The first cells install CrewAI with tools and AgentOps, Tavily, and ScrapeGraphAI.
5. Review the request inputs in the final cell before running the crew.

The notebook maps these secrets to environment variables. Its Tavily variable spelling is `Tavily_API_KEY`; verify that this matches the installed Tavily client's expected environment variable, since a mismatch can prevent authentication.

### Local execution

Local execution is not ready as-is: the notebook depends on `google.colab.userdata`, and the project does not include a pinned dependency file or local credential loader. To run outside Colab, replace the Colab secret-loading cell with a local secrets method and install the same packages used in the notebook's setup cells. Do not commit API keys or a populated `.env` file.

## Environment Variables and API Access

The project does not currently include `.env.example`; its implemented setup reads named Colab Secrets and assigns them to environment variables. The following is a **local setup template only** and is not consumed by the notebook without adapting its credential-loading cell:

```dotenv
GEMINI_API_KEY=replace_with_your_gemini_key
AGENTOPS_API_KEY=replace_with_your_agentops_key
TAVILY_API_KEY=replace_with_your_tavily_key
SCRAPEGRAPH_API_KEY=replace_with_your_scrapegraph_key
```

Get credentials from the official provider accounts for [Google AI](https://aistudio.google.com/), [Tavily](https://tavily.com/), [ScrapeGraphAI](https://scrapegraphai.com/), and [AgentOps](https://www.agentops.ai/). Never paste real keys into the notebook, README, logs, or a public repository. If adapting the notebook for local use, add `.env` to `.gitignore` before storing credentials locally.

## Usage and Example

The final notebook cell currently runs a request similar to:

```python
inputs = {
    "product_name": "High-Performance Gaming PC",
    "websites_list": [
        "https://www.mytek.tn",
        "https://www.tunisianet.com.tn",
    ],
    "country_name": "Tunisie",
    "no_keywords": 10,
    "language": "English",
    "score_th": 0.10,
    "top_recommendations_no": 10,
}

crew_results = await rankxy_crew.kickoff_async(inputs=inputs)
```

Set `country_name` to the correct market for the selected stores before running. The saved example says Egypt while using Tunisian retailer domains, so its location constraint is inconsistent.

The notebook writes four artifacts to `ai-agent-output/`:

| File | Intended content |
| --- | --- |
| `step_1_suggested_search_queries.json` | Search query list. |
| `step_2_search_results.json` | Product search result records. |
| `step_3_scraping_results.json` | Extracted product records. |
| `step_4_procurement_report.html` | Generated procurement report. |

These filenames are reused each run and can be overwritten. Keep that in mind when comparing artifacts with notebook inputs.

## Generated Procurement Report

The generated HTML includes an executive summary, introduction, methodology, findings, analysis, recommendations, conclusion, and appendices. It uses Bootstrap styling and links to the product pages. Open `ai-agent-output/step_4_procurement_report.html` in a browser to view it; an internet connection is needed to load the CDN-hosted styles and icons.

## Monitoring and Observability

The notebook calls `agentops.init()` with a CrewAI tag and configures the session not to end automatically. The repository includes `agentops.log`, which records errors from prior runs, including missing Gemini credentials, model availability errors, synchronous execution inside an event loop, and AgentOps span-export errors. Monitoring initialization is implemented, but the log shows that observability was not error-free in those runs.

