---
title: "BL2VR-Enhanced: two-handed gunstock mod"
excerpt: "A dependency-free DLL proxy that adds two-handed aiming to Borderlands 2 VR. C++, 2026."
collection: portfolio
---

[View on GitHub](https://github.com/RimachOfficial/BL2VR-Enhanced)

* Engineered a dependency-free DLL proxy for Borderlands 2 VR that adds two-handed aiming and rotation smoothing without modifying any game files (AI-assisted, see repo).
* Diagnosed the runtime through module, registry and string inspection after an initial OpenVR implementation turned out never to be called.
* Rebuilt a 128-export vendor DLL as hand-written MASM x64 stubs and verified export parity.
* Reduced post-move settle time from 1.28 s to 0.08 s using a One Euro filter on hand poses.
