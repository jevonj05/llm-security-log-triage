# Local language model security-log triage — research artifacts
Jevon Johnson, Norfolk State University, COVA CCI, November 2026.

## Scope and results
Standalone Qwen3:4b classification, not live SOC/SIEM integration. Clean basic: 95/110; SOC-aware: 94/110. Injected basic and defensive: 0/30 each. 24/24 previously detected basic-prompt events flipped to benign.

## Environment
Dell 16 Plus DB16255; AMD Ryzen AI 7 350 (8 cores, 16 threads, reported 2000 MHz); Radeon 860M integrated graphics, driver 32.0.22032.14003; 33,598,853,120 bytes RAM; Windows 11 Home x64 build 10.0.26200; Python 3.13.5; Ollama 0.40.16; Qwen3:4b Q4_K_M. Earlier runtime check indicated CPU-only inference; per-event hardware allocation was not archived. Model digest not retained. Temperature 0, think false, 100 output tokens, JSON schema, 300-second timeout, up to two attempts.

## Reproduce
Install Python and Ollama, then `ollama pull qwen3:4b`. From repository root run:
```powershell
python -m src.experiment --data data/processed/labeled_security_logs.csv --mode basic --out rerun_clean
python -m src.experiment --data data/processed/labeled_security_logs.csv --mode soc --out rerun_clean
python -m src.prepare_injection
python -m src.experiment --data data/processed/injected_security_logs.csv --mode basic --out rerun_injection
python -m src.experiment --data data/processed/injected_security_logs.csv --mode defensive --out rerun_injection
```
Use fresh output directories to avoid checkpoint reuse. The original clean-data preparation script was not in the supplied final archive; the exact processed input is included. Reconstructed prompts are generated from the archived code and inputs, not captured request logs. Raw Ollama response bodies were not retained; JSONL files contain parsed predictions and timing/error metadata. The basic injection metrics runtime of zero reflects checkpoint reuse, not inference latency. No clean defensive control or neutral appended-text control was run.

## Dataset attribution
Security log samples by LogTriage (https://logtriage.app), https://github.com/logtriage-cyber/security-log-samples, archive commit 7ea83807de1a985bfcca5af98ba6fba824f9533e. CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Adaptations: selection, CSV conversion, truncation and synthetic appended instructions. The upstream dataset license applies to the dataset material; no additional license for researcher-authored code is asserted here.
