# Simulation

Sim-to-real path for walking and stair climbing, from [STANDARDS.md](../../STANDARDS.md):

1. Train the policy in MuJoCo.
2. Export a lightweight ONNX policy.
3. Run that policy on the Raspberry Pi. See [`software/pi`](../pi/README.md).

Modeling references:

- [apirrone/Open_Duck_Mini](https://github.com/apirrone/Open_Duck_Mini) and [Open_Duck_Playground](https://github.com/apirrone/Open_Duck_Playground).
- [Rhoban/bam](https://github.com/Rhoban/bam) for servo modeling.
- [stanfordroboticsclub/StanfordQuadruped](https://github.com/stanfordroboticsclub/StanfordQuadruped) (Pupper) as a Pi 5 policy-runtime reference.

**TODO:** MuJoCo scenes, actuator models for these mechanisms, training configuration, the training host, and the checks that decide a policy is ready for a robot. No scenes, policies, or ONNX files are in this folder yet. This folder does not report training results.
