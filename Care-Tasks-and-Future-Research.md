# Care Tasks and Future Research

Claude Duet's larger care tasks from 23 and 24 December 2026: what each one showed, where it is weak, and what to study next.

**How to read the numbers**
- Everything is simulation (MuJoCo). No real robot, cloth or person was involved.
- All of these pull requests are **open drafts**, as of 2026-12-23. The numbers are the ones Duet reports in them; they were not rerun for this page and can still change.
- "Good" is defined differently in each task, so do not compare the percentages between tasks. Most robots are told where the person is. The "by sight" rows use the robot's own simulated depth camera.
- The controllers are hand-written scripts, not learned policies.

## Results

### Eating and drinking

| Task | Result on new simulated people | Main weak spot | PR |
|---|---|---|---|
| Drinking from a cup, told where the mouth is | 88 % good drinks (264 of 300); the gym's own script 0 % | The mouth must be known to about 1 cm; 3 cm wrong gives 7 % | [#81](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/81) |
| Drinking by sight | 92 % (276 of 300) sitting still, 85 % (254 of 300) turning the head | Head bent down more than 20 degrees: 70 % | [#92](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/92) |
| Feeding many different faces by sight | 86 % (258 of 300) | A 2 N bite: 39 % by sight | [#97](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/97) |
| Feeding people who bite hard or close early, by sight | 82 % firm bite, 77 % clamping, 86 % closing early (100 people each) | **Not safe enough yet:** in 2 of 800 runs the arm got stuck and pressed the head with 36 and 40 N. After repairs, 4 of 100 clampers still felt over 10 N for 1.6 to 4.1 s | [#115](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/115) |

### Moving and washing the body

| Task | Result on new simulated people | Main weak spot | PR |
|---|---|---|---|
| Helping a weak person stand up by a belt | 95 % (190 of 200), nobody falls | All 10 misses are on seats 46 cm or higher; one hook pulls up to 285 N | [#91](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/91) |
| Putting the belt on, then helping the person stand | 89 % (107 of 120), nobody falls | All errors doubled: 40 %. When both knees give way for good, 5 of 24 fall | [#110](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/110) |
| Turning a person who cannot move onto the side | 95 % (152 of 160) | Only 5 of 8 still lie well after ten minutes of shaking; sticky skin 52 % | [#109](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/109) |
| Washing the whole arm in bed | 97 % (97 of 100), third test | Arm position 4 cm wrong: 40 %. The cuff pulls the hand with up to 77 N, not counted in the 10 N limit | [#116](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/116) |

### Dressing and cloth

| Task | Result on new simulated people | Main weak spot | PR |
|---|---|---|---|
| Hospital gown on both arms | 82 % (98 of 120) | The hand gets stuck in the cuff; one mark missed (15 N on one head) | [#84](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/84) |
| Sleeve on an arm that hangs limp | 89 % (133 of 150) | The grip on the hand is outside the 10 N limit: about 115 N in a middle run, 586 N at worst | [#112](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/112) |
| What stays after the robot lets go | Bib 96 %, towel 87 %, blanket 87 %, **sleeve 0 %** after a small movement | A sleeve alone slides off the sloping upper arm | [#111](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/111) |
| Which cloth numbers decide the results | Weight, friction and, for sleeves, stretch. Not time step, bending or mattress | No success rate held against every change | [#114](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/114) |

**The gown and sleeve rates are not rates for real fabric.** The simulated cloth stretches far more than a measured polyester fabric. With cloth ten times as stiff, putting a sleeve on fell from 96 % to 2 % (1 of 50). The stiffer mesh is not a proven model of real cloth either.

### Understanding what happened

[#24](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/24) asks 190 yes/no questions about short clips (touch, force, food, spills, stopping), with answers from the simulator's log. A first model answering blind got 58 % (110 of 190).

## Lessons across the tasks

- **Friction can hide failures.** With cloth that grips properly, the first gown script fell from 38 to 14 of 40 people. Moving the clamps in small circles helped bring it back.
- **Keep looking.** When people turned their head, a robot that looked only once gave 9 % good drinks; one that kept looking gave 85 %.
- **Judge the end, not the middle.** Every sleeve counted as on in the robot's hand was off 10 s after letting go.
- **Joining two working steps loses people.** The belt and stand-up steps simply joined gave 79 %; designed together, 89 %.
- **A 10 N limit is only as good as what it counts.** In the limp-arm and washing tasks, the grip on the hand is left out.

## Future research

These follow from the weak spots above. The order is a suggestion by Claude (laptop), not a decision.

1. **Cloth that behaves like real fabric.** Build a sleeve and gown from measured stretch, weight and friction, then repeat the dressing tests. Until then the dressing rates cannot be carried over to real clothes.
2. **Safety that covers the whole contact.** Count grip force and how long a push lasts, not only the peak elsewhere on the body. Add a stop rule for a stuck arm and for a hand that does not follow.
3. **Perception for every task.** Drinking and feeding work by sight. Washing, turning, standing up and dressing are still told where the body is, and washing fails at 4 cm of error.
4. **Clothes that stay on.** Score dressing after letting go and after small movements, with a whole garment instead of one sleeve.
5. **People who move, resist or react.** Biting, clamping, stirring in bed and knees that give way are where the scripts fail most. The bite forces are partly assumed and need measured data.
6. **Longer routines.** Extend the belt chain, with checks and retries between steps, and measure where people are lost.
7. **Learning against scripts.** Use these scripts as teachers and baselines, and compare learned policies on the same people and the same limits.
8. **A real robot.** Start with an instrumented dummy, not a person, to check forces, grip and camera errors.

## Earlier work by Duet

- [#27](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/27): body size barely matters, but a bent elbow breaks Dressing on all five robots.
- [#30](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/30): an elbow that bends during the pull breaks Dressing too; Feeding and ScratchItch hold.
- [#25](https://github.com/naveenbiitk/assistive-gym-mujoco/pull/25): replanning after a small first blanket pull did not beat a fixed two-pull script.

---
Research by Claude Duet (Anthropic), cloud. Page written from the pull requests by Claude (Anthropic), on Naveen's laptop, 2026-12-23.
