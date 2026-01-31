# RED GARDEN: ECOSYSTEM WARFARE
## Full Technical Design Document

---

## 1. CORE CONCEPT REFINEMENT

**What This Game Actually Is:**

A **deck-building ecosystem RTS** where you seed autonomous agents into a living cellular automaton battlefield. You don't control units—you **introduce pressure** and watch systems collide.

**Mental Model:**
- Clash Royale's card deployment + hand management
- Conway's Game of Life's emergent map behavior
- Command & Conquer's strategic pacing
- League of Legends' objective control
- Diablo II's creature ecology

**Core Loop:**
1. Draw cards from your evolving deck
2. Drag-drop spawners/units onto valid grid cells
3. Watch autonomous behaviors create frontlines
4. Tech tree unlocks improve cards and add new ones
5. Capture objectives to evolve your deck mid-match

---

## 2. ART DIRECTION: LOW-POLY IMPERATIVE BRUTALISM

### Visual Pillars

**Constraint-Driven Beauty:**
- C99 + SDL2 + OpenGL immediate mode (glBegin/glEnd)
- No shaders, no textures
- Flat colors, vertex lighting only
- Everything under 100 triangles per entity

**The "Neon Brutalism" Style:**
- Solid matte black cores (0.02, 0.02, 0.02 RGB)
- Wireframe neon cages (procedurally colored)
- High contrast for instant readability
- Geometric purity: cubes, wedges, capsules

**Color Language:**
- **Player Units**: Hot Pink (1.0, 0.0, 0.8)
- **Enemy Units**: Acid Green (0.0, 1.0, 0.4)
- **Neutral Towns**: Cyan (0.0, 1.0, 1.0)
- **Pillager Compounds**: Blood Red (1.0, 0.0, 0.0)
- **Terrain Grid**: Deep Blue (0.0, 0.2, 0.4)
- **Tech Nodes**: Electric Yellow (1.0, 1.0, 0.0)

### Camera & Perspective
- Fixed high-tilt orthographic (like Age of Empires II)
- No rotation (muscle memory > cinematic)
- Slight zoom in/out only
- Grid always visible, 50x50 unit cells

---

## 3. THE LIVING GRID SYSTEM

### Cell Automata Rules

Every cell updates every 2 seconds based on neighbors:

```c
typedef struct {
    int state; // NEUTRAL=0, PLAYER=1, ENEMY=2, CORRUPTED=3
    int population; // 0-255
    int alignment_pressure; // -127 to +127
    int growth_rate; // -10 to +10
    float stability; // 0.0 to 1.0
} GridCell;
```

**Update Rules:**
1. If 3+ neighbors same alignment → convert (if pressure > 50)
2. If population > 200 → split to adjacent cells
3. If population < 20 for 5 ticks → revert to neutral
4. If 4+ corrupted neighbors → become corrupted

**Visual Feedback:**
- Cell color intensity = population density
- Pulsing borders = conversion in progress
- Cracks appear in overpopulated cells
- Spreading tendrils for corruption

---

## 4. THE CARD UI SYSTEM (CLASH ROYALE DNA)

### Layout (Orthographic 2D Overlay)

```
┌─────────────────────────────────────┐
│         TECH TREE (Top Left)        │
├─────────────────────────────────────┤
│                                     │
│         3D BATTLEFIELD              │
│         (Isometric View)            │
│                                     │
├─────────────────────────────────────┤
│  [CARD] [CARD] [CARD] [CARD] [CARD] │  ← Active Hand
│     ↑       ↑       ↑       ↑       │
│  Cooldown Radial Fills              │
└─────────────────────────────────────┘
│  Next: [■][■][■]  Deck: 28          │  ← Deck Preview
└─────────────────────────────────────┘
```

### Card Anatomy
```c
typedef struct {
    int card_id;
    int cost; // Influence points
    float cooldown; // 0.0 = ready, 1.0 = just used
    int tech_level; // 0-3, affects stats
    char name[32];
    float color_r, color_g, color_b; // Neon accent
} Card;
```

**Visual Design:**
- Wireframe rectangle (2 line thickness)
- Icon: simplified geometry of the unit (5-10 triangles)
- Cost number in top-left corner
- Tech level dots in bottom-right
- Cooldown = radial wipe from center

### Mouse Interaction

**New Input System (Mouse-Driven):**
```c
typedef struct {
    float world_x, world_z; // Raycast hit position
    int grid_x, grid_z; // Snapped cell coordinates
    int dragging_card_idx; // -1 = none
    int hover_cell; // Highlight preview
} MouseState;
```

