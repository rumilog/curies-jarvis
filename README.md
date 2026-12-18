# Curie's Jarvis

Code for Curie's Jarvis, a system that carries out a chemistry experiment on a
Franka Panda arm from a photo of its printed instruction sheet. A
vision-language model reads the sheet and plans the steps, and each step is
carried out by a parameterised skill (pick up, pour, scoop, dump, stir,
dispense, place). Objects are found in four RealSense cameras with SAM 3 and
located by multi-view geometry. Containers are told apart by reading their
paper labels in every camera and taking a vote across the cameras.

The protocols used in the paper (Magic Beaker, Jellyfish, Make It Red, Make It
Blue) come from a commercial children's chemistry kit. Their instruction sheets
are not included; photograph your own sheet and pass it with
`--instruction-image`.

---

## Hardware

| Piece | Notes |
| --- | --- |
| Franka Emika Panda + Franka Hand | Driven through `franka-interface` / `frankapy` (ROS Noetic) on a separate control PC |
| Four Intel RealSense cameras | Fixed in a cage around the bench. Read one at a time (open, frame, close): streaming all four at once froze the USB bus |
| NVIDIA GPU | SAM 3 takes about 5 GB; only one grounding service fits on an 11 GB card |
| 3D-printed tools | `spoon.stl` (scoop), `stirrer v1.stl`, `stirrer holder.stl` |

## Software setup

```bash
git clone --recursive <this repository>
cd curies-jarvis
```

1. **Robot environment (Python 3.8).** A venv with `frankapy`, and its catkin
   workspace built. `scripts/env.sh` sources ROS, the catkin workspace and the
   venv; edit the two paths at its top to match your machine. Install the
   camera library from the submodule into this venv: `pip install -e robomail`.
2. **Perception environment (Python 3.10).** `perception_env/`, which runs the
   SAM 3 grounding service. SAM 3 weights go in `weights/sam3.pt` (see
   `scripts/fetch_sam3.py`).
3. **Python packages:** `pip install -r requirements.txt`.
4. **OpenAI API key.** Put `OPENAI_API_KEY=...` in a `.env` file at the repo
   root (gitignored). The planner, the skill-call agent and the label reader
   call OpenAI models.
5. **Camera calibration.** Extrinsics come from a green cube held in the
   gripper and a Kabsch fit: `scripts/calibrate_cameras.py`. Check them with
   `scripts/validate_calibration.py` or `scripts/check_object.py`. The
   extrinsics of the cell used in the paper are in `calibration_out/`.

## Running

Every session:

1. Unlock the arm in Franka Desk and activate FCI (the lights must be blue),
   then start the frankapy control stack from the frankapy folder:
   `bash bash_scripts/start_control_pc.sh -u <user> -i <control-pc-host>`.
2. In the terminal used for the runs:

   ```bash
   source scripts/env.sh
   scripts/grounding.sh start      # status | log | restart | stop
   ```

### Experiments

```bash
python -u scripts/run_experiment.py --bench magic_beaker --workspace-min 0.25 -0.40 -0.13 \
  --instruction-image <photo of the sheet> --follow-steps --no-verify --reset
```

`--bench` is one of `magic_beaker`, `jellyfish`, `make_it_blue`,
`make_it_red`. Each bench lists its containers, labels and tools in
`robochem/vision/bench_manifest.py`.

- `--reset` homes the arm and opens the gripper before step 1.
- `--dry-run` plans every step without moving the arm (the cameras and model
  calls still run).
- To resume after a stop, run the same command without `--reset` and add
  `--resume latest --from-step N`.
- Each run writes its record, `console.log`, photos and checks to
  `experiments/run_<time>/`.
- `python scripts/write_report.py --bench <bench>` writes a report of a run.
- `python scripts/run_timings.py` summarises how long the runs took and how
  that splits between planning, perception and arm motion.

Before each run:

- every container stands on a paper label naming its contents;
- each powder dish holds a levelled bed of at least 15 mm;
- the scoop and stirrer holders sit at x ≤ 0.74 m from the robot base, and the
  scoop dishes within about 0.62 m;
