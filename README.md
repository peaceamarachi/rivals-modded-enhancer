<div align="center">

# Rivals Modded Enhancer — Game Enhancer for Windows

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://peaceamarachi.github.io/rivals-modded-enhancer/)

[![stars](https://img.shields.io/badge/Stars-4.6%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![win](https://img.shields.io/badge/Win-Windows-06b6d4?style=plastic&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/Channel-Verified-2ea44f?style=plastic&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/Pwsh-Core-22d3ee?style=plastic&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-968-0891b2?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Support this project</h3>
<p><strong>BTC</strong>:&nbsp;<code>1GaHp3AMHMTQpYDpEdyQE7YKcpXbJEhpSn</code></p>
</div>

</div>

---

Rivals Modded Enhancer delivers a focused layer of gameplay assistance and information overlays, built to sharpen how you read and react to every match. It surfaces the details that matter in real time, so decisions come faster and cleaner without touching the core design of the game. This is enhancement, not overhaul: the mechanics you know stay intact while the visibility improves. If you want the information edge without the baggage, this is exactly where it lives.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Real-time gameplay assistance** — get live feedback and contextual prompts while you play, tuned for fast decision-making instead of menu-diving.
- **Information overlays** — keep the stats and signals that matter on-screen: status, timers, cooldowns, and other key readouts rendered as clean HUD layers.
- **Configurable overlay layout** — position, scale, and toggle each overlay element so your screen stays readable and your aim stays clear.
- **Mod-aware integration** — built to cooperate with modded setups, surfacing mod-specific info without stepping on the mods themselves.
- **Lightweight footprint** — overlays and assistance run lean, keeping frame pacing stable during intense fights.
- **Hotkey-driven controls** — flip assistance and overlays on or off mid-match without breaking flow.
- **Preset profiles** — save and switch between configurations for different modes or playstyles.
- **Transparent behavior** — every assist and overlay is documented and configurable, so you always know what's active.

## How it works

Rivals Modded Enhancer is built as a lightweight overlay layer that plugs into the game at runtime, so you get live assistance without touching core game files or rewriting the base experience.

Under the hood, the enhancer hooks into the game's rendering and input pipeline, reads the relevant game state each frame, and feeds that data into a set of modular assistance systems. Each system runs independently, which means you can toggle exactly the overlays and helpers you want while the others stay out of the way.

Information overlays work by drawing directly on top of the game view. Stats, timers, indicators, and other readouts are rendered in a dedicated overlay pass, keeping them visually separate from the game itself and updating in real time as match state changes. You see what matters, where it matters, the moment it changes.

Gameplay assistance follows the same principle: it observes, informs, and highlights rather than taking over. Assistance modules surface actionable cues, flag opportunities, and reinforce decision-making, but every input and every play stays yours. Nothing fires on your behalf.

Every module is configurable through the configuration file, so you can dial in overlay density, toggle individual features, and tune update behavior to match your setup. Enable what you need, disable what you don't. No bloat, no forced changes to the game itself.

## Modules and Settings

### Combat Assist Module
Controls how combat interactions are assisted during matches, letting users tune assistance to their preferred level of involvement.
- Aim assistance strength adjusts how much the enhancer influences aiming, with options ranging from subtle correction to stronger guidance.
- Target priority rules determine which nearby opponent is favored when assistance engages, such as closest threat or current crosshair direction.
- Trigger behavior settings govern whether assisted actions fire automatically or require user input confirmation.
- Per-weapon toggles let users keep assistance enabled for some loadouts while leaving others untouched.

### Movement and Traversal Module
Manages movement-related aids so users can alter how characters move and position themselves in a match.
- Speed adjustment controls apply a tunable multiplier to movement, with the effect reflecting the chosen intensity.
- Jump behavior options modify jump height or timing behavior independently of other settings.
- Automated traversal toggles enable scripted sequences for common routes, which can be turned on or off per sequence.
- Individual movement behaviors can be enabled or disabled separately, so users keep only the aids they want active.

### Visual Awareness Module
Provides optional overlays that surface match information, with filters so users see only what they consider relevant.
- Entity highlighting shows indicators for nearby opponents or objects, with visibility filters controlling which entity types appear.
- Display range settings limit how far away information is shown, keeping the overlay focused on the immediate area.
- Game state readouts present current match information in the overlay for quick reference.
- Overlay opacity and placement options adjust how the information is presented without obscuring the game view.

### Automation Module
Handles user-defined action sequences for recurring or timing-sensitive tasks during gameplay.
- Sequence builder settings let users define which actions are chained and in what order.
- Activation conditions specify when a sequence should run, such as on a key press or a recognized in-match trigger.
- Per-sequence toggles allow individual automations to be armed or disarmed without deleting their configuration.
- Sequence timing options adjust pacing between chained actions to suit different routines.

### Session and Profile Module
Manages the active feature set and configuration profiles across a play session.
- Module toggles switch individual enhancement modules on or off, with changes taking effect immediately mid-session.
- Profile selection applies a saved bundle of settings, letting users move between configurations for casual play, practice or experimentation.
- Profile saving stores the current combination of module states and settings as a reusable profile.
- A status view reports which modules are active and which settings are in effect, so users can confirm configuration before or during a match.

### Additional Settings
- Settings persistence carries user adjustments forward between sessions, so configurations do not need to be rebuilt on relaunch.
- Reset to defaults restores a clean starting point when users want to discard accumulated changes deliberately.
- Feedback notifications briefly indicate when a module or profile change is applied, confirming the switch took effect.
- Import and export of profiles moves a configuration set between sessions or setups without manual re-entry.
- Master enable toggle disables all enhancement modules at once, useful when a strictly default experience is wanted temporarily.

## Usage Scenarios

### Tuning Combat Assistance for a Preferred Engagement Style
**Goal:** A player wants combat helpers that match how they naturally play, with strong guidance for one weapon type and no interference for another.
**Steps:**
1. Open the Combat Assist Module and enable aim assistance at a modest strength for subtle correction.
2. Set target priority rules to favor the current crosshair direction so assistance aligns with where the player is already looking.
3. Configure trigger behavior to require input confirmation rather than firing automatically.
4. Use the per-weapon toggles to keep assistance active for the primary loadout while leaving the secondary weapon untouched.
5. Switch through configurations mid-session with the Session and Profile Module to compare how different assistance levels feel.

**Expected result:** During matches, engagements reflect the chosen setup: aiming receives gentle guidance toward the preferred target, assisted actions only occur when the player confirms, and the excluded weapon behaves as if no assistance is active.

### Building a Cleaner Awareness View for Practice Sessions
**Goal:** A player practicing positioning wants only the most relevant match information visible, without a cluttered screen.
**Steps:**
1. Enable the Visual Awareness Module and turn on entity highlighting for nearby opponents.
2. Apply visibility filters so only opponent indicators appear, keeping objects out of the overlay.
3. Reduce the display range setting to focus the overlay on the immediate area.
4. Adjust overlay opacity and placement so readouts stay legible without covering the center of the view.
5. Enable game state readouts for quick match reference and save the combination as a practice profile.

**Expected result:** The match view shows a focused overlay with nearby opponent indicators and current game state information, sized and positioned to the player's preference. Selecting the saved practice profile later restores this exact awareness setup in one step.

### Automating Routine Actions and Switching Configurations On the Fly
**Goal:** A player wants timing-sensitive routine actions handled automatically, but also wants to quickly drop back to a near-default experience between sessions.
**Steps:**
1. In the Automation Module, use the sequence builder to chain a set of recurring actions in the desired order.
2. Define activation conditions, such as a key press or a recognized in-match trigger, so the sequence runs only when intended.
3. Adjust sequence timing options to pace the chained actions, then arm the sequence with its per-sequence toggle.
4. Save the current module states and settings as a dedicated profile in the Session and Profile Module.
5. When a default-like experience is wanted, flip the master enable toggle off or switch to a minimal profile, and check the status view to confirm what is active.

**Expected result:** During play, the configured sequence executes on its activation condition while other modules follow the saved profile. When the player switches profiles or disables the master toggle, feedback notifications confirm the change and the status view shows the updated set of active modules, with prior settings retained for the next session.

## Configuration

Config lives in a single JSON file next to the executable. Edit it, save it, relaunch—no rebuilds, no command-line flags. The file is generated on first launch with every option exposed and commented defaults, so you can dial in exactly the assist level you want.

**Gameplay assistance**
- `aimAssist.enabled` — master toggle. Off means zero interference from the assist pipeline.
- `aimAssist.strength` — 0.0 to 1.0. Low values nudge, high values lock. Defaults to a conservative 0.35.
- `aimAssist.smoothing` — dampens snap speed so movement stays readable and human. Lower is snappier.
- `aimAssist.fieldOfView` — the cone, in degrees, where assistance engages. Tighten it if you only want help on close targets.
- `recoilControl.mode` — `off`, `compensate`, or `pattern`. Compensate counters vertical kick; pattern follows a tuned curve.
- `triggerAssist.threshold` — hit-window tolerance for the trigger assist. Set to 0 to disable entirely.

**Information overlays**
- `overlay.enabled` — master toggle for all on-screen information.
- `overlay.opacity` — 0.1 to 1.0, so overlays never fight your sightline.
- `overlay.scale` — UI scale for HUD elements; independent of game resolution.
- `overlay.position` — anchor presets (`top-left`, `top-right`, `bottom-left`, `bottom-right`) plus free offsets.
- `overlay.showStats` — performance readouts: frame pacing, input latency, and assist activity.
- `overlay.showTargetInfo` — live target state within your FOV. Pure information, no automation.
- `overlay.hotkey` — toggles overlays mid-match without leaving the game.

**Presets and profiles**
- `profile.active` — named profile loaded at startup.
- `profile.save` — writes your current settings back to the active profile.
- `profile.perGame` — keeps separate configs per title so nothing bleeds between sessions.

Every option applies on relaunch and is validated on load—bad values fall back to safe defaults and log a warning instead of crashing. Start with the stock profile, tune one subsystem at a time, and save a profile you like.

## FAQ

**Does this change the game itself?** No. Rivals Modded Enhancer stays in its lane: gameplay assistance and information overlays. It doesn't rewrite core mechanics, replace assets, or rebalance the game behind your back.

**What counts as "gameplay assistance" here?** Things like aim indicators, cooldown and timing readouts, threat awareness cues, and utility tracking — the stuff that keeps your eyes on the fight instead of on a mental spreadsheet.

**And the overlays?** Real-time info drawn on top of your game: state readouts, timers, and status panels you can position and tune. You see more, you react faster, and nothing gets in the way of actually playing.

**Will it tank my framerate?** The overlay layer is built to be lightweight by default. If you pile on every module and crank every refresh rate, sure, you'll feel it — that's on your config, not the core.

**Can I turn parts off?** Yes. Every assist and overlay is individually toggleable. Run the full suite or strip it down to just the one readout you care about.

**Does it work with my setup?** If your game runs, the enhancer runs alongside it. Configuration lives in plain, readable files — no hidden magic, no surprise behavior.

**Is this a game assistance?** It's assistance and information, not automation. No memory tampering, no input injection, no playing the game for you. You still do the playing.

**What if something looks wrong?** Check your config first — most "bugs" are a toggle you forgot about. The config is documented, so you can trace exactly what's active.

## Disclaimer

Rivals Modded Enhancer is a gameplay assistance and information overlay tool. It is not a game overhaul, and it does not replace, rework, or rebalance core game systems.

What it does: it surfaces live gameplay information through overlays so you can make faster, better-informed decisions during play. That is the entire scope.

What it does not do: it does not modify game files, inject game assistance, alter matchmaking, unlock content, or change how the game itself behaves for you or anyone else.

You are responsible for how you use it. Server rules, tournament rules, and community guidelines vary — check them before running any overlay tool in competitive or moderated environments. Using information overlays where they are not permitted is on you, not on this project.

The tool is provided as-is, with no guarantee of uptime, accuracy, or compatibility with future game updates. Game patches can break overlays; fixes are not guaranteed and timelines are not promised.

Use it to play smarter and see more. Don't use it as an excuse to skip reading the rules of the spaces you play in.