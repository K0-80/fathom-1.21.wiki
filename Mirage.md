Of course. Here is the "Mirage" wiki page reformatted to match the style and structure of the "Scythe" example you provided.

***

"In the midst of chaos, find opportunity."
![mirage](https://github.com/user-attachments/assets/c06af4f1-4055-49c5-af9d-999911026cc1)
- The Mirage's power revolves around a stationary **Clone**.
- The Clone can be destroyed in 1 hit by player damage and expires after **15 seconds**.
- Anyone who hits the clone is tagged with the **Amethyst** effect.

### Abilities
You can only have one active ability at a time, determined by your enchantments.

#### Passive: Enlightened
- **On-Hit:** If you and your target are not grounded, summon a dagger that deals additional magic damage and applies a short burst of levitation to both you and your target.

#### Active Ability: Echo // Phase-Swap (Default Ability)
- **Activation:**
    - **Echo:** **Right-Click** to place a stationary clone of yourself at your current location.
    - **Phase-Swap:** **Right-Click** while a clone exists to teleport to its location, destroying it.
- **Cooldown:** **1 second**.

### Enchantments
- `Shatter (I-III)`: When your clone is destroyed (by `Phase-Swap` or expiring), it shatters, dealing 1/2/3 hearts of magic damage to all enemies within a 3-block radius and applying the Amethyst effect.
- `Phase-Shift (I-III)`:
    - **Normal:** Teleport 2/4/6 blocks forward when summoning a clone.
    - **While Shifting:** Teleport 2/4/6 blocks backward instead.
- `Tether (I-V)`: Replaces `Phase-Swap` with a projectile. On hit, create a tether that links the target and your clone. After 5/4/3/2/1 seconds, if the target is still within 25 blocks and in line of sight of the clone, they are teleported to it. The tether breaks if the clone is destroyed, line of sight is broken, or the target moves out of range.