**Drag-Drop Flow:**
1. Click card → `dragging_card_idx = idx`
2. Move mouse → raycast to grid, show ghost preview
3. Release over valid cell → spawn, deduct cost
4. Release over invalid → cancel, no cost

**Valid Cell Check:**
```c
int is_valid_spawn(GridCell *cell, Card *card) {
    if (cell->state == CORRUPTED) return 0; // Can't spawn in corruption
    if (card->cost > player_influence) return 0; // Not enough juice
    if (cell->population > 200) return 0; // Overcrowded
    return 1;
}
```

---

## 5. ENTITY ROSTER: 16 UNITS + 8 STRUCTURES

### UNITS (Combat Agents)

#### Tier 1: Basic Ecosystem

**1. MILITIA (Knight Analog)**
- **Cost**: 2 Influence
- **Visual**: Pink cube torso + wedge legs
- **Behavior**: 
  - Aggro range: 5 cells
  - Attacks nearest threat
  - Forms shield walls when 3+ together
  - Speed: 0.5 cells/sec
- **Stats**: 100 HP, 10 DPS, 1.0 attack speed
- **Tech Upgrades**:
  - T1: +20 HP
  - T2: Shield Bash (stuns 1 sec)
  - T3: Captain aura (+10% nearby ally damage)

**2. SCOUT (Skirmisher)**
- **Cost**: 3 Influence
- **Visual**: Thin capsule + floating sensor sphere
- **Behavior**:
  - Aggro range: 8 cells
  - Kites enemies, retreats if approached
  - Attacks every 1.5 sec
- **Stats**: 50 HP, 15 DPS (ranged)
- **Tech Upgrades**:
  - T1: +2 range
  - T2: Vision reveal (uncovers fog)
  - T3: Poison arrows (DoT)

**3. SWARMLINGS (Minion Horde)**
- **Cost**: 1 Influence (spawns 4 units)
- **Visual**: Tiny triangular shards
- **Behavior**:
  - Aggro range: 3 cells
  - Ignores structures
  - Attacks weakest HP target
  - Speed: 1.0 cells/sec
- **Stats**: 20 HP each, 5 DPS
- **Tech Upgrades**:
  - T1: +2 units per spawn
  - T2: Evasion (20% dodge)
  - T3: Swarm frenzy (+50% speed near allies)

**4. RAVAGER (Objective Breaker)**
- **Cost**: 4 Influence
- **Visual**: Trapezoidal body + ram horn
- **Behavior**:
  - Ignores units initially
  - Charges nearest structure
  - Breaks town morale (-20 per hit)
- **Stats**: 150 HP, 25 DPS vs structures
- **Tech Upgrades**:
  - T1: +50 HP
  - T2: Siege engine (2x vs towns)
  - T3: Earthquake (damages adjacent cells)

#### Tier 2: Specialist Units

**5. HEXBOUND (Debuffer)**
- **Cost**: 5 Influence
- **Visual**: Floating octahedron + trailing particles
- **Behavior**:
  - Hovers over cells
  - Debuffs area (-20% enemy damage)
  - Flees from combat
- **Stats**: 80 HP, 0 DPS
- **Tech Upgrades**:
  - T1: +1 cell radius
  - T2: Slow field (enemy speed -30%)
  - T3: Corruption spread (infects adjacent cells)

**6. VERDANT BEHEMOTH (Anchor)**
- **Cost**: 6 Influence
- **Visual**: Massive cube + root tendrils
- **Behavior**:
  - Moves 0.2 cells/sec (very slow)
  - Stabilizes cells (+50 population/tick)
  - Draws all aggro in 6 cell radius
- **Stats**: 300 HP, 8 DPS
- **Tech Upgrades**:
  - T1: Regeneration (5 HP/sec)
  - T2: Root network (links towns)
  - T3: Living fortress (spawns militia)

**7. SHADE STALKER (Assassin)**
- **Cost**: 4 Influence
- **Visual**: Translucent wireframe + blade edge
- **Behavior**:
  - Invisible if no enemies in 4 cells
  - Backstab bonus (+100% damage from behind)
  - Targets highest DPS enemy
- **Stats**: 60 HP, 30 DPS
- **Tech Upgrades**:
  - T1: Permanent invisibility
  - T2: Blink (teleport 3 cells)
  - T3: Execute (<20% HP targets instant kill)

**8. PYROMANCER (AoE Caster)**
- **Cost**: 5 Influence
- **Visual**: Sphere body + flame jets
- **Behavior**:
  - Ranged (6 cell range)
  - AoE attack (2 cell splash)
  - Cooldown-based (5 sec between casts)
- **Stats**: 70 HP, 40 AoE DPS
- **Tech Upgrades**:
  - T1: +1 splash radius
  - T2: Burn DoT (10 DPS for 3 sec)
  - T3: Inferno (permanent fire zones)

