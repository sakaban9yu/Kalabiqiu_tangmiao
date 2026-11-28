# Tangmiao Windows implementation — v6

## Changes in v6
- Idle, petting, angry, and dizzy states always render the separated rebound arms over the arm-free seated body.
- Typing arm art is split into independent left/right PNG overlays for down, up, and rebound poses. Each side uses its own `leftPawTyping` / `rightPawTyping` state and `douniLeftRaise` / `douniRightRaise` spring; one paw can press while the other remains at rebound.
- Added `bodyPickedUp`, sourced from the user's latest seated lifted-pose image. It is drawn in front of the keyboard while scruff dragging is active.
- The supplied tail remains rendered behind the character in normal and picked-up states.
- PNGs were losslessly alpha-preserved and color-quantized to keep the skin below the 2 MiB file limit.

## Verification
- `tests/skin-format/parse_test.cpp` compiled and passed.
- The parser successfully loaded `skins/tangmiao.kurocat` with 12 custom sprites.
- Windows/MSVC GUI runtime compilation and visual interaction testing still require the user's Windows machine.


## v7 visual corrections
- Draw the lifted seated plush before the keyboard so the keyboard remains in front.
- Removed the two stationary head-top sparkle overlays; only the three orbiting dizzy stars remain.
- Shifted Tangmiao's rendered keyboard left by 15 screen units to center it under the plush body.
- Keyboard translation is render-only; physical input hit-test coordinates remain unchanged.


## v10 focused correction (based on v7)
- Reverted the project and skin artwork to v7 as the baseline.
- Kept v7 tail image thickness and scale; only the lifted state gets a tucked, lower rear-hip anchor to close the body-tail gap. All other states retain v7 tail placement.
- Reduced the strong white glossy streaks only on the lifted-pose arms. No other expression artwork was changed.
- Skin display name is `糖喵`.
