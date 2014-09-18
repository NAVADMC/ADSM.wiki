<img src="http://navadmc.github.io/SpreadModel/images/SpreadModel%20GUI%20and%20Architecture.svg" width="100%">  
_Image Generated from [Doc](https://docs.google.com/presentation/d/1esot59XBF9Homizs9X3guI1gZMdRaiVoeIG9b88X39o/edit?usp=sharing)_  

This diagram is designed to give you an idea of the top level components at work inside the Animal Disease Spread Model (ADSM).  You should know that the C Engine was developed first and is essentially the same simulation that supports the old NAADSM project.  The User Interface has been completely redone with a Django based front end that uses web technology to create a modern application that runs on any system.  This document mainly focuses on the front end which was made to help users through the process of [creating a scenario](https://github.com/NAVADMC/SpreadModel/wiki/User-Guide:-Entering-a-scenario).  

### Hierarchy of Components
* __Viewer__
** Viewer is the simplest from a code standpoint since it is a compile of Chromium Web Renderer (used by Google Chrome) in order to get all the capabilities of a browser in a way that will work consistently on every system.  
** This diagram uses the viewer to explain the browser's role in the Django render process.  
** Django stores templates as HTML plus a rendering DSL
*** Render uses `context` variables to post-process the template into normal HTML
*** `context` comes from `views.py` and from `context_processor.py`
**** You can pass python strings to JavaScript using `context_processor.context['javascript_variables']` which are rendered (declared) in `base.html`
** JavaScript and HTML both access URL end points defined in `urls.py`.  More on that below.  

