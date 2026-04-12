# HL Nerf Format

Classic Half-Life multiplayer can be intimidating for new or returning players, particularly due to powerful mechanics that reward deep mechanical knowledge. HL Nerf modifies several core mechanics to create a more approachable environment while still respecting the original gameplay flow.

HL Nerf follows a set of guiding principles:

* Create an approachable gameplay experience that still feels familiar
* Reduce frustration in public matches
* Preserve the identity of classic Half-Life multiplayer
* Ensure every gameplay change has a clear purpose

While introducing players to competitive-style gameplay is beneficial, many players simply want enjoyable casual matches. HL Nerf aims to serve the niche of improving survivability for newer players without fundamentally changing the identity of Half-Life multiplayer.

The plugin has been tested by both casual and competitive players to ensure that the experience remains familiar and enjoyable for the entire player base.

## Core Gameplay Changes

### Gauss Weapon Changes

- Removed AoE Piercing From Charged Shots
  - Charged Gauss attacks no longer deal area-of-effect damage through surfaces. In order to damage a player through a wall the projectile must physically hit the target.
  - Prevents indirect wall kills that may feel unfair to new players
  - This by design, fixes the infamous "lamp gauss" bug, which allowed damage to propagate across the entire map
- Exponential Charge Scaling
  - Charged Gauss damage now scales exponentially instead of linearly.
    - Low charge-time shots deal significantly less damage
    - Prevents quick-charge shots from dealing disproportionately high damage
    - Still rewards deliberate, fully charged attacks

### Egon (Gluon Gun) Changes

- The Egon now deals less overall damage and includes damage falloff based on distance.
  - Server owners either disable the Egon or reduce the damage so much it becomes useless, this changes keeps the weapon's lethality at close quarters while removing the unfairness of long range attacks

### Spawn Protection Improvements

- 15 Armor for spawning players
  - Reduces early spawn deaths
  - Prevents many immediate one-shot kills
- 1 second of damage immunity after spawning
  - Provides a short reaction window
  - Prevents spawn trapping frustration

### Item Placement Adjustment

Battery and Health Kit placements have been swapped. Previously, batteries were often located in safer or less populated areas, allowing experienced players to stack armor early. With this change:
- Batteries are now more likely to be located in contested areas
- Players must engage in combat zones to build armor
- Reduces early-game snowballing

## Anti-Stomp System

HL Nerf includes an adaptive balancing feature designed to prevent severe skill imbalance from dominating matches. This is an optional feature, disabled by default.

If a player is detected as stomping (having a significantly higher kill/death ratio compared to others):
- Batteries disappear for that player
- HEV chargers appear empty for that player
- Activates only when one player clearly dominates the server
- Does not activate when multiple skilled players compete at similar performance levels
- Makes high-performing players easier to eliminate by limiting armor availability

Other players remain unaffected.

## Configuration

Server administrators can customize behavior using ConVars. Servers that modify the default configuration may appear as CUSTOM variant in the server list. Refer to the plugin's configuration file for available ConVars and descriptions.

## Requirements

**Required:**

- AMX Mod X 1.10 **ONLY**
  - This plugin requires proper gamedata files to function correctly

The plugin has been throughly tested with Half-Life 25th Anniversary Edition and HL Bugfixed Rebased. Older AMXX versions, non-standard HLDS builds (xash) and older ReHLDS versions **ARE NOT** supported. If the plugin appears to work on unsupported versions, it is incidental, not guaranteed.

## Contributing & Feedback

This project is open to:
- Gameplay suggestions
- Balance proposals
- Feature discussions
- Community testing feedback

Constructive feedback from both casual and competitive players is highly encouraged.