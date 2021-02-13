# Command configuration
Commands can be created, either using scripts or by using template-able command types in `commands.yml`

The available command types are `script` and `image`.

An example `script` command
```yaml
help:
  type: script
  path: commands/misc/help.js
  category: Misc
  description: "Shows the list of commands"
```

An example `image` command
```yaml
blur:
  type: image
  library: magick
  r: (input:0) || 8
  r_type: int>0
  list:
    - blur:
        params:
          - (r)
  title: Blur
  category: Image
  description: "Blurs the supplied image (usage: `blur [amount = 0+]`)"
```

### Script commands
The most versatile but also most complex command creation method.
In the config script commands do not have many options.
```yaml
name: # Can be changed to any string
  type: script
  path: # Path to the js file
  category: # Category to be shown under in the default help command
  description: # Description to be shown in the default help command
```

### Image commands
Image commands are used when a command utilises Jimp or GraphicsMagick/ImageMagick processing but requires no extra code
They are simple to set up
```yaml
name: # Can be changed to any string
  type: image
  library: # String,, either "jimp" or "magick"
  r: (input:0) || 8
  r_type: int
  list:
    - pixelate:
        params:
          - (r)
  title: Blur
  category: Image
  description: "Pixelates the supplied image (usage: `pixelate [amount = 0+]`)"
```