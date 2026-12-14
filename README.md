# 駝峰調車場模擬 Hump Yard Sim

Freight hump (gravity classification) yard simulation: cars are released over a 4.8 m crest and roll down a piecewise longitudinal profile under gravity, specific rolling resistance (empties resist more per tonne), aerodynamic drag/headwind, and a primary retarder. Retarder modes: off, manual strength, and an energy-based automatic controller targeting a chosen coupling speed. Cars are routed to three classification tracks and couple onto the standing cut; coupling speed is classified safe / hard / damaging, and stalls are detected.

Single self-contained `index.html`, zero external dependencies, zh-Hant UI, mobile-first. Core logic exposed as `window.__app` (`simulateRoll`, `accelAt`, `theoreticalSpeed`, `autoRetarderDecel`, …).

Disclaimer: non-profit educational teaching model; profile, resistance and safe coupling speed are approximations, not operating rules for any real yard.
