Arguments between `<..>` are optional. When they are listed between `[..]` they're not.

#### Recipe-related

| Command | alias | permission | argument details / function |
|-|-|-|-|
| `/ceh viewer <page>` | `/recipes <page>` | craftenhance.view | Opens a recipes viewer by default. When `page` is specified, the viewer will open at that page. |
| `/ceh createrecipe <key> <permissions>` | none | craftenhance.edit | A recipe with key `key` and permission `permissions` will be created, and an editor will open. |
| `/ceh changekey [oldkey] [newkey]` | none | craftenhance.edit | This command will change the key of recipe with key `oldkey` to `newkey`. |
| `/ceh reload` | `/ceh rl` | craftenhance.edit | Reloads the plugin. | 
| `/ceh setpermission [key]` [new_perm] | none | craftenhance.edit | Sets the permission of recipe with key `key` to `new_perm`. |
| `/ceh specs [key]` | none | craftenhance.edit | Shows the specifications of the recipe with key `key`. |
| `/ceh cleanitemfile` | none | craftenhance.edit | Removes the unused items from `items.yml` |
| `/ceh disabler` | `/ceh disable` | craftenhance.edit | Opens the vanilla recipe disabler gui |

#### Item-creation-related
