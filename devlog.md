---
layout: default
title: Devlog
---
# Devlog

Times are US Central, taken from the commit that holds the work.

## January 1, 2027

**7:05 AM** The project was set up: an empty Godot 4.7 project, the repositories, this page and the build scripts. Nothing of the game itself existed yet.

**7:37 AM** The design document was started.

**8:04 AM** The first technical test ran: a throwaway scene that measures how much the engine can draw at once.

**9:37 AM** That test became the first playable piece of the game, with a player character to control.

**9:51 AM** The game made its first sounds, and it has one weapon that is far too big.

**10:09 AM** The first colors and shapes were thrown out and redrawn to a proper art direction.

**10:35 AM** The shapes were redrawn once more, much bigger.

**10:42 AM** The game got changing light and weather, and a recorder that notes which part of the code was running whenever it stutters or crashes.

**10:53 AM** The game ran in a web browser for the first time, with touch controls, and the weather got its sounds.

**11:12 AM** The game got its own clock: a run now has a beginning, a middle and an end, and there is a reason to leave safety.

**12:29 PM** The weapons were redrawn to fit their world, the browser version got faster, and no two nights look the same any more.

**12:34 PM** The game got a title screen, menus, settings and a proper interface.

**12:58 PM** The biggest redraw yet: the place our people live was rebuilt from the ground up, by three AI artists working at the same time. Two small corners of it:

![Wooden gears taller than houses](assets/2027-01-01-gears.webp)

![Somebody still has to grow the cabbages](assets/2027-01-01-garden.webp)

**1:19 PM** The middle of the city was torn out and replaced with something that moves. It is by far the heaviest thing in the game, and the player has to plan around its weight. Every tooth on it is as tall as a person:

![One of the gears that turn it](assets/2027-01-01-drive.webp)

**2:05 PM** Moving around did not feel good enough, so the player got a mount, and half of the detail we had drawn into the ground was thrown out again so that you can see where you are going:

![Good boy](assets/2027-01-01-wolf.webp)

**2:42 PM** Too much of a night went into running around and repairing things. Now the crews look after their own weapons, and the player gets to do the shooting:

![Every shot is counted](assets/2027-01-01-by-hand.webp)

**3:00 PM** You could ride through a hundred thousand dead and they politely made room. Not any more: now they drag you down, and you have to fight your way through.

![Landing](assets/2027-01-01-leap.webp)

**3:42 PM** The big weapons on the city's edge can now be improved, and the player can raise three squads and send them out at night: warriors, archers and berserkers.

**4:14 PM** The dead are no longer alone. Four special enemies now walk among the crowd, and each one punishes a different habit. The game tells you at dusk what is coming.

**4:24 PM** What the scavengers bring home now matters the next morning, and some enemies are big enough to have names.

**4:36 PM** The biggest weapon got heavier. It took new dust, flying rock, slow motion and a camera that follows the shot.

**5:11 PM** The weapons became machines. Strings are hauled back, wheels turn, ribs bend, and everything lets go at once.

**5:32 PM** Everything grew. The city now stands on a cliff, the field around it is four times as large, and there are 250,000 dead on it instead of 100,000. They no longer stop at the wall: they climb over each other until they reach the top.

**5:47 PM** The heavy sounds were made again with Google's Lyria. We asked it for a few single blows with silence between them, and cut the game's sounds out of those. When something huge goes off, the small sounds step back for a moment.

**6:06 PM** War horns, made the same way. One of them you will not want to hear.

**6:42 PM** A quarter of a million dead were too much for the computer: 41 to 57 frames a second. One AI rewrote how the crowd moves while another checked its work, three rounds of it. The same views now run at 111 to 144, with every one of the dead still there.

**6:50 PM** The people on the wall got an answer to the climbing. It is heavy, it is hot, and it has to be earned.

**7:08 PM** The nights have music now, also made with Lyria: one low note, a few soft drums and a lot of cold. And because the dead climb, every night had to be balanced again. The test player now survives them, sometimes only just.

**7:28 PM** Browsers have one core for the whole horde, so there the dead far from the city now take longer strides and look around less often. The first try left a visible ring in the crowd. The second does not.

**8:54 PM** The sound was not good enough, so nearly all of it was made again. Explosions have layers now, machines creak and grind, and the dead have throats. The biggest change is silence: the whole battle sinks away just before the largest hit. An AI that can hear listened to every round and was not polite about the first one. The soft night music from earlier is gone. Drums and horns took its place.

**9:36 PM** It turned out the browser version had been silent for nine hours, and every test had missed it. Fixed, and the test now listens at the speakers.

**10:02 PM** The water was remade from nothing and is now the best looking thing in the game. It also does a great deal more than look good. The ground is no longer the same from one night to the next, and the biggest weapon can change it for good.
