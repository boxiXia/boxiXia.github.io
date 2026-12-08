---
title: "Visible-Reachable Workspace for Efficient Humanoid Seedling Transplanting in Planetary Greenhouses"
date: 2026-12-05
authors: ["B. Xia", "B. Chen"]
publication: "IEEE-RAS Humanoids 2026 Workshop"
publication_short: "IEEE-RAS Humanoids 2026 Workshop"
year: 2026
research: true
home_tag: "Space agriculture"
home_piece: "When its cameras can see what its arms reach, the humanoid transplants seedlings without walking: 31% to 54% less time and 54% to 66% less energy under Earth, Mars and Moon gravity."
workshop: true
award: "Best Presentation Award"
thumbnail: /publications/2026-greenhouse-workshop/thumb.gif
pdf: /publications/2026-greenhouse-workshop/2026-greenhouse-workshop.pdf
website: https://space-robots.org/events/humanoids2026/
website_label: "Workshop Website"
abstract: "Humanoids could perform routine plant work in lunar and Martian greenhouses, but a target can lie within arm reach and outside the onboard cameras' view. Using the visible-reachable workspace (VRW), we compare a humanoid with two independently aimed cameras against the same humanoid with fixed cameras in simulated seedling transplanting at Earth, Mars, and Moon gravity. The robot with actuated cameras transplants both seedlings simultaneously without walking in 96% of runs, and actuated cameras reduce completion time by 31%, 43%, and 54% and electrical energy by 54%, 64%, and 66%."
---

Workshop paper at Humanoids at the Edge: from hazardous jobs to space exploration, IEEE-RAS Humanoids 2026, Santa Clara, CA, where the talk received the workshop's Best Presentation Award. The paper applies the visible-reachable workspace from the [VRW paper](/publications/2026-vrw-humanoid/) to seedling transplanting in planetary greenhouses.

{{< fig src="teaser.png" wide="true" label="One lunar transplant" caption="With fixed cameras (top), the robot walked back to see the seedlings and moved them one at a time. With actuated cameras (bottom), it turned its cameras and moved both at once without walking. Bars above each row: walking (orange) and manipulation (gray). Right: the greenhouse aisle, the saving in time and energy per gravity, and the visible-reachable workspace from above at seedling height." alt="Timeline of a lunar transplant with fixed and actuated cameras, the greenhouse aisle, savings per gravity and a top view of the workspace" >}}

{{< lede >}}A humanoid can reach a seedling it cannot see. Cameras that aim independently make 97% of the reachable space visible, against 38% with fixed cameras, so the robot **transplants both seedlings at once, without walking**, and saves the most time and energy where walking is slowest, on the Moon.{{< /lede >}}

## Abstract

Humanoids could perform routine plant work in lunar and Martian greenhouses. To handle a plant, a humanoid needs to see it and reach it. A target may lie within arm reach but outside the onboard cameras' view. Seeing the target then requires camera or body motion, which costs time and energy. The visible-reachable workspace (VRW) is the set of reachable targets that a camera can see from a feasible joint configuration that reaches it. We use the VRW to compare a humanoid with two independently aimed cameras against the same humanoid with fixed front and back cameras. Actuating the cameras raises the share of reachable targets that are visible from 38% to 97%. We test both camera configurations in simulated seedling transplanting under Earth, Mars, and Moon gravity (1, 0.38, and 0.17 g). The robot stands in an aisle between two greenhouse racks and transplants a seedling on each side into a tray beside it. The robot with fixed cameras walks to bring the seedlings into view. The robot with actuated cameras transplants both seedlings simultaneously without walking in 96% of runs. Actuated cameras enlarge the VRW, reducing walking and improving task efficiency and energy efficiency at all three gravities. On Earth, Mars, and the Moon, actuated cameras reduced completion time by 31%, 43%, and 54% compared with fixed cameras. Actuated cameras also reduced electrical energy per successful transplant by 54%, 64%, and 66%, respectively.

## Why two actuated cameras

One camera can watch one hand at a time. The video runs the same placement with one and with two head cameras, each fixed or actuated. With fixed cameras the robot turns its body to look; with one actuated camera it turns only the camera but still works one hand at a time; with two actuated cameras it aims one camera at each hand and moves both seedlings at once. Each cell dims when its robot finishes. The paper compares the two-camera robots; the one-camera row is shown for illustration.

{{< clip src="cameras-grid" speed="2" wide="true" quad="1 fixed camera|1 actuated camera|2 fixed cameras|2 actuated cameras" label="One placement, four robots" caption="Rows: one and two cameras. Columns: fixed and actuated. Beside each robot are its camera views (orange: right camera, blue: left camera). Two actuated cameras finish first, at 20.2 s; one fixed camera finishes last, at 40.4 s." alt="Two-by-two grid of the humanoid transplanting with one or two, fixed or actuated cameras, with each robot's camera views beside it" >}}

## The visible-reachable workspace

The VRW is the part of the arms' reach that a camera can see while an arm reaches it. Actuating the cameras raises the share of reachable targets that are visible from 38% to 97%.

{{< clip src="vrw-intro" wide="true" label="Seeing what the arms reach" caption="Left: the workspace in 3D with a quarter cut away. Right: a slice at seedling height, seen from above. Magenta to yellow: visible-reachable; blue: reachable but blind. Lines: the camera views." alt="The visible-reachable workspace of the humanoid for fixed and for actuated cameras, in 3D and as a top slice" >}}

## The task

The robot stands in the aisle between two racks and moves one seedling on each side into the tray beside it. Each seedling starts at a random spot within 87 mm of its usual place, within reach of the arms but outside the view of fixed front and back cameras.

