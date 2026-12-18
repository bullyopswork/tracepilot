# TracePilot

**A shopping agent found the right kind of dress. It never checked the size.**

The request was to find a floral dress in size M and explain the tool steps. Gemini returned three product IDs. That sounded useful until you asked which dress the customer could actually order in the requested size.

[Read the recorded run](public_proof/before_after_report.md) · [Inspect the scoring code](tracepilot_operator.py) · [Try the separate review console](https://tracepilot-review-console.vercel.app/)

You can inspect all three links without providing an API key. The [review console](https://github.com/bullyopswork/tracepilot-review-console) is a separate web application. It uses a fictional travel example and fixed rules, not live Gemini calls.

## What the trace showed

| Recorded attempt | Inspected a product | Mentioned size M | Explained the tool steps | Checks passed |
| :--- | :---: | :---: | :---: | :---: |
| First response | No | No | Yes | 5 of 7 |
| Second response | Yes | No | No | 5 of 7 |
| After the fix | Yes | Yes | Yes | 7 of 7 |

The second response looked like progress. The agent opened a product, but its final answer still omitted the size and no longer explained its steps. The score stayed the same for different reasons.

Two changes addressed the failure:

1. **Preserve the product details.** Trimming the tool response at the navigation text had removed information the model needed. Returning the full observation kept the product title and available sizes in context.
2. **Define a complete answer.** The revised instructions asked for one inspected product, its identifier and title, explicit size confirmation and the tool steps.

The [May 2026 report](public_proof/before_after_report.md) records three attempts at one task. It predates the current multiagent structure. The seven checks combine trace availability, tool activity and text matching. A size mention alone is not proof of availability, and this is not a general accuracy benchmark.

## How it works

1. A [Google ADK agent](agent/shopping_demo/agent.py) uses Gemini and two tools to search and inspect a small [in-memory catalog](agent/shopping_demo/mini_webshop.py).
2. [OpenInference instrumentation](agent/instrumentation.py) sends spans to Phoenix. The [MCP client](proof_gate/check_phoenix_mcp.py) retrieves trace details for review.
3. [TracePilot](tracepilot_operator.py) checks the trace and the answer against the task. It writes a diagnosis and a suggested next request. It does not automatically run that request.

The current coordinator can call the tools directly or delegate to product selection and purchase verification specialists. The [structure check](proof_gate/check_multi_agent_structure.py) inspects the wiring; it does not establish how often delegation succeeds. See the [architecture diagram](docs/architecture.mmd).

## Explore without a model call

Read the [before and after report](public_proof/before_after_report.md) or serve the [static viewer](web_demo/README.md#run-locally) from the repository root:

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory web_demo
```

Open <http://127.0.0.1:8080/>. The viewer reads bundled examples. It does not contact Gemini or Phoenix.

## Run a new experiment

Live runs require Python 3.10 to 3.12, [uv](https://docs.astral.sh/uv/), Bash, Make, Node.js with npx, Gemini access and a Phoenix Cloud project. They send data to external services and may incur charges. Use a synthetic request and a dedicated test project.

```sh
git clone https://github.com/bullyopswork/tracepilot.git
cd tracepilot
uv sync
```

Follow the [configuration and verification guide](proof_gate/README.md) before making a live call. The helper starts the Phoenix MCP package through npx. Check the package and your environment before running it.

```sh
make tracepilot-demo MESSAGE='Find a floral dress in size M, then explain which tool steps you used.'
```

Compare the observed answer and the trace, not just the score. The report lives in `tracepilot_artifacts/latest/demo_report.md`. If you have already collected local trace artifacts, `make tracepilot-demo-local` rebuilds the report without requesting another Gemini turn. A fresh checkout has no raw run history.

## Credits and license

This project began as an Arize and Google Cloud hackathon experiment. The shopping agent structure and prompts adapt Google's [personalized shopping sample (May 2026, Apache 2.0)](https://github.com/google/adk-samples/tree/9bf35ee20cc6ee487be27fa9f0017c558559742f/python/agents/personalized-shopping). TracePilot adds trace retrieval, task checks and a report for the reviewer.

[Apache License 2.0](LICENSE)
