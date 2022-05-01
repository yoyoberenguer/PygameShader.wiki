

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



## HORIZONTAL GRADIENT

```python


@cython.boundscheck(False)
@cython.wraparound(False)
@cython.nonecheck(False)
@cython.cdivision(True)
cpdef create_horizontal_gradient_1d(
        int value,
        tuple start_color=(255, 0, 0),
        tuple end_color=(0, 255, 0)
):
    """
    CREATE AN ARRAY FILLED WITH A GRADIENT COLOR  
    
    :param value      : integer; Size of the gradient 1d width
    :param start_color: tuple; Tuple containing the starting RGB color 
    :param end_color  : tuple; Tuple containing the RGB values of the final color
    :return           : numpy.ndarray 2D array shape (w, 3) of type uint8 (unsigned char) 
     containing all the pixels 
    """
    cdef:
        float [:] diff_ =  \
            numpy.array(end_color, dtype=float32) - \
            numpy.array(start_color, dtype=float32)
        float [::1] row = numpy.arange(value, dtype=float32) / (value - 1.0)
        unsigned char [:, ::1] rgb_gradient = empty((value, 3), dtype=uint8)
        float [3] start = numpy.array(start_color, dtype=float32)
        int i=0

    with nogil:
        for i in prange(value, schedule=SCHEDULE, num_threads=THREAD_NUMBER):
               rgb_gradient[i, 0] = <unsigned char>(start[0] + row[i] * diff_[0])
               rgb_gradient[i, 1] = <unsigned char>(start[1] + row[i] * diff_[1])
               rgb_gradient[i, 2] = <unsigned char>(start[2] + row[i] * diff_[2])

    return asarray(rgb_gradient)



@cython.boundscheck(False)
@cython.wraparound(False)
@cython.nonecheck(False)
@cython.cdivision(True)
cpdef object horizontal_grad3d(
        int width,
        int height,
        tuple start_color=(255, 0, 0),
        tuple end_color=(0, 255, 0)
):
    """
    CREATE A GRADIENT FROM TWO COLORS

    :param width      : integer; width of the new surface in pixels
    :param height     : integer; height of the new surface in pixels
    :param start_color: tuple; Value RGB, Starting color
    :param end_color  : tuple; value RGB, ending color or final color
    :return           : Surface; pygame.Surface format 24 bit 
    size width x height converted for fast blit
    """
    cdef:
        float [:] diff_ =  \
            numpy.array(end_color, dtype=float32) - \
            numpy.array(start_color, dtype=float32)
        float [::1] row = numpy.arange(width, dtype=float32) / (width - 1.0)
        unsigned char [:, :, ::1] rgb_gradient = empty((width, height, 3), dtype=uint8)
        float [3] start = numpy.array(start_color, dtype=float32)
        int i=0, j=0

    with nogil:
        for i in prange(width, schedule='static', num_threads=THREAD_NUMBER):
            for j in range(height):
               rgb_gradient[i, j, 0] = <unsigned char>(start[0] + row[i] * diff_[0])
               rgb_gradient[i, j, 1] = <unsigned char>(start[1] + row[i] * diff_[1])
               rgb_gradient[i, j, 2] = <unsigned char>(start[2] + row[i] * diff_[2])

    return make_surface(asarray(rgb_gradient)).convert()

```