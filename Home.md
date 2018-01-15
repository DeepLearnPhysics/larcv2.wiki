# What is LArCV?

It's a software that provides...
* 2D image and 3D volumetric data representations + file I/O
* 2D/3D data processing algorithms + development environments for new algorithms
* data processing framework to read/write/analyze/modify a large chunk of data with algorithms
* extensive Python interfaces that allow bindings to Python code (your jupyter notebook, [caffe](http://caffe.berkeleyvision.org), [TensorFlow](https://www.tensorflow.org), [PyTorch](http://pytorch.org))

See [Introduction](https://github.com/DeepLearnPhysics/larcv2/wiki/Introduction) to learn more about LArCV.

# Why LArCV?

LArCV is developed to bridge a physics experiment software and deep neural network (DNN) softwares. The latter is developed by an industry or open-source software community. One major challenge for experimental physicists (us!) to use DNN software is to interface the data representation of their experiment data set. In most cases both data and file format follow different paradigm between two softwares. LArCV is aimed to fill this gap with four key features:
1. Volumetric/image data representation
2. Volumetric/Image processing algorithms
3. Interface to other open-source softwares (Python/C++)
4. File I/O

With 1 physics data is represented in the format natural to DNN softwares which ultimately work on simple matrix (tensor) format. You can develop your own algorithm (2) to process such data. With 3 you can use external softwares such as OpenCV and numpy for data massaging, and interface with popular DNN softwares such as tensorflow, pytorch, and caffe. Last but not the least, with you can save your data at any state using 4.

# Why "LArCV" (name)?
We started this for [MicroBooNE experiment](https://www-microboone.fnal.gov) originally, which employees liquid argon time projection chamber (LArTPC) detector. The first version borrowed lots of pieces from [LArOpenCV](https://github.com/NevisUB/LArOpenCV/tree/fmwk_update), an OpenCV based pattern recognition software for LArTPCs. We kept the software open but took out "Open" from its name to depart from being specific to OpenCV. The followed up version is [LArbys/LArCV](https://github.com/LArbys/LArCV) which had MicroBooNE or LArTPC specific components. This [larcv2](https://github.com/DeepLearnPhysics/larcv2) now decoupled from MicroBooNE and also from being LArTPC.