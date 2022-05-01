## DITHERING 

```python
dithering(object surface_, int factor_=2)

    """
    Dithering is used in computer graphics to create the illusion of "color depth" in images with
    a limited color palette - a technique also known as color quantization. In a dithered image,
    colors that are not available in the palette are approximated by a diffusion of colored pixels
    from within the available palette. The human eye perceives the diffusion as a mixture of 
    the colors within it (see color vision). Dithered images, particularly those with relatively
     few colors, can often be distinguished by a characteristic graininess or speckled appearance
    
    Take a Pygame surface as argument format 24-32 bit and convert it to a 3d array format 
    (w, h, 3) type float (float32, single precision). 
    As the image is converted to a different data type format (uint8 to float32), 
    the transformation cannot be applied inplace. The image returned by the method dithering 
    is a copy of the original image.   
    
    :param surface_: Pygame surface format 24-32 bit 
    :param factor_ : integer; Value must be > 1 otherwise an exception will be thrown 
    :return        : Surface; 
    
    """
```

e.g:

```python
dithering(surface_)
```


![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat.png)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat_DITHERING2.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat_DITHERING.jpg)


```python
dithering_int(object surface_, int factor_=2)
    """
    Dithering is used in computer graphics to create the illusion of "color depth" in images with
    a limited color palette - a technique also known as color quantization. In a dithered image,
    colors that are not available in the palette are approximated by a diffusion of colored pixels
    from within the available palette. The human eye perceives the diffusion as a mixture of 
    the colors within it (see color vision). Dithered images, particularly those with relatively
     few colors, can often be distinguished by a characteristic graininess or speckled appearance

    Take a pygame surface as argument format 24-32 bit and convert it to a 3d array format 
    (w, h, 3) type float (float32, single precision). 
    As the image is converted to a different data type format (uint8 to float32), 
     
    *This transformation can be applied inplace.*

    :param surface_: Pygame surface format 24-32 bit 
    :param factor_ : integer; Value must be > 1 otherwise an exception will be thrown 
    :return        : void; 

    """
```

e.g:

```python
dithering_int_c(surface_)
```

## PIXELATION

```python
pixelation(object surface_)
    """
    Pixelate a pygame.Surface 
    
    This method cannot be used for the game display as the change 
    is applied in a new Surface
    
    :param surface_: pygame.Surface; 
    :return: pixelated surface
    """
```

e.g:

```python
pixelation(surface)
```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat.png)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat_PIXELATE.jpg)


## SPECTRUM SURFACE

```python

spectrum(int width, int height, float gamma=1.0)
    """
    CREATE A PYGAME SURFACE DISPLAYING THE LIGHT SPECTRUM 380-750 nm

    Color   Wavelength(nm) Frequency(THz)
    Red     620-750        484-400
    Orange  590-620        508-484
    Yellow  570-590        526-508
    Green   495-570        606-526
    Blue    450-495        668-606
    Violet  380-450        789-668

    :param width: integer; width of the image
    :param height: integer; height of the image
    :param gamma: float; gamma value 
    :return: Return a pygame surface 24-bit (width, height) converted for fast 
    blit 

    """
```

e.g

```python
spectrum(width, height, gamma)
```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/SPECTRUM.png)


## CONVERT TO 27 COLORS

```python


@cython.boundscheck(False)
@cython.wraparound(False)
@cython.nonecheck(False)
@cython.cdivision(True)
cpdef inline void convert_27colors(object surface_):

    """
    THIS ALGORITHM CONVERT AN IMAGE USING 27 COLORS ONLY

    :param surface_: numpy.ndarray; containing the pixels RGB. Array shape (w, h, 3)  
    :return: void 
    """
```

e.g:

```python
    convert_27colors_c(array_)
```
