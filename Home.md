# What is LArCV?

It's a software that provides...
* 2D image and 3D volumetric data representations + file I/O
* 2D/3D data processing algorithms + development environments for new algorithms
* data processing framework to read/write/analyze/modify a large chunk of data with algorithms
* extensive Python interfaces that allow bindings to Python code (your jupyter notebook, [caffe](http://caffe.berkeleyvision.org), [TensorFlow](https://www.tensorflow.org), [PyTorch](http://pytorch.org))

See **[Introduction](https://github.com/DeepLearnPhysics/larcv2/wiki/Introduction)** and follow wiki pages to learn more about LArCV. 

# Apart from LArCV: our group
If you are enthusiastic about applying ML techniques to physical science research work, you would be most welcome to join [our group](http://deeplearnphysics.org). We are a group of experimental particle physicists from several physics experiments, working together to develop ML techniques for data reconstruction and analysis. LArCV is one of many we carry as a collaborative effort. We would be excited to hear about your ideas and research. We are keen to provide necessary help if you want to get started. Feel free to [contact us](mailto:contact@deeplearnphysics.org).

# Why "LArCV" (name)?
We started this for [MicroBooNE experiment](https://www-microboone.fnal.gov) originally, which employees liquid argon time projection chamber (LArTPC) detector. The first version borrowed lots of pieces from [LArOpenCV](https://github.com/NevisUB/LArOpenCV/tree/fmwk_update), an OpenCV based pattern recognition software for LArTPCs. We kept the software open but took out "Open" from its name to depart from being specific to OpenCV. The followed up version is [LArbys/LArCV](https://github.com/LArbys/LArCV) which had MicroBooNE or LArTPC specific components. This [larcv2](https://github.com/DeepLearnPhysics/larcv2) now decoupled from MicroBooNE and also from being LArTPC.