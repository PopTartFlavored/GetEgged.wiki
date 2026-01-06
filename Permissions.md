# Permissions

GetEgged uses a permission-based system to control which mobs players can egg.

## Core Permissions

- **`getegged.get`**  
  Allows use of the `/getegged get` command to obtain the egging tool.
- **`getegged.give`**  
  Allows use of the `/getegged give <player>` command to give the egging tool to another player.

---

## Animal Permissions

- **`getegged.animal.<MOB>`**  
  Allows egging a specific animal mob.  
  Example: **`getegged.animal.SHEEP`**

- **`getegged.animal.*`**  
  Allows egging **all** animal mobs.

---

## Monster Permissions

- **`getegged.monster.<MOB>`**  
  Allows egging a specific monster mob.  
  Example: **`getegged.monster.ZOMBIE`**

- **`getegged.monster.*`**  
  Allows egging **all** monster mobs.

---

## Golem Permissions

- **`getegged.golem.<MOB>`**  
  Allows egging a specific golem mob.  
  Example: **`getegged.golem.IRON_GOLEM`**

- **`getegged.golem.*`**  
  Allows egging **all** golem mobs.

---

## Villager Permissions

- **`getegged.villager.<MOB>`**  
  Allows egging a specific villager type (VILLAGER and WANDERING_TRADER).  
  Example: **`getegged.villager.VILLAGER`**

- **`getegged.villager.*`**  
  Allows egging **all** villager types.

---

## Notes

- `<MOB>` **must be fully capitalized**  
  (Matches Bukkit `EntityType` names)

- Examples:  
  **`getegged.animal.PIG`**,  
  **`getegged.monster.SKELETON`**,  
  **`getegged.golem.SNOW_GOLEM`**

- Using `*` grants permission for all mobs in that category and overrides specific mob permissions.

---

## Bypass Permissions

- **`getegged.tamed`**  
  Allows egging of other players' tamed entities

- **`getegged.economybypass`**  
  Allows bypass of economy withdrawals when egging an entity

- **`getegged.usagebypass`**  
  Allows bypass of egging tool usage/consumption

---

## Admin Permissions

- **`getegged.reload`**  
  Allows use of `/getegged reload` command to reload the config file.
