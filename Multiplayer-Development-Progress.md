# Multiplayer Development Progress

Here's where things stand with [MHnet](https://github.com/Kolyn090/MHFU-Reunited/wiki/MHnet-Multiplayer). All of this work is still in private development.

A checkmark means the feature worked in testing. It doesn't mean it has been tested in every quest, on every device or over every kind of connection. Completing a quest and returning to the hall without an error are two different things, so I track both.

- ✅ Tested successfully
- 🟡 Partially tested or more testing needed
- 🔧 Implemented
- ⏳ Pending
- 🔒 Not released

## Connecting and using the Gathering Hall

| Feature | Status | Notes |
|---|---|---|
| PRO Ad Hoc server connectivity | ✅ Tested | Connected successfully in development. |
| Public relay server connectivity | ✅ Tested | Connected successfully over the internet. More network configurations still need testing. |
| Cross-platform gathering hall entry | ✅ Tested | Native iOS and PPSSPP hunters can enter the same hall. |
| Hunter discovery and visibility | ✅ Tested | Hunters can find and see each other. |
| Gathering hall synchronization | ✅ Tested | Hunter movement and state observed in the hall. |
| Gathering hall notifications | ✅ Tested | Hall notifications worked during testing. |
| Quest advertisement and discovery | ✅ Tested | Hunters can see posted quests. |
| Quest details synchronization | ✅ Tested | Quest details appeared correctly. |
| Cross-platform quest acceptance | ✅ Tested | Hunters can join quests posted by the other platform. |
| Hunter quest-state synchronization | ✅ Tested | Hunters' quest states were synchronized during play. |

## Quests and cooperative play

| Feature | Status | Notes |
|---|---|---|
| In-quest multiplayer synchronization | ✅ Tested | Hunters have played together in quests; not every monster or combat interaction has been checked. |
| iOS-hosted quests | ✅ Tested | Quests hosted by native iOS hunters worked. More setups still need testing. |
| PPSSPP-hosted quests | ✅ Tested | Quests hosted by PPSSPP hunters worked. |
| Cross-platform quest completion | ✅ Tested | Quest rewards and saved progression were confirmed in tested runs. |
| Quest failure and abandonment | ✅ Tested | Both worked in testing. Connection loss is tracked separately below. |
| Supply box synchronization | ✅ Tested | Tested with hosts on both platforms. |
| Ballista ownership synchronization | ✅ Tested | Mounting, firing, dismounting and transferring control worked with hosts on both platforms. |
| Treasure hunt flag synchronization | ⏳ Pending | Flag-related treasure points may not be credited correctly. |
| Dragonator behavior | ⏳ Pending | Ballista testing did not cover the Dragonator. |
| Event quests | 🟡 Partial | Hunters with the same event quest were able to join it together. Transferring an event quest between platforms is not supported. |
| Online training | ⏳ Pending | Still to be investigated. |

## Exchange and progression

| Feature | Status | Notes |
|---|---|---|
| Item exchange | ✅ Tested | Both directions, including some in-quest exchanges. |
| Guild Card exchange | ✅ Tested | Both directions. |
| Automatic Guild Card updates | ✅ Tested | Updates worked in testing; not every field or kind of update has been checked. |
| Friendship and Unity progression | ✅ Tested | Expected increases observed on iOS and PPSSPP. |
| Felyne exchange | 🟡 Partial | PPSSPP-to-iOS exchange worked and survived saving and reloading. The reverse direction still needs testing; the original giver keeps its Felyne, so the attempted return could not be tested. |
| PSP save data integrity | ✅ Tested | The collected saves passed structural checks. |
| iOS save data integrity | ✅ Tested | The collected saves passed structural checks. |
| Native iOS save migration | ✅ Tested | Copying a compatible English iOS save through Files worked in a private build. |
| Dedicated MHnet application identity | 🔧 Implemented | Allows separate installation alongside the original game if the signing tool preserves the identity. |
| Save preservation across MHnet updates | ⏳ Pending | Needs further update and save checks. |

See [Save Data](https://github.com/Kolyn090/MHFU-Reunited/wiki/Save-Data) for migration instructions and backup advice.

## Players, connectivity and communication

| Feature | Status | Notes |
|---|---|---|
| Three-player multiplayer | ✅ Tested | An iPad and two PPSSPP hunters played and completed quests together. Other host and hall-return arrangements still need testing. |
| Four-player multiplayer | ✅ Tested | Quest completion and hall return worked. Not all hunters' saves or hosting details were checked. |
| Native iOS-to-iOS multiplayer | 🟡 Partial | Quests, rewards and Guild Card exchange worked. Communication errors followed a connection interruption on return to the hall; the cause of the interruption is still unknown. |
| Mixed iOS and PPSSPP multiplayer | ✅ Tested | A mixed three-player session worked from finding each other through quest completion, rewards and hall return. |
| Multiplayer disconnection and recovery | 🟡 Partial | An iOS guest rejoined after losing connection. A separate PPSSPP connection-loss test was inconclusive. |
| Internet multiplayer compatibility | ✅ Tested | Play through public relays worked; more networks and reliability tests are needed before release. |
| Long-duration multiplayer stability | 🟡 More testing needed | I've had successful extended multiplayer sessions, but more structured long-duration testing is still needed to understand how reliable longer hunts are across different setups. |
| Cross-platform chat functionality | ✅ Tested | Basic iOS–PPSSPP messaging, first-use consent and selected settings-reset behavior worked. |

## Verification and release preparation

| Feature | Status | Notes |
|---|---|---|
| Original-game behavior recording | 🔧 Implemented | Used to compare how the original games behave in multiplayer. |
| Extended diagnostics | 🟡 Partial | Additional tools for investigating problems have been built and used; some checks remain. |
| Cross-platform data translation fidelity | ✅ Tested | Checked the game information captured in testing, not every possible kind of data. |
| Integrated multiplayer release readiness | ⏳ Pending | More safety, device, gameplay and connection checks are needed. |
| Public multiplayer release | 🔒 Not released | No announced release date. |

Many thanks to the PPSSPP developers and the other community projects listed in [Credits and Acknowledgements](https://github.com/Kolyn090/MHFU-Reunited/wiki/Credits-and-Acknowledgements). The results above are from my own MHnet development and testing.
