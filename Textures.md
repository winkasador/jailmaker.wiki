# Texture Specification
In order to load a texture in Jailbreak, you need to create a `.yml` file that tells it where it is.  
You can also supply extra metadata in regards to decryption.

> Loading textures without a `.yml` file is not possible, but is being [discussed](https://github.com/winkasador/jailmaker/issues/8).

| Property | Type | Description |
|-|-|-|
| path | Content Path | Where the file is |
| encryption | Encryption | The encryption system and key the file was encrypted with, if applicable |

```yml
path: Escapists|images/tiles_jungle.gif
encryption:
  mode: blowfish-compat
  key: mothking
```