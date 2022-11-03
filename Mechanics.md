# Player Controls
## Movement
Movement will be Half-Life style physics based, first person with jumping, sprinting and crouching.
Custom Key binds will be available, but defaults will be WASD, Space, Left Shift and Left CTRL.
## Gun Controls
### Firing/Aiming
* Mouse 1: Fire
* Mouse 2: Focus
* Mouse Movement 3: Aim
### Selecting Bullets
* Using the scroll wheel will change the active bullet in your revolver This will be reflected on the HUD

# AI
## NPC (Passive / Targets)
NPC's will be basic, using NavMeshAgents and randomly generated focal points to navigate their surroundings, interacting with each stop.
i.e., in a grocery store, NPC will walk to random isle, peruse an object, and move on. They don't really need to be good.
### Spawning/ Generation
NPC's will have three rigged base-models, with multiple areas for color variation, leading to sufficiently unique characters that can be differentiated.
## NPC (Police)
Police NPCs are spawned when an incorrect person is shot - they have no ranged attacks but do have a baton, which is a one hit kill.
You can shoot them, but your felony count will increase, so another cop will spawn at the door on kill.