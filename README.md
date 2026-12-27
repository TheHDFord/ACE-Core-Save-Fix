# ACE Core Save Fix
Unofficial fix for the Arma Reforger mod [ACE Core](https://reforger.armaplatform.com/workshop/60C4CE4888FF4621) (required). Not made by or affiliated with the ACE team. Not on the workshop yet.

ACE Core 1.4.4 was built for game version 1.7 and registers a save rule with the class `ScriptedStatePersistenceConfig`. The game has since renamed that class to `StatePersistenceConfig`. In 1.9 the rule is dropped, the log shows

    [PERSISTENCE] Failed to request persistent state.

and the game's whole save system stays off: saved sessions do not load and nothing is saved. Existing saves are not damaged.

This mod adds the same rule under the new name. Load it after ACE Core. It can go once ACE Core uses `StatePersistenceConfig` itself. Tested with the Overthrow campaign on game version 1.9.0.42.

## Licence
[Arma Public License (APL)](https://www.bohemia.net/community/licenses/arma-public-license)
