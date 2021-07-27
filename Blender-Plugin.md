# Blender Plugin


The best way to make scene files is with the blender plugin! Install and use just like any plugin. Export just like any format!

***


## Things to consider(This will get easier):

Triangulate verything

Currently you must rotate everything on the x axis 90 degrees for correct alignment

Camera position is exported

You can only export one object but it can have multiple materials. Just control j everything at the end.

Emission color and brightness is done through main color

Add textures like normal but then convert them to ppm4 files with the same name and put them in the same folder as the scene file 
(https://replit.com/@PhilipPrager1/ppm-converter#main.py) They are currently only for principled color and world environment textures

***

## Materials

Material type is decided from values in a Principled Shader(make sure your object has one) . For example if metallic is above 0.5 the object will have a metal material in Dogeray.

Here are all the values and what the do:

principled.inputs['Metallic'] >0.5 = Metal

principled.inputs['Transmission'] > 0.5 = Glass

principled.inputs['Emission'] >0.5 = Emissive

principled.inputs['Roughness'] = Roughness for metal

principled.inputs['IOR'] = Refraction index for glass

principled.inputs['Color'] = main color, color texture, or emissive color 

By default the material is diffuse.

***

## Settings
There are a few export settings:

Samples per Pixel =How many samples per update

Max bounces = Max bounces per ray

Emission Brightness = How much emission colors should be multiplied. Higher Number means brighter lights.

Background Intensity = How intense background light should be. 1 is normal.

FOV = Field of View





