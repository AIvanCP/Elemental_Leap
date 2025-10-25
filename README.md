# Elemental Leap Psycasts Mod

## Overview
This mod adds nine elemental leap psycast abilities to RimWorld (Royalty DLC required):
- **Fire Leap**: Flames and burning damage
- **Ice Leap**: Frost and movement slow
- **Lightning Leap**: Electric shock and stun
- **Wind Leap**: Shockwave and knockback
- **Earth Leap**: Ground rupture and knockdown
- **Void Leap**: Soul drain and consciousness reduction
- **Solar Leap**: Radiant burst combining fire and lightning (Level 4)
- **Poison Leap**: Toxic cloud and poison damage
- **Healing Leap**: Restorative wave that heals allies

## Key Features
- **Enhanced Targeting UI**: See minimum range ring (white) around caster and AoE damage radius (red) at target location
- **Detailed Tooltips**: Hover over abilities to see range and AoE information
- **Friendly Fire Protection**: Allied pawns are immune to harmful effects
- **Multiple Acquisition Methods**: Obtain through psytrainers from traders, quests, and ancient complexes

## Installation
1. Extract to your RimWorld Mods folder
2. Enable in the game's mod menu (load after Royalty)
3. Start a new game or add to existing save

## How to Obtain Abilities
You can acquire Elemental Leap psycasts through:
- **Psytrainer items** - One-use items that teach the ability (similar to vanilla psytrainers)
- **Orbital traders** - Exotic goods traders occasionally stock them (rare)
- **Caravan traders** - Outlander and Empire caravans may carry them (rare)
- **Quest rewards** - Can appear as rewards for completing quests
- **Ancient complexes** - Rarely found in ancient pods and treasure caches

Each psytrainer costs approximately 1200 silver and requires psylink level 3 to use (Solar Leap requires level 4).

## Compilation Instructions
To compile the C# source code:

1. Ensure you have Visual Studio 2019 or later installed
2. Open `Source\ElementalLeap\ElementalLeap.csproj`
3. Verify the reference paths in the .csproj file point to your RimWorld installation:
   - Assembly-CSharp.dll: `D:\Game\Rimworld\RimWorldWin64_Data\Managed\`
   - UnityEngine dlls: `D:\Game\Rimworld\RimWorldWin64_Data\Managed\`
4. Update paths if your RimWorld is installed elsewhere
5. Build the project (Ctrl+Shift+B) or use:
   ```powershell
   msbuild ElementalLeap.csproj /p:Configuration=Release /t:Rebuild
   ```
6. The compiled DLL will be placed in the `Assemblies` folder automatically

## How It Works

### Core Mechanic
All elemental leaps share the same basic behavior:
1. Select a target tile within range (5-24.9 tiles)
2. Pawn jumps to the location (jump pack style)
3. Upon landing, triggers AoE effect in 6-tile radius
4. Caster receives buff for 8 seconds
5. Enemies receive debuff/damage for 8 seconds
6. Friendly pawns are immune to negative effects
7. Buildings and items are not affected

### Ability Details

#### Fire Leap
- **Impact Damage**: 15 flame damage
- **Caster Buff**: -10% incoming damage for 8s
- **Enemy Debuff**: Fire DOT (5 damage/sec) for 8s
- **Visual**: Red-orange flames circling caster

#### Ice Leap
- **Impact Damage**: 10 frostbite damage
- **Caster Buff**: -10% incoming damage, immune to slow
- **Enemy Debuff**: -60% movement speed for 8s
- **Visual**: Blue frost mist around caster

#### Lightning Leap
- **Impact Damage**: 20 EMP damage
- **Caster Buff**: +20% movement, +15% manipulation
- **Enemy Debuff**: 1-second stun + reduced consciousness
- **Visual**: Electric sparks circling caster

#### Wind Leap
- **Impact Damage**: 12 blunt damage
- **Caster Buff**: +15 dodge chance, +10 melee hit chance
- **Enemy Debuff**: Knockback + -30% movement, reduced accuracy
- **Visual**: Dust and wind effects

#### Earth Leap
- **Impact Damage**: 18 blunt damage
- **Caster Buff**: +15% armor (blunt & sharp)
- **Enemy Debuff**: Knockdown + -40% movement
- **Visual**: Brown dust and ground cracks

#### Void Leap
- **Impact Damage**: 15 psychic damage
- **Caster Buff**: +20% psychic sensitivity (lifesteal placeholder)
- **Enemy Debuff**: -10% consciousness, -30% movement
- **Visual**: Purple-black void energy

## Technical Notes

### File Structure
```
ElementLeap/
├── About/
│   ├── About.xml          (Mod metadata)
│   └── Preview.png        (Mod preview image - add your own)
├── Assemblies/            (Compiled DLL goes here)
├── Defs/
│   ├── AbilityDefs/
│   │   └── ElementalLeap_Abilities.xml
│   └── HediffDefs/
│       └── ElementalLeap_Hediffs.xml
├── Source/
│   └── ElementalLeap/
│       ├── CompAbilityEffect_ElementalLeap.cs
│       ├── HediffComp_ElementalLeapVisuals.cs
│       └── ElementalLeap.csproj
├── Textures/
│   └── UI/
│       └── Abilities/     (Place ability icons here)
│           ├── FireLeap.png
│           ├── IceLeap.png
│           ├── LightningLeap.png
│           ├── WindLeap.png
│           ├── EarthLeap.png
│           └── VoidLeap.png
└── README.md
```

### Key Classes
- **CompAbilityEffect_ElementalLeap**: Main ability logic, handles jump, AoE, damage, buffs
- **CompProperties_AbilityElementalLeap**: XML-configurable properties for each ability variant
- **HediffComp_ElementalLeapVisuals**: Spawns persistent visual effects (motes) around caster
- **HediffComp_DamageOverTime**: Applies damage over time (Fire Leap burning)

### Customization
You can easily create new elemental variants by:
1. Copying an existing AbilityDef in `ElementalLeap_Abilities.xml`
2. Changing the defName, label, description, and iconPath
3. Adjusting the CompProperties_AbilityElementalLeap values:
   - `aoeRadius`: Effect radius
   - `impactDamage`: Initial impact damage
   - `casterHediff`/`enemyHediff`: Buff/debuff references
   - `explosionColor`: Visual effect color (R, G, B, A)
   - Special effects: `stunDuration`, `shouldKnockback`, `shouldKnockdown`

## Icons Needed
Create or find 64x64 or 128x128 PNG icons for each ability and place in `Textures/UI/Abilities/`:
- FireLeap.png (red/orange flame icon)
- IceLeap.png (blue ice/frost icon)
- LightningLeap.png (white/blue lightning icon)
- WindLeap.png (green/gray wind icon)
- EarthLeap.png (brown earth/rock icon)
- VoidLeap.png (purple/black void icon)
- SolarLeap.png (yellow/golden sun icon)
- PoisonLeap.png (green toxic icon)
- HealingLeap.png (light green/white healing icon)

## Version History
See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

## Known Limitations
- Lifesteal mechanic for Void Leap is not fully implemented (requires additional code)
- Fire spread is disabled (by design) to prevent environmental damage
- Visual effects use basic motes (can be enhanced with custom textures)

## Compatibility
- **RimWorld Version**: 1.6
- **Required DLC**: Royalty
- **Load Order**: Load after Ludeon.Rimworld and Ludeon.Rimworld.Royalty
- **Compatible with VPE**: Load after Vanilla Psycasts Expanded (optional)

## Contributing
Feel free to submit issues or pull requests on GitHub.

## Credits
Created by AIvanCP

## License
Free to use and modify for personal use.
