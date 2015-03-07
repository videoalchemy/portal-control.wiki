> the game plan, gear and logistics
___________


####tech strategy 

#####game plan

#####primary tools and algorithms
- Processing programming language
- Mad Mapper? depends on solution for projector/kinect alignment
- buffer (off-screen image)
- Kinect / Projector alignment
- closest point tracking using the kinect
     - feedback loop track the point associated with the closest object detected by the Kinect.
- Feedback loop 
     - using PImage and PGraphics in a way that samples the output screen, creating a feedback loop
- reference image
     - reference images used to inform pixel color
- flow field
     - to control particle movement and/or to use as in conjuction with the feedback loop somehow (tentative)

____________________
####on-site details
- address:
- contact:
- staging area:
- install location:
- restrictions:


____________________
####gear list
- screens and projectors - provided by Chabot Space and Science Center
- Kinect - Model 1414
- MacBookPro 
- USB extension cables - requires further testing


_____________________
####libraries under consideration
- SimpleOpenNI
- [openCV] - a Processing Library for the OpenCV computer vision library by GregBorstein
- [Keystone] - video projection mapping library for Processing
- [Blobscanner] - blob detection and analysis
- [Kinect Projector Toolkit] - Gene Kogan's library for aligning a projector and a Kinect
- [SurfaceMapper] - enables the projection of textures on multiple surfaceds


___________________________
[openCV]:https://github.com/atduskgreg/opencv-processing
[keystone]:http://keystonep5.sourceforge.net/
http://www.ixagon.se/surfacemapper/
[Blobscanner]:https://sites.google.com/site/blobscanner/home/
[Kinect Projector Toolkit]:http://www.genekogan.com/works/kinect-projector-toolkit.html
[SurfaceMapper]:http://www.ixagon.se/surfacemapper/