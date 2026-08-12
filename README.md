# Top-Down Shooter — Unity 6 / URP Prototype

A third-person, top-down shooter prototype built in **Unity 6.0 (6000.0.40f1)** with the
**Universal Render Pipeline**. The focus of this project is gameplay feel — mouse-driven
aiming, procedurally-adjusted upper-body aim via Animation Rigging, and a damped
Cinemachine follow camera tuned specifically for a constantly-rotating character.

> **Status: work in progress.** This is an active prototype, not a finished game.
> Locomotion, aiming, weapon switching and the camera system are implemented.
> Combat resolution (damage, enemies) is not — see [Roadmap](#roadmap) for an honest
> breakdown of what is and isn't done.

---

## Demo

![Gameplay](docs/demo.gif)

*Movement and character facing are fully decoupled — the character strafes in any
direction while the upper body and weapon stay locked to the mouse cursor.*

▶️ **[Full clip (20s, 1280p)](docs/demo.mp4)** — weapon switching across all five
weapons, walk/run transitions, and the damped camera follow.

---

## Tech stack

| Area | Choice |
|---|---|
| Engine | Unity 6.0 LTS (`6000.0.40f1`) |
| Render pipeline | URP 17.0.4 |
| Input | Input System 1.13 (`PlayerControls.inputactions`, generated C# wrapper) |
| Camera | Cinemachine 3.1.7 |
| Animation | Animation Rigging 1.3.1 — multi-aim constraints for head and weapon |
| Navigation | AI Navigation 2.0 (installed, not yet driving agents) |
| Scripting | C# 9, .NET Standard 2.1 |

---

## What's implemented

**Movement** — `CharacterController`-driven locomotion with separate walk/run speeds and
manual gravity integration. Movement is fully decoupled from character facing.

**Mouse aiming** — a screen-to-world ray is cast against an aim layer mask each frame.
The hit point drives both the character's facing direction and the position of an `Aim`
transform that the Animation Rigging constraints track, so the upper body and weapon
follow the cursor independently of the movement direction.

**Animation** — a 2D blend tree driven by movement projected onto the character's local
axes (`Vector3.Dot` against `transform.right` / `transform.forward`), so the correct
strafe animation plays regardless of which way the character is facing. Upper-body
weapon poses are layered through an `UpperBody` avatar mask.

**Weapon switching** — five weapon models (pistol, revolver, auto-rifle, shotgun, rifle)
parented to a weapon holder, toggled at runtime.

**Camera** — see below.

---

## Camera design note

The camera is a Cinemachine 3 rig: a `CinemachineCamera` with a `CinemachineFollow`
component, driving the main camera through a `CinemachineBrain`.

The non-obvious decision here is the **binding mode**. The player character rotates
continuously to face the mouse cursor — every frame, `transform.forward` is overwritten
by the aim direction. Under any of Cinemachine's `LockToTarget*` binding modes, the
camera inherits that rotation and spins with the character, which makes a top-down
shooter unplayable within seconds.

The rig therefore uses `BindingMode.WorldSpace`, which keeps the follow offset in world
space so the camera tracks the player's **position** while staying axis-aligned at a
fixed 65° pitch:

```
Main Camera ──[CinemachineBrain]──┐ driven by
                                  ▼
CM Follow Camera
├─ CinemachineCamera   Follow = Player, LookAt = none (fixed angle, no aim component)
└─ CinemachineFollow   FollowOffset  = (0, 4.198, -0.902)
                       BindingMode   = WorldSpace
                       PositionDamping = (0.5, 0.5, 0.5)
```

Damping is deliberately light. Heavier damping reads as smoother in isolation but adds
input latency between the character and the framing, which hurts in a game where the
cursor position relative to the character determines where you shoot.

---

## Project structure

```
Assets/
├─ Animations/
│  ├─ Animator Controllers/   Player_AC — locomotion blend tree + upper-body layer
│  ├─ AvatarMasks/            UpperBody.mask
│  └─ Player/                 Mixamo clips (idle, fire poses per weapon class)
├─ InputSystem/
│  ├─ PlayerControls.inputactions
│  └─ PlayerControls.cs       generated wrapper
├─ Models/                    character_main.fbx, weapon.fbx
├─ Prototype materials/       greybox material set
├─ Scenes/SampleScene.unity
├─ Scripts/
│  ├─ Player.cs               owns the PlayerControls lifecycle
│  ├─ PlayerMovement.cs       locomotion, aiming, animator parameters
│  ├─ PlayerWeaponController.cs
│  └─ WeaponVisualController.cs
├─ Settings/                  URP renderer + quality assets
└─ Textures/
```

---

## Running it

```bash
git clone https://github.com/bensinvani/top-down-shooter.git
```

Open with **Unity 6000.0.40f1** (Unity Hub will offer to install it if missing) and load
`Assets/Scenes/SampleScene.unity`.

Packages resolve automatically on first open. Note that `Packages/manifest.json`
references `com.coplaydev.unity-mcp` from a Git URL — an editor-only tooling package
that is not part of the game. Remove that line if you'd rather not fetch it.

**Controls**

| Input | Action |
|---|---|
| `WASD` | Move |
| Mouse | Aim |
| `Left Shift` | Run |
| `Left Mouse` | Fire (animation only — see Roadmap) |
| `1`–`5` | Switch weapon |

---

## Roadmap

Known gaps, in the order I'd address them:

- [ ] **Combat resolution.** `PlayerWeaponController.Shoot()` currently only fires the
      animation trigger. Needs a hitscan raycast, impact decals/VFX, and a damage
      interface (`IDamageable`) so hits actually resolve.
- [ ] **Migrate `WeaponVisualController` to the Input System.** It's the one script still
      polling legacy `Input.GetKeyDown` for weapon switching, while the rest of the
      project uses the generated `PlayerControls` wrapper. Inconsistent, and it won't
      respond to rebinding.
- [ ] **Weapon data as ScriptableObjects.** Fire rate, damage, spread and ammo are not
      yet modelled — they belong in a `WeaponDataSO` rather than in fields on the
      controller, so weapons become designer-tunable assets.
- [ ] **Enemies.** NavMesh agents with a simple chase/attack state machine; AI Navigation
      is already installed for this.
- [ ] **Object pooling** for projectiles, impacts and shells before any of the above ships.
- [ ] **Assembly definitions** to split gameplay from editor tooling and cut iteration time.

---

## Credits

- Character model and animations: [Mixamo](https://www.mixamo.com/) (Adobe)
- Greybox/prototype textures: third-party prototype material pack
- All gameplay code in `Assets/Scripts/` is my own.

## License

[MIT](LICENSE.md)
