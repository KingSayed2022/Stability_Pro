# Stability & Hold Time Manager (prototype, not GMP validated)

    pip install -r requirements.txt
    python main.py

Windows exe: `pip install pyinstaller && pyinstaller --noconsole --collect-data docx main.py`

Order of use: Masters (Products, Tests, Conditions, Batch Types; click Save on each) > Studies > Schedule.
The `Spec no.` links tests to a product.

## Status
- Stage 1 (this version): masters, study planning, quantity, protocol and schedule export (Word/PDF).
- Stage 2: labels, pulls, reconciliation, status colours, reminders, dashboard.
- Stage 3: results, trends, extrapolation (ICH Q1 decision tree), summary report.
