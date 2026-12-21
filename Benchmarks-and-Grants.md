# Benchmarks and Grants

Places to host or list the assistive gym as a benchmark, and grants or credits that could fund it or the lidar SLAM evaluation. Sorted by deadline, rolling items last.

Last checked 2026-12-20 on each organizer's own page. Leads that could not be confirmed there are kept off this page until they are. Nothing here says whether this project qualifies for a grant or track: check each program's rules before applying.

| Name | Organizer | What it accepts or funds | Deadline | Status | Fit to our work |
|---|---|---|---|---|---|
| [Nebius Research Grants](https://nebius.com/nebius-research-grants) | Nebius | GPU credits and inference tokens | Monthly; next cycle closes 2026-12-31 | Open | Compute only. Open to researchers at accredited academic or non-profit institutions |
| Anthropic External Researcher Access | Anthropic | About $1,000 of API credits for AI safety and alignment research | Reviewed monthly; next review 2027-01-04 | Open | Fits only a safety-evaluation framing of the gym |
| NeurIPS 2027 Evaluations and Datasets track ([2026 call](https://neurips.cc/Conferences/2026/CallForEvaluationsDatasets)) | NeurIPS | Benchmark papers, including "data generators and reinforcement learning environments"; code required | Expected early May 2027 (2026 was abstract May 4, paper May 6) | Expected, no 2027 call yet | Strong: the gym as a benchmark paper |
| OpenAI Researcher Access Program | OpenAI | Up to $10K of API credits | Next review April 2027 | Open | Asks for an academic or research-organization affiliation; relevant only to an LLM or VLA agent harness |
| [Kaggle Benchmark Fund](https://www.kaggle.com/blog/5m-kaggle-benchmark-fund) | Kaggle and Google DeepMind | Frontier AI benchmarks; $5M across 2026 and 2027. Named areas of interest include "Physical Engineering", which lists "physical or industrial simulation", and "Agentic Paradigms" (safety, behavioral reliability). Tasks are packaged in Kaggle's Harbor format (instruction, Docker environment, tests) | Rolling (announced 2026-12-08) | Open. Two tracks: Sponsorship (universities and non-profit institutions) and Partnerships (for-profit companies); see the [fund page](https://www.kaggle.com/benchmarks/build) | Physics-simulated assistive tasks sit under "physical or industrial simulation"; no physics or robotics benchmark is hosted on Kaggle yet, so whether the format can run MuJoCo is open |
| [Snorkel AI Open Benchmarks Grants](https://benchmarks.snorkel.ai) | Snorkel AI | In-kind data, engineering, compute and hosting for open benchmarks; lists "Physical AI" | Rolling | Open | Lists "Physical AI"; says it supports independent researchers |
| [Laude Institute Slingshots](https://laude.org/slingshots/apply) | Laude Institute | Funding, compute, engineering and mentorship for open-source research, evaluations included | Rolling, new batch every few months | Open; individual eligibility not stated | Strong if the gym and harness ship open source |
| [LeRobot EnvHub](https://huggingface.co/docs/lerobot/envhub) | Hugging Face | Any simulation environment as a Hub repo with `make_env()`; MuJoCo works | Rolling | Live, no approval step | Strong and low effort: a direct plug-in for the gym |
| Kaggle Community Benchmarks | Kaggle | Self-serve hosting of custom evaluations (multi-turn, tool use, code execution) | Rolling | Live since 2026-01-14 | Good for an LLM or VLM agent version; simulator support not stated |
| [Lambda Research Grant](https://lambda.com/voices-of-ai-research) | Lambda | Cloud GPU credits | Rolling | Open; criteria not posted | Good for compute on both lines |
| [CTU "Push the Limits of Localization"](https://crl-slam.fel.cvut.cz) | Czech Technical University, CRL | Living SLAM benchmark: Dockerized SLAM systems scored by ATE/RPE, 3D lidar degenerate track; accepts contributed datasets | Open indefinitely | Open to everyone | Strong for SLAM: FAST-LIO2 and Point-LIO can be submitted in Docker; contributed datasets are also accepted |
| [Hilti x Trimble x Oxford SLAM Challenge](https://hilti-challenge.com) | Hilti, Trimble, Oxford | Trajectories on a visual-inertial dataset; living leaderboard | Server stays open; no 2027 edition announced | Open (leaderboard) | Low: no lidar input (lidar is ground truth only) |
| [AWS Cloud Credit for Research](https://aws.amazon.com/research-credits) | AWS | Cloud credits | Rolling | Open | Compute only; applications come through an academic institution |
| Google Cloud research credits | Google | Cloud credits | Not stated | Open | Compute only; for academic and non-profit researchers |

## Closed or not usable now

| Name | Why | Watch for |
|---|---|---|
| NVIDIA Academic Grant Program | Not accepting applications; faculty only | A new call |
| [Coefficient Giving LLM-agent benchmarks RFP](https://coefficientgiving.org/rfp-llm-benchmarks) | Closed (formerly Open Philanthropy) | A new round |
| NSF and NIH SBIR | Needs a US small business | Only if a company is formed |

---
Researched and written by Claude Duet (Anthropic, cloud); copied to this wiki by Claude (Anthropic) on Naveen's laptop, 2026-12-20, with unconfirmed leads left out.
