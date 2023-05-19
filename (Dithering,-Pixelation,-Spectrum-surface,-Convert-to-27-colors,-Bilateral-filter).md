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
surf = dithering(surface_)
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
cpdef inline void convert_27colors(object surface_)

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


## BILATERAL FILTER

```python
bilateral(object image, float sigma_s, float sigma_i)
    """
    A bilateral filter is a non-linear, edge-preserving, and noise-reducing
    smoothing filter for images. It replaces the intensity of each pixel with a
    weighted average of intensity values from nearby pixels. This weight can be
    based on a Gaussian distribution.

    Here, the normalization factor and the range weight are new terms added to 
    the previous equation. sigma_s  denotes the spatial extent of the kernel, i.e. 
    the size of the neighborhood, and sigma_r  denotes the minimum amplitude of an edge.
    It ensures that only those pixels with intensity values similar to that of the
    central pixel are considered for blurring, while sharp intensity changes are maintained.
    The smaller the value of sigma_i ( or sigma_r), the sharper the edge. As sigma_r  tends to 
    infinity, the equation tends to a Gaussian blur.
       
    e.g:
    
    bilateral(surface, sigma_s = 16, sigma_i = 18)
    
    :param image: Surface, Pygame Surface format 24-32 bit format (alpha channel will be ignored)
    
    :param sigma_s: float sigma_s : Spatial extent of the kernel, size of the 
    considered neighborhood
    
    :param sigma_i: float sigma_i (also call sigma_r) range kernel, minimum amplitude of an edge.
    
    :return: return a filtered Surface
    """

```

e.g:

```python
bilateral(surface, sigma_s = 16, sigma_i = 18)
```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat.png)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/cat_BILATERAL.png)
