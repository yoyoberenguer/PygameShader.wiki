## PLASMA 

```python

plasma_config(
        surface_,
        frame,
        hue_=1.0/6.0,
        sat_=1.0/6.0,
        value_=1.0/8.0,
        a_=1.0/255.0,
        b_=1.0/12.0,
        c_=1.0/12.0) -> void
    """
    CUSTOMISABLE PLASMA EFFECT

    :param a_           : float; default value 1.0/255.0 control the plasma equation
    :param b_           : float; default value 1.0/12.0 control the plasma equation
    :param c_           : float; default value 1.0/12.0 control the plasma equation
    :param value_       : float; default value 1.0/8.0 value factor
    :param sat_         : float; default value 1.0/6.0 saturation value
    :param hue_         : float; default value 1.0/6.0 hue value factor
    :param surface_     : pygame.surface; compatible 24 - 32 bit
    :param frame        : integer; Variable that need to change over time
    :return             : void
    """

plasma(surface_, frame, palette_)
    """
    CREATE A PLASMA EFFECT INPLACE
    
    :param surface_: pygame.Surface; compatible 24 - 32 bit 
    :param frame   : float; frame number
    :param palette_: 1d array containing colors
    :return:
    """
  
```


The default values will display a plasma effect that will be 
blend seamlessly to the given surface. 

You can modify the HSV (hue, sat, value) values in order to get
a customized plasma effect. 

The plasma shapes can also be change with the values a_, b_, c_. 

Compatible 24 - 32 bit with or without alpha layer
    
e.g:

`plasma_config(surface, frame)`

`plasma_config(IMAGE, frame, 0.5, 0.12, 0.38, 0.1)`

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_plasma_config.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_plasma_config1.jpg)  


***

## BRIGHTNESS 

This shader control the pygame display brightness level     
Compatible 24 - 32 bit with or without alpha layer

```python 

brightness(surface_, shift_)

    """
    INCREASE/DECREASE A SURFACE BRIGHTNESS
    
    Parameter shift_ is a float value in range [ -1.0 ... 1.0]. with +1.0 for the 
    maximum brightness. A value of 0.0 will not perform any changes to the original 
    surface.
    An error message will be raised if shift_ value does not belongs to [-1.0 ... 1.0]

    :param surface_ : pygame.surface; 
    :param shift_   : float must be in range [ -1.0 ... 1.0 ]
    :return         : void
    """
  
```

e.g:

brightness(surface, -0.2)
brightness(surface, 0.2)



```python 

brightness_exclude(
        object surface_,
        float shift_,
        color_=(0, 0, 0)
)
    """
    INCREASE/DECREASE A SURFACE BRIGHTNESS (OPTIONAL EXCLUDE COLOR)
    
    The optional setting (color_) allow you to select a color that will not 
    be included in the processing. This can be useful if you know the background 
    color RGB values and do not wish the background to undergo a change in brightness    
    
    Parameter shift_ is a float value in range [ -1.0 ... 1.0]. with +1.0 for the 
    maximum brightness. A value of 0.0 will not perform any changes to the original 
    surface.
    An error message will be raised if the shift_ does not belongs to [-1.0 ... 1.0]
   
    Parameter color_ is a tuple of RGB colors e.g (1, 1, 1) 
    default color_ values are (0, 0, 0)
  
    :param surface_ : pygame.surface; 
    :param shift_   : float must be in range [ -1.0 ... 1.0 ]
    :param color_   : tuple RGB to be excluded from the process, default (0, 0, 0)
    :return         : void
    """
```

e.g 
   
brightness_exclude(surface_, -0.5, (255, 0, 0))



```python

brightness_bpf(
        object surface_,
        float shift_,
        unsigned char bpf_threshold = 64)
    """
    INCREASE/DECREASE SURFACE BRIGHTNESS 

    bpf_threshold is an integer value in range [0..255] that 
    determines the pixels threshold for the brightness algorithm. 
    The sum RGB below this threshold will not be included in the process  
    R + G + B < Threshold 


    :param surface_: Pygame.Surface compatible 24 - 32 bit 

    :param shift_: float, must be in range [-1.00 ... +1.00]

    :param bpf_threshold : integer value in range [0 ... 255].
    threshold RGB. Values R+G+B < threshold will not be included in the process
    :return: void 
    """

e.g:
 
brightness_bpf((surface_, shift_, 64)

```
    
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_BRIGHT1.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_BRIGHT2.jpg)      


*** 

## SATURATION 

```python

saturation(object surface_, float shift_)
    """
    SHADER SATURATION

    This shader control the saturation level of the pygame display or surface/texture
    This method will raise an error message if the parameter shif_ is not in range [-1.0 ... 1.0]
    
    :param surface_: pygame.Surface; compatible 24 - 32 bit
    :param shift_  : float must be in range [ -1.0 ... 1.0] 
    :return        : void
    """
```

e.g:

saturation(surface, 0.2)

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_SAT.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_SAT0.jpg)    

***

## HEATWAVE EFFECT 

```python

heatwave_vertical(
        object surface_,
        unsigned char [:, :] mask,
        float factor_,
        float center_,
        float sigma_,
        float mu_)
    """

    APPLY A GAUSSIAN TRANSFORMATION TO A SURFACE

    This effect can be use to simulate air turbulence or heat flow/convection

    :param surface_  : pygame.Surface; compatible 24 - 32 bit 
    :param mask      : numpy.ndarray shape (x, y) uint8, (values 255 or 0).
                       Apply transformation to the original array
                       if the value @(x, y) is 255 else remain unchanged.
    :param factor_   : Control the maximum of the gaussian equation.
                       No transformation if factor_ equal zero
    :param center_   : Control the center of the gaussian equation (if center_ equal zero,
                       the Gauss equation is centered
                       at x=0 and maximum is 0.4 with amplitude_ = 1.0)
    :param sigma_    : float; sigma value of the gauss equation
    :param mu_       : float; mu value of the gauss equation
    """
```

e.g: 

```python  
b = 0.1
heatwave_vertical(
                image, numpy.full((WIDTH, HEIGHT), 255, dtype=numpy.uint8),
                b * uniform(150, 800), 0,
                sigma_=uniform(2, 4), mu_=b * 2
            )
```

## demo 

https://www.youtube.com/watch?v=XgLF2BWP0Rs  --> `at 1 min 47 secs`



*** 

## RGB SPLIT - CHROMATIC ABERRATION

```python

rgb_split_clean(object surface_, int offset_=10)
    """

    THIS SHADER CREATE AN RGB SPLIT EFFECT (SUPERPOSED CHANNEL R, G, B WITH GIVEN OFFSET)
    The final image has a different width and height since the offset value is removed to keep only 
    the overlapping R, G, B channels 
    Setting the Offset_ to zero will have no effect to the original image.


    :param surface_ : pygame Surface to process (24bit format)
    :param offset_  : integer; offset for (x, y) to add to each channels RGB 
    :return         : void

    """
```

e.g:

IMAGE = rgb_split_clean(IMAGE, 8)

![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens.jpg)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_SPLIT_RGB_CLEAN1.jpg)  
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/Aliens_SPLIT_RGB_CLEAN.jpg)  