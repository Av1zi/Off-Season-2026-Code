# Battery current management – validation required

Draft changes; do not deploy directly to competition. Current limits and ramps are initial test values, not validated settings.

- Check real motor configurations in Phoenix Tuner, including shooter follower and steer controllers. The deployed effective shooter ratio (1.0) is intentionally preserved. Verify the physical ratio and retune the shot table before changing it to 27.0 / 20.0.
- Hood uses a bounded 0.3 s seating pulse followed by zero output; verify that the hood reaches and remains at the intended angle. Position control remains deferred until calibrated.
- Intake agitation reduced from -10 to -5 V; verify ball flow. Position-based termination is deferred until encoder direction and endpoints are verified. Add jam detection and zero-output pauses after verifying YAMS command end behavior.
- Shooter now uses zero duty cycle at idle, and a 0.25 s closed-loop ramp. Test spin-up and recovery; verify follower settings and coast behavior.
- Drive supply limit remains 50 A, joystick translation acceleration is 7 m/s² and rotation acceleration is 12 rad/s²; autonomous path constraints are unchanged. Test direction changes, aiming, command transitions and emergency stop.
- Log battery voltage, brownouts, per-module supply current and mechanism currents. Compare identical driving/shooting tests with a known healthy battery. Use PDH/DS logs for total current and channel mapping; check battery internal resistance, connectors and wiring.
- Run ./gradlew build with WPILib dependencies; then test on blocks and carpet before merging. No hardware tests or build performed in this review.
