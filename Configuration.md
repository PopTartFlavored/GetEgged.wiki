# Configuration

GetEgged is fully configurable via its `config.yml` file. Below is a breakdown of the key settings available in version 0.9.

> ⚠️ **Note:** All changes to the config require a `/getegged reload` to take effect.  
Economy enabled change requires a server restart.

---

## Egging Tool Settings

- **`material`**  
  Type: `string`  
  Default: `"SLIME_BALL"`  
  Material name used for egging tool.

- **`name`**  
  Type: `string`  
  Default: `Egging Tool`  
  Custom name for egging tool  

- **`lore`**  
  Type: `string`  
  Default: `"Right click me on a mob to turn it into a spawn egg."`  
  Custom lore added to egging tool

---

# Usage settings

- **`mode`**  
  Type: `string`  
  Default: `NONE`  
  Set to `NONE, DURABILITY, or CONSUME` to choose which usage mode you want    
  `NONE` - Unlimited uses on egging tool  
  `DURABILITY` - Set number of uses on egging tool (set by max-uses)  
  `CONSUME` - One use per egging tool  

- **`durability.max-uses`**  
  Type: `int`  
  Default: `25`  
  Max number of uses for egging tool when usage mode set to `DURABILITY`. Ignored if mode set to anything else.

---

# Egging Settings

These settings set how and what is allowed in the egging process  

- **`allow-taming-egged`**  
 Type: 'boolean'  
 Default: 'false'  
 Toggles if everyone is allowed to egg other player's tamed entities

- **`economy.enabled`**  
  Type: 'boolean'  
  default: 'false'  
  Toggles economy usage  

- **`default-price`**  
  Type: 'double'  
  default: '100.00'  
  Default/Fallback price  

- **`animals-price`**  
  Type: 'double'  
  default: '100.00'  
  Price of entities using animal permissions

- **`monsters-price`**  
  Type: 'double'  
  default: '500.00'  
  Price of entities using monster permissions

- **`golems-price`**  
  Type: 'double'  
  default: '250.00'  
  Price of entities using golem permissions

- **`villager-price`**  
  Type: 'double'  
  default: '250.00'  
  Price of entities using villager permissions

---

## Default `config.yml`

```yaml
egging-item:
  material: SLIME_BALL
  name: "Egging Tool"
  lore: "Right click me on a mob to turn it into a spawn egg."
  enchant-glow: true

  usage:
    # NONE = Unlimited uses on egging tool
    # CONSUME = One use per egging tool
    # DURABILITY = Set number of uses on egging tool
    mode: NONE # DURABILITY | CONSUME | NONE

    # Only used when mode is set to DURABILITY ignored otherwise
    durability:
      max-uses: 25


egging:
  # true/false for everyone to be able to egg other players tamed mobs.
  allow-tamed-egging: false

  economy:
    enabled: false
    # Default/fallback price
    default-price: 100.00
    # Price of entities using animal permissions
    animals-price: 100.00
    # Price of entities using monster permissions
    monsters-price: 500.00
    # Price of entities using golem permissions
    golems-price: 250.00
    # Price of entities using villager permission
    villager-price: 250.00
