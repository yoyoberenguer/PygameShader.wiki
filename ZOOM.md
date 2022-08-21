## ZOOM-IN / ZOOM-OUT

```python

zoom(surface_, unsigned int delta_x, unsigned int delta_y, float zx=0.9999)
    """
    ZOOM WITHIN AN IMAGE
    
    Zoom-in or zoom-out (factor zx) toward a given centre point (delta_x, delta_y) 
    
    :param surface_ : pygame.Surface
    :param delta_x  : int; Zoom centre x coordinate must be in range [0 ... w] 
    :param delta_y  : int; Zoom centre y coordinate must be in range [0 ... h]
    :param zx       : float; Zoom factor (0.9999 no zoom) must be in range [0.0 ... 0.9999]
    :return         : Returns an image with a zoom effect
    """

e.g:
```

```python
IMAGE = zoom(IMAGE, 400, 300, zx=0.5)
```


![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/zoom0.png)
![alt text](https://github.com/yoyoberenguer/PygameShader/blob/main/PygameShader/doc/zoom1.png)

---