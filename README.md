# SitePulse AI — Website Audit Automation

**An end-to-end technical marketing automation that turns a website URL into an AI-assisted, human-reviewed audit report.**

Built with n8n, JavaScript, Claude, Google PageSpeed Insights, Gmail and Google Sheets.

> **Project status:** Working personal portfolio prototype. The original workflow was manually tested during development; the sanitized public exports require configuration and have not been independently execution-tested.

## Business problem

Small marketing teams often need to inspect SEO metadata, tracking implementations, website performance and basic accessibility across multiple tools. Repeating these checks manually makes preliminary audits time-consuming and difficult to standardize.

SitePulse AI consolidates these checks into one workflow, translates technical observations into prioritized recommendations and requires human approval before distributing the report.

## What it does

| Capability | Implementation |
| --- | --- |
| Website intake | Password-protected n8n form and basic URL normalization and validation |
| Technical SEO | CSS selectors and JavaScript checks for title, description, H1 headings, canonical URL and language |
| Marketing technology | Raw HTML indicators for GTM, GA4, Meta Pixel, Microsoft Clarity and Hotjar |
| Accessibility | Counts images with missing or empty alt attributes |
| Performance | Authenticated PageSpeed Insights REST API request using mobile Lighthouse analysis |
| Decision logic | Switch and Edit Fields nodes classify performance and assign an optimization priority |
| AI analysis | Claude with a structured output parser and evidence-focused prompt |
| Human oversight | Gmail approval request and Boolean IF condition |
| Reporting | HTML summary sent via Gmail after explicit approval |
| Audit history | Google Sheets records approved, distributed audits |
| Reliability | Retries on selected nodes and a separate error notification workflow |

## Workflow architecture

The project contains **23 nodes in the main workflow and 2 nodes in the error handler**.

```mermaid
flowchart TD
    A["Authenticated URL form"] --> B["Normalize and validate URL"]
    B --> C["Fetch HTML"]
    C --> D["Extract and analyze SEO"]
    D --> E["Detect tracking indicators"]
    E --> F["Check image alt attributes"]
    F --> G["PageSpeed Insights API"]
    G --> H["Extract performance metrics"]
    H --> I{"Performance score"}
    I -->|"90–100"| J["Good / Low priority"]
    I -->|"50–89"| K["Needs improvement / Medium priority"]
    I -->|"0–49"| L["Poor / High priority"]
    J --> M["Consolidate audit data"]
    K --> M
    L --> M
    M --> N["Basic LLM Chain"]
    O["Claude"] -.-> N
    P["Structured Output Parser"] -.-> N
    N --> Q["Gmail: request approval"]
    Q --> R{"Approved?"}
    R -->|Yes| S["Retrieve approved report"]
    S --> T["Generate HTML"]
    T --> U["Send report"]
    U --> V["Append audit history"]
    R -->|No| W["Stop distribution"]
    X["Automatic execution failure"] --> Y["Error Trigger"]
    Y --> Z["Email error notification"]
```

## Technical design

### Deterministic checks before AI

JavaScript and native n8n nodes collect and evaluate observable website evidence before the language model is called. This separates measurable findings from AI interpretation and reduces reliance on unsupported AI assumptions.

The performance integration extracts the Lighthouse score, First Contentful Paint (FCP), Largest Contentful Paint (LCP), Total Blocking Time (TBT), Cumulative Layout Shift (CLS) and Speed Index. Native Switch routing classifies the overall score, and the branches converge into a consistent audit payload.

### Structured AI output

Claude receives the consolidated audit data. Its prompt instructs it to treat website content as untrusted, avoid inventing metrics and explain limitations. The output parser checks the response structure.

The JSON report contains an executive summary, four assessment sections, limitations, conclusion and an array of recommendations. Each recommendation includes category, issue, evidence, priority, solution and expected business impact.

Schema validation checks structure, not factual accuracy. Human review remains necessary.

### Human-in-the-loop and reliability

The approval email contains the structured report. The workflow waits for a decision, then checks the Boolean approval response. Only approved reports continue to HTML generation, email delivery and spreadsheet logging.

HTML retrieval, PageSpeed Insights and the LLM Chain have retry-on-failure enabled with a five-second interval. A separate Error Trigger workflow sends failure details by email when linked to the main workflow. Retries help with transient failures but cannot resolve invalid credentials or exhausted daily quotas.

## Repository contents

| File | Description |
| --- | --- |
| [sitepulse-main-workflow-sanitized.json](sitepulse-main-workflow-sanitized.json) | Importable main audit workflow |
| [sitepulse-error-handler-sanitized.json](sitepulse-error-handler-sanitized.json) | Importable error notification workflow |
| README.md | Architecture, implementation and setup documentation |

Both exports are inactive and have had personal recipients, credential references, private spreadsheet identifiers and instance-specific metadata removed or replaced.

