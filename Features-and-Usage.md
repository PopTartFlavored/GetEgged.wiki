GetEgged allows players to capture mobs into spawn eggs while preserving important data such as names, age, tamed status, variants, colors, and horse stats.

> ⚠️ **Note:** GetEgged is under active development. Behavior and features may change between versions.

---

## ⚙️ Usage

1. **Obtaining the Egging Tool**
   - Use the command:  
     ```text
     /getegged get
     ```
     - Players with permission `getegged.get` can obtain the tool.

   - Giving another player the egging tool:  
     ```text
     /getegged give <player>
     ```
     - Player with permission `getegged.give` can give the tool to other players.

2. **Egging a Mob**
   - Right-click a mob with the egging tool to store it in a spawn egg.
   - The tool usage behavior depends on the configured `mode`:
     - Unlimited (NONE), limited durability (DURABILITY), or consumed per use (CONSUME).

3. **Economy Costs**
   - When economy is enabled (`economy.enabled: true`):
     - Players must have sufficient funds to egg mobs.
     - Costs are based on entity category:
       - Animals – `animals-price`
       - Monsters – `monsters-price`
       - Golems – `golems-price`
       - Villagers – `villager-price`
       - Default – `default-price`
   - Players with `getegged.economybypass` bypass costs.

4. **Permissions**
   - Permissions control who can egg which mobs (see [Permissions Wiki](Permissions)).
   - Tamed mob protection:
     - Players cannot egg tamed mobs belonging to other players unless they have `getegged.tamed` or `allow-tamed-egging` is enabled in config.

---

## ⚠️ Known Limitations

- Villager profession and trades are not yet restored.
- Entities with inventories (except saddles and horse armor) cannot be egged.

---

## 📝 Notes

- Egging tool settings (`material`, `name`, `lore`) are fully configurable in `config.yml`.
- Always use `/getegged reload` after changing config values. Economy toggle changes require a server restart.
- The plugin preserves mob data such as names, age, tamed status, variants, colors, and horse stats.
