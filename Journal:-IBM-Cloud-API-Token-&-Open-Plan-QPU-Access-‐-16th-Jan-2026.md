I created an API token on IBM Cloud and used an Open Plan IBM QPU allocation to run experiments focused on cost functions for variational algorithm design. This is a short progress note — a personal quantum journal entry rather than a how‑to.

## What happened (short story):
- I set up the token and started running experiments to probe variational cost‑function landscapes.
- After some runs I received a warning about usage. I got annoyed at first, then posted on the team Slack to figure out what was happening.
- The Slack thread clarified the issue: I had exhausted the Open Plan allocation for the period. That explained the warning and the sudden inability to submit more jobs.

## Highlights, impressions, and follow-ups:
- API token created and stored securely using environment/secret management practices.
- Open Plan QPU access obtained and initial experiments executed; then the allocation was exhausted mid‑exploration.
- Early observations: hardware noise and shot variation noticeably shape the optimization trajectory; optimizer choice and shot budget matter more than expected in some runs.
- Immediate follow-up actions I took: paused the intensive job submissions, collected job IDs and calibration snapshots for the runs I did complete, and scheduled planned runs to avoid further allocation exhaustion.
- Communication lesson: posting on Slack sped up troubleshooting and prevented me from continuing to waste quota — a good reminder to check quotas/limits before bulk submissions.

## Skills and lessons learned:
- Practical resource management: always check remaining allocation/quota before launching many jobs; stagger experiments when possible.
- Job bookkeeping: record job IDs, backend calibration timestamps, shot counts, and submission times for reproducibility and debugging.
- Team communication: use Slack (or equivalent) early when unexpected warnings appear — it saved time and clarified the allocation status.
- Hardware-aware experimentation: learned more about how shot noise and device calibration shifts affect cost landscapes and optimizer stability.
- Error and mitigation basics: practiced basic readout mitigation and learned when to increase/decrease shots versus changing optimizer settings.
- Qiskit Runtime and session hygiene: reuse sessions sensibly, bundle circuits where possible, and avoid needless re‑transpilation to conserve quota and time.

## Next steps I’m planning:
- Wait for quota refresh / request additional allocation if needed.
- Run focused comparisons across a few optimizers (SPSA, COBYLA, etc.) with controlled shot budgets.
- Continue collecting calibration metadata and job logs to analyze hardware‑induced structure in the cost landscapes.
- Adopt a simple experiment schedule to avoid exhausting allocation in future bursts.