## Setup and demonstration

### Requirements

- An n8n instance supporting the exported node versions (the prototype was built in n8n Cloud).
- Google PageSpeed Insights API enabled in a Google Cloud project, with an API key.
- Claude access through a compatible Anthropic Chat Model credential or supported n8n AI integration. API usage may incur charges.
- Gmail and Google Sheets credentials.
- A spreadsheet for audit history and an email address you control.

### Import and configure

1. Download both JSON files and import each into n8n using **Import from File**.
2. Configure Basic Auth on the Form Trigger using your own strong credentials.
3. In the HTML retrieval HTTP Request node, use the normalized URL from the Validate URL node: `{{ $('Code (Validate URL)').first().json.website_url }}`. The current export references the raw form input instead.
4. Configure the PageSpeed HTTP Request node with generic Query Auth. The query parameter name must be `key`; its value is your API key.
5. Connect a Claude credential and select an available compatible model. The exported model selection may not be available in every environment.
6. Connect Gmail credentials and replace all `your-email@example.com` placeholders in both workflows with your own address. Confirm the final report email uses HTML.
7. Create a spreadsheet with the following headers in the first row:

   `Audit Date` | `Website URL` | `Page Title` | `SEO Issues Count` | `Performance Score` | `Performance Status` | `Priority` | `Approval Status`

8. Select the spreadsheet and its sheet in the Google Sheets node, replacing `YOUR_SPREADSHEET_ID`, and verify the column mappings.
9. Save the error handler and select it under the main workflow's **Settings → Error Workflow**.
10. Keep the workflow restricted to personal testing. Submit a known, permitted public URL through the test form, inspect the findings and approve or reject the email.

A successful approved run sends the HTML report and appends an audit history row. A rejected report should not reach either destination.

## Quality assurance

During development, the prototype was manually exercised using public website inputs, including SEO extraction, AI output generation and approval routing. No independent test logs or measured time savings are included in this repository.

The following test matrix can be used to reproduce and verify behavior after import:

| Scenario | Expected behavior |
| --- | --- |
| Valid public URL | Audit data and AI report generated |
| Empty or malformed URL | Input rejected |
| Unreachable website | Request failure handled after retries |
| Pinned performance score of 95, 72 or 35 | Good, Needs Improvement or Poor branch respectively |
| Invalid AI output | Structured parser rejects the response |
| Approval | Report sent and audit row appended |
| Rejection | No report distribution or approved audit row |
| Controlled automatic workflow failure | Error notification sent when the error workflow is linked |

Use synthetic or pinned data for branch tests and a separate controlled workflow for automatic error-trigger tests. Manual executions do not trigger the configured error workflow in the same way as automatic executions.

## Business value

- Reduces repetitive data collection across multiple marketing tools.
- Standardizes preliminary technical audits and prioritization.
- Converts technical observations into language that marketing teams can act on.
- Retains human control over AI-generated recommendations.
- Creates a historical record for comparing future audits.

These are intended benefits, not measured commercial outcomes. A future benchmark could compare manual audit time against automation runtime plus human review time, and measure recommendation accuracy against a manually verified reference audit.

## Known limitations and future improvements

- **Security:** Basic URL validation is not comprehensive SSRF protection. Do not expose this prototype as a public audit service. Network restrictions, safe redirect handling and stronger URL checks are needed before production use.
- **Scope:** Audits the submitted page, not an entire website. Broken-link crawling and full conversion-rate analysis are not implemented.
- **SEO:** Title and description length thresholds and multiple H1 checks are review heuristics, not strict ranking requirements.
- **Tracking:** Raw HTML patterns indicate possible technologies; they do not prove events fire correctly or detect every dynamically loaded tag.
- **Accessibility:** Empty alt text can be valid for decorative images. Image checks are not a full accessibility or WCAG audit.
- **Performance:** Lighthouse is a simulated mobile measurement, not a complete assessment of real-user Core Web Vitals. Missing performance scores and unmatched routing conditions need explicit handling.
- **Reporting:** Detailed recommendations are available in the structured approval payload but are not rendered as a dedicated section in the final HTML summary. Dynamic HTML values need escaping before external distribution.
- **Operational resilience:** Explicit request and approval timeouts, partial-audit fallbacks and handling of trigger-level errors remain future improvements.
- **Data handling:** Only audit permitted public pages; avoid sensitive data in AI prompts, logs and email. Review API usage and provider data policies.

## Skills demonstrated

Workflow orchestration · REST API integration · Query authentication · JavaScript · CSS selectors · JSON transformation · Conditional routing · Prompt engineering · Structured AI output · Human approval · Error handling · Automated reporting · Data integration

## About this project

SitePulse AI is a personal technical marketing and AI automation portfolio project, designed to demonstrate the implementation of an end-to-end workflow using accessible tools without requiring administrative access to the audited website.
