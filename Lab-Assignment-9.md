***## We create a private REST service with mashup of two public API’s Flickr photo search and Uclarify.***

Image search using Flickr: We give keyword to search the images related.

The images which are recently uploaded with that keyword tag are displayed. 

The image is then served as input to Uclarify, which reads the images and gives the keywords related to image.

**## Screenshots and flow is shown below:**

Home screen for Flickr photo search

![](https://github.com/Achu0015/ASE-Lab-Assignments/blob/master/Lab9/Documentation/Screen%20shots/Home%20page.png)

Here we type the keyword Smiley in the search tab:

![](https://github.com/Achu0015/ASE-Lab-Assignments/blob/master/Lab9/Documentation/Screen%20shots/search%20results.png)

Some more results tagged with word Smiley

![](https://github.com/Achu0015/ASE-Lab-Assignments/blob/master/Lab9/Documentation/Screen%20shots/search%20results1.png)

Now these images are served as input to Uclarify, the tags are shown related to image content

![](https://github.com/Achu0015/ASE-Lab-Assignments/blob/master/Lab9/Documentation/Screen%20shots/image%20tags.png)

The REST call is made through WebStorm, where we retrieve the JSON data for the images:

![](https://github.com/Achu0015/ASE-Lab-Assignments/blob/master/Lab9/Documentation/Screen%20shots/json%20format.png)

![](https://github.com/Achu0015/ASE-Lab-Assignments/blob/master/Lab9/Documentation/Screen%20shots/Json1.png)