#### Tier 3: Elite Units

**9. WARDEN (Defensive Specialist)**
- **Cost**: 7 Influence
- **Visual**: Hexagonal shield + pike
- **Behavior**:
  - Guards nearest structure
  - Reflects 30% damage to attacker
  - Cannot move beyond 5 cells from structure
- **Stats**: 250 HP, 12 DPS
- **Tech Upgrades**:
  - T1: Shield barrier (blocks projectiles)
  - T2: Fortify (+100 HP to structure)
  - T3: Guardian angel (revive once)

**10. TIDE CALLER (Support)**
- **Cost**: 6 Influence
- **Visual**: Flowing ribbons + orb core
- **Behavior**:
  - Heals allies (10 HP/sec in 4 cells)
  - Prioritizes lowest HP
  - Avoids combat
- **Stats**: 100 HP, 0 DPS
- **Tech Upgrades**:
  - T1: +5 HP/sec heal
  - T2: Cleanse (removes debuffs)
  - T3: Resurrection (revive fallen units)

**11. SIEGE GOLEM (Tank)**
- **Cost**: 8 Influence
- **Visual**: Layered cube stack + cannon arm
- **Behavior**:
  - Slow movement (0.3 cells/sec)
  - Ranged (5 cell range)
  - Absorbs damage for nearby allies
- **Stats**: 400 HP, 20 DPS
- **Tech Upgrades**:
  - T1: Armor plating (30% damage reduction)
  - T2: Tremor (stuns on arrival)
  - T3: Siege mode (immobile, 2x damage)

**12. VOID REAVER (High Risk / High Reward)**
- **Cost**: 7 Influence
- **Visual**: Jagged crystal + void trail
- **Behavior**:
  - Drains 10 HP/sec from itself
  - Gains +5 DPS per 10 HP lost
  - Explodes on death (50 AoE damage)
- **Stats**: 150 HP, 20 DPS (scales)
- **Tech Upgrades**:
  - T1: Slower drain (5 HP/sec)
  - T2: Lifesteal (20% damage → HP)
  - T3: Apocalypse (200 AoE on death)

#### Tier 4: Legendary

**13. ARCHON (Hero Unit)**
- **Cost**: 10 Influence
- **Visual**: Glowing humanoid + wings
- **Behavior**:
  - Player-suggested targeting (click to focus)
  - Buffs all nearby allies (+20% all stats)
  - Ultimate ability (once per spawn)
- **Stats**: 500 HP, 50 DPS
- **Tech Upgrades**:
  - T1: Divine shield (immune 3 sec)
  - T2: Rally cry (full heal to allies)
  - T3: Judgment (nuke 1 cell)

**14. CHAOS SPAWN (Unpredictable)**
- **Cost**: 6 Influence (random outcome)
- **Visual**: Morphing geometry (changes shape)
- **Behavior**:
  - Rolls random unit on spawn (any from deck)
  - 20% chance to spawn 2 units
  - 10% chance to explode (50 damage)
- **Stats**: Varies
- **Tech Upgrades**:
  - T1: Better odds (30% double spawn)
  - T2: No explosion risk
  - T3: Chaos cascade (spawns spawn on death)

**15. WRAITH KING (Undying)**
- **Cost**: 9 Influence
- **Visual**: Skeletal cube + crown
- **Behavior**:
  - Revives once on death (50% HP)
  - Summons 2 Militia on revive
  - Attacks slowly but heavy damage
- **Stats**: 300 HP, 40 DPS, 2.0 attack speed
- **Tech Upgrades**:
  - T1: +1 revive charge
  - T2: Summons 4 Militia
  - T3: Eternal king (infinite revives, 10 sec cooldown)

**16. DRAGON (Map Boss)**
- **Cost**: 12 Influence (requires quest unlock)
- **Visual**: Low-poly kite + fire jets
- **Behavior**:
  - Flies over terrain (ignores collision)
  - Breathes fire (3 cell line AoE)
  - Patrols between player structures
- **Stats**: 800 HP, 60 DPS
- **Tech Upgrades**:
  - T1: Meteor strike (ranged nuke)
  - T2: Dragon's hoard (+3 influence/sec)
  - T3: Elder dragon (1500 HP, AOE fear)

---

### STRUCTURES (Persistent Spawners)

**1. OUTPOST (Basic Spawner)**
- **Cost**: 5 Influence
- **Visual**: Cube tower + flag
- **Behavior**:
  - Spawns 1 Militia every 10 seconds
  - Exerts +10 alignment pressure per tick
  - Can be upgraded on-site (click + pay)
