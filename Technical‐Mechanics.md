# 🪴 Technical Mechanics & Code Integrations

Floraclysm runs on advanced, runtime-efficient Fabric API event registries. This page explains the underlying mechanics that give your plants their professional feel.

---

## 🔄 Random Placement Rotations
To prevent repetitive, unnatural grid lines across wide fields, all custom flowers hook into a dynamic blockstate array matrix layout. 
*   Every time a chunk loads or a player right-clicks a flower onto the soil, the engine assigns a random rotation flag choice (**0°, 90°, 180°, or 270°**).
*   This breaks the traditional north-facing flower lock, creating fluid, organic botanical arrangements across the terrain.

## 🏺 Flower Pot Registry Logic
Custom flowers connect directly into Minecraft’s global `POTTED_BY_BLOCK` interaction registry using explicit Java field accessibility mapping.
*   **Placing:** Right-clicking an empty vanilla Flower Pot while holding Jade Weep, Meadow Grace, or Lavender places a custom **Potted Block Variant** block state.
*   **Hitboxes:** The potted variations use anonymous block signatures that duplicate the precise rendering layout and compact collision boundaries of vanilla potted plants.
*   **Breaking / Drops:** Custom block loot tables feature a split dual-pool configuration block. Destroying a potted plant rolls both items simultaneously, dropping **one empty flower pot AND your specific custom flower** on the ground floor.
