# Introduction
PPTShow is an open source free Java generated PPT toolkit.  
It is completely independent of other programs on any system to help users use code to generate PPT files.  
But PPT to generate pictures , PPT to generate video function is achieved by calling Microsoft Office , so only available under Windows.  

# We support
* adding pages to the PPT;
* adding text, graphics, line segments, pictures to pages;
* text support for sub-paragraph text, support for multiple styles of text appearing in the same line;
* support for background music;
* support for PPT page background style settings;
* support for element and page animations, with element animations supporting order adjustment and moment settings;
* support for common element style settings;
* Support PPT to video and PPT to picture in Windows environment (please make sure Microsoft Office is installed and activated)

# We do not support
* Only pptx files can be generated, not ppt files
* Not recommended to use PPTShow to read PPT files (reading is still in demo state, not suitable for production environment)
* No support for table elements at the moment

# TODO
Our current plans are not developed yet:
* Table element support
* Embedded font support

# Frequently Asked Questions
Q: Can it be used for commercial purposes?  
A: PPTShow follows the Apache License 2.0 open source agreement, which allows users to use it for purposes including but not limited to commercial use and personal study.  

Q: Is it possible to generate PPT documents in Linux environment?  
A：Support  

Q：Does the PPT generate images with messy Chinese or default fonts?  
A: No, we generate pictures by calling the system Office, so there is no need to worry about similar problems.  

Q: Is it possible to set the animation order of elements?  
A: We support setting the order and common operations such as appearing at the same time and appearing after the previous animation is finished.  

Q：Does PPTShow guarantee the availability or take responsibility for the loss caused by code problems?  
A: PPTShow does not guarantee the usability of the project and is not responsible for any loss, please test the function by yourself before using it.  