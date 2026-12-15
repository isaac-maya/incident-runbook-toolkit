# Incident Runbook Toolkit

A small tool that turns incident signals into a runbook draft, a service-boundary contract report and recommended tests.

## Run

```bash
pip install -r requirements.txt
python3 runbook_generator.py     # regenerates sample_runbook.md and contract_report.md
streamlit run app.py             # optional interactive view
```

## What it shows

- Incident signals are mapped to concrete response steps.
- The contract report names service-boundary risks and follow-up tests.
- `sample_runbook.md` and `contract_report.md` are generated artifacts.
- `incident_samples.json` contains synthetic sample incidents.

## Limits

The samples are synthetic and the output is a draft for a human to review. It does not integrate with an incident platform.

## License

MIT. See `LICENSE`.
