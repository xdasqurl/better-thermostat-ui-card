# Patched build artifact — aux-heat PREHEATING label fix

**This is not a source change.** It's a preservation copy of a hand-patched,
already-minified build (`better-thermostat-ui-card.js`) that was deployed
directly to a running Home Assistant instance's `www/community/` folder,
alongside the pre-patch backup the live system kept
(`better-thermostat-ui-card.js.bak_pre_auxheat_rename`). No corresponding
change exists anywhere in `src/` yet — these files are kept here only so the
patch isn't lost, not as something to merge.

## What it does

Corrects the card's "Preheating" label while Better Thermostat's optional
aux-heat feature is active — `hvac_action: preheating` is factually wrong
while the room is actually being heated by the auxiliary source rather than
about to be. The relevant upstream source is `src/shared/climate-colors.ts`,
which is where a real fix should be implemented and built properly from
source, then this directory deleted.

## Companion change

This label fix pairs with the Better Thermostat core feature itself —
see `KartoffelToby/better_thermostat`, PR branch
`xdasqurl/Better-Thermostat-AuxHeat@feature/aux-heat-on-develop-rebased-v2`.
