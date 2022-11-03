# Game Rules
## Level description
Starting a game loads the player into the scene with six bullets with six names of people they need to find. You'll need to talk to the NPCs to determine who/where each person is, and your questions are based on the active bullet in your gun. There is a time benefit, which gives you a tier-based boost based on your timing as follows:
* Gold: 2x boost, requirement = < 10s per person
* Silver: 1.5x boost, requirement = < 20s per person
* Bronze: 1x, requirement = >20s per person

You get $10,000 for every successful kill, and a -$5000 fine for any missed-kill, plus a felony charge.

# Gameplay
## Movement
Movement will be Half-Life style physics based, first person with jumping, sprinting and crouching.
Custom Key binds will be available, but defaults will be WASD, Space, Left Shift and Left CTRL.
## Gun Controls
#### Firing/Aiming
* Mouse 1: Fire
* Mouse 2: Focus
* Mouse Movement 3: Aim
#### Selecting Bullets
* Using the scroll wheel will change the active bullet in your revolver This will be reflected on the HUD

## Dialogue
Press E to talk to an NPC - your question will be randomized and about the active person in your revolver. NPCs will *not* state that they are the person but will not mislead you in your search.

## NPC Generation and Behavior
NPC's will have three rigged base-models, with multiple areas for color variation, leading to sufficiently unique characters that can be differentiated.
#### NPC (Passive / Targets)
NPC's will be basic, using NavMeshAgents and randomly generated focal points to navigate their surroundings, interacting with each stop.
i.e., in a grocery store, NPC will walk to random isle, peruse an object, and move on. They don't really need to be good.
#### NPC (Police)
Police NPCs are spawned when an incorrect person is shot - they have no ranged attacks but do have a baton, which is a one hit kill.
You can shoot them, but your felony count will increase, so another cop will spawn at the door on kill.
#### NPC Communication
Passive NPC's (not Cops) can talk to you via composited sentences, Mad-libs style, mentioning either appearance or behavior. i.e. a player might say
"[PERSON] is tall and has green shoes" or "[PERSON] likes dairy products"
