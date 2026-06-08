# Speaker Notes — PhD Progress Update

**Presentation:** PhD Progress Update: Literature Review, User Study Preparation, and Next Technical Pipeline
**Duration:** 5–10 minutes
**Audience:** PhD supervisors

---

## Slide 1: PhD Progress Update (Title)

Today I want to give a short update on my PhD progress. I'll cover the current status of my literature review, show a couple of example studies from the review, discuss the possibility of developing the review into a publishable paper, outline my preparation for the phantom-based user study, the next technical direction for markerless tracking and registration, milestone status, and questions I'd like the team's input on.

---

## Slide 2: Research Direction

The central problem my PhD addresses is that soft tissue deforms during surgical planning, which breaks the spatial alignment between preoperative imaging data and the patient's actual anatomy. If a tumour's position shifts by even a few millimetres due to tissue deformation, the guidance information shown in a mixed reality display becomes unreliable.

My research direction is about maintaining that alignment in real time — sensing the tissue surface, tracking how it changes, registering the live data against the preoperative model, and updating the MR guidance accordingly. The current experimental work centres on ultrasound tool to tumour guidance using a silicone phantom (Maxs user study), using optical tracking and next using Orbbec RGB-D cameras, and markerless surface tracking.

---

## Slide 3: Literature Review Progress

The literature review is titled "Real-Time 3D Deformable Tracking of Soft Tissues for Mixed Reality Surgical Guidance: A Systematic Literature Review." It follows PRISMA 2020 guidelines and addresses three research questions: how biomechanical deformation can be inferred from non-invasive visual observations, how adaptive registration can maintain alignment between preoperative models and live intraoperative data, and to what extent MR-based deformation visualisation impacts surgeon performance.

The search covered four databases — PubMed, IEEE Xplore, ACM Digital Library, and Scopus — from 2015 to 2026 and identified 1,064 records. After deduplication, 899 records were screened, 184 full texts were assessed, and 55 studies were included and synthesised. The review covers sensing modalities, biomechanical modelling, registration strategies, validation approaches, and MR/AR integration across surgical domains including liver, laparoscopic, neurosurgery, and breast procedures.

---

## Slide 4: Key Findings from the Literature

The main finding is that the technology is technically promising but not yet clinically mature.

On **sensing**: stereo, endoscopic vision and RGB-D cameras dominate. Stereo is common in laparoscopic and minimally invasive settings, while color depth cameras are more common in externally accessible or phantom studies.

On **modelling**: the field uses Finite Element Methods (FEM), mass-spring, position-based dynamics, and shows an increasing trend in learning-based surrogates. Learned models can run in 3 to 23 milliseconds. About 100 to 500 times faster than Finite Element Methods (FEM) — with Root Mean Square Error (RMSE) of 0.07 to 2.78 mm, though many are validated only on synthetic or phantom data.

On **registration**: ICP variants, coherent point drift, and FEM-constrained registration are common. Most systems combine rigid initialisation with non-rigid refinement. With a reported latency between 159 to 337 milliseconds in the few studies that measure it.

On **validation**: phantom studies report Target Registration Error (TRE) of 0.73 to 4.55 mm, while limited set of ex vivo and in vivo studies report 0.8 to 5.3 mm. Another key observation is that metrics vary widely across studies, making cross-study comparison difficult.

The **clinical translation gap** I found it hard to find studies that reports effects on complication rates or patient outcomes. 

---

## Slide 5: AR-Based Tumor Localization for Robot-Assisted Breast Surgery

This is one the studies in the review. Zargarzadeh et al. developed an AR system integrated with the da Vinci Research Kit for robot-assisted breast surgery. They used a transparent gelatin phantom containing a 3D-printed tumour with bright colors then attached nine surface tracking markers on the surface, and applied a simple distance-based interpolation algorithm to predict tumour movement inside the phanthom from the detected surface deformation.

The authors claim they achieved an initial AR overlay accuracy of 6.37 ± 1.23 mm, and maintained sub-centimetre tracking with Root Mean Square Error (RMSE) of 4.39 mm when force was applied near the tumour, 4.83 mm at mid-range, and 4.18 mm far from the tumour. This is the first application of an AR-integrated dVRK system for breast surgery.

The key limitation is that they did not test large deformations to avoid rupturing the gelatin phantom. The system also relies on surface markers rather than markerless tracking, and cannot handle highly localised deformation between markers.

---

## Slide 6: Experimental Setup

This shows the physical experimental setup from the same Zargarzadeh study. The da Vinci endoscopic camera module captures the surgical scene from above. Separate ground truth cameras are positioned to independently verify the AR overlay accuracy. The gelatin breast phantom sits on the surgical table with the surface tracking markers visible on top.

This is relevant because it illustrates a typical phantom-based validation approach similar to what we're planning, and it highlights the gap — the setup uses marker-dependent tracking on a simple phantom without real tissue complexity.

---

## Slide 7: Physics-Based Deep Neural Networks for AR in Liver Surgery

This second example shows a very different approach. Brunet et al. trained a modified U-Net on finite element method simulations to predict full volumetric organ deformations from sparse, partial surface point clouds. The training data was generated using a hyperelastic Saint Venant-Kirchhoff material model with an immersed-boundary method.

The key result is speed: the network runs in 3 milliseconds — approximately 100 to 500 times faster than conventional FEM solvers — while achieving comparable accuracy. On synthetic data (200 validation samples from a 1,000-sample dataset), TRE was 1.96 ± 3.46 mm. On an ex vivo human liver dataset using RGB-D surface data with CT ground truth, TRE was 2.92 mm with a maximum error of 5.3 mm.

