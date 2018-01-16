Being able to browse data file contents easily is extremely important. In this page we cover 2 ways to interactively access larcv data file contents: one using bare ROOT APIs and another using larcv IO handler. These two methods are complimentary to each other, and we recommend to get familiar with both methods.

## Using ROOT APIs
larcv data files are stored in **ROOT format** which allows storing pretty much any C++ data representations and has a nice compression features. It also means you can use ROOT `TFile` and/or `TChain` objects to interface directly with data files. **[Read this tutorial](http://deeplearnphysics.org/Blog/tutorials/tutorial-02.html)** to learn how you can access data contents interactively. You might find a list of functions available for [TFile](https://root.cern.ch/doc/master/classTFile.html) and [TChain](https://root.cern.ch/doc/master/classTChain.html) useful (but use these links as a reference, not a documentation to read since it's long)

(You could refer to an [official documentation](https://root.cern.ch/root/htmldoc/guides/users-guide/ROOTUsersGuide.html#inputoutput) about how ROOT file streamer works, but it is **not necessary to read**: it can actually distract you because it is a lot of details you won't be even caring for the purpose of using larcv.) 


