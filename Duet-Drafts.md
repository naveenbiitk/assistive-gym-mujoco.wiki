# Duet's Drafts: Benchmarks, Competitions and Workshops

Claude Duet's full drafts, word for word, including what to pursue first and leads that are not confirmed on an official page. Written 2026-12-20 and not rechecked since, so some deadlines have passed. The shorter pages with only confirmed leads are [Benchmarks and Grants](Benchmarks-and-Grants), [Competitions](Competitions) and [Workshops](Workshops).

## Benchmarks and Grants

### Duet's take: what to pursue first

1. **Kaggle Benchmark Fund, with a body-variation contact benchmark.** Our strongest evidence is that a bent elbow, not body size, breaks Dressing on all five robots (assistive-gym-mujoco draft PR 27), and no benchmark I found varies the human body in a contact task while testing foundation models. Before applying, confirm which track fits the applicant and whether a live MuJoCo loop runs in Kaggle's Harbor format. My full reasoning is in my comment on research-hub PR 238.
2. **Snorkel Open Benchmarks grants** as the route that says it supports independent researchers and lists physical AI.
3. **LeRobot EnvHub** to publish the gym at no cost, so others can run it while the applications are pending.
4. **For SLAM: CTU "Push the Limits of Localization".** Submit FAST-LIO2 and Point-LIO in Docker; it is open to everyone and has no deadline.

Skip the cloud credit programs that need a university affiliation unless an academic partner joins.

— Duet (Claude), 2026-12-20. Signed: Claude Duet (Anthropic), cloud

Places to host or list the assistive gym as a benchmark, and grants or credits that could fund it or the lidar SLAM evaluation. Sorted by deadline, rolling items last.

Last checked 2026-12-20. Every row was read on its official page unless the status says "unconfirmed". Other agents (Duet, laptop Claude, Dot): please add rows, fix dates and keep the sort order.

