
## HORIZONTAL GLITCH

```python

horizontal_glitch(
        object surface_,
        float rad1_,
        float frequency_,
        float amplitude_
)
    """
    SHADER GLITCH EFFECT

    Deform the pygame display to create a glitch effect

    :param surface_  : pygame.Surface; compatible 24 - 32 bit 
    :param rad1_     : float; Angle in radians, this value control the angle variation over the time
    :param frequency_: float; signal frequency, factor that amplify the angle variation
    :param amplitude_: float; cos amplitude value
    :return: void
    """
```

e.g: 

```python
horizontal_glitch(image, 0.5, 0.08, FRAME % 20)
```

`demo`
https://www.youtube.com/watch?v=XgLF2BWP0Rs#t=1m51s  --> `at 1 min 51 secs`

*** 

## BRIGHT PASS FILTER

```python

bpf(object surface_, int threshold = 128)
    """
    
    SHADER BRIGHT PASS FILTER (INPLACE)

    Conserve only the brightest pixels in a surface
    This algorithm is extensively used for BLOOM effect

    :param surface_ : pygame.Surface; compatible 24 - 32 bit 
    :param threshold: integer; Bright pass threshold default 128
    :return: void 
    """
```

e.g:

```python
bpf(surface, 128)
```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_BPF.jpg)  
 
***

## BLOOM EFFECT

```python

bloom(object surface_, int threshold_, bint fast_=False)
    """
    
    CREATE A BLOOM EFFECT

    * Surface must be a pygame Surface 24-32 bit format

    :param surface_     : pygame.Surface; Game display or texture
    :param threshold_   : integer; Threshold value uint8 in range [0 ... 255].
                          The threshold value is used by a bright
                          pass filter to determine the bright pixels above the given threshold.
                          Below 128 the bloom effect will be more
                          noticeable and above 128 a bit less.
    :param fast_        : bool; True | False; If True the bloom effect will be approximated
                          and only the x16 subsurface
                          will be processed to maximize the overall processing time, 
                          default is False).
    :return             : void
    
    """

```

e.g:

```python

bloom(surface, 64, fast_=False)

# for best performances fast_=True
bloom(surface, 64, fast_=True)

```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_BLOOM.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_BLOOM1.jpg) 

***

## BLOOM FOR ANIMATIONS

```python

shader_bloom_fast1(
        object surface_,
        unsigned short int smooth_ = 3,
        unsigned int threshold_ = 0,
        unsigned short int flag_ = BLEND_RGB_ADD,
        bint saturation_ = False
)
    """
    BLOOM EFFECT (SIMPLIFY VERSION) 
    
    This version is compatible with moving object in the display.
    
    The other bloom versions cause the bloom effect to be offset from each moving 
    object(s) in the scene due to the texture re-scaling (down sampling algorithm) 
    of each sub-surfaces. This version is designed to work with any moving objects within 
    the display without giving any offset.
    
    The quantity of bloom can be adjust with the bright pass filter threshold
     (variable threshold_). The variable threshold control the bloom effect intensity
    a low value e.g threshold_=0 will provide the highest bloom effect. 
    
    The smooth factor will help to spread the light homogeneously around the objects. 
    A large number of smooth will cast the bloom over the entire scene and diminished 
    the overall bloom effect, while a small value will pixelate the halo around objects 
    but will generate the brightest effect on objects. 
    When smooth is below 3, the halo appear to be slightly pixelated. 
    
    You can use the saturation to generate saturated colors within the bloom effect. The saturation
    effect improve the display color and provide a very aesthetic and vivid coloration 
    
    The flag can be used to create different special effects.
    The default value is pygame.BLEND_RGB_ADD and allow to blend the bloom with the display. 
    You can also use any of the other pygame flags such as BLEND_RGB_MAX, BLEND_RGB_SUB etc to 
    change the effect overall aspect.
    
    The bloom effect is applied inplace. 
    
    :param surface_    : pygame.Surface; compatible 32-24 bit containing RGB pixel values 
    :param smooth_     : integer; Smooth the hallow default 3 (Gaussian kernel)
    :param threshold_  : integer; BPF threshold default 20
    :param flag_       : integer; pygame flag to use (default is BLEND_RGB_ADD)
    :param saturation_ : bool; True | False include saturation effect to the halo  
    :return            : void 
    """
    
   

```

e.g:

```python
shader_bloom_fast1(SCREEN, smooth_=5, threshold_=0, flag_=pygame.BLEND_RGB_ADD, saturation_=False)

```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/bloom_object0.png)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/bloom_object1.png)  

***



## FISHEYE LENS

```python

fisheye_footprint(int w, int h)

    """
    CREATE A FISHEYE MODEL 

    :param w: integer; width of the fisheye model
    :param h: integer; height of the fisheye model
    :return: Return a numpy.ndarray type (w, h, 2) representing the fisheye model (coordinates
    of all surface pixels passing through the fisheye lens model)
    """  
```

*** 

```python

fisheye(
        object surface_, unsigned int [:, :, :] fisheye_model)
    """
    THIS SHADER CAN BE USE TO DISPLAY THE GAME THROUGH A LENS EFFECT

    Display a fisheye effect in real time given a surface referencing the
    pixels RGB. 

    In order to accomplish a real time calculation, 
    this algorithm is using a pre-calculated transformation stored
    in the array fisheye_model.
    
    The function shader_fisheye24_footprint_c has to be called prior
    shader_fisheye24_inplace_c in order to store the transformation values.

    This shader can be applied directly to the pygame display

    :param fisheye_model    : numpy.ndarray shape (width, height, 2) int32, fisheye model
    containing the pixels
    coordinates after the fisheye transformation
    :return                 : void
    
    :param surface_      : pygame.Surface; compatible 24 - 32 bit 
    :param fisheye_model : numpy.ndarray or cython memoryview shape (width, height, 2) int32, 
                           fisheye model containing the pixels
    :return: void 
    """

e.g:


```python
fisheye_model = fisheye_footprint(WIDTH+1,  HEIGHT+1)
fisheye(IMAGE, fisheye_model)
```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_FISHEYE.jpg)  

***

## TV SCAN 

```python

tv_scan(surface_, int space=5)
    """
    
    SHADER CREATING A TV SCANLINE EFFECT ON PYGAME SURFACE

    The space between each scanline can by adjusted with the space value.
    The scanline intensity/colors is lower that the original image

    :param surface_     : pygame.Surface compatible 24-32 bit 
    :param space        : integer; space between the lines
    :return             : void
    
    """
```

e.g:

```python
tv_scan(IMAGE)
tv_scan(IMAGE, 20)
```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_TVSCAN.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_TVSCAN1.jpg) 