# ThreadProcessor
ThreadProcessor is a tool to run multiple ProcessDriver on different threads, and designed specifically for fast data-read to fill a _batch_ of data for training deep neural network. It speeds up data-read via multithreading technique. 

ThreadProcessor configuration looks very similar to that of a ProcessDriver. In fact, there are only 2 additional parameters, `NumThreads` and `NumStorage`. 

* `NumStorage` ... defines the size of a circular-buffer. Each element holds a batch of data (batch size is set at run-time).
* `NumThreads` ... defines number of threads used to fill a circular-buffer. Typically set to the same value as `NumStorage`.

Below is an example taken from [here](https://github.com/DeepLearnPhysics/larcv2/blob/9383d35714f942a3b73b75d3d92ef8f5b06d0feb/larcv/app/ThreadIO/test/test_image2d.cfg).

```
    ThreadProcessor: {
      Verbosity:    2
      EnableFilter: false
      RandomAccess: false
      InputFiles: ["copy00.root"]
      ProcessType:  ["BatchFillerImage2D","BatchFillerImage2D"]
      ProcessName:  ["test","label"]
      NumThreads: 6
      NumStorage: 6
      
      ProcessList: {
        test: {
          CaffeMode: false
          Verbosity: 2
          ImageProducer: "data"
          Channels: [0,1,2]
        }
        label: {
          CaffeMode: false
          Verbosity: 2
          ImageProducer: "segment"
          Channels: [0,1,2]
        }
      }
    }
```

## Big picture: how ThreadProcessor works


## BatchHolder and BatchFillerTemplate, and 


