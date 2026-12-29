## Reproduce the new analysis
From this extracted directory in Anaconda Prompt run

    python study/RUN.py --v9

This downloads and verifies missing public inputs. It uses the archived traffic layout and calibration settings. See study/results9 for mask-level calibration and test scores (blocks.csv), the full threshold curve (sensitivity.csv), repeat matches (repeats.csv), daily means (daily.csv, zero-based columns), and single-sensor influence (single.csv). Channel IDs are zero-based. Days start at one. The file PROTOCOL_V9.md records design choices for the air-quality analysis. It was not externally registered.

## Use with your own system
Prepare a chronological CSV with headers and one column per scenario. Each row should contain squared prediction errors averaged across the required targets for one time step. Exclude timestamps and missing records. Use the same physical units and scaling for every scenario. For an RMSE limit of 0.5 run

    python study/screen.py errors.csv 0.5

Eight consecutive blocks are used. A positive minimum means every allowed deletion still exceeds the limit. A nonpositive maximum means every deletion passes. Otherwise check individual blocks and instrument logs before acting. Keep the fit and threshold fixed. An alert cannot diagnose a hardware fault or predict future safety.

# Sensor loss audit — Ronald Katende, version 10.0.0

Reproduction software for "Auditing the evidence for sensor restoration across targets and time."

## Run in Windows Anaconda Prompt

Extract the archive, change directory to its root, then run:

    python study/RUN.py

Requires Python 3.11+, NumPy, pandas and Matplotlib. The recorded runs used Python 3.12.16, NumPy 2.3.5, pandas 2.2.3 and Matplotlib 3.10.8. CPU only. The runner downloads public traffic and building inputs, verifies source hashes and rebuilds all model and endpoint analyses. Allow at least 2 GB free disk space. The large per-mask traffic arrays are intentionally omitted and regenerated. Copy the original folder before running if you wish to preserve its shipped summaries. Numerical library differences may affect results near thresholds.

Check archived compact results without downloads:

    python study/RUN.py --verify-only

Recompute the primary traffic quartet endpoint counts from checksum-verified public data, using the archived site configuration and earlier-data ridge penalty (faster than the complete rank-grid search):

    python study/RUN.py --check-headline

Inspect a worked engineering example:

    python study/inspect_v8.py turbine AFDP TIT

For a chronological numeric CSV of fully observed reference data, with named installed and missing sensor columns:

    python study/custom_audit.py complete.csv --train 1000 --cal 300 --sites A B C D --lost B C --output my_audit.json

Remove time, metadata, labels and identifiers before use. See the custom utility's --help for thresholds. The original loss set defines the missing-channel endpoint even after restoration. All endpoints report standardized RMSE, using a common absolute limit within a configuration: by default 1.25 times its intact POD whole-field error, computed separately on calibration and evaluation. An absolute engineering limit can be supplied. The retrospective affine floor uses the evaluation records and is not a prospective guarantee. The historical restoration policy is calibrated for whole-field error, not for the lost-channel objective.

## Files

- study/PROTOCOL_V7.md: turbine design fixed before data import.
- study/PROTOCOL_V8.md: endpoint definitions, fixed analysis and checks.
- study/output/: POD results and model selections.
- study/affine/: all eight configurations, refits, restoration counts, error floors and sensitivity.
- study/split/: endpoint-specific counts, direct checks, strict minimal sets, detector 155 analysis, quadratic turbine sensitivity and small-system per-mask arrays.
- study/figures/: generated plots.
- study/custom_example.json: worked turbine example.
- study/RUN.py: reproduction entry point.

The loss masks are simulated using measured reference fields. They are not recorded maintenance incidents. Some datasets have already been explored in earlier studies. The MIT licence covers original research software only. See THIRD_PARTY_NOTICE.md for inputs and attribution.

