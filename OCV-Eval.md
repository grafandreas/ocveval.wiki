# OCV Eval - an experimentation / development platform for OpenCV

OpenCV is a powerful package for creating image processing pipelines. However, immediate feedback of the created images is not always available. There are a few solutions, which have pros and cons. E.g. working with a Jupyter Notebook, you might need special code to display the images in the pipeline and content assist might not what you expect.

OCVEval is an experimental platform based on Xtext/Xbase and OpenCV.

Kudos: The base infrastructure of this is taken from Christian Dietrich's excellent mql project. https://github.com/cdietrich/mql

## What does it do

OCVEval is an RCP application that supports editing / execution and visualization of OpenCV code (actually, all Java libraries can be used).

The main views are the editor, that allows you to write OpenCV based code and the View, that shows the results of the pipeline.

![](images/rcp-overview.png)

On execution (no compilation required), the result view shows the results of the step of the execution. Note that there is no additional code required to show the results. Everything is automatically inferred by the tool.

![](images/rcp-pipeline.png)

Full content assist is provided when editing

![](images/rcp-contentassist.png)
## Status

This is the initial commit, comment on how to compile / install are not provided yet (OpenCV .dll and jar is not included in this repo).




