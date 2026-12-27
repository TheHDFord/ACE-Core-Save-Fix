# ACE Core Save Fix
Unofficial fix for the Arma Reforger mod [ACE Core](https://reforger.armaplatform.com/workshop/60C4CE4888FF4621) (required). Not made by or affiliated with the ACE team. 
Workshop: https://reforger.armaplatform.com/workshop/6BD4A17C3E905D28

![Without the fix nothing saves or loads](docs/preview.jpg)

ACE Core 1.4.4 was built for game version 1.7 and registers a save rule with the class `ScriptedStatePersistenceConfig`. Game version 1.8 renamed that class to `StatePersistenceConfig`. The rule is dropped, the log shows

    [PERSISTENCE] Failed to request persistent state.

and the game's whole save system stays off: saved sessions do not load and nothing is saved. Existing saves are not damaged.

This mod adds the same rule under the new name. Tested on game version 1.9.0.42 with Conflict on Everon and an Overthrow campaign, with ACE Core alone and with all ACE mods.

**The ACE team has already fixed this** in their development version: [issue #513](https://github.com/acemod/ACE-Anvil/issues/513), [pull request #514](https://github.com/acemod/ACE-Anvil/pull/514). This mod is only for servers on the workshop release 1.4.4. Once ACE Core 1.5 is released it is no longer needed.

## Licence
[Arma Public License (APL)](https://www.bohemia.net/community/licenses/arma-public-license)
