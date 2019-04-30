An example of creating a user interface using **Qt Designer** will be explained here. 

For resize to happen, the layout management has to be followed for the GUI elements placed. In the sense, how each element is related to other element for example horizontal layout i.e., horizontal to each other. And then the parent window should follow layout such as Form layout or Grid layout. Then and only, the resize works. ( atleast as per @gsvarma understanding ). This infact has been attempted while creating default container layout at the beginning of project which later discontinued because of issues in setting up the layout.

Alternatively, Qt Designer can be used to create layout which is resizable. But the downside is, the GUI elements which are to be placed on UI are to be known prior.

_Example_:

**Source Code** - https://github.com/gapran/sim_platform/tree/gpa-i30-resize

![](https://user-images.githubusercontent.com/17321286/56974490-41250d80-6b6f-11e9-8dc3-d8d11fbfd15e.jpg)



**References**: \
Issue - [#30](https://github.com/gapran/sim_platform/issues/30)