> the overview and a list of features by release
____________________________


####Project Overview

####The nomenclature of Portal Control
- user-vertex shape
- user-vertex image
- recursion mask:  blocks portions of a feedback loop with shapes derived from the pixel values of reference images.  For example, if brightness > 200, then feedback loops for that pixel region, otherwise, feedback is blocked.
- flow map


####Spec list by release

#####v1.0.0 - minimum viable product
- align Kinect and projector
- track users and project at their location
- create emergent shapes with user locations as vertices
- texture map Colombo & RVL images into user-vertex shape

#####v1.1.0 - intro to feedback
- feedback loop in user-vertex shape
- recursion-masks block portions of feedback-layer based on pixel values from user-vertex-image
- user-vertex-image follows the center of mass of user-vertex-shape
     - use easing to calc motion (simple method)
     - use Newton's laws to calc motion, where center of mass from user-vertex-shape is attractor and (width/2, height/2) of user-vertex-image is the attracted body