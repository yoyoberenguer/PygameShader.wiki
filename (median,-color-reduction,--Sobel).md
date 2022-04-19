
## MEDIAN GREYSCALE 

```python

median_grayscale(surface_, kernel_size_=2) -> void

    """

    SHADER MEDIAN FILTER (GRAYSCALE)
 
    :param surface_: pygame.Surface; compatible 24 - 32 bit with or without alpha layer
    :param kernel_size_: integer; Kernel size (must be > 0), default value = 2
    :return: void 
    """

```
This shader cannot be used for real time rendering as the performance of the algorithm is not
satisfactory. The algorithm can be use offline to change surfaces or textures

The surface is compatible 24 - 32 bit with or without alpha layer
    
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_MEDIA_G.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_MEDIA_G8.jpg)

***

## MEDIAN AVG 

```python

median_avg(surface_, kernel_size_=2) -> void

    """
    
    :param surface_: pygame.Surface; compatible 24 - 32 bit with or without alpha layer
    :param kernel_size_: integer; Kernel size (must be > 0), default value = 2
    :return: void 
    """
```

SHADER MEDIAN FILTER (AVERAGE)
    
Perform the averaging of the neighboring pixels (default kernel is 2 pixels)
Unlike the median sort algorithm the averaging of neighborhood pixels tend to decrease 
the brightness of an image and add a blur that underline and superpose the contours. 
This algorithm produce a superposing effect (drunk effect)

This shader cannot be used for real time rendering as the performance of the algorithm is not
satisfactory. The code would have to be changed and improved with C or assembly language in order to
be used for real time rendering.
In the state, this shader can be used for texture/surface transformation offline
The surface is compatible 24 - 32 bit with or without alpha layer
    
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_MEDIA_AVG8.jpg)  

***

## COLOR REDUCTION 

```python

color_reduction(surface_, color_=8) -> void

    """
     COLOR REDUCTION SHADER

    :param surface_: pygame.Surface; compatible 24 - 32 bit 
    :param color_: integer must be > 1 default 8
    :return: void 

    """
```

Decrease the amount of colors in the display or texture.
The method of color reduction is very simple: every color of 
the original picture is replaced by an appropriate color from 
the limited palette that is accessible.

This mode gives a retro look to your game display 

The surface is compatible 24 - 32 bit with or without alpha layer
 
e.g:

`color_reduction(surface)`

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/bck.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/bck_COLOR.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/bck_COLOR1.jpg)  

***

## SOBEL 

```python

sobel(surface_, threshold_ = 64) -> void
    """

    :param surface_: pygame.Surface; compatible 24 - 32 bit 
    :param threshold_: integer; Value for detecting the edges default 64
    :return:
    """
```
  
Transform the game display or a pygame surface into a sobel equivalent model
(surface edge detection).

The surface is compatible 24 - 32 bit with or without alpha layer

The changes are automatically applied inplace to the surface, you do not need to create a 
new surface.  

e.g:

`sobel(surface, 64)`

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_SOBEL.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_SOBEL1.jpg) 

***
## SOBEL FAST 

```python

sobel_fast(surface_, threshold_ = 64, factor_ = 1)

    """
    SHADER FAST SOBEL (EDGE DETECTION)

    :param surface_: pygame.surface compatible 24-32 bit 
    :param threshold_: integer; default value is 24 
    :param factor_: integer; default value is 1 (div by 2)
    :return:
   
    """
```
Transform the game display or a pygame surface into a sobel equivalent model
(surface edge detection).

This version is slightly fastest than shader_sobel24_inplace_c as
it down-scale the array containing all the pixels and apply the sobel algorithm to a smaller
sample. 
When the processing is done, the array is re-scale to its original dimensions.
If this method is in theory faster than sobel algorithm, down-scaling and up-scaling
an array does have some side effect, ex decreasing the overall image definition
(jagged lines non-antialiasing)
    
Compatible 24 - 32 bit with or without alpha layer   
    
e.g:

sobel_fast(surface, 64, factor_=1)

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_SOBEL_F1.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_SOBEL_F2.jpg) 

***