The mod ships with custom effects you can use for your brews.
Below is a full list of all effects currently present in the mod, along with their extended keys and behaviour.

### Alcohol (`effect.brewery.alcohol`)
When applying this effect while the player already has it, the new effect's amplifier and duration are added to the existing one's. \
When a player has this effect, they have a small chance of obtaining some negative status effects for a short time each second. The probabilities, amplifiers and durations of the effects scale with the amplifier of the Alcohol effect.

The possible status effects are:
```txt
- Nausea
- Darkness
- Blindness
- Slowness
- Poison (minimum alcohol amplifier needed is set in config)
- Alcohol Poisoning (minimum alcohol amplifier needed is set in config)
```

The Alcohol effect can also randomly switch out letters in the player's chat messages and jitter the player's movement while not sneaking. \
Additionally, there is a slight chance each tick, also scaling with the Alcohol amplifier, to apply a shader to the player's screen.

The available shaders are:
```txt
- minecraft:shaders/post/deconverge (possible at alcohol amplifier 2 or above)
- minecraft:shaders/post/phosphor (possible at alcohol amplifier 3 or above)
- minecraft:shaders/post/blobs2 (possible at alcohol amplifier 5 or above)
```

Note that amplifiers start counting at 0, so amplifier 2, for example, would match the displayed effect level `III` (3).

Each tick, players with an Alcohol amplifier of at least 3 have a chance of vomiting. This displays green particles for 3 seconds, then reduces the alcohol effect's duration by 20 seconds and its amplifier by 2.

If the player decides to sleep with an active Alcohol amplifier of 2 or above, they will wake up with the Hangover effect for 2 minutes, with an amplifier two less than the Alcohol effect's amplifier.

The Alcohol effect cannot be cured by drinking milk.

### Alcohol Poisoning (`effect.brewery.alcohol_poisoning`)
When a player has this effect, they will lose some health and [food level](https://minecraft.wiki/w/Hunger#Mechanics) every second. \
The health loss in half hearts can be calculated as

`healthLoss = 0.2 * (amplifier + 1)`.

The food level loss in points is always 1, but will not reduce the food level further than half a leg.

The Alcohol Poisoning effect cannot be cured by drinking milk, but can be cured by drinking from a honey bottle.

### Hangover (`effect.brewery.hangover`)
Similarly to Alcohol, when a player has this effect, they have a small chance of obtaining some negative status effects for a short time each second. The probabilities, amplifiers and durations of the effects scale with the amplifier of the Hangover effect.

The possible status effects are:
```txt
- Darkness
- Poison
- Slowness
```

The Hangover effect cannot be cured by drinking milk.