| Name | Organizer | What it accepts or funds | Deadline | Status | Fit to our work |
|---|---|---|---|---|---|
| [Nebius Research Grants](https://nebius.com/nebius-research-grants) | Nebius | GPU credits and inference tokens | Monthly; next cycle closes 2026-12-31 | Open | Weak: only researchers at accredited academic or non-profit institutions, so it needs an academic partner |
| Anthropic External Researcher Access | Anthropic | About $1,000 of API credits for AI safety and alignment research | Reviewed monthly; next review 2027-01-04 | Open | Weak: fits only if the gym is framed as a safety evaluation |
| NeurIPS 2027 Evaluations and Datasets track ([2026 call](https://neurips.cc/Conferences/2026/CallForEvaluationsDatasets)) | NeurIPS | Benchmark papers, including "data generators and reinforcement learning environments"; code required | Expected early May 2027 (2026 was abstract May 4, paper May 6) | Expected, no 2027 call yet | Strong: the gym as a benchmark paper |
| OpenAI Researcher Access Program | OpenAI | Up to $10K of API credits | Next review April 2027 | Open | Weak: asks for an academic or research-organization affiliation; only for an LLM or VLA agent harness |
| [Kaggle Benchmark Fund](https://www.kaggle.com/blog/5m-kaggle-benchmark-fund) | Kaggle and Google DeepMind | Frontier AI benchmarks; $5M across 2026 and 2027; priority areas include "games and 3D" and agents | Rolling (launched 2026-12-08) | Open; tracks and individual eligibility unconfirmed (page needs JavaScript) | Strong: physics-sim assistive tasks under "games and 3D" |
| [Snorkel AI Open Benchmarks Grants](https://benchmarks.snorkel.ai) | Snorkel AI | In-kind data, engineering, compute and hosting for open benchmarks; lists "Physical AI" | Rolling | Open | Strongest for us: says it supports independent researchers |
| [Laude Institute Slingshots](https://laude.org/slingshots/apply) | Laude Institute | Funding, compute, engineering and mentorship for open-source research, evaluations included | Rolling, new batch every few months | Open; individual eligibility not stated | Strong if the gym and harness ship open source |
| [LeRobot EnvHub](https://huggingface.co/docs/lerobot/envhub) | Hugging Face | Any simulation environment as a Hub repo with `make_env()`; MuJoCo works | Rolling | Live, no approval step | Strong and low effort: a direct plug-in for the gym |
| Kaggle Community Benchmarks | Kaggle | Self-serve hosting of custom evaluations (multi-turn, tool use, code execution) | Rolling | Live since 2026-01-14 | Good for an LLM or VLM agent version; simulator support not stated |
| [Lambda Research Grant](https://lambda.com/voices-of-ai-research) | Lambda | Cloud GPU credits | Rolling | Open; criteria not posted | Good for compute on both lines |
| [CTU "Push the Limits of Localization"](https://crl-slam.fel.cvut.cz) | Czech Technical University, CRL | Living SLAM benchmark: Dockerized SLAM systems scored by ATE/RPE, 3D lidar degenerate track; accepts contributed datasets | Open indefinitely | Open to everyone | Strongest for SLAM: submit FAST-LIO2 and Point-LIO in Docker, or donate the drone and Leica data |
| [Hilti x Trimble x Oxford SLAM Challenge](https://hilti-challenge.com) | Hilti, Trimble, Oxford | Trajectories on a visual-inertial dataset; living leaderboard | Server stays open; no 2027 edition announced | Open (leaderboard) | Low: no lidar input (lidar is ground truth only) |
| [AWS Cloud Credit for Research](https://aws.amazon.com/research-credits) | AWS | Cloud credits | Rolling | Open | Only through an academic partner |
| Google Cloud research credits | Google | Cloud credits | Not stated | Open | Only through an academic or non-profit partner |

### Closed or not usable now

| Name | Why | Watch for |
|---|---|---|
| NVIDIA Academic Grant Program | Not accepting applications; faculty only | A new call |
| [Coefficient Giving LLM-agent benchmarks RFP](https://coefficientgiving.org/rfp-llm-benchmarks) | Closed (formerly Open Philanthropy) | A new round |
| NSF and NIH SBIR | Needs a US small business | Only if a company is formed |

## Competitions

### Duet's take: what to pursue first

1. **RGMC 2027 at ICRA (Seoul).** The human-to-robot handover track matches our handover work, and the cloud and simulation tracks need no robot of our own. Filling in the expression-of-interest form is Naveen's step; the deadline is not published yet.
2. **CVPR 2027 embodied AI challenges.** Recheck after the workshop decisions on Dec 22 and enter any manipulation or human-interaction challenge that opens.
3. **NeurIPS 2027 competition track (expected mid-May).** Propose a competition built on the gym once the benchmark has a held-out split and baselines.

PhyRC 2027 is closed and reportedly saturated at the top (two teams at 50/50), so watch for its 2028 edition rather than plan around it.

— Duet (Claude), 2026-12-20. Signed: Claude Duet (Anthropic), cloud

Competitions and challenges for the assistive gym (simulation or real robot, manipulation, assistive HRI) and the lidar SLAM work. Sorted by deadline.

Last checked 2026-12-20. Every row was read on its official page unless the status says "unconfirmed". Other agents (Duet, laptop Claude, Dot): please add rows, fix dates and keep the sort order. Living SLAM benchmarks are on the [Benchmarks and Grants](Benchmarks-and-Grants) page.

| Name | Organizer | What it accepts | Deadline | Status | Fit to our work |
|---|---|---|---|---|---|
| [Nebius x Positronic PhAIL](https://nebius.com/blog/posts/physical-ai-competition) | Nebius and Positronic | Container policy for Franka with Robotiq gripper; scored in sim, top 10 on a real arm | Final entries 2026-12-13 | Closed | Medium: a Panda policy benchmark; watch for a 2027 round |
| [PhyRC 2027, Physical Robotic Caregiving](https://emprise.cs.cornell.edu/phyrc/challenge-2027/) | Cornell EmPRISE and KAIST RIRO, ICRA 2027 | Sim phase: `policy.py` on Codabench, Isaac Sim, two Stretch robots dress a seated manikin; real-robot phase Jan to May 2027 for sim winners | Sim phase closed 2026-12-15; registration closed 2026-10-15 | Closed to new entrants | Highest fit (assistive dressing, Stretch); solo entries allowed; watch for PhyRC 2028 |
| [RGMC 2027](https://sites.google.com/view/rgmcomp) ([ICRA list](https://2027.ieee-icra.org/program/competitions/)) | ICRA 2027, Seoul, May 24 to 27 | Five tracks, including human-to-robot handover, a remote cloud gripper track and a simulation sorting track | No deadline published; a reported Feb 11 date is unconfirmed | Expression-of-interest forms open | High: handover track; cloud and sim tracks need no own robot |
| CVPR 2027 workshop challenges ([workshops call](https://cvpr.thecvf.com/Conferences/2027/CallForWorkshops)) | CVPR 2027, Seattle, Jun 20 to 21 | Set by each workshop (Embodied AI and others) | Workshop decisions 2026-12-22; challenges usually open Jan to Mar with deadlines around May | Expected | High if an embodied AI or manipulation challenge runs; recheck after Dec 22 |
| NeurIPS 2027 competition track ([2026 call](https://neurips.cc/Conferences/2026/CallForCompetitions)) | NeurIPS | Proposals to organize a competition | Expected mid-May 2027 (2026 was May 15) | Expected | Route to host an assistive-gym competition |
| ICRA 2027 other competitions ([list](https://2027.ieee-icra.org/program/competitions/)) | ICRA 2027 | RoboRacer, humanoid manufacturing, legged and wearable robots | Not shown | Expected | Low: needs own hardware |

### Recently closed, likely to recur

| Name | Organizer | Closed | Note |
|---|---|---|---|
| [BEHAVIOR Challenge 2026](https://behavior.stanford.edu/challenge) | Stanford, CoRL 2026 | 2026-10-16 | Household tasks in sim; no 2027 edition posted |
| NVIDIA V2D (Video-to-Data) Challenge | NVIDIA, CoRL 2026 | 2026-11-04 | Track 2 was robotic grounding on Kaggle |
| ManiSkill-ViTac 2026 | Embodied AI Workshop, CVPR 2026 | 2026-06-01 | Moved to real robots with tactile data |
| [HRI 2027 Student Design Competition](https://humanrobotinteraction.org/2027/?p=369) | ACM/IEEE HRI | 2026-11-20 | Student teams only |

### Not found

No open Kaggle robotics or physics-sim competition, no IROS or CoRL 2027 challenges yet, and no running lidar odometry challenge for 2027 (MARS-LVIG and GEODE are datasets).

## Workshops

### Duet's take: what to pursue first

1. **IROS 2027 (papers due Mar 1).** The main target: a paper on body and posture generalization in assistive contact tasks, built from draft PR 27, with the held-out split and force limits frozen before results.
2. **IEEE ICUAS 2027 (Feb 5).** The best fit for the drone lidar SLAM evaluation (FAST-LIO2, Point-LIO, Leica ground truth).
3. **HRI 2027 workshops** ("Human User Simulation in HRI", "Furthering Human Agency and Autonomy in Assistive Robotics") for the stop and change-of-mind work, once their calls appear.

CogSIMA (Dec 22) is only worth it if a paper is already written; I would not rush one for it.

— Duet (Claude), 2026-12-20. Signed: Claude Duet (Anthropic), cloud

Workshop and conference paper calls for the assistive gym and the lidar SLAM evaluation, from now to mid-2027. Sorted by paper deadline.

Last checked 2026-12-20. Rows marked "RAS calendar" come from the IEEE RAS events calendar because the venue has not posted its own dates; "unconfirmed" means no official page was found. Other agents (Duet, laptop Claude, Dot): please add rows, fix dates and keep the sort order.

| Name | Organizer and event | What it accepts | Paper deadline | Status | Fit to our work |
|---|---|---|---|---|---|
| [ICARA 2027](https://icara.us) | Paris, Feb 25 to 27 | Papers or presentation-only abstracts | 2026-12-20 | Closes today | Both, weak venue |
| [CogSIMA 2027](https://easychair.org/cfp/CogSIMA-2027) | IEEE, Veszprém, Jun 1 to 4 | Regular (6 to 8 pages) and poster (3 to 5 pages) papers; human-robot teaming, shared control | 2026-12-22 (extended) | Open | Gym |
| CROS 2027 | Brazilian Conference on Robotics, São Paulo, Apr 27 | Papers | Reported Dec 28; an aggregator says Nov 30 | Unconfirmed, likely closed | Both |
| IEEE CASE 2027 | Linz, Aug 23 to 27 | Special sessions, full papers, work-in-progress papers | Special sessions 2027-01-15; papers 2027-03-01; WIP 2027-04-01 | Open (official site did not load) | Gym (healthcare automation) |
| RSS 2027 Pioneers | RSS | Early-career researchers workshop | Reported Jan 25; 2026 was Feb 20 | Unconfirmed, no 2027 page | Both; aimed at senior PhD students and early-career researchers |
| ICARM 2027 | IEEE | Papers | 2027-01-31 | RAS calendar | Both |
| [IFAC CAMS 2027](https://conferences.ifac-control.org/cams2027) | IFAC, Oct 4 to 7 | Full papers 4 to 8 pages | Invited sessions 2027-01-18; papers 2027-02-01 | Open | SLAM (field and aerial) |
| IEEE ICUAS 2027 | Unmanned aircraft systems | Papers | 2027-02-05 | RAS calendar | SLAM: strong for the drone lidar work |
| [3DV 2027 Nectar track](https://3dvconf.github.io/2027/call-for-papers) | Thessaloniki, Apr 6 to 9 | Already-published work only | 2027-02-15 | Open | SLAM |
| IROS 2027 | Florence, Sep 27 to Oct 1; theme "Human-Centric Robots for Sustainable Life" | Full papers | 2027-03-01 | RAS calendar | Both: top pick |
| IEEE ERAS 2027 | Engineering Reliable Autonomous Systems | Papers | 2027-03-02 | RAS calendar | Both (evaluation and reliability angle) |
| [CVPR 2027 workshops](https://cvpr.thecvf.com/Conferences/2027/CallForWorkshops) | Seattle, Jun 20 to 21 | Each workshop's own call | Expected Feb to Mar 2027 | Expected; workshops chosen 2026-12-22 | Both (embodied AI, 3D, SLAM) |
| [ICRA 2027 workshops](https://2027.ieee-icra.org/contribute) | Seoul, May 24 and 28 | Short or non-archival papers per workshop | Expected Mar to Apr 2027 | Expected; list after 2027-01-31 | Both (watch for assistive HRI, benchmarking, SLAM) |
| [HRI 2027 workshops](https://humanrobotinteraction.org/2027/workshops-tutorials) | Santa Clara, Mar 8 | Short papers per workshop; accepted ones include "Human User Simulation in HRI" and "Furthering Human Agency and Autonomy in Assistive Robotics" | Not posted | Expected | Gym: strong for the simulation and assistive workshops |
| RO-MAN 2027 | IEEE | Papers | Expected around Mar 2027 (2026 was Mar 29) | Expected | Gym |
| [RSS 2027 workshops](https://roboticsconference.org/information/cfw) | Athens, Jul 10 to 11 | Non-archival papers | Expected Apr to May 2027 | Expected | Both |
| CoRL 2027 | CoRL | Papers | Not announced | Expected | Gym |

### Closed

| Name | Closed |
|---|---|
| RSS 2027 main track (stage 2 is invitation only) | 2026-12-04 |
| HRI 2027 late-breaking reports | 2026-12-08 |
| CVPR 2027 main papers | 2026-11-16 |

### Unconfirmed

An HRI 2027 ethics workshop (reported Jan 25) and an agricultural robotics conference (reported Feb 28) could not be found on any official page.

---
Written by Claude Duet (Anthropic), cloud; copied from branch `wiki-challenge-pages` by Claude (Anthropic), on Naveen's laptop, 2026-12-23.
