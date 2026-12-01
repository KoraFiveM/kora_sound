> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# kora_sound

Sound playback for the Kora framework, built on kora_lib, with area sync, distance
falloff, sound categories, loop/stop, and per-player anti-spam.

## Requirements and installation

Requires `kora_lib`. The normal install path is the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe). Manually: `ensure kora_lib`, then `ensure kora_sound`. Settings live in `config.lua`.

## Client export

The exports are registered under the `interact-sound` resource name (see Compatibility), so existing callers keep working.

```lua
exports['interact-sound']:PlaySound(soundFile, volume?, options?)
-- options = { loop = true, id = 'someHandle' }  -- id required to loop or stop later
exports['interact-sound']:StopSound(id)
```

## Server exports
```lua
exports['interact-sound']:PlaySound(src, soundFile, volume?, options?)
exports['interact-sound']:PlaySoundAll(soundFile, volume?, options?)
exports['interact-sound']:PlaySoundInArea(coords, radius, soundFile, volume?, options?)
exports['interact-sound']:StopSound(id, target?)  -- target: a src, or omit to stop everyone who got it
```
`options = { loop = true, id = 'someHandle' }` on any of the play exports.

- **Volume**: pass one explicitly, or omit it to use the sound's category
  preset (`Config.soundCategory` / `Config.categories`), or the global
  default if it's in neither.
- **Falloff**: `PlaySoundInArea` scales volume down with distance from
  `coords`, down to `Config.minFalloffVolume` at the edge of `radius`. It's a
  snapshot at call time -- players who walk into range afterward won't pick
  up an already-started loop; call it again if you need that.
- **Rate limit**: `Config.rateMax` calls per `Config.rateWindowMs` (default 4 per
  2000ms) per player applies to the legacy `InteractSound_SV:*` net events, since those are the ones a
  player's own client can trigger directly. The exports above aren't gated —
  they're for trusted server-side code; a resource forwarding raw client
  input into them should add its own check. Legacy events that play for other
  players (`PlayOnAll`, `PlayOnOne` to another player) are ignored unless
  `Config.allowClientBroadcast` is true. Requires a kora_lib with `Kora.guard`.

## Examples
```lua
-- One-shot, category-resolved volume
exports['interact-sound']:PlaySoundInArea(coords, 15.0, 'DoorOpen')

-- Looping alarm for everyone, stoppable later
exports['interact-sound']:PlaySoundAll('security-alarm', nil, { loop = true, id = 'bank_alarm' })
-- ... later:
exports['interact-sound']:StopSound('bank_alarm')
```

## Compatibility

The classic `InteractSound_CL:*` / `InteractSound_SV:*` events from the
original resource still work, for anything else on your server already
calling them directly.

Sound files go in `client/html/sounds/` as `.ogg`; reference them by name
without the extension.

## Credits

Based on [plunkettscott/interact-sound](https://github.com/plunkettscott/interact-sound).
This version rebuilds it on kora_lib and adds area falloff, sound categories,
loop/stop, and per-player cooldown on top of the original's event API.


## Documentation
Full docs (exports, events, configuration, sounds, troubleshooting) are in [`.workspace/docs/`](.workspace/docs/index.md).

## Install

1. Install with the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe), or copy this folder into your `resources` directory.
2. Make sure its dependencies start first: `kora_lib`.
3. Add `ensure kora_sound` to your `server.cfg`.

## Configuration

Settings live in `config.lua`. Debug output is off by default.

## Licence

MIT, see [LICENSE](LICENSE).