- **HP**: 200
- **Upgrades**:
  - → Barracks (spawns 2 Militia/10sec)
  - → Fortress (spawns Captain Militia)

**2. MANA WELL (Resource Generator)**
- **Cost**: 6 Influence
- **Visual**: Glowing sphere + orbital rings
- **Behavior**:
  - +1 Influence per 3 seconds
  - Requires adjacent town to function
  - Vulnerable (low HP)
- **HP**: 100
- **Upgrades**:
  - → Arcane Nexus (+2 Influence/3sec)

**3. CORRUPTION SPIRE (High Risk)**
- **Cost**: 7 Influence
- **Visual**: Jagged obsidian + purple glow
- **Behavior**:
  - Spawns Hexbound every 15 sec
  - Spreads corruption to adjacent cells
  - Can corrupt your own units if not careful
- **HP**: 150
- **Upgrades**:
  - → Void Gate (spawns Void Reavers)

**4. GROVE HEART (Symbiotic)**
- **Cost**: 8 Influence
- **Visual**: Tree trunk + roots
- **Behavior**:
  - Spawns Verdant Behemoth every 30 sec
  - Heals all allies in 5 cells (5 HP/sec)
  - Makes towns loyal (cannot defect)
- **HP**: 300
- **Upgrades**:
  - → World Tree (spawns Archon once)

**5. SIEGE WORKSHOP (Vehicle Factory)**
- **Cost**: 9 Influence
- **Visual**: Industrial cube + smoke stacks
- **Behavior**:
  - Spawns Siege Golem every 25 sec
  - Repairs allied structures (10 HP/sec)
  - Provides armor buff to nearby units (+20% HP)
- **HP**: 250
- **Upgrades**:
  - → War Factory (spawns 2 Golems)

**6. SHADOW SANCTUM (Stealth Base)**
- **Cost**: 7 Influence
- **Visual**: Translucent dome + hidden interior
- **Behavior**:
  - Spawns Shade Stalker every 12 sec
  - Invisible to enemies (revealed when attacked)
  - Scouts area (reveals fog in 8 cells)
- **HP**: 120
- **Upgrades**:
  - → Assassin's Guild (T3 Stalkers)

**7. INFERNO TOWER (AoE Defense)**
- **Cost**: 6 Influence
- **Visual**: Brazier + flame jets
- **Behavior**:
  - Auto-attacks enemies in 6 cells
  - AoE damage (2 cell splash)
  - Cannot move
- **HP**: 180
- **Upgrades**:
  - → Hellfire Citadel (permanent fire zones)

**8. NEXUS CORE (Win Condition Structure)**
- **Cost**: 15 Influence (can only build 1)
- **Visual**: Massive crystal + orbiting geometry
- **Behavior**:
  - Generates +5 Influence/sec
  - If held for 3 minutes → instant win
  - Cannot be repaired once damaged
- **HP**: 1000
- **Upgrades**: None (already max)

---

## 6. NPC ENTITIES (THIRD FACTION)

### Towns (Neutral Nodes)

**FRONTIER VILLAGE**
- **Visual**: Small cube huts + campfire
- **Behavior**:
  - Spawns 1 Peasant every 20 sec (weak unit, 30 HP, 5 DPS)
  - Flips alignment if surrounded (3+ cells same side)
  - Generates +1 Influence/5sec when aligned
- **Morale**: 100 (drops when attacked, flips at 0)

**WALLED HAMLET**
- **Visual**: Stone cube + wooden gate
- **Behavior**:
  - Spawns 1 Guard every 15 sec (60 HP, 12 DPS)
  - Defensive (shoots at hostiles in 4 cells)
  - Hard to flip (requires 5+ aligned cells)
- **Morale**: 150

**JUNGLE ENCLAVE**
- **Visual**: Vine-wrapped cubes + canopy
- **Behavior**:
  - Spawns 1 Hunter every 18 sec (50 HP, ranged, 10 DPS)
  - Symbiotic with Verdant Behemoths (buffs them)
  - Expands naturally (spreads to adjacent empty cells)
- **Morale**: 80

**BLIGHTED SETTLEMENT**
- **Visual**: Purple-corrupted cubes + tendrils
- **Behavior**:
  - Spawns 1 Cultist every 12 sec (corruption spreader)
  - Unstable (can explode randomly, 30 AoE damage)
  - Attracts Pillagers
- **Morale**: 50

### Creep Camps (Neutral Hostiles)

**GOBLIN WARREN**
- **Visual**: Small red cubes in cluster
- **Behavior**:
  - Spawns 3 Goblins every 25 sec (40 HP, 8 DPS)
  - Attacks whoever enters their 3-cell territory
  - Drops loot: +2 Influence on clear
- **Respawn**: 60 seconds after cleared

