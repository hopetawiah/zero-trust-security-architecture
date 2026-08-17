# Source Notes

This GitHub package was prepared directly from the uploaded MPhil thesis document.

## Source-derived materials

- research title, programme and institution
- objectives and methodology
- CICIDS2017 file selection and dataset counts
- architecture assumptions
- evaluation metrics
- Chapters 4–6 quantitative results
- embedded thesis figures
- Appendix E Python simulation code
- Appendix F manuscript-submission record

## Code reconstruction

`code/zero_trust_simulation.py` was reconstructed from the paragraph-level source code in Appendix E.

One DOCX visual line-wrap in the key `Containment Effectiveness (%)` was repaired so the file is syntactically valid Python.

The reconstructed script was validated with Python `compile()` and produced **zero syntax errors**.

## Important caution

Detection time and attack spread are explicitly documented in the thesis as simulation-based indicators, rather than direct measurements from CICIDS2017 or a live university network. The GitHub README preserves that limitation.
