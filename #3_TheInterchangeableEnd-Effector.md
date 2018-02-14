**Background:** Robot arms on Earth and in space are great for the task that they have been specified and designed for. For example an industrial robot that has been designed to weld car frames together is fantastic at welding said frames, however it is useless to manipulate objects. Instead this would require a whole separate system or robot. The reason for this is the end-effector. These are rigid and fixed links that cannot change. But why? Why not develop a system that can swap its end-effector to perform different tasks. This will require a system that can lock in a completely rigid manner. The issue with such a mechanism is the precise nature of alignment. One such solution for said issue would be the FRGF (Flight Releasable Grapple Fixture) that is used on all Space Shuttle payloads. This uses two rotating faces to then tighten 3 lines across a large opening (see figure for simple explanation). 

![](http://www.capcomespace.net/dossiers/espace_US/shuttle/sts/OV%20RMS%20effecteur.jpg)
![](http://www.capcomespace.net/dossiers/espace_US/shuttle/sts/OV%20RMS%2004.jpg)

This mechanism requires 2 D.o.F and could be designed to attach to the end of a robot arm to act as a replaceable end-effector linkage. How small can this mechanism be replicated and is there a way to pass power through contacts in the linkage?

**Goals:** To create a 5 D.o.F arm with a self centering locking mechanism that can swap between different attachments. This needs to create a fully rigid link with the attachment module.

**Constraints:** The mechanism needs to self center either itself or the attachment to the guiding mechanism before then locking to a fully rigid link.