# What is LArCV?

It's a software that provides...
* 2D image and 3D volumetric data representations + file I/O
* 2D/3D data processing algorithms + development environments for new algorithms
* data processing framework to read/write/analyze/modify a large chunk of data with algorithms
* extensive Python interfaces that allow bindings to Python code (your jupyter notebook, [caffe](http://caffe.berkeleyvision.org), [TensorFlow](https://www.tensorflow.org), [PyTorch](http://pytorch.org))

# Is LArCV for me?

Here are example cases LArCV **might be useful for you**.
* Looking for machine learning (ML) projects using open data set.
* Interested in image/volumetric data processing software toolkit.
* Want to apply ML for data analysis but there is no related effort in collaboration.
* Need tools to bridge between non-ML software/data and open-source ML softwares.
* To keep data file size reasonable, I need a better format than mine = plain image format (like png) or zipped csv text file.

Here are example cases LArCV is **probably not for you**.
* You (or your collaboration) already have necessary software tools to apply ML.
* I am happy with the way I have been working without LArCV.

This is getting boring, but here are example cases **we would love you to join**
* You used LArCV and have constructive criticism to it (please share!)

# Apart from LArCV: our group
Even if you decided LArCV is not for you, if you are enthusiastic about applying ML techniques to physical science research work, you would be most welcome to join [our group](http://deeplearnphysics.org). We consist of physicists across different experiments, working together to develop ML techniques for data reconstruction and analysis. LArCV is one of many we carry as a collaborative effort. We would be excited to hear about your ideas and research. We are keen to provide necessary help if you want to get started. Feel free to [contact us](mailto:contact@deeplearnphysics.org).


# Typical workflow using LArCV



LArCV is developed to bridge a physics experiment software and deep neural network (DNN) softwares. The latter is developed by an industry or open-source software community. One major challenge for experimental physicists (us!) to use DNN software is to interface the data representation of their experiment data set. In most cases both data and file format follow different paradigm between two softwares. LArCV is aimed to fill this gap with four key features:
1. Volumetric/image data representation
2. Volumetric/Image processing algorithms development
3. Interface to other open-source softwares (Python/C++)
4. File I/O

With 1 physics data is represented in the format natural to DNN softwares which ultimately work on simple matrix (tensor) format. You can develop your own algorithm (2) to process such data. With 3 you can use external softwares such as OpenCV and numpy for data massaging, and interface with popular DNN softwares such as tensorflow, pytorch, and caffe. Last but not the least, with you can save your data at any state using 4.

## Use larcv


## Develop larcv