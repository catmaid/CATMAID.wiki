Before you can start tracing, you need to log in.  You can do this in the boxes in the top right hand corner of the page.

### Basic Concepts

There are two modes that you'll use in these instructions.  The
"navigate" mode is for moving fast around the stack, and is the
default mode - it's shown in the toolbar with this icon:

[[tool-icons-navigate.png]]

To move around in this mode you can:

* Click and drag with the mouse to pan around the dataset, as in
  Google maps
* Use the mouse wheel to scroll through sections
* Press ',' and '.' to move one slice up or down the stack
* Press '<' and '>' to move ten slices up or down the stack
* Press '-' to zoom out
* Press '+' to zoom in
* Click on a section of the overview in the bottom right hand corner
  to jump to that area

In this mode you won't see any of the tracing annotations, however.

First, zoom in on an area that you'd like to start tracing in and
click on the icon to change to tracing mode:

[[tool-icons-trace.png]]

If there are any treenodes in view, you'll now see them as yellow dots:

[[no-edges-with-arrow.png]]

But you'll probably want to trace with the edges between treenodes
also shown.  You can do that by clicking the "show edges?" checkbox
shown in the image above.  Then the view will look more like:

[[edges-with-arrow.png]]

Before starting tracing, it's a good idea to create a neuron in the
logical structure of the project to keep your tracing organized.
(Otherwise, it will go into the top level "Fragments" folder.)  To
create a neuron (or a group of neurons) you need to use the object
tree, which can be opened with the icon indicated by the arrow in the
image above.

Once the object tree is open, you can navigate down to where you want
to put your neuron.  Then right-click on the group you want to create
a new neuron in, and select "Create neuron":

[[object-tree-create-neuron.png]]

You might want to rename the neuron by right clicking on it and
selecting "Rename Neuron".  Now click on your neuron to make sure that
it is highlighted in blue, like this:

[[highlighted-neuron.png]]

While the neuron is highlighted like that, any new skeletons you
create by clicking in the interface will be children of that neuron.
You can now close the object tree (by clicking in the top right hand
corner of the pane).

So, to place the first node in your neuron's skeleton, just left-click
within a membrane that doesn't already have yellow node in it.  You
should see a green node appear, like this:

[[first-node.png]]

The green node is always the **active node**.  This is important,
since whenever you click subsequently, the new node will be linked to
whatever was the active node.
