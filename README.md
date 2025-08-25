# QB-QuantumSupplier - Futuristic Drug Growing System

A complete QBCore script that adds a unique sci-fi themed drug growing operation to your FiveM server. Players can grow and process "Quantum Flora" - a fictional futuristic drug that requires scientific equipment and expertise.

## Features

🧬 **Unique Drug System**
- Completely fictional "Quantum Essence" drug
- Sci-fi themed with advanced equipment requirements
- Multi-stage growing process with realistic timers

⚡ **Advanced Mechanics**
- Plants need periodic energizing with energy cells
- Quantum stabilizers boost growth speed by 30%
- Time-of-day effects (faster growth at night)
- Weather effects (thunderstorms boost growth)

🔬 **Scientific Theme**
- Researcher NPC with professional dialogue
- Three research zones with specialized names
- High-tech equipment requirements

💰 **Balanced Economy**
- High barrier to entry ($1200+ for spores)
- Premium sell prices ($200 per essence)
- Two-step process: harvest raw matter → process into essence

## Installation

### 1. Download & Extract
Place the `qb-quantumsupplier` folder in your `resources/[qb]/` directory.

### 2. Add Items to QBCore
Copy the items from `shared/items.lua` into your `qb-core/shared/items.lua` file:

```lua
['quantum_spores'] = { ... },
['energy_cells'] = { ... },
['quantum_stabilizer'] = { ... },
['bio_container'] = { ... },
['extraction_kit'] = { ... },
['quantum_essence'] = { ... },
['raw_quantum_matter'] = { ... }
```

### 3. Add Images
Place these PNG files in your `qb-inventory/html/images/` folder:
- `quantum_spores.png`
- `energy_cells.png`
- `quantum_stabilizer.png`
- `bio_container.png`
- `extraction_kit.png`
- `quantum_essence.png`
- `raw_quantum_matter.png`

### 4. Start the Resource
Add to your `server.cfg`:
```
ensure qb-quantumsupplier
```

### 5. Restart Server
Restart your server or use `refresh` and `start qb-quantumsupplier` in console.

## Configuration

### Debug Mode
For testing, enable debug mode in `config.lua`:
```lua
Config.Debug = {
    enabled = true, -- Shows blips and zone outlines
    showBlips = true, -- Map blips for locations
    showZoneOutlines = true -- Green circles around growing zones
}
```

**For live server, set `enabled = false` to hide debug features.**

### Key Locations
- **Supplier NPC**: Island location at `vector4(-2165.78, 5197.63, 16.88, 101.33)`
- **Growing Zones**: Around `vector3(482.17, 5564.9, 789.56)`

### Customize Settings
Edit `config.lua` to adjust:
- Growth times
- Harvest yields
- Police alert chances
- Item prices
- Zone locations

## How to Use (Player Guide)

### Step 1: Visit the Supplier
- Find the yellow chemistry blip on your map
- Travel to the remote island location
- Talk to the scientist NPC

### Step 2: Buy Equipment
Purchase required items from the supplier:
- **Quantum Spores** ($1,200) - Seeds to plant
- **Bio-Containment Unit** ($2,000) - Required for planting
- **Energy Cells** ($300) - Keep plants energized
- **Quantum Stabilizer** ($800) - Speed up growth
- **Essence Extraction Kit** ($1,500) - Harvest plants

### Step 3: Find Growing Zones
- Look for the green objective blip on your map
- Travel to the research area coordinates
- Find the green circular zones (if debug enabled)

### Step 4: Plant Quantum Spores
- Stand inside a growing zone
- Use Quantum Spores from inventory
- Requires: 1x Quantum Spores + 1x Bio-Containment Unit

### Step 5: Maintain Plants
- **Energize** plants every 8 minutes with Energy Cells
- **Apply Stabilizer** for 30% faster growth (one-time use)
- **Monitor** plant stages: Spore → Growing → Mature

### Step 6: Harvest & Process
- Use Extraction Kit on mature plants to get Raw Quantum Matter
- Return to supplier NPC
- Process 2x Raw Matter into 1x Quantum Essence
- Sell Quantum Essence for $200 each

## Plant Growth System

### Growth Stages
1. **Spore** (0-40% of growth time)
2. **Growing** (40-100% of growth time) 
3. **Mature** (Ready for harvest)

### Growth Time
- **Base time**: 20 minutes
- **With Stabilizer**: 14 minutes (30% faster)
- **Night time**: Additional 20% boost
- **Thunderstorms**: Additional 25% boost

### Maintenance
- Plants need energy cells every 8 minutes
- Without energy, plants grow slower
- Stabilizer can only be applied once per plant

## Economy Guide

### Investment Required
- **Minimum startup**: ~$4,700
  - 1x Quantum Spores ($1,200)
  - 1x Bio-Container ($2,000)
  - 1x Extraction Kit ($1,500)

### Profit Potential
- **Per plant**: 2-4x Raw Matter → 1-2x Essence → $200-400
- **With stabilizer**: Faster turnaround
- **Max plants**: 8 per player across all zones

### Risk vs Reward
- **High barrier to entry** prevents server flooding
- **Police alerts** on harvest (12% chance)
- **Weather damage** possible during storms
- **Premium pricing** rewards dedicated players

## Police Integration

### Alert System
- 12% chance of police alert on plant harvest
- Requires minimum 1 cop online
- Alert message: "Unusual energy readings detected"
- Coordinates sent to police for investigation

### Roleplay Opportunities
- **Drug raids** on growing operations
- **Equipment seizures** (expensive to replace)
- **Undercover operations** at supplier location
- **Scientific investigation** storylines

## Troubleshooting

### Common Issues

**Plants not spawning?**
- Check that qb-target is installed and working
- Verify you're in a designated growing zone
- Ensure you have required items

**Can't interact with NPC?**
- Make sure qb-target is running
- Check if NPC spawned correctly
- Try restarting the resource

**Items not working?**
- Verify items are added to qb-core/shared/items.lua
- Check item images are in inventory folder
- Restart qb-core after adding items

**Database errors?**
- Ensure oxmysql is running
- Check MySQL connection
- Database table creates automatically

### Debug Commands
Enable debug mode and look for:
- Green circles around growing zones
- Map blips for both locations
- Console errors for additional info

## Support & Customization

### Customizing the Script
- **Change locations**: Edit coordinates in `config.lua`
- **Adjust economy**: Modify prices and yields
- **Add more zones**: Extend `Config.GrowingZones` array
- **Change NPC**: Update model and scenario in config

### Compatible With
- QBCore Framework
- qb-target
- qb-inventory
- qb-menu
- Any police job system

### Performance
- Optimized for minimal server impact
- Plants only check growth every 2 minutes
- Clean resource cleanup on stop
- Efficient database queries

## Credits

Created for QBCore Framework
- Requires qb-core, qb-target, qb-inventory
- Compatible with most QBCore servers
- Designed for balanced gameplay

---

*For support or questions, refer to your server's development team or QBCore community resources.*