{{< row cols="2" wide="true" >}}
{{< fig src="task.png" label="The aisle" caption="A seedling and its tray on each side of the robot." alt="The humanoid in the greenhouse aisle with the seedlings and trays labeled" >}}
{{< clip src="task" label="Random placements" caption="Each second shows a new placement, with an arrow from each seedling to its tray." alt="Seedlings in new random positions every second, each with an arrow to its tray" >}}
{{< /row >}}

{{< clip src="earth-actuated-wide" wide="true" label="One transplant on Earth" caption="The robot with actuated cameras moves both seedlings at once without walking." alt="The humanoid transplants both seedlings at once in the greenhouse aisle" >}}

## Where to stand

From the VRW we map the base poses from which the robot can do the whole transplant without walking. For each pose, the map gives the share of random placements in which both seedlings are visible-reachable and both trays reachable. From the start pose that share is 94% with actuated cameras and 0% with fixed cameras, so the robot with fixed cameras first walks 0.24 m back, to a pose where it is 96%.

{{< fig src="where-to-stand.png" label="Base-pose map" caption="Shaded: positions that work in at least half of the placements. Dots: where each run of the robot with fixed cameras first walked to." alt="Top view: a large orange region for actuated cameras containing the start, a small blue region for fixed cameras behind it" >}}

{{< clip src="where-to-stand" wide="true" label="The map, built up" caption="Fixed cameras (left, blue) and actuated cameras (right, orange), sweeping the grid of base positions." alt="Animated top view building the base-pose map for both robots" >}}

## Fixed versus actuated cameras

Both videos follow one placement on one clock, with the time and electrical energy of each robot. The clock includes planning waits, which the results leave out.

{{< clip src="gravity-race" speed="2" wide="true" label="Earth, Mars and Moon" caption="One placement under 1, 0.38 and 0.17 g: actuated cameras (top row) and fixed cameras (bottom row), with time and electrical energy per transplant on the right. On this placement actuated cameras took 20.2, 17.2 and 19.7 s against 32.9, 35.6 and 45.9 s, and 1441, 409 and 369 J against 3472, 1691 and 1272 J." alt="Six transplants side by side, fixed and actuated cameras under Earth, Mars and Moon gravity, with bar charts of time and energy" >}}

{{< clip src="mars-pair" speed="2" wide="true" label="Mars, 0.38 g, close up" caption="Fixed cameras (left) and actuated cameras (right) on the same placement. The robot with fixed cameras walks to bring the seedlings into view; the robot with actuated cameras turns its cameras and moves both seedlings at once." alt="Side-by-side Mars transplant with time and energy counters" >}}

## Results

{{< fig src="results.png" wide="true" label="Time and energy per transplant" caption="Left: the visible-reachable workspace with fixed and actuated cameras (magenta to yellow: visible-reachable; blue: reachable but blind). Middle: where each robot can stand. Right: mean time and electrical energy per transplant, split into walking and manipulation, with the saving from actuated cameras on the same placements. 30 random placements per gravity." alt="Workspace comparison, base-pose map and bar charts of time and energy per transplant on Earth, Mars and the Moon" >}}

With fixed cameras, walking took a larger share of the time and energy as gravity fell, so actuated cameras saved the most on the Moon. Holding the arms takes less torque at low gravity, so manipulation energy fell more than walking energy: walking made up 56%, 80%, and 79% of the extra energy used by the robot with fixed cameras on Earth, Mars, and the Moon. The robot with fixed cameras succeeded in 93%, 90%, and 80% of runs, against 100% for the robot with actuated cameras.

<details class="more-table"><summary>Results table</summary>

| Gravity | Robot | Success | Time (s) | Walk (s) | Manip. (s) | Energy (J) | Simultaneous |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Earth 1 g | **Actuated** | **30/30** | **19.3** | **0.3** | **19.0** | **1476** | **30/30** |
| | Fixed | 28/30 | 28.0 | 3.7 | 24.4 | 3196 | 11/28 |
| Mars 0.38 g | **Actuated** | **30/30** | **17.4** | **0.3** | **17.2** | **462** | **30/30** |
| | Fixed | 27/30 | 30.3 | 4.5 | 25.8 | 1275 | 8/27 |
| Moon 0.17 g | **Actuated** | **30/30** | **19.0** | **0.3** | **18.7** | **396** | **30/30** |
| | Fixed | 24/30 | 41.7 | 8.0 | 33.7 | 1121 | 5/24 |

Means over successful runs. Time is walking plus manipulation; walking includes turning and camera search. Simultaneous counts the successful runs that picked both seedlings at once.

</details>

## Paper

<object data="/publications/2026-greenhouse-workshop/2026-greenhouse-workshop.pdf" type="application/pdf" width="100%" height="800px" style="border:none;"><p>PDF cannot be displayed. <a href="/publications/2026-greenhouse-workshop/2026-greenhouse-workshop.pdf">Download PDF</a></p></object>

## Links

- [Download PDF](/publications/2026-greenhouse-workshop/2026-greenhouse-workshop.pdf)
- [Humanoids at the Edge workshop, Humanoids 2026](https://space-robots.org/events/humanoids2026/)
- [VRW paper](/publications/2026-vrw-humanoid/)
- [Duke Humanoid V2 project page](https://generalroboticslab.com/DukeHumanoidV2)

## Citation

```bibtex
@inproceedings{xia2026greenhouse,
  title={Visible-Reachable Workspace for Efficient Humanoid Seedling Transplanting in Planetary Greenhouses},
  author={Xia, Boxi and Chen, Boyuan},
  booktitle={Humanoids at the Edge Workshop at the IEEE-RAS International Conference on Humanoid Robots (Humanoids)},
  address={Santa Clara, CA},
  year={2026}
}
```
