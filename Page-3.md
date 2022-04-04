
```python

invert(object surface_) -> void

    """
    SHADER INVERT PIXELS
    
    :param surface_: pygame.surface; compatible 24 - 32 bit surfaces
    :return: void
   
    """
```

Invert all pixels of the display or a given texture   
Compatible 24 - 32 bit with or without alpha layer
       
e.g:

`invert(surface)`

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_INVERT.jpg)  

***


```python 

hsl_effect(surface_, shift_) -> void
    """
    ROTATE THE HUE OF THE GAME DISPLAY OR GIVEN TEXTURE
    
    :param surface_: pygame.Surface; Compatible 24 - 32 bit surfaces
    :param shift_: float; float value in range [-1.0 ... 1.0]
    :return: void 

    """
```
Compatible 24 - 32 bit with or without alpha layer
    
   
e.g:

`hsl_effect(surface, 0.2)`

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_HSL_1.jpg) 
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_HSL_2.jpg) 

***