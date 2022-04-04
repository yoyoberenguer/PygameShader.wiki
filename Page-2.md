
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
the brightness of an image and add a blur that underline and superpose the contours of an image. 
This algorithm produce a effect of superposing the image (drunk effect)

This shader cannot be used for real time rendering as the performance of the algorithm is not
satisfactory. The code would have to be changed and improved with C or assembly language in order to
be used for real time rendering.
In the state, this shader can be used for texture/surface transformation offline
The surface is compatible 24 - 32 bit with or without alpha layer
    
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_MEDIA_AVG8.jpg)  
