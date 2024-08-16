# Overview
This page provide's an overview of Seun Ladipo's contribution to the Security Camera final project.

# Video Outline
Final Video Link: (https://drive.google.com/file/d/1HuRXl6EgVDsgAu8UfssVm8crB7tCG9o8/view?usp=sharing)

The video demonstrates:

* Setup of the code and buildroot repository in tandem
* Connection of the screen to the Camera System through ssh
* Detection of motion by the system
* Anomaly counting by the system for the end user 

## Challenges
My most difficult challenge when implementing this project were:

* One challenge I encountered was getting the system to interface through buildroot. The system has to be verifiable through a screen in order for the system to have its intended utility. This was solved through enabling X11 Forwarding through SSH on the system. This allowed the image steam to be verified by the end user. 
* Another challenge I encountered was getting opencv to compile with buildroot. This would have been impossible without help from the open source repository I found (https://github.com/erstrom/buildroot-opencv). Not only was this project very similar to what I wanted to accomplish but was also very well documented for another user to use.    

## Lessons Learned
The most important topics I learned from this project were:

* The first lesson I learned from this project is to use your resources and start early. It is a bit cliche but even the simplest of projects can have an unforeseen amount of work and the earlier you start the easier it is to answer unknowns in the system. Also the vast array of open source projects makes it more so of finding the solution to a question someone else has solved for a large portion of issues we encounter. 
* The system itself does have some limitations. I noticed when I increased the frame rate of the PI it would cause for more of a strain on the system.  This caused issues in the system and caused crashing in earlier stages of testing. 
