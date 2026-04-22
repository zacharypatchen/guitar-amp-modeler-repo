# Guitar Amp Modeler

This MATLAB-based application provides a comprehensive environment for modeling and simulating guitar amplifier speaker behavior. It allows users to analyze the performance of drivers in both **Infinite Baffle** and **Closed Box** configurations using advanced electro-acoustic modeling.

---

## Modeling Overview: Lumped Element Analysis
The core of this application utilizes **Lumped Element Modeling (LEM)**. This approach represents the complex physical interactions of a loudspeaker as an electrical equivalent circuit. By treating mechanical and acoustic properties as discrete electrical components (inductors, capacitors, and resistors), the app can accurately predict frequency and impedance responses.

### What is modeled:
* **Electromechanical Parameters:** Voice coil inductance ($L_e$), DC resistance ($R_e$), and motor strength ($Bl$).
* **Mechanical Properties:** Moving mass ($M_{ms}$), compliance ($C_{ms}$), and mechanical resistance ($R_{ms}$).
* **Acoustic Transitions:** Piston-to-beamwidth transitions, cone break-up frequencies based on material speed of sound (Paper, Carbon Fiber, Aluminum, Beryllium), and 2 $\pi$ radiation loading.
* **Enclosure Effects:** For Closed Box models, the app accounts for internal volume ($V_b$), air compliance, and the effects of internal stuffing/damping materials.

---

## How to Install and Run
The project is provided as a **MATLAB Toolbox (.mltbx)** for easy integration.

### Installation
1.  Navigate to the `release/` folder in your local repository.
2.  Double-click `guitar_amp.mltbx` or drag it into the MATLAB Command Window.
3.  Follow the prompts to install the app into your MATLAB Apps gallery.

### Running from Command Line
Once installed, you can launch the GUI at any time by typing the following into the MATLAB Command Line:
```matlab
guitar_amp
