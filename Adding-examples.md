Examples help demonstrate different programming concepts and functionality of the library. They can be found on the [p5.js learning page](http://p5js.org/site/learning/#examples), and run on the page, allowing people to edit and play with them. We are in the process of porting [examples](http://processing.org/examples/) from the Processing site, as well as creating new ones, and would love your help.

It is best to build and test the example code using your own HTML file, linking to the most recent version of p5.js.

Then place your example as a single JS file (do not include the HTML) in the [learning/examples_src folder](https://github.com/lmccart/p5js.org/tree/master/site/learning/examples_src) of the [p5js.org repository](https://github.com/lmccart/p5js.org). If there are any assets (images, json, etc) place them in the [learning/examples_assets folder](https://github.com/lmccart/p5js.org/tree/master/site/learning/examples_assets). Please keep these assets files as small as possible.


First, email [hello@p5js.org](mailto:hello@p5js.org) to let us know which examples you would like to contribute.


###Generating documentation

Run `grunt requirejs:yuidoc_theme` once first to generate all local files needed. Run it again anytime you make changes to the core JS files behind the yuidoc reference page. These are changes in files located in the yuidoc-p5-theme-src folder, NOT inline documentation changes to src. This regenerates the templates, then run `grunt yui` to regenerate the referenced based on the updated theme.

Run `grunt yui` to regenerate documentation without recompiling the code. You can view it locally in docs/reference (note that you need to be running a server for it to display correctly). If you notice the page not updating, try deleting the `reference/` folder and running the command again.

Periodically, the reference folder is manually copied over to p5js.org.