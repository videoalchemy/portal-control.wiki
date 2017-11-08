> the overview and a list of features by release
____________________________


#### Project Overview
Portal Control is an interactive video installation where implicate order and computational feedback emerge from the individual and collective behaviors of participants.


___________________________
#### Spec list by release

##### v0.1.0 - setup
- [x] git repo
- [x] readme
- [x] release tags in git

##### 0.2.0 - requirements phase
- [x] requirements
- [x] overview metaphor
- [x] general research
- [x] list features


##### v1.0.0 - minimum viable product
- align Kinect and projector
- track users and project at their location
- create emergent shapes with user locations as vertices
- texture map Colombo & RVL images into user-vertex shape

##### v1.1.0 - intro to feedback
- feedback loop in user-vertex shape
- recursion-masks block portions of feedback-layer based on pixel values from user-vertex-image
- user-vertex-image follows the center of mass of user-vertex-shape
     - use easing to calc motion (simple method)
     - use Newton's laws to calc motion, where center of mass from user-vertex-shape is attractor and (width/2, height/2) of user-vertex-image is the attracted body

##### Future Release - a receptacle for potential
- Area of user-vertex-shape controls affects size of user-vertex-image
- Treat silheoutte blob (from kinect/openCV) as a sprite
     - sprites are what Shiffman uses when he attaches a png as the image for a particle syste.  This combined with an additive effect, or something similar, produces partcle systems like smoke, fire, etc.
     - sprites as png can have their own shape, size AND alpha  (something I'd thought I have to rely loadGraphics to do)
     - grab the frame from kinect, process through openCV, ask for each blob, make a png out of it and draw to screen.  Essentially creating a particle system where each particle is a png (alpah intact) image of 1 frame, or one slice of time.
     - each blob has an associated image with its associated parameters
     - blob info can be translated into the affect the blob is having on the image

- the blob object
     - is a depth map greyscale siloutte of a user as detected by openCV
     - each blob has unique id
     - each blob has an arrary containing sprites (pngs with alphas inact), which follow the passing of time.  Use this for the feedback loop.  Whereas shiffman's particle system all have the same sprite assigned to each particle, the portal control particle systems will contain particles, each from a different moment in time (and thus the feedback loop, printing imgaes of previous selves.
     - each blob has an image assigned to it
     - each blob generates its own behavioral patterns.  
     - each blob affects its image different
     - each blob has a unique image assigned to it.(Colombo!)
     - the particle system inherets a its behavoior from the blob.

- fractal tree branching algorithm shiffman covers in NOC about efficient way of handling recursion, may be helpful when handling entire arrays of sprites, each array contains the passing of time as told by a series of single images sorted chronologically.  A looping series of pgraphics? 


_______________________________
#### The nomenclature of Portal Control
##### user-vertex shape
##### user-vertex image
##### recursion mask:  
- blocks portions of a feedback loop with shapes derived from the pixel values of reference images.  For example, if brightness > 200, then feedback loops persist for that pixel region, otherwise, feedback is blocked.
  
##### user-vertex flow map: 
- determine direction of vectors in flow field using pixel values from a reference image.  For example, depth map greyscale value of 0-255 maps to vector angle of 0-2PI radians, such that particles move left at lowest depth and right at highest depth. 

##### base-case-plane
- the bottom most plane that must be masked based on depth.  remove floor
