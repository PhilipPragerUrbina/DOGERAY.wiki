## Welcome to the DOGERAY wiki(VERY WIP)!

Scene is stored rts (ray traced scene file).
The best way to make scene files is with the blender plugin!
 Things to consider(This will get easier):

Triangulate verything

Currently you must rotate everything on the x axis 90 degrees for correct alignment

material type is decided from values. For example if mettalic is above 0.5. Use principled

Camera position is exported

You can only export one object but it can have multiple matirials. Just control j everything at the end.

Emission color and brightness is done through main color

add textures like normal but then convert them to ppm4 files after and put them in the same folder as the scene file 
(https://replit.com/@PhilipPrager1/ppm-converter#main.py)





***




How the file format works:
every line is an object
every attribute is separated by comma(no spaces)

use a slash to comment eg:  /hello

x,y,z,type, r,g,b,extra, lam, dimx,dimy,dimz,mat
for cubes you can also add in rotation x,y,z at the end in degrees
for traingles position, dimensions and rotation are each one vertex
use r instead of number for random number between 0 and 1
first three are position: eg: 0,0,-1
then there is object type. 0=sphere 1=plane 3=tri
the next three are rgb values for the matirials.  should be 0-1 but you can go above for lights
next is extra value. 0-1.  Is for fuzziness when using metal and for refraction index when using glass/next is lambert. 0 for no 1 for yes. only for diffuse
next three are dimensions. 
lastly specify what material you want.  0=diffuse  1=light   2=chrome 3=metal 4=glass
 then come face normals, 3 vertex normals, 3 text coords, is smooth, is debug checker texure, color texture name("no" if none)
 normals and tex coords are in pairs of 3 eg: 1,2,4

your done now load up the program and it should work


 put settings with *

   *,camx,camy,camz,apeture, looktargetx,looktargety,looktargetz,focus distance, fov, max depth, samples per frame, background intensity 


