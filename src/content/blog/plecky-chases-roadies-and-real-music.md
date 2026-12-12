---
title: 'Plecky part 5: chases, roadies and real music'
date: '2026-11-29 12:00'
author: 'acidjunk'
category: ['Computerz', 'Music']
tags: ["Computerz","Music","plecky","gamedev","godot","rust"]
thumbnail: '/images/posts/plecky-chases-roadies-and-real-music/rex.png'
status: 'published'
---

*Part 5 of the Plecky series. Part 1: [a plectrum with rock hair](/plecky-a-plectrum-with-rock-hair/). Part 2: [MIDI, calibration, iPad and Windows](/plecky-midi-calibration-ipad-and-windows/). Part 3: [LAN party, stars and Android](/plecky-lan-party-stars-and-android/). Part 4: [Coco, worlds and a jetpack](/plecky-coco-worlds-and-a-jetpack/). Part 6: [a website and the App Store](/plecky-a-website-and-the-app-store/).*

Another busy week. Every world now ends with two boss levels, Plecky got a bazooka, there's a tool to turn a recording into game loops, and the first real songs are in the game. Plecky is at version 0.5.0 now.

**Update:** Plecky has its own site now: [plecky-rhythm-platformer.com](https://plecky-rhythm-platformer.com). With the trailer, and you can sign up there for the public test.

![The title screen, now with the menu song playing](/images/posts/plecky-chases-roadies-and-real-music/title.png)

## End level 1: the chase

The first end level of every world is a chase. A band member runs off with his instrument and you have to catch him. Fall behind the left edge of the screen and you lose one of your three lives.

![Chasing Ukki in Catch Me](/images/posts/plecky-chases-roadies-and-real-music/chase.png)

The runner's track is just the bot's own run of the level, recorded and played back. That was a nice shortcut.

The first version was too hard. Too many jumps, and the runner stopped and started, which felt weird. So now he's elastic: he slows down when you're far behind, speeds up when you get close, and gets tired near the end. Half the jumps are gone. And when you catch him you give him a **high five**, with confetti:

![Caught! High five](/images/posts/plecky-chases-roadies-and-real-music/highfive.png)

There are seven chases now, one per world. The Metal one is **Flying V**: a whole level with a jetpack that never runs dry, through tunnels and between spikes.

![Flying V: the whole level on the jetpack](/images/posts/plecky-chases-roadies-and-real-music/flyingv.png)

## End level 2: the roadie

The second end level is a boss fight: the **roadie**. The world's band member stands on a stage and throws his instrument at you, on the beat of course. Throws, volleys of notes, stomps that send a shockwave over the floor, and charges. With every new round of the fight another layer of the song comes in.

Plecky fights back Worms style. A **bazooka** fires on every beat by itself. Crates come down on parachutes with banana bombs and pink bombs. And there's a ninja rope to swing from the stage lights.

![Rex Riot, the Rock roadie](/images/posts/plecky-chases-roadies-and-real-music/rex.png)

![Grim Reaper, the Death Metal roadie](/images/posts/plecky-chases-roadies-and-real-music/grim.png)

After the first play test: way too hard, and the bosses didn't move at all. So now the roadie comes off his stage and walks around, round 1 has rest bars, there's a yellow flash just before he fires, and you have hearts instead of dying from one hit. On touch there are now two buttons: FIRE and SWAP.

## Real music!

At the end of part 4 I wrote "hopefully some real music". It happened.

The title screen now plays "Plecky, Hit the Line" and the avatar gallery plays "Avatar Workshop". The avatars dance on the beat of the song.

And the first real level song: **Hell Is Waking**, 188 BPM death metal. It replaces Grinder, the placeholder level from last week.

Full disclosure: these songs are made with [Suno](https://suno.com). That's a quick way to get proper songs into the game and test the whole pipeline, way better than my synth placeholders. But the plan is real bands.

To get a song into the game I needed a tool. So now there is **Plecky Loops**: a separate desktop app (Rust, Mac and Windows) that opens one long recording, puts a bar grid on it and cuts it into 4- or 8-bar loops and breaks. You can listen to every transition before you export, so you hear exactly the hard cut the game will make at a checkpoint. It exports the WAVs plus a `loops.toml` that the level generator reads.

![Plecky Loops with Hell Is Waking cut into 4-bar pieces](/images/posts/plecky-chases-roadies-and-real-music/loops.png)

Finding the first beat by eye was annoying, so it got a "Drag first beat" mode to find the one by ear, and a transport that works like a DAW. There's also `plecky-tempo`, a script that measures a song's tempo map and downbeat. Handy for songs that drift in tempo.

Also new in the music department:

- **Breaks**: pieces of a bar or two that don't loop, like a fill. The level gets a free fall or a slide exactly as long as the break, and at the next checkpoint the loops start again. **Free Fall** is the test level for it.
- **Checkpoints sound better.** I asked for a heavier effect, like in 140. That became a bit too much (shockwaves, confetti), so now it's in between: two rings and a short retro chime, Nintendo style.

## Avatar themes

The customizer got **themes**, again in that Worms / Team17 spirit: Cowboy, Astronaut, Firefighter, Pirate, Viking, Ninja, Wizard, Chef and more, fourteen in total. Hats got their own slot, with eleven new ones. Press THEME and you get a random Plecky in that theme.

![An astronaut Plecky in the customizer](/images/posts/plecky-chases-roadies-and-real-music/themes.png)

## Smaller stuff

- **Power-ups**: high jump, a shield, float and a magnet that pulls in the tickets. Every platform level has one now.
- **A tuning editor** for platform levels. Pause, go two seconds back, see the bar lines on the ground, and move a checkpoint so it lands exactly on the music. Needed now that real songs are coming in.

![The tuning editor in Slow Rock](/images/posts/plecky-chases-roadies-and-real-music/editor.png)

- **Controllers**: a game pad works everywhere now, also on the iPad and iPhone. The touch buttons hide when you use a pad. There's rumble, and the light bar on a PlayStation pad takes the level's colour.
- **A pause menu**, and the version and build number on the title screen, so you can see which build you're playing.
- **A Linux build** (with the Steam Deck in mind). In CI the Windows and Linux builds now play a level with the bot. A build that can't reach the gig fails.
- **A promo video in one command**: it records gameplay with the real audio and cuts a landscape and a portrait version with ffmpeg.
- Some research into where Plecky could run next: Steam first, consoles through a porting company later, and a first experimental web build.

## Where we are after five weeks

- 7 worlds, each with a chase and a roadie fight at the end
- the first real song in a level, and real music in the menus
- Plecky Loops to turn recordings into loops
- version 0.5.0, on macOS, Windows, Linux, iPad, iPhone and Android

## Calling all metal bands

So we're going to look for metal bands who want to work together on this. Every world in Plecky is a genre: rock, metal, blues rock, death metal, thrash, and more to come. Every level is built on the loops of one song, and the bosses at the end of each world are band members.

What we're looking for:

- bands that play rock, metal, death metal, thrash, stoner, grunge... the heavier the better
- songs, or separate stems (drums, bass, guitars), at a steady tempo
- maybe a few short extras for the effects: an explosion, a drum roll, a dubstep intro

What you get: your music in a game, your band in the credits, and who knows, maybe your drummer as the next roadie boss.

Interested, or do you know a band that would be? Sign up on [plecky-rhythm-platformer.com/bands](https://plecky-rhythm-platformer.com/bands/) or send me a message on [LinkedIn](https://www.linkedin.com/in/renedohmen/).

Next: more songs through Plecky Loops, so the placeholder synths can go one by one.
