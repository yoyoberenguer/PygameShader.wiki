

## EMBOSS

```python

emboss(object surface_, unsigned int flag=0)
    """
    EMBOSS A PYGAME SURFACE 
    
    :param surface_: pygame.Surface; compatible 24-32 bit
    :param flag    : integer; special pygame flag such as BLEND_RGB_ADD, BLEND_RGB_MULT etc
    :return        : void
    """
```

e.g:

```python
emboss(surface)
```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat.png)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat_EMBOSS.jpg)  


## PALETTE CHANGE

```python
palette_change(
        object surface_,
        object palette_)
    """
    CHANGE AN IMAGE BY CHANGING THE COLOR PALETTE 
    
    LIST_PALETTES contains all the palettes available
    in the project.
    
    e.g: 
    from PygameShader.Palette import LIST_PALETTES
    print(LIST_PALETTES.keys())
    
    :param surface_: pygame.Surface; 
    :param palette_: numpy.ndarray containing all the RGB color values 
    :return: void
    """

```

e.g:

`List all the available palettes`
```python
from PygameShader.Palette import LIST_PALETTES
print(LIST_PALETTES.keys())

palette_change(IMAGE, PICO_8_CUSTOM)
```
|                                           IMAGE                                                                  | PALETTE          |
| -----------------------------------------------------------------------------------------------------------------|------------------|
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Parrot.png)                 | ORIGINAL         |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/parrot_AMSTRAD_CPC.png)     | CPC              |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/parrot_APPLE_II.png)        | APPLE            |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/parrot_CGA_MODE4_HIGH.png)  | CGA              |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/parrot_COMMODORE_64.png)    | COMMODORE 64     |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/parrot_PICO_8_CUSTOM.png)   | PICO 8           |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/parrot_TO7.png)             | TO7              |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/parrot_ZX_SPECTRUM.png)     | ZX SPECTRUM      |