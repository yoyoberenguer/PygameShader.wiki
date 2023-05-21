

## EMBOSS

```python

emboss(object surface_, unsigned int flag=0)
    """
    EMBOSS A PYGAME SURFACE 
    
    :param surface_: pygame.Surface; compatible 24-32 bit
    :param flag    : integer; special pygame flag such as BLEND_RGB_ADD, BLEND_RGB_MULT etc
    :return        : pygame.Surface; Emboss effect 
    """
```

e.g:

```python
surf = emboss(surface)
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
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1.png)                | ORIGINAL         |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_AAP64.png)           | AAP64            |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_AAPSPLENDOR128.png)  | AAPSLENDOR128    |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_APOLLO.png)          | APOLLO           |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_FAMICUBE.png)        | FAMICUBE         |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_FUNKYFUTURE.png)     | FUNKYFUTURE      |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_IRIDESCENTCRYSTAL.png) | IRIDESCENTCRYSTAL |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_LOSPEC500.png)       | LOSPEC500        |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_SILVER.png)          | SILVER           |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_TWILIOQUEST76.png)   | TWILIOQUEST76    |
| ![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/image_1_VINIK24.png)         | VINIK24          |


## HORIZONTAL GRADIENT

```python
create_horizontal_gradient_1d(
        int value,
        tuple start_color=(255, 0, 0),
        tuple end_color=(0, 255, 0)
)
    """
    CREATE AN ARRAY FILLED WITH A GRADIENT COLOR  
    
    :param value      : integer; Size of the gradient 1d width
    :param start_color: tuple; Tuple containing the starting RGB color 
    :param end_color  : tuple; Tuple containing the RGB values of the final color
    :return           : numpy.ndarray 2D array shape (w, 3) of type uint8 (unsigned char) 
     containing all the pixels 
    """
```


```python
horizontal_grad3d(
        int width,
        int height,
        tuple start_color=(255, 0, 0),
        tuple end_color=(0, 255, 0)
)
    """
    CREATE A GRADIENT FROM TWO COLORS

    :param width      : integer; width of the new surface in pixels
    :param height     : integer; height of the new surface in pixels
    :param start_color: tuple; Value RGB, Starting color
    :param end_color  : tuple; value RGB, ending color or final color
    :return           : Surface; pygame.Surface format 24 bit 
    size width x height converted for fast blit
    """
```

