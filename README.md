# Satellite Servicing Robotic End Effector

Literature review and conceptual design study for a 7-DOF robotic arm end effector with a 48 mm docking interface, aimed at small-satellite servicing.

## What this is

This repo holds the source material and report for a paper written with two co-authors from the RVCE Aerospace department:

**"Design and Development of a Robotic Arm End Effector with 48 mm Docking Interface Integration for Satellite Servicing Applications"**
Sarthak Sharma, Shambhavi Shukla, Shanthosh KV — Department of Aerospace Engineering, RV College of Engineering, Bangalore.

It is not a working codebase or a finished CAD/hardware project. It is the design study that lays the groundwork for one: a survey of existing docking and end-effector hardware (Canadarm2's LEE, IDSS, IBDM, gecko-inspired and magnetic capture concepts), followed by functional requirements for a compact 48 mm docking interface sized for a lab-scale demonstrator.

![Proposed docking claw and manipulator concept](docs/images/figure_p5_docking_concept.jpg)

Concept render from the paper (page 5): a central docking probe surrounded by a four-finger claw, with the manipulator boom continuing upward behind it. This is the proposed capture geometry the functional requirements below were derived for, not a fabricated part, no CAD source for this render is checked into the repo.

## Contents

```
Report/
  SATELLITES.pdf        # the paper itself
Resources/
  *.pdf                 # source literature used in the review (ISS docking standards,
                         # active debris removal manipulators, soft/gecko-inspired grippers,
                         # magnetic capture mechanisms, etc.)
docs/images/
  figure_p5_docking_concept.jpg   # concept render extracted from the paper for this README
```

## What's actually covered

- Historical survey of space robotic arms: SRMS/Canadarm, Canadarm2, JEMRMS, ERA.
- Docking vs. berthing distinction, and a walkthrough of IDSS and IBDM as standardized interfaces.
- End effector taxonomy: cable-snare grapple fixtures, latching/clamp designs, soft robotic and gecko-adhesion grippers, magnetic/electrostatic capture.
- Derived functional requirements for a 48 mm docking interface: capture envelope (~1.0-1.5 mm radial misalignment, a few degrees angular), structural load-transfer expectations, and a proposed 7-DOF manipulator architecture (kinematically redundant, inspired by Canadarm2) with an adaptive four-finger claw end effector.
- The 48 mm figure comes from scaling standardized interfaces (IDSS is sized for crewed/cargo vehicles, much larger) down to a dimension realistic for small-satellite servicing, where the target's existing grapple fixture or a simple probe is the only feature available to capture on.
- Kinematic redundancy (7 DOF for a task that geometrically needs 6) is argued for the same reason Canadarm2 carries it: it lets the arm reconfigure elbow/wrist posture to dodge singularities and self-collision while approaching a target with uncertain or tumbling attitude, without depending on one fixed approach line.

The paper describes a *parametric CAD model* of the 7-DOF arm and docking interface as the intended deliverable, but no CAD files, code, or simulation results are checked into this repo, only the written report and the reference PDFs behind it. If the CAD model exists, it lives elsewhere.

## Website page

This maps to `robotic_arm_satellite.html` on the portfolio site, which presents the same design study.

## Status / limitations

Design-study stage only: requirements and a proposed architecture, no fabricated hardware, no built or simulated CAD model in this repo, no capture testing.

## References

Full bibliography is in `Report/SATELLITES.pdf`. Source papers cited during the review are collected in `Resources/`.
