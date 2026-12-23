# Laser Frequency Stabilisation using a Transfer Interferometer (Winter Project — IISER Pune)

This repo compiles the code, notes, and analysis scripts from my Winter Project at IISER Pune under Prof. Umakant Rapol (27th November – 24th December, NIUS). The bigger goal of the project is to build a compact laser lock using an ECDL reference laser (RL, 513.2 nm) and a slave laser (SL) in a Mach-Zehnder Interferometer, subtracting the overall phase error of the RL from the SL to estimate SL frequency drift.

Worked through an altered Mach Zehnder Interferometer in a box, BS005 (700–1000 nm) vs. BS004 back-reflection and polarization shifts, thin-film Al coating calculations (with a ~3 nm oxidation assumption), dust diffraction and optical cleaning, faulty BS mounts, switching to a breadboard with iris beam walking, and resetting the `iBEAM SMART` laser after wavemeter checks showed THz-scale linewidth.

Recorded intensity waveforms of a single laser under a triangular piezo ramp in batches—starting with $V_{max}, V_{min}$ envelope logs (too coarse at ~0.1 s for fringe-period phase fits), then higher-resolution DSO captures (e.g., 500 ms/div), excluding edge-clipped segments rather than bridging across them.

<img width="989" height="669" alt="fringe_contrast_var_low" src="https://github.com/user-attachments/assets/f5a7572b-36db-4ae3-a972-b05c76425149" />

Fringe contrast over time in the lower-contrast regime shows how alignment, smaller fringes, and an unisolated open-air table let acoustic, thermal, and mechanical drift swing visibility around.

<img width="989" height="670" alt="fringe_contrast_var_high" src="https://github.com/user-attachments/assets/2d939625-a580-40c4-99d0-ac38b00094cf" />

Once alignment was cleaner and fringes were broader/near-circular, contrast stayed much higher over the window, matching expectations that larger fringes are less washed out by minor tremors.

Built the phase extraction pipeline with CH2 median smoothing, strict top/bottom turnaround detection, fringe period ($T_p$) scanning, least-squares quadrature sinusoidal fitting, flagging high-residual half-ramps, and gap-safe same-parity unwrapping exported to `phases.csv`.

<img width="1089" height="690" alt="turnarounds" src="https://github.com/user-attachments/assets/61295d31-e1ab-4919-b788-cf79d0aa7873" />

Assuming negligible frequency error over the window, the near-balanced MZI ($\Delta L < 10\text{ mm}$) acts more like a nanometer-scale path-length drift sensor than a frequency discriminator, with UP ramps staying roughly within $-0.1$ to $+0.6\text{ rad}$ (~50–60 nm at $\lambda/2\pi \approx 81.7\text{ nm/rad}$) and DOWN ramps showing flipped sign symmetry.

<img width="4015" height="2423" alt="phase_4panel_up_down" src="https://github.com/user-attachments/assets/55307ce0-185a-4985-bcd7-d1aa2c7d8678" />

Adjusting arm-length imbalance in an altered transfer setup, adding isolation/damping, and subtracting a reference laser channel motivates a discrete-time PID control loop to convert phase-error differences into actuator updates.
