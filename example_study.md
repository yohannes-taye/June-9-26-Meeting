## AR-Based Tumor Localization for Robot-Assisted Breast Surgery

### Study Overview

* **Research aim:** To develop a non-invasive augmented reality (AR) system for robot-assisted breast surgery that visually superimposes and tracks tumor position during real-time tissue deformation.


* **Methodology:**
* Integrated a distance-based weighted vector sum interpolation algorithm with the da Vinci Research Kit (dVRK) and a Unity AR application.


* Tested the system using a transparent gelatin breast phantom containing a 3D-printed tumor and nine surface tracking markers.


* Conducted two-stage experiments to assess initial AR overlay accuracy and real-time movement prediction under applied physical forces.




* **Key results:**
* Demonstrated an initial AR overlay positioning accuracy with a distance error of 6.37 ± 1.23 mm between the actual and augmented tumors.


* Maintained sub-centimeter tracking accuracy during simulated tissue deformations.


* Recorded total Root-Mean-Squared Error (RMSE) values of 4.39 mm, 4.83 mm, and 4.18 mm when physical force was applied near, mid-range, and far from the tumor, respectively.




* **Main contribution:** This study represents the first application of an AR-integrated dVRK system for breast surgery, introducing a simple yet accurate interpolation algorithm to solve the challenge of tracking tumors in highly deformable tissue.


* **Limitation:** The study did not test large tissue deformations to prevent rupturing the experimental gelatin phantom.



---

### Visual Placeholder

**[Insert Figure 1: Framework of the proposed system — PDF page 2]**

* **Demonstrates:** This comprehensive flowchart outlines the complete system architecture, illustrating the data pipeline from the physical surgical scene (phantom and ECM camera) through Python-based marker tracking, into the distance-based interpolation algorithm, and finally rendered as an AR overlay on the dVRK console via the Unity application.



---

### Citation

Zargarzadeh et al. (2024)

---

**Suggested Slide Layout:**

* **Left Column:** Study Overview text (bulleted list).
* **Right Column:** Figure 1 (Framework diagram) with the brief Citation placed in the bottom right corner.