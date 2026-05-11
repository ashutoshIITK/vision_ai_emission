## Download weights files

- Please download the following two files (zip) and copy them to `data_models` folder

- [weights.zip](https://www.dropbox.com/s/bsr7zsz7inhxv8x/weights.zip?dl=0)

- The zip file contains weights for `YOLOv8` model for vehicle class and orientation detection and `tiny-ConvNeXt` weights for vehicle make and model classification

## Download sample video files

- You can use any video file as the sample file. Please maintain the data structure well. Please be careful about the image resolution the most. Focal length and sensor height are important but their ratio can always be calibrated. 

- [demo_video.zip](https://www.dropbox.com/s/2gs4phdg6a7i4fa/Device-1.zip?dl=0)

- Please download above zip file and copy `.mp4` file to `data_video/1/` folder (1 is the `FILE_INDEX` and will increment for the numbers of videos available for processing). You can modify the structure in the code as you like. Make sure that inside the sub-folder `1`, you have Device-1.mp4. Copy Device-1.csv to `city/amsterdam_city/gps_logs_fixed/` folder.


# Issues

Please open issues or contact me ash_k@mit.edu

