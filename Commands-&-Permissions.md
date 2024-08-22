# Commands & Permissions

This page details the commands available in **[Your Project Name]** and the associated permissions required to use them. Understanding these commands and permissions will help you manage your server effectively and control access to different plugin features.

## Commands

Below is a list of all the commands available in the plugin, along with their descriptions and usage examples.

### `/bee`

- **Description:** Primary command to interact with the plugin's bee-related features.
- **Usage:** `/bee [subcommand]`
- **Subcommands:**
  - `/bee give`  
    **Description:** Give all stuff of plugin.
      - `/bee give tools <tools>`  
      **Description:** Give tools of plugin.
      **Exemple:** `/bee give tools bee_jar`.
      - `/bee give bee <beetype>`  
      **Description:** Give bee spawn egg of plugin.
      **Exemple:** `/bee give bee andesite_bee`.
      - `/bee give beehive <upgrade>`  
      **Description:** Give beehive item of plugin.
      **Exemple:** `/bee give beehive upgrade_1`.
  - `/bee summon <type> [<baby>] [<nectar>]`  
    **Description:** Summon bee of plugin.
    **Exemple:** `/bee summon cobblestone_bee true false`.

## Permissions

Permissions allow you to control which players have access to specific commands and features. Below is a list of permissions associated with each command and their recommended default access levels.

### `ressourcefulbeeslike.command.give`

- **Description:** Grants access to the `/bee give` command and its subcommands.
- **Sub-Permissions:**
  - `ressourcefulbeeslike.command.give.tools`  
    **Description:** Allows use bee give tools command.
  - `ressourcefulbeeslike.command.give.beetype`  
    **Description:** Allows use bee give beetype command.
  - `ressourcefulbeeslike.command.give.beehive`  
    **Description:** Allows use bee give beehive command.

### `ressourcefulbeeslike.command.summon`

- **Description:** Grants access to the `/bee summon` command.

## Summary

By configuring the appropriate permissions, you can control who has access to the powerful commands provided by **ResourcefulBeesLike**. Ensure that permissions are assigned according to the roles and responsibilities of the players on your server.
