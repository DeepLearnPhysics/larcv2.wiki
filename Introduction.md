# 

LArCV is developed to bridge a physics experiment software and deep neural network (DNN) softwares. The latter is developed by an industry or open-source software community. One major challenge for experimental physicists (us!) to use DNN software is to interface the data representation of their experiment data set. In most cases both data and file format follow different paradigm between two softwares. LArCV is aimed to fill this gap with four key features:
1. Volumetric/image data representation
2. Volumetric/Image processing algorithms development
3. Interface to other open-source softwares (Python/C++)
4. File I/O

With 1 physics data is represented in the format natural to DNN softwares which ultimately work on simple matrix (tensor) format. You can develop your own algorithm (2) to process such data. With 3 you can use external softwares such as OpenCV and numpy for data massaging, and interface with popular DNN softwares such as tensorflow, pytorch, and caffe. Last but not the least, with you can save your data at any state using 4.

## Use larcv


## Develop larcv
