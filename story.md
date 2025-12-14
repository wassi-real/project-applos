## START
The year is 2099. The world didn't just end; it got evicted.

The sky above **Sector 4** looks like a bruised lung—swollen, purple, and leaking acid rain. You are **Roy**. You are fifteen years old, you smell like engine oil and dried blood, and you are currently shivering in a sewage outflow pipe.

Fifty years ago, The Regime sold humanity to the Demon King, **Zona**. They didn't even fight. They just signed the paper. Now, demons wear human skin suits and call themselves "Senators." We call them *Meat-Puppets*.

Your stomach screams. You haven't eaten in three days. Above your head, heavy boots crunch on the metal grate.

"Sniff it out," a voice growls above. It sounds like wet gravel grinding in a blender. A Husker. A low-level demon grunt. "Boss says he smells fresh marrow."

You clutch your stomach. You have a choice. Die like a rat, or fight like a feral dog.

- [Stay quiet and pray to a dead god](SEWER_HIDE) <san:-10>
- [Crawl deeper into the chemical sludge](SEWER_DEEP) <hp:-10>
- [Kick the grate and scream (SUICIDE)](DEATH_EARLY)

## DEATH_EARLY
You kick the grate open. You scream a war cry that sounds more like a puberty voice crack.

The Husker looks down. He's seven feet of necro-muscle and rusted steel plating. He doesn't even use his weapon. He just steps on your head.

Your skull collapses like a wet cardboard box.

**GAME OVER.**

- [REBOOT SYSTEM](START) <reset:true>

## SEWER_HIDE
You hold your breath until your lungs burn. The stench of raw sewage and demon-sulfur is eye-watering.

"Nothing here," the Husker grunts. "Just more waste."

They walk away. You exhale, trembling. You survive. Survival is the only victory that matters in 2099.

Your comms unit—a jagged piece of tech wired directly into your mastoid bone—crackles to life.

"**Roy?** You alive, you little gonk? or are you just roadkill?"

It's **Vex**. Leader of The Applos. She sounds pissed. She always sounds pissed.

- [Answer Vex](ANSWER_VEX)

## SEWER_DEEP
You drag yourself deeper into the pipe. The sludge rises to your chest. It burns. Chemical runoff from the flesh-factories up top.

You trip over something soft. A corpse. Half-eaten.

You suppress the urge to vomit. The corpse is wearing a Regime belt. On the belt is a **Rusty Shiv**. Nasty piece of metal. Covered in tetanus, but sharp enough to cut a throat.

- [Loot the Shiv and answer comms](ANSWER_VEX) <get:Shiv>

## ANSWER_VEX
You tap your ear. "I'm here, Vex. Smelling like shit, but I'm vertical."

"Good. Get your ass to the **Slaughterhouse District**. Intel says **Zona** is manifesting physically tonight."

You freeze. **Zona**. The Demon King.

He is scaled to **Something Higher**. The last time he manifested physically, he erased the entire country of Australia just by flexing his gravity aura. He doesn't fight; he rewrites geography.

"Did you hear me, meat-bag?" Vex barks. "Tank and Jinx are waiting. If you aren't here in ten mikes, I'm eating your rations."

- [Head to the Slaughterhouse District](MEET_TEAM)

## MEET_TEAM
You crawl out of the sewers into the ruins of Sector 4.

The Slaughterhouse District is a graveyard of skyscrapers. Skeletons of buildings pierce the smog like broken ribs.

You find The Applos hiding in a bombed-out cathedral.

**VEX**: Lean, covered in scars, holding a katana that glows with trapped souls.
**TANK**: A cyborg behemoth. 80% chrome. He's holding a Minigun ripped off a helicopter.
**JINX**: The tech-witch. Hovering over a holo-map, eyes glowing neon blue.

"Kid made it," Tank rumbles. His voice vibrates your teeth. "Catch."

He tosses you a **Plasma Repeater**.

- [Check the weapon](ASSAULT_BRIEF) <get:Plasma Rifle>

## ASSAULT_BRIEF
"Listen up," Vex says, pointing her sword at the map. "Zona is at the Spire. He's trying to crack the Tectonic Plate. If he succeeds, he opens a direct rift to the 9th Circle of Hell. Magma everywhere. Everyone dies."

Jinx swipes the map. "I've analyzed his energy signature. It's... it's off the charts. He has enough Hax to warp reality within a 500-mile radius. Gravity manipulation, soul ripping, matter erasure."

"So how do we kill him?" you ask.

Tank laughs. "We hit him really, really hard."

Vex shakes her head. "No. We flank. Tank draws aggro at the front gate. Jinx hacks the barrier. Roy and I climb the spine and plant the **God-Killer Charge**."

She hands you a heavy, humming black sphere. "Don't drop it. It's unstable anti-matter."

- [Take the Bomb](GATE_ASSAULT) <get:God-Killer Bomb>

## GATE_ASSAULT
The Spire looms ahead. A mile-high needle of obsidian.

"PARTY TIME!" Tank screams.

He kicks the front gate. The ten-ton steel doors fly off their hinges and crush two Regime Guards into red paste.

**BRRRRRRRRT!**

Tank's minigun spins up. Green tracers light up the night. He is fighting an entire battalion of Huskers. Limbs fly. Oil sprays. It's a meat grinder.

"MOVE!" Vex yells.

You sprint toward the side entrance. A **Shadow Stalker** drops from the ceiling—invisible, fast, razor claws.