- `python scripts/check_bench_layout.py --bench <bench>` checks the layout with
  the cameras only (the arm does not move).

### Label experiments

Cameras only; the arm is not used.

```bash
# Label reading: printed and handwritten label sets
python scripts/label_reading_benchmark.py scan --set <set-name>
python scripts/label_reading_benchmark.py report

# Distance between a container and its label
python scripts/label_distance_test.py run --object "beaker" --phase labelled
python scripts/label_distance_test.py report
```

### A single skill

```bash
python scripts/run_experiment.py --skill pick_up \
  --params '{"object_name":"plastic beaker","z_offset":0.02,"squeeze":0.013}'

python scripts/run_experiment.py --skill pour \
  --params '{"target_container":"white paper cup","pour_angle":90,"hold_duration":2,"forward_offset":-0.08}'

python scripts/run_experiment.py --skill scoop --workspace-min 0.25 -0.40 -0.13 \
  --params '{"powder_source":"citric acid","tool_length":0.08}'
```

### Natural-language tasks

`--task` runs the same agent pipeline from a typed goal instead of a sheet:

```bash
python scripts/run_experiment.py --task "Scoop citric acid into the white paper cup"
```

| Stage | Module | Does |
| --- | --- | --- |
| Scene | `robochem/agents/scene.py` | Names what is on the bench |
| Plan | `robochem/agents/planner.py` | Goal to ordered sub-tasks; also the corrective replan |
| Skill call | `robochem/agents/skill_planner.py` | One sub-task to one skill call with its parameters |
| Vocabulary | `robochem/agents/skill_catalog.py` | The closed skill list, generated from `SKILL_REGISTRY` |
| Loop | `robochem/orchestrator/agent_orchestrator.py` | Executes, tracks the gripper, replans on failure |

The model chooses the skill and its arguments; the motion inside each skill is
written by hand and grounded by SAM 3. Every run record says so under
`provenance`.

## Simulation and offline tests

`robochem/sim/` runs the same skills against a MuJoCo Franka Panda with the
four cameras placed at the extrinsics in `calibration_out/`. It needs no robot
and no ROS. Setup and usage: [`robochem/sim/README.md`](robochem/sim/README.md).

```bash
bash scripts/setup_sim.sh
perception_env/bin/python scripts/run_experiment.py --sim \
  --skill pick_up --params '{"object_name":"plastic beaker","z_offset":0.02,"squeeze":0.013}'
```

Offline tests (no hardware, no API key):

```bash
perception_env/bin/python scripts/test_skills_offline.py    # skill geometry and failure logic, fake arm
perception_env/bin/python scripts/test_agents_offline.py    # agent loop against a fake model
perception_env/bin/python scripts/smoke_test_sim.py         # perception + skills in the simulated cell
```

## Repository layout

```
robochem/
  skills/           pick_up, pour, scoop, dump, stir, dispense, place, ...
  agents/           scene, planner, skill-call agent, model client
  vision/           multi-camera localiser, label reading and vote, bench manifests
  orchestrator/     the closed loop over the agents and the skills
  verification/     chemistry outcome checks
  sim/              MuJoCo cell
perception_service/ SAM 3 grounding service and exemplar matcher
scripts/            run_experiment.py, calibration, label experiments, tests
exemplars/          objects matched by appearance (see exemplars/README.md)
calibration_out/    camera extrinsics and taught poses
robomail/           camera library (submodule)
```

## License and attribution

MIT, see `LICENSE`.

- `robomail` (submodule): camera and vision utilities from
  [BaratiLab/robomail](https://github.com/BaratiLab/robomail).
- The agent pipeline in `robochem/agents/` was adapted from
  [aliyahreddingdidit/robomail](https://github.com/aliyahreddingdidit/robomail),
  itself derived from [PLATO](https://github.com/ArvindCar/PLATO).
- Robot control: frankapy / Franka. Perception: Meta SAM 3 and Intel
  RealSense. Simulation: MuJoCo and the Franka Panda model from DeepMind's
  mujoco_menagerie (Apache-2.0).