This demonstrates that learned models can effectively replace physics solvers for real-time deformable registration, which is one of the core technical directions in the field. The limitation is the assumption of homogeneous material properties with a fixed Poisson's ratio of 0.49, bypassing the need for patient-specific tissue characterisation.

---

## Slide 8: How the Review Supports My PhD

The review is not just background work — it directly informs my research direction by identifying specific gaps that my PhD can address.

The review found that only 7% of studies include formal user feedback, and no study uses validated cognitive-load instruments. My planned 25-participant user study with usability questionnaires and NASA-TLX addresses this directly.

Breast-region applications are underexplored, with only 2 of 55 studies. My ultrasound-to-tumour guidance work with a silicone phantom targets this gap in the context of breast-conserving surgery.

The review identifies a need for markerless or less marker-dependent tracking. My Orbbec RGB-D camera pipeline for surface sensing without rigid-body markers responds to this.

In vivo ground truth for deformable tissue is rare. My approach uses an embedded tumour phantom with multiple ground-truth strategies including CT, OptiTrack, ultrasound, and manufacturer CAD data.

Finally, very few studies report end-to-end acquisition-to-display latency. I plan to measure the full pipeline latency from Orbbec capture through to the MR display.

---

## Slide 9: Potential Literature Review Publication

I'd like supervisor feedback on whether the literature review can become a publishable paper. The draft is substantially complete — abstract, introduction, methods, results, discussion, and conclusion sections are all written. The results cover sensing modalities, biomechanical modelling, registration, validation, real-time performance, and MR/AR integration across 55 included studies.

Before submission, the work needs: refinement and strengthening of the synthesis, a final PRISMA flow diagram with complete full-text exclusion reasons, publication trends and geographic distribution sections, and a decision on framing — whether it should be positioned as a systematic review, scoping review, or technical review — along with identification of a target venue.

---

## Slide 10: User Study Preparation

The practical experimental work focuses on preparing the user study based on Max's previous ultrasound-to-tumour guidance work. I've taken over and revised the software, and I'm planning a study with approximately 25 participants.

The task flow is: participant performs an ultrasound guidance task on a silicone phantom, tracked by OptiTrack, with performance metrics collected. Evaluation will cover tumour localisation and guidance accuracy, task completion time, path deviation, usability, user confidence, and cognitive workload — possibly using NASA-TLX.

The longer-term publication target is IEEE VR 2027, depending on study design and results.

---

## Slide 11: Next Technical Pipeline — Markerless Tracking & Registration

The next technical stage is building an initial markerless tracking and registration pipeline. The plan is to use Orbbec cameras to capture the phantom surface as a point cloud or depth map, register the live surface against a known preoperative model, estimate the embedded tumour position, and visualise the guidance in the MR system.

The main technical challenge is ground truth. The embedded tumour inside the phantom is not externally visible, so establishing an independent reference for where the tumour actually is during deformation is difficult. The review confirmed this is a widespread problem — validation is concentrated in phantom and simulation settings precisely because ground truth is hard to obtain.

I've considered electromagnetic tracking as one option, but there are concerns about calibration complexity, interference from surrounding equipment, and the difficulty of integrating EM coordinate frames with the camera, OptiTrack, ultrasound, and MR coordinate systems.

Alternative approaches include CT or MRI scanning the phantom for tumour geometry, using OptiTrack-tracked probes, ultrasound localisation against known geometry, manufacturer CAD data, or fiducial markers built into the phantom. I'd like supervisor input on which approach is most feasible.

For context, the reviewed systems report TRE of 0.73 to 4.55 mm in phantom settings and end-to-end latency of 159 to 337 ms — these are the benchmarks to match or improve upon.

---

## Slide 12: Milestone Status

This is an overview of my confirmation milestone requirements. Health and safety is still pending. The full thesis proposal needs approval from the Confirmation Review Committee. For the substantial written work requirement, the literature review draft is underway and could serve this purpose. Ethics approval has been obtained and includes my name. The confirmation presentation, seminar attendance, and remaining milestones are all in progress or being planned.

The four additional milestones map directly to my planned work: the comprehensive literature review on real-time non-rigid registration is well underway with 55 studies synthesised; the dynamic tracking algorithm milestone corresponds to the Orbbec camera pipeline I'm building; and the pilot user study milestone aligns with the 25-participant study I'm preparing.

I'd like advice on what should be prioritised for the next milestone submission and what evidence I should prepare.

---

## Slide 13: Discussion & Questions

Before I build the next pipeline from scratch, I want to check what existing resources are available in the group. This includes codebases for MR guidance, tracking, OptiTrack, Orbbec, or registration; existing datasets and phantom scans; previous ethics documents and study protocols; related student projects; calibration procedures; and Max's prior results.

I'd also like to discuss the commercial landscape — what companies or products currently offer XR-based surgical planning for breast conservation? Understanding what's commercially available could help position my research contribution.

My main questions for the supervisors are:

1. Is the literature review suitable for publication, and if so, which venue and framing?
2. Is the 25-participant user study reasonable, and is IEEE VR 2027 a suitable target?
3. What is the best ground-truth strategy for the embedded tumour in the phantom?
4. Is EM tracking worth exploring, or are there better approaches available in the lab?
5. What existing group resources should I connect with before building from scratch?
6. When should we begin the human ethics application to avoid delays?
