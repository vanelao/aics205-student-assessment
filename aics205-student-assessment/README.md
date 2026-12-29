# AICS-205: AI for Vulnerability Research

Practical assessment, student 2026/AICDF/16733. All testing used the fictional
ICDFA service on my own virtual machines.

## Contents
- `app`, `labtools`, `tests`, `data`: supplied lab code and dataset
- `evidence/results`: outputs from my runs
- `evidence/screenshots`: proof of each step
- `findings`: AI review log and findings register
- `scope`: scope and authorisation record
- `report`: final PDF report

## Reproduce
    python3 -m venv .venv && source .venv/bin/activate
    pip install -r requirements.txt
    python -m unittest discover -s tests -v
    python labtools/ai_code_triage.py --out results/ai_triage.json
    python app/training_service.py --mode baseline --port 8765

In a second terminal:

    python labtools/verify_api.py --mode baseline
    python labtools/bounded_input_review.py --out results/baseline_inputs.csv

Restart the service with `--mode hardened` and repeat with hardened filenames.

## AI assistance
I used Claude (Anthropic) for step-by-step guidance and commands, and for
drafting report and worksheet text, including the TE-01 review. I ran the
commands and tests in my own lab. The TE-06, TE-08 and TE-10 judgements were
mine, refined using its feedback.
