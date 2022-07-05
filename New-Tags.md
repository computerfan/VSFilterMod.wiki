#summary List of new tags this Mod brings.
#labels Featured

# List of new override tags

##  Font scale 
`\fsc<scale>`

Similar to aggregate \fscx<scale>\fscy<scale>. Animatable by \t.

*Example*
`\fsc200` — make the text double size.

##  Leading 
`\fsvp<leading>`

Changes text leading. Animatable by \t.

*Example*

![fsvp example](https://mirrors.vmoe.info/vsfiltermod/doc/img/1.jpg)

##  Baseline obliquity 
 \frs<angle>

Character's baseline obliquity. Rotation anchor depends from style definition and \an tag. Animatable by \t.

*Example*

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/3.jpg)

##  Z coordinate 
`\z<arg>`

Sets z coordinate. It may be signified as a distance from screen to text. It's noticeable in case of using \frx and \fry tags. Animatable by \t.

##  Distortion 
`\distort(u1,v1,u2,v2,u3,v3)`

Distorts text by moving corner pins to specifed relative coordinates. Animatable by \t.

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/5.jpg)

*Example*

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/ce9b31019906.png)

##  Boundaries deforming 
`\rnd<arg>`

`\rndx<arg>`

`\rndy<arg>`

`\rndz<arg>`

Moves border points on random number of pixels from (-arg,arg) interval in selected direction. Animatable by \t.

*Example*

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/9.jpg)

##  Gradients 
`\$vc(left-top-color,right-top-color,left-bottom-color,right-bottom-color)`

`\$va(left-top-transparency,right-top-transparency,left-bottom-transparency,right-bottom-transparency)`

Creates gradients by using anchor colors or opacity levels. May be slow. Animatable by \t.

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/6e0b6374e7f9.png)

*Example*

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/fff25b6247fd.png)

##  Images instead of color fills 
`\$img(path_to_png_file[,xoffset,yoffset])`

Replaces color fill with repeated image pattern. Parameters are slashed (/) path to image and optional fill's base offset. Path may be relative to current subtitle file location. First VSFilterMod loads attached images and if fails trys to find them localy. VSFilterMod supports only 24 or 32 bit truecolor pngs with or without transparency channel. Offset is animatable by \t. Note that \be and \blur tag will not blur image but only mask which is used to place fill.

*Example*
 
![](https://mirrors.vmoe.info/vsfiltermod/doc/img/13.jpg)
 
![](https://mirrors.vmoe.info/vsfiltermod/doc/img/12.png)
and`{\3vc(&HFF00FF&,&HFFFF00&,&H00FFFF&,&HFFFFFF&)\1img(Z:/subs/as.png,0,0)\pos(300,250)\bord10\p1}m -150 0 b -150 -80 -80 -150 0 -150 80 -150 150 -80 150 -1 150 80 80 150 4 150 -80 150 -150 80 -150 0{\p0}`

##  Polar move 
`\mover(x1,y1,x2,y2,angle1,angle2,radius1,radius2[,t1,t2])`

It works like \move but now it's possible to use rounded, oval or spiral trajectories.

*Example*
`\mover(10,10,60,60,0,0,0,0)` — it's equivalent to \move(10,10,60,60).
   
`\mover(0,0,0,0,-90,0,150,150)` — moves relatively to upper left screen corner along an arc of a circle (-90,0) with radius 150 points.

##  Spline-move 
`\moves3(x1,x2,x2,y2,x3,y3[,t1,t2])`

`\moves4(x1,x2,x2,y2,x3,y3,x4,y4[,t1,t2])`
 
It moves subtitle by spline curve trajectory. Functions with three or four base points are available, they produce cubic or bicubic Bezier curve trajectory.

##  Shaking  
`\jitter(left,right,up,down,period[,seed])`

It performs subtitle position shaking. First four parameters adjust maximum offset in every direction, fifth parameter sets shaking period in milliseconds, sixth parameter sets the initial seed for random number generator so the form shaking will not change upon calls. Animatable by \t.

##  Moveable vector clip 
`\movevc(x1,y1)`
 
`\movevc(x1,y1,x2,y2[,t1,t2])`

It moves vector clips (\clip, \iclip) independently to subtitles (unaffected by \move or \pos). Parameters are same to \move. Pixel precision.