> Kinect / Projector alignment and calibration
_________________________



#### Kinect and Projector Alignment and Calibration
- The [AR Sandbox] project from UC Davis provides install instructions and along with procedures for Kinect/projector alignment.
- [AR Sandbox - Instructions]

##### the Projector
- Ideally, the projector should have a short throw length and a native 4:3 aspect ratio to match the field-of-view of the Kinect camera. 
- The projector's native resolution is secondary; XGA (1024x768 pixels) is sufficient, as the sandbox overall's resolution is limited by the Kinect camera's 640x480 pixels. 
- For practical reasons, short-throw projectors generally project above centerline, i.e., the bottom edge of the projected image appears above an imaginary horizontal plane through the projector's lens. The ideal projector for an AR Sandbox would be a centerline projector, so it could be mounted directly next to the Kinect camera. Since centerline short-throw projectors are rare and typically very expensive, the compromise is to mount an above-centerline projector above the sandbox's rear long edge, while the Kinect is mounted above the sandbox's center (see Figure 1).
- We recommend the **BenQ MX620ST** above-centerline short-throw XGA DLP projector with 13000:1 contrast ratio and 3000 ANSI lumens, which generally sells for around $550. At maximum zoom, it matches the Kinect camera's field-of-view and can thus be mounted at the same height as the Kinect camera, simplifying setup.

##### Kinect Hacking
- [Kinect Hacking site from UC Davis researchers] - great resource

##### Kinect alignment
- according to the AR Sandbox guys: The Kinect camera should be aligned such that its field-of-view exactly matches the sandbox as well. This is most easily achieved by mounting the Kinect vertically above the center of the sandbox, orienting it straight down, and then **fine-tuning its position and orientation** while observing its depth image in the RawKinectViewer application.

##### Kinect's Intrinsic Calibration:
- Ideally, the Kinect camera should be calibrated intrinsically to capture a proper 1:1 representation of the sand surface. 
- All Kinect cameras are pre-calibrated at the factory, but while that calibration is servicable, it is not very good.
- Most importantly, Kinect cameras benefit from per-pixel depth correction; without that, a Kinect will capture a completely flat surface as a bowl-like shape, which noticeably affects elevation contour lines and water flow. 
- Intrinsic calibration is described in detail in the Kinect package's README file, and the following two videos:
     - [Intrinsic Kinect Camera Calibration with Semi-transparent Grid](http://www.youtube.com/watch?v=Qo05LVxdlfo)
     - [Intrinsic Kinect Camera Calibration Check](http://www.youtube.com/watch?v=VQh4joyZwx8)
- There is no video for the per-pixel depth correction calibration step, which needs to be done first, but it is fairly simple and explained in the README file.
- For simplicity, intrinsic calibration should be performed before the Kinect is mounted above the sandbox.

##### Kinect's Extrinsic Calibration:
- Extrinsic calibration establishes the position and orientation of the Kinect with respect to the sandbox, and the mathematical plane equation of the "ideal" level sand surface and its position and size in 3D size. 
- It is explained in the following two videos:
     - [AR Sandbox Calibration - Step 4](http://www.youtube.com/watch?v=9Lt4J_BErs0)
     - [AR Sandbox Calibration - Step 5](http://www.youtube.com/watch?v=RmE6tkXoSJw)
- Unlike intrinsic calibration, extrinsic calibration has to be performed with the Kinect mounted above the sandbox, and needs to be repeated any time any changes are made to the physical sandbox layout, i.e., any changes to the position or orientation of the projector or camera or the sandbox itself. 
- Also, depending on the sandbox assembly's mechanical stability, it might have to be redone on a regular basis (every month or so). Fortunately, the process only takes a few minutes.


##### Kinect and Projector Calibration
- The final calibration step is to **measure the precise alignment of the Kinect camera's field of view and the projector's image.** 
- This is done using a calibration prop and a dedicated calibration utility, explained in detail in the following video: 
     - [New AR Sandbox Calibration Procedure](http://www.youtube.com/watch?v=V_-Qn7oEsn4)
- Like extrinsic calibration, this procedure has to be performed any time the AR Sandbox' physical layout changes in any way.