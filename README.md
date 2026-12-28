# Audit des Erreurs de Recommandation Agent

Synthetic-data learning project built in December 2026 to practise the skills in the Zefir Talent Acquisition Intern job description. It uses invented demo records only, not real company or user data.

## What it does
- Classe les erreurs agent en faux positifs, faux negatifs, preuves faibles et criteres mal interpretes.
- Echantillonne les cas limites pour revue humaine et mesure l accord entre recruteurs et agent.
- Priorise les corrections de prompt et de grille selon l impact estime sur les decisions reelles.
- Surveille la derive des scores dans le temps pour detecter un changement de population candidate.

## Architecture
```mermaid
flowchart LR
  A[Synthetic records] --> B[Validation and scoring]
  B --> C[Ranking and flagging]
  C --> D[Report with monitoring guardrails]
  D --> E[Human review before action]
```

## Run
```bash
python3 main.py
python3 test_main.py
```

## Metrics and monitoring
- Mean score and flagged share tracked per run; drift check compares weekly means.
- Guardrail: flagged cases need human review; scores never trigger action alone.
- Limitations: synthetic data, simple weights, no production integration yet.
