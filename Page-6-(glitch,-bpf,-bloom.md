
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
https://www.youtube.com/watch?v=XgLF2BWP0Rs  --> `at 1 min 50 secs`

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

bloom(surface, 64, fast_=True)

```

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_BLOOM.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_BLOOM1.jpg) 

***
