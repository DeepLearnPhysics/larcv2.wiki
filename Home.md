# What is LArCV?

It's a software that provides...
* 2D image and 3D volumetric data representations + file I/O
* 2D/3D data processing algorithms + development environments for new algorithms
* data processing framework to read/write/analyze/modify a large chunk of data with algorithms
* extensive Python interfaces that allow bindings to Python code (your jupyter notebook, [caffe](http://caffe.berkeleyvision.org), [TensorFlow](https://www.tensorflow.org), [PyTorch](http://pytorch.org))

See [Introduction](https://github.com/DeepLearnPhysics/larcv2/wiki/Introduction) to learn more about LArCV.

# Why LArCV?

LArCV is developed to bridge a physics experiment software and deep neural network (DNN) softwares. The latter is developed by an industry or open-source software community. One major challenge for experimental physicists (us!) to use DNN software is to interface the data representation of their experiment data set. In most cases both data and file format follow different paradigm between two softwares. LArCV is aimed to fill this gap with three key features:
1. Physics data representation suited for volumetric/image processing
2. File I/O
3. Volumetric/Image processing algorithms

With 1 physics data is represented in the format natural to DNN softwares which ultimately work on simple matrix (tensor) format. With 2 one can also "save" converted data representation in a file, which is typically smaller than the original data file with full physics information. This makes a large chunk of data more portable with a smaller file size. Finally 3 provides algorithms to pre-process image/volumetric data before/after interfacing with DNN software. This does not require data to be saved in LArCV specific file format: one can convert experiment data into 1 first, then apply 3 on the fly without saving any output file.

# Why "LArCV" (name)?
We started this for [MicroBooNE experiment](https://www-microboone.fnal.gov) originally, which employees liquid argon time projection chamber (LArTPC) detector. The first version borrowed lots of pieces from [LArOpenCV](https://github.com/NevisUB/LArOpenCV/tree/fmwk_update), an OpenCV based pattern recognition software for LArTPCs. We kept the software open but took out "Open" form its name to depart from being specific to OpenCV. The followed up version is [LArbys/LArCV] which had MicroBooNE or LArTPC specific components. This [larcv2](https://github.com/DeepLearnPhysics/larcv2) now decoupled from MicroBooNE and also from LArTPC.