Documentation supporting Debrief-JS

# History
The initial version of Debrief was created in 1995, for the analysis of simulated underwater engagements.  From it's initial c++ implementation, it moved to Java in 2000.  After updating the AWT UI to Swing, it moved to being based on Eclipse in 2005.

In 2018, consideration is being invested in what a future version of Debrief could look like, inside and out.

## Shortcomings of existing implementation
* **Favours power users, at the expense of new-users**. There isn't a precedent for an application like Debrief. So, there are no standard UI strategies to replicate - meaning users don't arrive with existing experience in using such an application.
* **Only delivered as desktop application**.  Modern computing has moved away from the desktop, with many applications accessed via web-browser or mobile.
* **Technical debt**.  As track/data rendering and TMA interaction have matured, the relevant code has grown much larger than the original architecture expected.  The more complex areas of Debrief functionality should be refactored into independent modules (including the separation of content and presentation).

# High level requirements

# UX/UI Thoughts

# Data thoughts
