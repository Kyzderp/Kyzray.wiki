#####/kr on/off#####
Turns the xrayer on/off.

#####/kr clear#####
Clears the display, but keeps xrayer on.

#####/kr radius &lt;radius&gt;#####
Sets the rectangular radius to xray inside. Alias: /kr r &lt;radius&gt;

#####/kr &lt;block&gt;#####
Sets the block(s) to be xraying for, can take the name or numerical ID. For multiple blocks, just separate using commas. Ex: /kr hopper,chest,146

You can also provide the y coordinates to look for, with /kr &lt;block&gt; &lt;y1&gt; &lt;y2&gt;. Ex: /kr sign,chest 40 70. Otherwise, by default it searches within the radius and from bedrock to build limit.

If it's not displaying, remember to turn /kr on

#####/kr area#####
Toggles the display of the box around the area searched in. If enabled, a red wireframe box will be drawn around the entire area that was being searched in.

#####/kr reload#####
I almost never use this, not sure why I even added it. It just does the same thing as running the /kr &lt;block&gt; command again. Since the xray area does not move with your person (it only calculates once!), you must reload or run the /kr &lt;block&gt; command again if you move, in order to search again at your new position.

#####/kr dist &lt;#&gt;#####
Sets the distance to see through, in blocks. The key to use the see through feature can be found in Options &gt; Controls.

#####/kr lag#####
This is the fun one! This helps look for possible lag sources due to falling water spreading out at the bottom. All it searches for is the 'L'-shape consisting of water blocks, then highlights the bottom block in red, the direction it's spreading out in blue, and also all the water above the red to show how tall the water is falling from.

Here, in South Exit, you can see the red block at the bottom of a tall column of blue blocks:

![](http://puu.sh/ghydK/2dfad0e9fd.png)

Upon taking a closer look... badly caught water, it's missing a sign.

![](http://puu.sh/ghz4Z/3fd4235866.jpg)

Rinse and repeat. Sometimes it kinda derps and highlights multiple-block-wide walls of water, not sure what actually causes that, but for the purpose of looking for lag sources, I think it's alright :P