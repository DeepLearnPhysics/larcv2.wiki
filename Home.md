# What is LArCV?

It's a software that provides...
* 2D image and 3D volumetric data representations + file I/O
* 2D/3D data processing algorithms + development environments for new algorithms
* data processing framework to read/write/analyze/modify a large chunk of data with algorithms
* extensive Python interfaces that allow bindings to Python code (your jupyter notebook, [caffe](http://caffe.berkeleyvision.org), [TensorFlow](https://www.tensorflow.org), [PyTorch](http://pytorch.org))

See [Introduction](https://github.com/DeepLearnPhysics/larcv2/wiki/Introduction) to learn more about LArCV.

# Why "LArCV" (name)?
We started this for [MicroBooNE experiment](https://www-microboone.fnal.gov) originally, which employees liquid argon time projection chamber (LArTPC) detector. The first version borrowed lots of pieces from [LArOpenCV](https://github.com/NevisUB/LArOpenCV/tree/fmwk_update), an OpenCV based pattern recognition software for LArTPCs. We kept the software open but took out "Open" from its name to depart from being specific to OpenCV. The followed up version is [LArbys/LArCV](https://github.com/LArbys/LArCV) which had MicroBooNE or LArTPC specific components. This [larcv2](https://github.com/DeepLearnPhysics/larcv2) now decoupled from MicroBooNE and also from being LArTPC.