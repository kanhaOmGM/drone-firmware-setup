BLACKBOX_LOGS — Configuration Analysis
------------------------------------
This directory includes sanitized analysis outputs derived from Betaflight blackbox logs.
These visualizations help explain how tuning adjustments impacted flight controller behavior.

Contents:
- /sanitized_plots/: vibration analysis, PID response graphs, and gyro stability plots.
- notes.txt (optional): explanations of tuning iterations or PID changes.

Purpose:
To document how blackbox data can be interpreted to refine configuration decisions,
such as adjusting D-term filtering, feedforward, or throttle response.

No raw binary logs (.BFL) are included — only educational visualizations and summaries.

All tuning was performed with propellers removed under safe, bench-level conditions.
