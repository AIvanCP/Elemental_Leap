# Changelog - Elemental Leap Psycasts

## Version 1.1.0 (Latest)

### Major Improvements
- **Enhanced Targeting UI**: 
  - Now shows minimum range ring (white) around caster when targeting
  - Shows AoE damage radius (red) at the target location when selecting a tile
  - Both rings are visible simultaneously for better combat planning

- **Improved Tooltips**:
  - Added minimum range information to ability tooltip when hovering
  - Shows "Min range: 5 tiles" alongside the AoE radius
  - Better visibility of ability constraints before casting

### Bug Fixes
- **Fixed Psytrainers**: Added proper CompProperties_UseEffectLearnAbility components
  - Psytrainers now correctly teach abilities when used
  - No more VPE compatibility errors in logs
  
- **Fixed Trader Patches**: 
  - Wrapped trader stock additions in PatchOperationSequence with tests
  - Eliminates "Failed to find node with xpath" errors
  - Now handles modded traders gracefully

- **Fixed DrawEffectPreview**: 
  - Properly displays both minimum range and AoE radius with distinct colors
  - Red ring for AoE damage zone at target
  - White ring for minimum range exclusion zone around caster

### Technical Changes
- Updated `CompAbilityEffect_ElementalLeap.cs`:
  - Enhanced `DrawEffectPreview` method with color differentiation
  - Improved `ExtraLabelMouseAttachment` to show min range info
  - Removed invalid override that caused compilation errors
  
- Updated `ElementalLeap_Psytrainers.xml`:
  - Added CompProperties_UseEffect and CompProperties_UseEffectLearnAbility to all psytrainers
  - Now properly integrated with Royalty's ability learning system

- Updated `ElementalLeap_TraderPatches.xml`:
  - Split combined trader patches into separate operations
  - Added PatchOperationTest to check trader existence before patching
  - Improved error handling with "success=Always"

### Metadata Updates
- Version bumped to 1.1
- Added GitHub URL to About.xml
- Updated description with new features
- Updated README with compilation instructions and feature documentation

## Version 1.0.0 (Initial Release)

### Features
- **Fire Leap**: Jump ability with flame burst effect
  - Impact: 15 flame damage in 6-tile radius
  - Caster buff: -10% incoming damage for 8 seconds
  - Enemy debuff: Fire DOT (5 damage/second) for 8 seconds
  - Visual: Red-orange flame particles circling caster

- **Ice Leap**: Jump ability with frost burst effect
  - Impact: 10 frostbite damage in 6-tile radius
  - Caster buff: -10% incoming damage, slow immunity for 8 seconds
  - Enemy debuff: -60% movement speed for 8 seconds
  - Visual: Blue frost mist particles

- **Lightning Leap**: Jump ability with electric discharge
  - Impact: 20 EMP damage in 6-tile radius
  - Caster buff: +20% movement, +15% manipulation for 8 seconds
  - Enemy debuff: 1-second stun + consciousness/movement reduction
  - Visual: Electric spark particles

- **Wind Leap**: Jump ability with shockwave blast
  - Impact: 12 blunt damage + knockback in 6-tile radius
  - Caster buff: +15 dodge, +10 hit chance for 8 seconds
  - Enemy debuff: -30% movement, reduced accuracy
  - Visual: Dust burst and wind particles

- **Earth Leap**: Jump ability with ground rupture
  - Impact: 18 blunt damage + knockdown in 6-tile radius
  - Caster buff: +15% armor (blunt & sharp) for 8 seconds
  - Enemy debuff: Knockdown + -40% movement
  - Visual: Brown dust and ground crack particles

- **Void Leap**: Jump ability with void energy drain
  - Impact: 15 psychic damage in 6-tile radius
  - Caster buff: +20% psychic sensitivity for 8 seconds
  - Enemy debuff: -10% consciousness, -30% movement
  - Visual: Purple-black void swirl particles

- **Solar Leap**: Advanced jump ability with radiant burst (Level 4)
  - Impact: 22 flame damage + 90-tick stun in 7-tile radius
  - Caster buff: Enhanced damage resistance, speed, and manipulation for 10 seconds
  - Enemy debuff: Fire DOT + brief stun
  - Visual: Golden-yellow radiance
  - Higher psyfocus cost (0.06) and entropy (35)

- **Poison Leap**: Jump ability with toxic cloud
  - Impact: 8 toxic damage in 5-tile radius
  - Caster buff: Enhanced dodge and toxic resistance for 8 seconds
  - Enemy debuff: Poison DOT + movement reduction
  - Visual: Green toxic mist

- **Healing Leap**: Support jump ability (no damage)
  - Heals all friendly pawns in 6-tile radius for 20 HP
  - Applies buff to allies: enhanced consciousness, movement, and damage resistance
  - No effect on enemies
  - Visual: Light green restorative wave
  - Longer cooldown (1200 ticks = 20 seconds)

### Technical Implementation
- Custom `CompAbilityEffect_ElementalLeap` class for ability logic
- `HediffComp_ElementalLeapVisuals` for persistent visual effects
- `Hediff_PendingLeapImpact` for deferred impact execution
- Friendly fire immunity built into ability
- No environmental damage (buildings/items safe)
- Jump mechanics similar to vanilla jump pack
- 8-second buff/debuff duration (480 ticks)
- 10-second cooldown (600 ticks) for most abilities
- 5-24.9 tile range

### Acquisition System
- **Psytrainer items**: 6 unique psytrainer items (one per element)
- **Market value**: ~1200 silver each
- **Trader availability**: Added to orbital and caravan exotic goods traders (rare)
- **Quest rewards**: Integrated into standard quest reward pools
- **Ancient loot**: Can be found in ancient complex pods (very rare)
- **Trade tags**: ExoticMisc, Psytrainer for proper trader categorization

### Balance
- All abilities have same range and cooldown for consistency
- Damage values balanced against vanilla psycasts
- AoE radius fixed at 6 tiles for all variants
- Buffs provide meaningful but not overpowered bonuses
- Debuffs are impactful but temporary

### Known Limitations
- Lifesteal mechanic for Void Leap not fully implemented (uses psychic sensitivity as placeholder)
- Visual effects use basic game motes (could be enhanced with custom textures)
- Fire effect intentionally does not spread to prevent environmental chaos
- Icon placeholders need replacement with proper artwork

### Requirements
- RimWorld 1.4 or 1.5
- Royalty DLC (required)

### Compatibility
- Should be compatible with most mods
- Load after Royalty DLC
- No known conflicts

---

## Future Plans

### Version 1.1.0 (Planned)
- [ ] Implement proper lifesteal mechanic for Void Leap
- [ ] Add custom visual effects (better motes/flecks)
- [ ] Create proper ability icons
- [ ] Add sound effects for each element
- [ ] Balance adjustments based on feedback

### Version 1.2.0 (Planned)
- [ ] Add more element variants (Nature, Metal, Light, Shadow)
- [ ] Psycast training system integration
- [ ] Custom research requirements
- [ ] Ability upgrades/variants

### Version 2.0.0 (Planned)
- [ ] Combo system (chain different leaps)
- [ ] Elemental interaction mechanics
- [ ] Custom particle effects and animations
- [ ] Integration with other psycast mods

---

## Bug Reports
Please report bugs with:
1. RimWorld version
2. Mod list (especially other psycast mods)
3. Steps to reproduce
4. Error log from dev console (Ctrl+F12)

## Credits
Created for RimWorld modding community
Built using RimWorld Royalty API
