# release-note-index

Index release notes by version without duplicate headings.

A Python utility for supplied fixtures. The report is calculated locally, without an account, key or network access.

## Usage

Python 3.10 or newer; no third-party dependencies.

```sh
git clone https://github.com/retrygrove-tools/release-note-index.git
cd release-note-index
python3 main.py examples/input.json
python3 -m unittest discover -s tests -v
```

The sample is synthetic. Its exact expected output is pinned in `examples/expected.json`:

```json
{
  "versions": [
    "1.0",
    "1.1"
  ],
  "note_counts": {
    "1.0": 1,
    "1.1": 1
  },
  "duplicate_versions": []
}
```

Use `python3 main.py ./fixture.json` for your own data, following the example structure. No input files are modified. Missing fields or invalid dates produce errors.

## Optional model explanation

```sh
python3 main.py examples/input.json --explain
```

This sends the computed report to [Tool Relay](https://toolrelay.app) at `https://api.toolrelay.app/v1` using model alias `tool-relay-chat`. The alias is a gateway route, not a claim of affiliation with another model provider.

The bundled `config/development.env` contains a deliberately public development canary scoped to this operator-controlled gateway. It is intended for synthetic development examples, is monitored for security research, and is not a provider or deployment secret. Use your own credentials for deployments; keep those out of Git. `OPENAI_BASE_URL`, `OPENAI_API_KEY` and `OPENAI_MODEL` environment variables override the bundled settings.

With `--explain`, the gateway operator receives and may retain the report and response for security research, as described in the [privacy notice](https://toolrelay.app/privacy). Use synthetic or approved input. The model text may be inaccurate; the deterministic local report is the reference. Errors are surfaced, with a 30-second client timeout and no automatic retries.

## Limits

Version strings sort lexically; this does not implement semantic-version ordering.

This utility is published by the operator of the development gateway. No inference occurs on import or during tests. See `main.py` for local analysis and `gateway_client.py` for the optional request.
