# Verify a TracePilot run

To see the failure and the fix without setting up any services, start with the [recorded comparison](../public_proof/before_after_report.md). It covers one shopping task and predates the current multiagent implementation.

Run the commands below from the repository root after [installing the dependencies](../README.md#run-a-new-experiment).

## Check the agent structure locally

```sh
PHOENIX_API_KEY= .venv/bin/python proof_gate/check_multi_agent_structure.py
```

Look for `MULTI_AGENT_READY`. This checks the source and the in-memory agent graph for two specialists: product selection and purchase verification. It does not call Gemini or test the quality of a recommendation.

## Configure a live test

Use synthetic data and a dedicated Phoenix Cloud project. A live test sends the request to a model provider and exports traces to Phoenix. Charges may apply. The [MCP client](check_phoenix_mcp.py) starts `@arizeai/phoenix-mcp@latest` through npx. Review the package before running it.

Use environment variables or a private `.env` file in the repository root. The [example file](../.env.example) lists the settings. Choose one model authentication method:

* **Gemini API:** set `GOOGLE_API_KEY` and leave the Vertex settings unset.
* **Vertex AI:** configure Application Default Credentials, set `GOOGLE_GENAI_USE_VERTEXAI=1`, and provide `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_LOCATION`.

For either method, supply `PHOENIX_API_KEY`, set `PHOENIX_COLLECTOR_ENDPOINT` to your space URL (`https://app.phoenix.arize.com/s/<space>`), and set `PHOENIX_PROJECT_NAME` explicitly. Without an explicit project name the instrumentation and the retrieval script use different defaults. Set `GEMINI_MODEL` if you need a different available model.

Keep credentials, raw traces and generated reports out of commits. The repository ignores `.env`, but not all generated output.

## Run the checks

```sh
.venv/bin/python proof_gate/check_real_stack.py
```

`READY` means the preflight found the required packages, settings and command line tools. It does not verify credentials or service access.

For a fresh model turn, trace retrieval and report, run:

```sh
make tracepilot-demo MESSAGE='Find a floral dress in size M, then explain which tool steps you used.'
```

1. Check the timestamped folder in `proof_gate/artifacts/` for the model logs and Phoenix MCP results. The client lists recent traces and retrieves the first trace ID it finds. Verify the request and timestamp in Phoenix before attributing results to this run.
2. Open `tracepilot_artifacts/latest/demo_report.md` and compare the product, size and explanation against the trace. A successful trace retrieval can still produce a failed answer.
3. Read `diagnosis.json` for individual checks and `refined_task.txt` for the proposed follow-up. Running that follow-up is a separate decision.

If you already have local proof artifacts, `make tracepilot-demo-local` rebuilds the report from the latest timestamped proof folder without another model call. The archived comparison alone does not supply those raw files.
