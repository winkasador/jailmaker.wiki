# Mod Manifest Specification
**A mod manifest is the main file of a mod which specifies what content the mod adds, and also some metadata about who made it.**

Find below a list of all entries that can be put into a mod manifest.

| Property | Type | Description |
|-|-|-|
| id | String | The unique ID your mod uses, this will be used in content paths internally. |
| type | ModType | What kind of mod this is. Either 'mod' or 'utility'. Utility mods cannot be played, but provide content.
| authors | List<CreditedUser> | A list of people who made the mod alongside their social media links.
| credits | List<CreditedUser> | A list of people whose work was used in the mod, alongside links to their social media
| macros | Dictionary | Shorthands that can be used in filepaths, and will be replaced by the full path when loaded

### Example
```yml
id: escapists
type: mod
authors:
  - name: Winkassador!
    links: [https://github.com/winkasador/]
credits:
  - name: Mouldy Toof Studios
  - name: Team17
    links: [https://www.team17.com/]

macros:
  Escapists: C:/Program Files (x86)/Steam/steamapps/common/The Escapists/Data/

content:
  tileset: [Content|Data/Tilesets]
  image: [Content|Data/Textures]
  sound: [Content|Data/Sounds]
  bindings: [Content|Data/Bindings]
```