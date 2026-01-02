# Permissions

GetEgged uses a permission-based system to control which mobs players can capture.

## Core Permissions

- **`getegged.get`**  
  Allows use of the `/getegged get` command to obtain the capture item.
- **`getegged.give`**  
   Allows use of the `/getegged give <player>` command to give the capture item to another player.

---

## Animal Permissions

- **`getegged.animal.<MOB>`**  
  Allows capturing a specific animal mob.  
  Example:
**`getegged.animal.SHEEP`**

- **`getegged.animal.*`**  
Allows capturing **all** animal mobs.

---

## Monster Permissions

- **`getegged.monster.<MOB>`**  
Allows capturing a specific monster mob.  
Example:
**`getegged.monster.ZOMBIE`**


- **`getegged.monster.*`**  
Allows capturing **all** monster mobs.

---

## Golem Permissions

- **`getegged.golem.<MOB>`**  
Allows capturing a specific golem mob.  
Example:
**`getegged.golem.IRON_GOLEM`**


- **`getegged.golem.*`**  
Allows capturing **all** golem mobs.

---

## Notes

- `<MOB>` **must be fully capitalized**  
(Matches Bukkit `EntityType` names)

- Examples:

**`getegged.animal.PIG`,
`getegged.monster.SKELETON`,
`getegged.golem.SNOW_GOLEM`**

---

## Admin Permissions

-**`getegged.reload`**  
    Allows use of `/getegged reload` command to reload the config file.
***