- [Shoot it!](FIGHT_STALKER_SHOOT) {item:Plasma Rifle}
- [Stab it!](FIGHT_STALKER_STAB) {item:Shiv}
- [Freeze!](FIGHT_STALKER_DIE)

## FIGHT_STALKER_SHOOT
You raise the Plasma Rifle and squeeze. The recoil almost dislocates your shoulder.

*THWUMP-THWUMP-THWUMP.*

Blue bolts of superheated plasma chew through the Stalker's chest. It screeches—a sound like tearing metal—and dissolves into ash.

"Nice shooting, Tex," Vex yells. "Up the stairs!"

- [Climb the Spire](SPIRE_CLIMB)

## FIGHT_STALKER_STAB
You panic. You drive the shiv upward blindly.

Luck is on your side. The blade slides under the Stalker's chitin armor and pierces its brain stem. It collapses on top of you, bleeding black ichor all over your face.

"Gross," Vex mutters, kicking the corpse off you. "Let's go."

- [Climb the Spire](SPIRE_CLIMB) <san:-5>

## FIGHT_STALKER_DIE
You freeze. The Stalker decapitates you instantly.

**GAME OVER.**

- [REBOOT](START) <reset:true>

## SPIRE_CLIMB
You are 200 floors up. The air is thin. The sound of Tank's war downstairs is just a dull thudding now.

You reach the Throne Room antechamber.

Jinx is there, hacking the door. She looks pale.

"I'm reading spatial distortion," she whispers. "Roy... inside that room, physics doesn't work right. Zona is bending space-time just by existing."

The massive doors groan open.

Inside, the room isn't a room. It's a void. A swirling galaxy of darkness.

And in the center, floating above a throne made of human bones, is **ZONA**.

- [Enter the Sanctum](BOSS_INTRO)

## BOSS_INTRO
Zona stands twelve feet tall. His skin is vantablack armor. His eyes are burning red suns.

He looks at you. You feel gravity increase. Your knees buckle.

"**INSECTS,**" Zona speaks. His voice hits you like a physical slap. "YOU DARE BRING DUST INTO MY TEMPLE?"

He raises a hand. The ceiling rips open. You see the literal stratosphere. He just erased the roof with a thought.

"I AM THE END OF DAYS. I AM THE CONTINENT BREAKER."

He snaps his fingers.

- [Shoot him in the face!](BOSS_FIGHT_1)

## BOSS_FIGHT_1
You and Vex open fire. Plasma and Spirit-blades fly.

Zona doesn't dodge. The bullets hit an invisible barrier inches from his face and vanish. Matter Erasure.

"**BORING.**"

He points a finger at Jinx.

"**GRAVITY CRUSH.**"

*SPLAT.*

Jinx implodes. One second she is a tech-witch, the next she is a sphere of compressed meat the size of a baseball.

"JINX!" Vex screams. She charges.

Zona backhands her. She flies across the room at Mach 1, smashing through a marble pillar. She doesn't get up.

It's just you. You and the God-Killer Bomb.

- [Throw the bomb at him](BOSS_BAD_END)
- [Suicide Charge (Tackle him)](BOSS_TRUE_END)
- [Beg for mercy](BOSS_COWARD_END)

## BOSS_BAD_END
You throw the sphere.

Zona catches it. He looks at it like it's a toy.

"**CUTE.**"

He crushes it in his hand. He contains the explosion within a gravity bubble. A nuke goes off in his palm, and he just smirks.

"**MY TURN.**"

He punches the ground. The Tectonic Plate cracks. The continent splits in half. Lava consumes everything.

**GAME OVER: EXTINCTION EVENT.**

- [REBOOT](START) <reset:true>

## BOSS_COWARD_END
You drop the bomb. You fall to your knees. "Please... I submit."

Zona pauses. He floats down. He smiles, revealing rows of shark teeth.

"**SUBMISSION ACCEPTED.**"

He grabs your head. He doesn't kill you. He rips your soul out and eats it. He turns your body into a Husker. You spend the next eternity as a mindless slave, trapped in your own rotting flesh, watching him burn the world.

**GAME OVER: A FATE WORSE THAN DEATH.**

- [REBOOT](START) <reset:true>

## BOSS_TRUE_END
You don't throw it. You arm it. 3... 2...

You scream a curse word that would make a sailor blush. You sprint.

Zona looks surprised. "**WHAT ARE YOU—**"

You tackle his leg. You jam the anti-matter charge directly into a crack in his armor.

"**EAT SHIT, ZONA!**"

*CLICK.*

**BOOM.**

A white light brighter than a thousand suns swallows the room.

It vaporizes you instantly. No pain. Just light.

It tears through Zona's Hax shields. It rips his atoms apart. The explosion vaporizes the top half of the Spire.

***

**EPILOGUE**

The crater where Sector 4 stood is now a lake. The sky has cleared for the first time in 50 years. The sun is actually yellow.

People are climbing out of the bunkers. The demons are disconnected, confused, weak. Tank survived the ground war. He found Vex in the rubble—broken, but alive.

They built a statue in the new capital. It's ugly, made of scrap metal. But the plaque reads:

**ROY.**
**THE BOY WHO KILLED HELL.**

**VICTORY.**

- [PLAY AGAIN](START) <reset:true>

## DEATH
Your vital signs have flatlined.

The Regime wins. Zona laughs.

- [Restart](START) <reset:true>