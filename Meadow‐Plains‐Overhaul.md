# 🌾 Biome Overhaul: The Serene Meadow Plains

The Plains biome is enhanced into a scenic, peaceful meadowland by integrating native plant layers that naturally complement your wild Lavender fields.

---

## 🌸 White Flower Carpets
*   **Block Base:** Utilizes vanilla `pink_petals` properties under a custom asset rewrite.
*   **Behavior:** Natively supports multi-stage stacking blocks (1 to 4 flowers deep per tile). 
*   **Appearance:** Renders as beautiful, sprawling blankets of tiny white daisy heads, completely coating fields in white petal sheets.

## 🟢 Deep Moss Ground Patches
*   **Block Base:** Vanilla `moss_block`.
*   **Behavior:** Driven by a native vegetation patch algorithm. Instead of sitting awkwardly on top of grass like a plant, the features overwrite grass blocks entirely, bedding flush into the grass borders.

## 🍓 Wild Forageable Accents

### 🌿 Primitive Fern Spores
*   Sprinkles vanilla **Ferns** into the short grass layers. This breaks up repetitive terrain vectors with complex, feather-like foliage shapes.

### 🍒 Sweet Berry Bushes
*   Generates native **Sweet Berry Bushes** pre-set to their final fully-grown stage (`age=3`). This injects bright pops of forageable red berries across open clearings.

### 🌳 Rare Birch Landmarks
*   Injects a highly-restricted rarity filter calculation that occasionally grows isolated vanilla **Birch Trees** in wide open meadows. This provides beautiful, lonely landmarks without choking out the plains ecosystem.
