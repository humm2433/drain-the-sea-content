# Game updates (over the air)
DRAIN THE SEA v0.8+ checks `game/version.json` on start/resume.
If `v` is higher than the installed bundle, it downloads `file`, checks `sha256`, and applies it on next start (or when the player taps RESTART & APPLY).
A bundle that fails to start within 25 s is rolled back automatically.
Native (Java) changes still need a new APK: raise `minNative` for those.
