
cpdef inline void median_grayscale(
        object surface_,
        int kernel_size_=2
):
    """
    SHADER MEDIAN FILTER (GRAYSCALE)

    This shader cannot be used for real time rendering as the performance of the algorithm are not
    satisfactory. The code would have to be changed and improved with C or assembler in order to
    be adapted for a real time application. 

    In the state, this shader can be used for texture/surface transformation offline

    The surface is compatible 24 - 32 bit with or without alpha layer
    
    * The changes are automatically applied inplace to the surface you do not need to create a 
      new surface.  

    :param surface_: pygame.Surface; compatible 24 - 32 bit with or without alpha layer
    :param kernel_size_: integer; Kernel size (must be > 0), default value = 2
    :return: void 
    """