# COMMON INSTRUCTIONS
* Must be written in C
* Must be written in accordance with the norm
* Your functions should not quit unexpectedly
* All memory must be freed, no leaks tolerated
* Requires Makefile with at least these rules: $(NAME), all, clean, fclean and re
* For bonuses in the project, a rule "bonus" has to be included in the Makefile, which will add forbidden headers, libraries or functions on the main part
* Libft can be used; Libft's makefile must compile first and then the overarching makefile
# MANDATORY PART - MiniRT
* **Program name** - miniRT
* **Turn in files** - All your files
* **Makefile** - all, clean, fclean, re, bonus
* **Arguments** - a scene in format *.rt
* **External functs.**   
    * open, close, read, write, printf, malloc, free, perror, strerror, exit
    * All functions of the math library (-lm man man 3 math)
    * All functions of the MinilibX
* **Libft authorized** - yes
### CONSTRAINTS
* You must use the miniLibX (Either OS version, or from its sources). If working with sources, must be compiled before overarching Makefile
* The program window must remain fluid: switching to another window, minimization, etc..
* you need at least 3 simple geometric objects: plane, sphere, cylinder.
* if applicable, all possible intersections and the inside of the object must be handled correctly.
* Your program must be able to resize the object's unique properties: diameter for a sphere and the width and height for the cylinder.
* Your program must be able to apply translation and rotation transformation to the objects, lights, and cameras (except for spheres and lights).
* Light management: spot brightness, hard shadows, ambiance lighting (objects are never completely in the dark). You must implement Ambient and diffuse lighting.
* The program displays the image in a window and respect the following rules:
    * Pressing ESC must close the window and quit the program cleanly.
    * Clicking on the X on the window's frame must close the window and quit the program cleanly.
    * The use of images of the minilibX is strongly recommended
* Your program must take as a first argument a scene description file with the .rt extension.
    * Each type of element can be separated by one or more line break(s).
    * Each type of information from an element can be separated by one or more space(s).
    * Each type of element can be set in any order in the file.
    * Elements which are defined by a capital letter can only be declared once in the scene.
    * Each element first's information is the type identifier (composed by one or two character(s)), followed by all specific information for each object in a strict order such as:
### OBJECTS
        * **Ambient lighting:**
        `A 0.2 255,255,255`
            * identifier: **A**
            * ambient lighting ratio in range [0.0,1.0]: **0.2**
            * R,G,B colors in range [0-255]: **255, 255, 255**
        * **Camera:**
        `C -50.0,0,20       0,0,1        70`
            * identifier: **C**
            * x,y,z coordinates of the view point: **-50.0,0,20**
            * 3d normalized orientation vector. In range [-1,1] for each x,y,z axis: **0.0,0.0,1.0**
            * FOV : Horizontal field of view in degrees in range [0,180]: **70**
        * **Light:**
        `L   -40.0,50.0,0.0   0.6      10,0,255`
            * identifier: **L**
            * x,y,z coordinates of the light point: **-40.0,50.0,0.0**
            * the light brightness ratio in range [0.0,1.0]: **0.6**
            * (unused in mandatory part) R,G,B colors in range [0-255]: **10, 0, 255**
        * **Sphere:**
        `sp 0.0,0.0,20.6  12.6  10,0,255`
            * identifier: **sp**
            * x,y,z coordinates of the sphere center: **0.0,0.0,20.6**
            * the sphere diameter: **12.6**
            * R,G,B colors in range [0-255]: **10, 0, 255**
        * **Plane:**
        `pl 0.0,0.0,-10.0 0.0,1.0,0.0 0,0,255`
            * identifier: **pl**
            * x,y,z coordinates of a point in the plane: **0.0,0.0,-10.0**
            * 3d normalized normal vector. In range [-1,1] for each x,y,z axis: **0.0,1.0,0.0**
            * R,G,B colors in range [0-255]: 0,0,255
        * **Cylinder:**
        `cy  50.0,0.0,20.6   0.0,0.0,1.0 14.2 21.42   10,0,255`
            * identifier: **cy**
            * x,y,z coordinates of the center of the cylinder: **50.0,0.0,20.6**
            * 3d normalized vector of axis of cylinder. In range [-1,1] for each x,y,z axis: **0.0,0.0,1.0**
            * the cylinder diameter: **14.2**
            * the cylinder height: **21.42**
            * R,G,B colors in range [0,255]: **10, 0, 255**
* Example of the mandatory part with a  minimalist **.rt** scene:
```
 A  0.2                                 255,255,255
 C  -50,0,20      0,0,1    70
 L  -40,0,30               0.7          255,255,255

 pl 0,0,0         0,1.0,0               255,0,255
 sp 0,0,20                 20           255,0,0
 cy 50.0,0.0,20.6 0,0,1.0  14.2  21.42  10,0,255
```
* if any misconfiguration of any kind is encountered in the file the program must exit properly and return "Error\n" followed by an explicit error message of your choice.
* For the defense, it would be ideal to have a set of scenes with the focus on what is functional.
# BONUS PART
* Add specular reflection to have a full Phong reflection model.
* Color disruption: checkerboard.
* Colored and multi-spot lights.
* One other 2nd degree object: Cone, Hyperboloid, Paraboloid..
* Handle bump map textures.

_You are allowed to use other functions and add features to your scene description to complete the bonus part as long as their use is justified during your evaluation. You are also allowed to modify the expected scene file format to fit your needs. Be smart!_
# THE ABOVE AND BEYOND
* reflection
* transparency
* refraction
* more complex objects
* soft shadows
* caustics
* global illumination
* bump map-ping
* .obj file rendering
* Skybox
* sun illumination
* multi-threading

[miniRT.pdf](https://github.com/user-attachments/files/16545279/miniRT.pdf)