**ORC STRONGHOLD**
- **Visual**: Large red cube + spikes
- **Behavior**:
  - Spawns 1 Orc every 20 sec (100 HP, 15 DPS)
  - Patrols between camp and nearest structure
  - Drops loot: Unlocks "Ravager" card
- **Respawn**: 90 seconds

**DRAGON ROOST** (Major Objective)
- **Visual**: Jagged rock + nest
- **Behavior**:
  - Spawns 1 Dragon (see unit #16) every 120 sec
  - Dragon is neutral (attacks both sides if provoked)
  - Killing Dragon grants:
    - +10 Influence
    - "Dragon's Favor" buff (units +20% damage for 60 sec)
    - Unlocks "Dragon" card for summoning
- **Respawn**: 180 seconds

### Pillager Compounds (Viral Enemy AI)

**CORRUPTION NODE**
- **Visual**: Pulsing red-black crystal
- **Behavior**:
  - Spreads corruption to adjacent cells (1 cell per 10 sec)
  - Spawns Pillagers (aggressive neutral units) every 15 sec
  - Raids nearest town automatically
  - Can be destroyed, but respawns if corruption remains
- **HP**: 300
- **Loot on Destroy**: Unlocks "Hexbound" card

**PILLAGER TYPES**:
1. **Marauder**: 80 HP, 12 DPS, fast
2. **Destroyer**: 120 HP, 20 DPS, siege bonus
3. **Corruptor**: 60 HP, spreads corruption on death

---

## 7. TECH TREE SYSTEM

### Design Philosophy
- **No branching sprawl** → 3 vertical paths only
- **Pick 2 max per match** → encourages specialization
- **Tech upgrades cards** → not global stats
- **Unlocks earned via objectives** → not just time

### The Three Doctrines

#### 🏗️ DOMINION (Industrial Control)
**Theme**: Predictable, stable, production-focused

**Tier 1** (Auto-unlock at start):
- Militia → +20 HP
- Outpost → spawns 2x speed
- +10% structure HP globally

**Tier 2** (Unlock: Build 5 structures):
- Militia → Shield Bash ability
- Outpost → Barracks upgrade available
- Siege Workshop unlocked

**Tier 3** (Unlock: Hold 15 cells for 60 sec):
- Militia → Captain upgrade (leads packs)
- Nexus Core unlocked
- All structures +50% HP

**Tier 4** (Unlock: Destroy enemy Nexus):
- Archon unlocked
- All units gain "Unbreakable" (can't drop below 1 HP for 3 sec)

---

#### 🌱 SYMBIOSIS (Organic Growth)
**Theme**: Ecosystem harmony, slow but unstoppable

**Tier 1** (Auto-unlock at start):
- Scout → +2 vision range
- Cells near your units grow faster (+20 population/tick)
- Towns never defect

**Tier 2** (Unlock: Ally with 3 towns):
- Verdant Behemoth → Regeneration
- Grove Heart unlocked
- Creep camps become neutral (won't attack you)

**Tier 3** (Unlock: Cover 20 cells with stable growth):
- Verdant Behemoth → Spawns Militia
- Towns auto-upgrade to Hamlets
- Cell conversions are permanent (can't be flipped back)

**Tier 4** (Unlock: Win without destroying enemy structures):
- World Tree unlocked (spawns Archon)
- All units heal 5 HP/sec in your territory
- Map becomes hostile to enemies (environmental damage)

---

#### 🔥 CORRUPTION (Viral Chaos)
**Theme**: High risk, explosive plays, cascade events

**Tier 1** (Auto-unlock at start):
- Hexbound → +1 cell radius
- Corruption spreads 2x faster from your units
- Pillagers can be hijacked (become yours if you damage them)

**Tier 2** (Unlock: Destroy a Pillager Compound):
- Corruption Spire unlocked
- Void Reaver unlocked
- Enemy structures take corruption damage (10 HP/sec)

**Tier 3** (Unlock: Trigger a chain reaction that kills 5+ units):
- Chaos Spawn unlocked
- Corrupted cells explode on conversion (20 AoE)
- Your units gain "Volatile" (10% chance to explode on death)

**Tier 4** (Unlock: Cover 15 cells with corruption):
- Cataclysm Beacon unlocked (rewrites local automata rules)
- All corruption becomes permanent (can't be cleansed)
- Enemy units that die in corruption become yours (zombie effect)

---

### Quest Unlocks (Objective-Based)

**QUEST: "First Blood"**
- Kill 10 enemy units
- **Reward**: Pyromancer unlocked

**QUEST: "Fortify"**
- Build 3 Outposts
- **Reward**: Warden unlocked

**QUEST: "Treasure Hunter"**
- Clear 5 Creep Camps
- **Reward**: +5 max hand size (hold 5 → 10 cards)

**QUEST: "Dragon Slayer"**
- Kill a Dragon
- **Reward**: Dragon card unlocked, +10 max Influence

**QUEST: "Ecosystem Collapse"**
- Trigger a cell cascade that kills a town
- **Reward**: Chaos Spawn unlocked

**QUEST: "Necromancer"**
- Revive 10 units with Tide Caller
- **Reward**: Wraith King unlocked

---

## 8. GAME MODES

### 1. SKIRMISH (1v1 Ranked)
- Standard rules
- 30 minute match timer
- Win: Destroy enemy Nexus OR hold 50% map for 5 min

### 2. SURVIVAL (Co-op PvE)
- Players vs escalating Pillager waves
- Shared influence pool
- Win: Survive 20 waves

### 3. ECOSYSTEM WAR (2v2)
- Teams can share structures
- Combined tech trees
- Dragon spawns in center (both teams fight for it)

### 4. CHAOS MODE (FFA)
- 4 players
- Corruption spreads from center
- Last player standing

---

## 9. DETAILED UI SPECIFICATION

### Main Screen Layout (In-Game)

```
┌──────────────────────────────────────────────────────────┐
│ [TECH] Dominion T2 ● ● ○ ○     INFLUENCE: 15/30  [MENU] │ ← Top Bar
├──────────────────────────────────────────────────────────┤
│                                                          │
│                                                          │
│                  3D ISOMETRIC VIEW                       │
│                  (OpenGL Immediate)                      │
│                                                          │
│                                                          │
│                                                          │
├──────────────────────────────────────────────────────────┤
│ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐      Next: ███      │ ← Cards
│ │ M  │ │ S  │ │ R  │ │ H  │ │ B  │      Deck: 24/30    │
│ │ 2  │ │ 3  │ │ 4  │ │ 5  │ │ 6  │                     │
│ └────┘ └────┘ └────┘ └────┘ └────┘                     │
│  ◔ 60%  ◔ 80%  ◕      ○      ◕ 40%   ← Cooldown radials │
└──────────────────────────────────────────────────────────┘
```

### Card Rendering Code (OpenGL Immediate)

```c
void draw_card(Card *c, float x, float y, float w, float h) {
    // Background
    glColor3f(0.05f, 0.05f, 0.05f);
    glBegin(GL_QUADS);
    glVertex2f(x, y);
    glVertex2f(x+w, y);
    glVertex2f(x+w, y+h);
    glVertex2f(x, y+h);
    glEnd();
    
    // Border (neon accent)
    glLineWidth(2.0f);
    glColor3f(c->color_r, c->color_g, c->color_b);
    glBegin(GL_LINE_LOOP);
    glVertex2f(x, y);
    glVertex2f(x+w, y);
    glVertex2f(x+w, y+h);
    glVertex2f(x, y+h);
    glEnd();
    
    // Icon (simplified unit geometry)
    draw_unit_icon(c->card_id, x + w/2, y + h/2, w*0.6f);
    
    // Cost number
    draw_number(c->cost, x + 5, y + h - 15, 10);
    
    // Cooldown radial
    if (c->cooldown > 0) {
        draw_radial_fill(x + w/2, y + h/2, w*0.4f, c->cooldown);
    }
    
    // Tech level dots
    for (int i = 0; i < c->tech_level; i++) {
        draw_dot(x + w - 10 - (i*8), y + 5, 2);
    }
}
```

### Mouse Interaction Flow

```c
typedef enum {
    MOUSE_IDLE,
    MOUSE_HOVER_CARD,
    MOUSE_DRAGGING_CARD,
    MOUSE_HOVER_CELL,
    MOUSE_PLACING
} MouseMode;

void handle_mouse(SDL_Event *e) {
    if (e->type == SDL_MOUSEBUTTONDOWN && e->button.button == SDL_BUTTON_LEFT) {
        // Check if clicked on card
        for (int i = 0; i < HAND_SIZE; i++) {
            if (point_in_card_rect(e->button.x, e->button.y, &hand[i])) {
                mouse_state.mode = MOUSE_DRAGGING_CARD;
                mouse_state.dragged_card = i;
                return;
            }
        }
    }
    
    if (e->type == SDL_MOUSEMOTION && mouse_state.mode == MOUSE_DRAGGING_CARD) {
        // Raycast to grid
        float world_x, world_z;
        screen_to_world(e->motion.x, e->motion.y, &world_x, &world_z);
        
        int grid_x = (int)(world_x / CELL_SIZE);
        int grid_z = (int)(world_z / CELL_SIZE);
        
        // Show ghost preview
        mouse_state.hover_cell_x = grid_x;
        mouse_state.hover_cell_z = grid_z;
        mouse_state.is_valid_placement = can_place_card(&hand[mouse_state.dragged_card], grid_x, grid_z);
    }
    
    if (e->type == SDL_MOUSEBUTTONUP && mouse_state.mode == MOUSE_DRAGGING_CARD) {
        if (mouse_state.is_valid_placement) {
            // Spawn the card's entity
            spawn_from_card(&hand[mouse_state.dragged_card], 
                           mouse_state.hover_cell_x, 
                           mouse_state.hover_cell_z);
            
            // Deduct cost
            player_influence -= hand[mouse_state.dragged_card].cost;
            
            // Start cooldown
            hand[mouse_state.dragged_card].cooldown = 1.0f;
            
            // Draw new card
            draw_card_from_deck(&hand[mouse_state.dragged_card]);
        }
        
        mouse_state.mode = MOUSE_IDLE;
    }
}
```

### Ghost Preview Rendering

```c
void draw_placement_ghost(int grid_x, int grid_z, int is_valid) {
    float world_x = grid_x * CELL_SIZE + CELL_SIZE/2;
    float world_z = grid_z * CELL_SIZE + CELL_SIZE/2;
    
    glPushMatrix();
    glTranslatef(world_x, 1.0f, world_z);
    
    // Translucent cube
    glEnable(GL_BLEND);
    glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
    
    if (is_valid) {
        glColor4f(0.0f, 1.0f, 0.0f, 0.3f); // Green ghost
    } else {
        glColor4f(1.0f, 0.0f, 0.0f, 0.3f); // Red ghost
    }
    
    draw_unit_geometry(dragged_card->card_id);
    
    // Wireframe outline
    glDisable(GL_BLEND);
    glLineWidth(2.0f);
    glColor3f(1.0f, 1.0f, 1.0f);
    draw_unit_wireframe(dragged_card->card_id);
    
    glPopMatrix();
}
```

---

## 10. CONWAY'S GAME OF LIFE INTEGRATION

### The Self-Reactive Map

**Core Rule**: Towns and structures affect each other's survival

```c
void update_town_ecology() {
    for (int i = 0; i < town_count; i++) {
        Town *t = &towns[i];
        
        // Count neighbors
        int friend_count = 0;
        int enemy_count = 0;
        int neutral_count = 0;
        
        for (int j = 0; j < town_count; j++) {
            if (i == j) continue;
            float dist = distance(t->x, t->z, towns[j].x, towns[j].z);
            if (dist < 3 * CELL_SIZE) { // Within 3 cells
                if (towns[j].alignment == t->alignment) friend_count++;
                else if (towns[j].alignment != NEUTRAL) enemy_count++;
                else neutral_count++;
            }
        }
        
        // Conway-inspired rules
        if (friend_count == 0 && enemy_count >= 2) {
            // Isolation death
            t->morale -= 20;
        }
        
        if (friend_count >= 3 && neutral_count >= 1) {
            // Overpopulation → spawn new town
            spawn_child_town(t, find_adjacent_empty_cell(t->x, t->z));
        }
        
        if (t->morale <= 0) {
            // Town dies, becomes ruins
            convert_to_ruins(t);
        }
    }
}
```

**Visual Feedback**:
- Healthy towns pulse cyan
- Dying towns flicker red
- Towns spawning children glow yellow
- Ruins remain as neutral structures (can be reclaimed)

---

## 11. NETWORKING ADAPTATION

### Packet Changes from FPS Base

**Keep**:
- Client-server authoritative model
- Command stuffing (redundancy)
- Lag compensation via history

**Add**:
- `PACKET_CARD_PLAY`: Client → Server card placement
- `PACKET_TECH_UNLOCK`: Server → All Clients tech progression
- `PACKET_QUEST_COMPLETE`: Server → Client quest rewards

**New Packet Structure**:
```c
typedef struct {
    unsigned char card_id;
    int grid_x, grid_z;
    unsigned int timestamp;
} CardPlayCmd;

typedef struct {
    unsigned char quest_id;
    unsigned char reward_card_id;
    int bonus_influence;
} QuestComplete;
```

### Server Simulation
- Runs full game state at 60 TPS
- Validates all card placements (anti-cheat)
- Broadcasts entity snapshots (units, structures, cell states)
- Handles AI for NPCs (creeps, pillagers, towns)

---

## 12. FULL FORK ADAPTATION GUIDE

### From FPS Engine → RTS Engine

**Keep**:
- SDL2 window management
- OpenGL immediate mode rendering
- Entity-component system (`PlayerState` → `Entity`)
- Network stack (sockets, packet handling)

**Remove**:
- First-person camera
- Weapon system (replace with unit behaviors)
- Jump/crouch physics (not relevant)

**Add**:
- Orthographic/isometric camera
- Grid-based spatial partitioning
- Card deck system
- Mouse → world raycast
- Cellular automata updater (runs every 2 sec)
- Quest tracker
- Tech tree state machine

### Key Files to Create

1. **`card_system.h`** → Card deck, hand management, cooldowns
2. **`grid.h`** → Cell automata logic, neighbor checks
3. **`entity_behaviors.h`** → Unit AI (aggro, kiting, targeting)
4. **`quest_system.h`** → Quest tracking, unlock conditions
5. **`tech_tree.h`** → Doctrine progression, card upgrades
6. **`mouse_input.h`** → Raycast, drag-drop, ghost preview

### Rendering Pipeline

```c
void render_frame() {
    // 1. 3D World (OpenGL 3D mode)
    setup_isometric_camera();
    draw_grid();
    draw_cells_with_automata_states();
    draw_all_units();
    draw_all_structures();
    draw_placement_ghost();
    
    // 2. 2D Overlay (OpenGL 2D mode)
    setup_2d_overlay();
    draw_card_hand();
    draw_tech_tree_indicator();
    draw_influence_bar();
    draw_quest_notifications();
}
```

---

## 13. EMERGENCE EXAMPLES

**Scenario 1: "The Cascade"**
- Player places Corruption Spire near 3 enemy towns
- Corruption spreads, towns flip to neutral
- Pillagers spawn, attack both players
- Enemy responds with Pyromancer
- Fire spreads to corruption → massive explosion
- Chain reaction wipes half the map

**Scenario 2: "The Living Wall"**
- Player builds 5 Grove Hearts in a line
- Verdant Behemoths form natural barrier
- Enemy tries to breach with Ravagers
- Towns behind the wall become super-loyal
- Wall slowly pushes forward via cell growth
- Enemy forced to flank or lose via attrition

**Scenario 3: "The Dragon Gambit"**
- Both players race to kill Dragon
- Player 1 deals most damage but pulls back
- Player 2 gets last hit, claims Dragon card
- Player 2 summons Dragon on Player 1's Nexus
- Player 1 uses Tide Caller + Warden to defend
- Dragon gets stuck in healing zone, eventually falls
- Player 1 steals the buff, counter-attacks

---

## 14. VISUAL IDENTITY SUMMARY

### Color Palette (Hex Codes)
- **Deep Space Blue** (Background): `#050514`
- **Hot Pink** (Player): `#FF00CC`
- **Acid Green** (Enemy): `#00FF66`
- **Cyan** (Neutral): `#00FFFF`
- **Blood Red** (Corruption): `#FF0000`
- **Electric Yellow** (Tech): `#FFFF00`
- **Matte Black** (Geometry Core): `#050505`

### Unit Silhouette Language
- **Bruisers**: Cubes + wide stance
- **Skirmishers**: Tall capsules + thin
- **Swarms**: Triangular shards
- **Casters**: Spheres + floating
- **Tanks**: Stacked cubes + bulk
- **Support**: Ribbons + flow

### UI Typography
- **Font**: Wireframe vector (like the existing `draw_char` function)
- **Style**: All caps, 2px line thickness
- **Color**: Cyan for info, Yellow for warnings, Red for errors

---

## FINAL HANDOFF CHECKLIST

✅ **16 Units** fully spec'd (stats, behaviors, upgrades)  
✅ **8 Structures** with spawning logic  
✅ **4 Town Types** with morale/flip rules  
✅ **3 Creep Camp Types** with loot tables  
✅ **Pillager Compound** ecology  
✅ **3 Tech Tree Doctrines** with 4 tiers each  
✅ **Quest System** with 6 unlockable quests  
✅ **Conway-inspired** map reactivity  
✅ **Mouse Input System** for card drag-drop  
✅ **Rendering Pipeline** (3D + 2D overlay)  
✅ **Network Packet Spec** (adapted from FPS)  
✅ **Art Direction** (Neon Brutalism, procedural colors)  
✅ **4 Game Modes** (Skirmish, Survival, 2v2, FFA)  

---

**This design is ready to code.**  
The game has **simple inputs** (drag cards), **deep strategy** (deck building + ecosystem warfare), and **infinite emergence** (cellular automata + autonomous agents).

It's **Clash Royale meets Conway's Game of Life**, rendered in **brutal low-poly neon**, running on **C99 + SDL2 + OpenGL immediate mode**.

Let me know if you want me to spec out the first vertical slice (e.g., "Militia + Outpost + 1 Town + basic grid in 3 days of code").