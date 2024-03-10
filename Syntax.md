The syntax in CatSh is... weird... to say the least but anyways heres how you use the language!

# sprites:
sprites are initialized by a colon (`:`) then a sprite name without quotes. ("Stage" will initialize the backdrop "sprite". note that you shall only have one sprite named Stage otherwise your scratch project wont import.). all the blocks are read after the sprite name and dot (`.`)

sprites are ended with a semicolon (`;`). this is to indicate that this sprite has no more code in that sprite and you can create new sprites.
## example code:
```
:sprite1.
 - blocks here -
;
```

# blocks:
## special blocks:
special blocks include the `import` and `define` block.
### define
the define block is a special block to define a variable or a list.
Usage:
`{define var/list varname = default_value}
### import
the import block is a really IMPORTant (haha) block that imports assets
Usage:
{import png/svg/wav "path goes here"}
## normal blocks:
normal blocks are blocks that will actually be visible in scratch. as you might've seen blocks are initialized with a curly bracket (`{`) and then you need to specify the blocks parent and child ids (ids starting with one, they're global meaning they dont depend on the number of blocks in the sprite.) the id can be -1 (meaning no block id) or a positive integer. then you need to supply the blocks... (bro im so tired its 12am i should be asleep rn. gn)