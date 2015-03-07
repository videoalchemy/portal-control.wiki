> when finally I come across the clue I'm looking for, it goes here
_________________________________


###related projects

####[AR Sandbox] 
- install instructions including Kinect / Projector Alignment and Calibration

####KinectPhysics
- a polygon blob sketch in kidkinect project / ex-kinect-proj in jayjaycody github
- CustomShape sketch from same directory as KinectPhysics

___________________________
###tutorials list
- [Using PGraphics as layers in Processing](http://funprogramming.org/143-Using-PGraphics-as-layers-in-Processing.html)


___________________
###topics in detail

####Git Tags
- create tag  
```git tag v1.0.0```    
- list tags  
```git tag```  
- delete tag  
```git tag -d v1.0.0```  
- push tags from CLI  
```git push --tags```  
- source: [Git Tip of the Week: Tags](http://alblue.bandlem.com/2011/04/git-tip-of-week-tags.html)



####PGraphics
- [Using PGraphics as layers in Processng] - PGraphcis to layer objects, drawy behind objects without worrying about the function's order in draw
- PGraphcis in action
```
// 0. Declare the variable with Pgraphics type
PGraphics layer01;
PGraphics layer02;

// 1. declare the variable using PGraphics data type
layer01 = createGraphics(width, height);
layer02 = createGraphics(width, height);

// 3. Use drawing functions on the variable 
layer01.beginDraw();
layer01.ellipse(x,y,z,a);
layer01.endDraw();
```

####Kinect and Projector Alignment and Calibration
- The [AR Sandbox] project from UC Davis provides install instructions and along with procedures for Kinect/projector alignment.
- [AR Sandbox - Instructions]:http://idav.ucdavis.edu/~okreylos/ResDev/SARndbox/Instructions.html

#####the Projector
- Ideally, the projector should have a short throw length and a native 4:3 aspect ratio to match the field-of-view of the Kinect camera. 
- The projector's native resolution is secondary; XGA (1024x768 pixels) is sufficient, as the sandbox overall's resolution is limited by the Kinect camera's 640x480 pixels. 
- For practical reasons, short-throw projectors generally project above centerline, i.e., the bottom edge of the projected image appears above an imaginary horizontal plane through the projector's lens. The ideal projector for an AR Sandbox would be a centerline projector, so it could be mounted directly next to the Kinect camera. Since centerline short-throw projectors are rare and typically very expensive, the compromise is to mount an above-centerline projector above the sandbox's rear long edge, while the Kinect is mounted above the sandbox's center (see Figure 1).
- We recommend the **BenQ MX620ST** above-centerline short-throw XGA DLP projector with 13000:1 contrast ratio and 3000 ANSI lumens, which generally sells for around $550. At maximum zoom, it matches the Kinect camera's field-of-view and can thus be mounted at the same height as the Kinect camera, simplifying setup.

#####Kinect Hacking
- [Kinect Hacking site from UC Davis researchers] - great resource



____________________________
###problem sets
- [link to problem-sets repo](https://github.com/VideoAlchemy/portal-control/tree/master/problem-sets)


####image processing
- [x] create processsing sketches for icm shiffman practice 15.0-15.9
- [ ] 15.0 Intro to images
- [ ] 15.1 Animate an Image
- [ ] 15.2 Array of Images
- [ ] 15.3 the Pixel Array
- [ ] 15.4 Image processing with Pixels
- [ ] 15.5 Pixel Neighbors
- [ ] 15.6 Painting with pixels
- [ ] 15.7 Capture and Live Video
- [ ] 15.8 Movie Objects and displaying vids
- [ ] 15.9 Intro to Computer Vision

####flow fields
____________________

[AR Sandbox]:http://idav.ucdavis.edu/~okreylos/ResDev/SARndbox/Instructions.html
[AR Sandbox - project site]:http://idav.ucdavis.edu/~okreylos/ResDev/SARndbox/index.html

[Kinect Hacking site from UC Davis researchers]:http://idav.ucdavis.edu/~okreylos/ResDev/Kinect/index.html