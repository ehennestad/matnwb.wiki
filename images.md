
<a name="T_5D69E798"></a>
# <span style="color:rgb(213,80,0)">Storing Image Data in NWB</span>

Image data can be a collection of individual images or movie segments (as a movie is simply a series of images), about the subject, the environment, the presented stimuli, or other parts related to the experiment. This tutorial focuses in particular on the usage of:

-  [**<samp>types.core.OpticalSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OpticalSeries.html) and [**<samp>types.core.AbstractFeatureSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/AbstractFeatureSeries.html) for series of images that were presented as stimulus 
-  [**<samp>types.core.ImageSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/ImageSeries.html), for series of images (movie segments); 
-  [**<samp>types.core.GrayscaleImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/GrayscaleImage.html), [**<samp>types.core.RGBImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/RGBImage.html), and [**<samp>types.core.RGBAImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/RGBAImage.html), for static images 
<a name="beginToc"></a>
## Table of Contents
[Create an NWB File](#H_3394E0F0)
 
[OpticalSeries: Storing series of images as stimuli](#H_02DDAF83)
 
[AbstractFeatureSeries: Storing features of visual stimuli](#H_8A87EBD8)
 
[ImageSeries: Storing series of images as acquisition](#H_EC128D14)
 
[External Files](#H_91053109)
 
[Static Images](#H_F8123EE7)
 
&emsp;[RGBAImage: for color images with transparency](#H_2EA61755)
 
&emsp;[RGBImage: for color images](#H_D64AC655)
 
&emsp;[Images: a container for images](#H_D45EE760)
 
[Index Series for Repeated Images](#H_E87CA44B)
 
[Writing the images to an NWB File](#H_09D098C1)
 
<a name="endToc"></a>
<a name="H_3394E0F0"></a>
# Create an NWB File
```matlab
nwb = NwbFile( ...
    'session_description', 'mouse in open exploration',...
    'identifier', 'Mouse5_Day3', ...
    'session_start_time', datetime(2018, 4, 25, 2, 30, 3, 'TimeZone', 'local'), ...
    'timestamps_reference_time', datetime(2018, 4, 25, 3, 0, 45, 'TimeZone', 'local'), ...
    'general_experimenter', 'LastName, FirstName', ... % optional
    'general_session_id', 'session_1234', ... % optional
    'general_institution', 'University of My Institution', ... % optional
    'general_related_publications', 'DOI:10.1016/j.neuron.2016.12.011' ... % optional
);
nwb
```
<a name="H_02DDAF83"></a>
# OpticalSeries: Storing series of images as stimuli

[**<samp>OpticalSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OpticalSeries.html) is for time series of images that were presented to the subject as stimuli. We will create an [**<samp>OpticalSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OpticalSeries.html) object with the name <samp>"StimulusPresentation"</samp> representing what images were shown to the subject and at what times.


Image data can be stored either in the HDF5 file or as an external image file. For this tutorial, we will use fake image data with shape of <samp>('time', 'x', 'y', 'RGB') = (200, 50, 50, 3)</samp>. As in all [**<samp>TimeSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/TimeSeries.html), the first dimension is time. The second and third dimensions represent x and y. The fourth dimension represents the RGB value (length of 3) for color images. **Please note**: As described in the [dimensionMapNoDataPipes](https://neurodatawithoutborders.github.io/matnwb/tutorials/html/dimensionMapNoDataPipes.html) tutorial, when a MATLAB array is exported to HDF5, the array is transposed. Therefore, in order to correctly export the data, we will need to create a transposed array, where the dimensions are in reverse order compared to the type specification.


NWB differentiates between acquired data and data that was presented as stimulus. We can add it to the [**<samp>NWBFile</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/NwbFile.html) object as stimulus data.


If the sampling rate is constant, use <samp>rate</samp> and <samp>starting_time</samp> to specify time. For irregularly sampled recordings, use <samp>timestamps</samp> to specify time for each sample image.

```matlab
image_data = randi(255, [3, 50, 50, 200]); % NB: Array is transposed
optical_series = types.core.OpticalSeries( ...
    'distance', 0.7, ...  % required
    'field_of_view', [0.2, 0.3, 0.7], ...  % required
    'orientation', 'lower left', ...  % required
    'data', image_data, ...
    'data_unit', 'n.a.', ...
    'starting_time_rate', 1.0, ...
    'starting_time', 0.0, ...
    'description', 'The images presented to the subject as stimuli' ...
);

nwb.stimulus_presentation.set('StimulusPresentation', optical_series);
```
<a name="H_8A87EBD8"></a>
# AbstractFeatureSeries: Storing features of visual stimuli

While it is usually recommended to store the entire image data as an [**<samp>OpticalSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OpticalSeries.html), sometimes it is useful to store features of the visual stimuli instead of or in addition to the raw image data. For example, you may want to store the mean luminance of the image, the contrast, or the spatial frequency. This can be done using an instance of [**<samp>AbstractFeatureSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/AbstractFeatureSeries.html). This class is a general container for storing time series of features that are derived from the raw image data.

```matlab
% Create some fake feature data
feature_data = rand(3, 200);  % 200 time points, 3 features

% Create an AbstractFeatureSeries object
abstract_feature_series = types.core.AbstractFeatureSeries( ...
    'data', feature_data, ...
    'timestamps', linspace(0, 1, 200), ...
    'description', 'Features of the visual stimuli', ...
    'features', {'luminance', 'contrast', 'spatial frequency'}, ...
    'feature_units', {'n.a.', 'n.a.', 'cycles/degree'} ...
);
% Add the AbstractFeatureSeries to the NWBFile
nwb.stimulus_presentation.set('StimulusFeatures', abstract_feature_series);
```
<a name="H_EC128D14"></a>
# ImageSeries: Storing series of images as acquisition

[**<samp>ImageSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/ImageSeries.html) is a general container for time series of images acquired during the experiment. Image data can be stored either in the HDF5 file or as an external image file. When color images are stored in the HDF5 file the color channel order is expected to be RGB.

```matlab
image_data = randi(255, [3, 50, 50, 200]);
behavior_images = types.core.ImageSeries( ...
    'data', image_data, ...
    'description', 'Image data of an animal in environment', ...
    'data_unit', 'n.a.', ...
    'starting_time_rate', 1.0, ...
    'starting_time', 0.0 ...
);

nwb.acquisition.set('ImageSeries', behavior_images);
```
<a name="H_91053109"></a>
# External Files

External files (e.g. video files of the behaving animal) can be added to the [**<samp>NWBFile</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/NwbFile.html) by creating an [**<samp>ImageSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/ImageSeries.html) object using the <samp>external_file</samp> attribute that specifies the path to the external file(s) on disk. The file(s) path must be relative to the path of the NWB file. Either <samp>external_file</samp> or <samp>data</samp> must be specified, but not both. <samp>external_file</samp> can be a cell array of multiple video files.


The <samp>starting_frame</samp> attribute serves as an index to indicate the starting frame of each external file, allowing you to skip the beginning of videos.

```matlab
external_files = {'video1.pmp4', 'video2.pmp4'};

timestamps = [0.0, 0.04, 0.07, 0.1, 0.14, 0.16, 0.21];
behavior_external_file = types.core.ImageSeries( ...
    'description', 'Behavior video of animal moving in environment', ...
    'data_unit', 'n.a.', ...
    'external_file', external_files, ...
    'format', 'external', ...
    'external_file_starting_frame', [0, 2, 4], ...
    'timestamps', timestamps ...
);

nwb.acquisition.set('ExternalVideos', behavior_external_file);
```
<a name="H_F8123EE7"></a>
# Static Images

Static images can be stored in an [**<samp>NWBFile</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/NwbFile.html) object by creating an [**<samp>RGBAImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/RGBAImage.html), [**<samp>RGBImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/RGBImage.html) or [**<samp>GrayscaleImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/GrayscaleImage.html) object with the image data. All of these image types provide an optional <samp>description</samp> parameter to include text description about the image and the <samp>resolution</samp> parameter to specify the pixels/cm resolution of the image.

<a name="H_2EA61755"></a>
## RGBAImage: for color images with transparency

[**<samp>RGBAImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/RGBAImage.html) is for storing data of color image with transparency. <samp>data</samp> must be 3D where the first and second dimensions represent x and y. The third dimension has length 4 and represents the RGBA value.

```matlab
image_data = randi(255, [4, 200, 200]);

rgba_image = types.core.RGBAImage( ...
    'data', image_data, ...  % required
    'resolution', 70.0, ...
    'description', 'RGBA image' ...
);
```
<a name="H_D64AC655"></a>
## RGBImage: for color images

[**<samp>RGBImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/RGBImage.html) is for storing data of RGB color image. <samp>data</samp> must be 3D where the first and second dimensions represent x and y. The third dimension has length 3 and represents the RGB value.

```matlab
image_data = randi(255, [3, 200, 200]);

rgb_image = types.core.RGBImage( ...
    'data', image_data, ...  % required
    'resolution', 70.0, ...
    'description', 'RGB image' ...
);
```
<a name="H_C8483399"></a>
## **GrayscaleImage: for grayscale images**

[**<samp>GrayscaleImage</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/GrayscaleImage.html) is for storing grayscale image data. <samp>data</samp> must be 2D where the first and second dimensions represent x and y.

```matlab
image_data = randi(255, [200, 200]);

grayscale_image = types.core.GrayscaleImage( ...
    'data', image_data, ...  % required
    'resolution', 70.0, ...
    'description', 'Grayscale image' ...
);
```
<a name="H_D45EE760"></a>
## Images: a container for images

Add the images to an [**<samp>Images</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/Images.html) container that accepts any of these image types.

```matlab
image_collection = types.core.Images( ...
    'description', 'A collection of logo images presented to the subject.'...
);

image_collection.image.set('rgba_image', rgba_image);
image_collection.image.set('rgb_image', rgb_image);
image_collection.image.set('grayscale_image', grayscale_image);

nwb.acquisition.set('image_collection', image_collection);
```
<a name="H_E87CA44B"></a>
# Index Series for Repeated Images

You may want to set up a time series of images where some images are repeated many times. You could create an [<samp>ImageSeries</samp>](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/ImageSeries.html) that repeats the data each time the image is shown, but that would be inefficient, because it would store the same data multiple times. A better solution would be to store the unique images once and reference those images. This is how [<samp>IndexSeries</samp>](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/IndexSeries.html) works. First, create an [<samp>Images</samp>](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/Images.html) container with the order of images defined using an [<samp>ImageReferences</samp>](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/ImageReferences.html). Then create an [<samp>IndexSeries</samp>](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/IndexSeries.html) that indexes into the [<samp>Images</samp>](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/Images.html).

```matlab
rgbImage = imread('street2.jpg');
grayImage = uint8(sum(double(rgbImage), 3) ./ double(max(max(max(rgbImage)))));
GsStreet = types.core.GrayscaleImage(...
    'data', grayImage, ...
    'description', 'grayscale image of a street.', ...
    'resolution', 28 ...
);

RgbStreet = types.core.RGBImage( ...
    'data', rgbImage, ...
    'resolution', 28, ...
    'description', 'RGB Street' ...
);

ImageOrder = types.core.ImageReferences(...
    'data', [types.untyped.ObjectView(RgbStreet), types.untyped.ObjectView(GsStreet)] ...
);
Images = types.core.Images( ...
    'gs_face', GsStreet, ...
    'rgb_face', RgbStreet, ...
    'description', 'A collection of streets.', ...
    'order_of_images', ImageOrder ...
);

types.core.IndexSeries(...
    'data', [0, 1, 0, 1], ... % NOTE: 0-indexed
    'indexed_images', Images, ...
    'timestamps', [0.1, 0.2, 0.3, 0.4] ...
)
```
<a name="H_1CBAEB29"></a>

Here *data* contains the (0-indexed) index of the displayed image as they are ordered in the <samp>ImageReference</samp>.

<a name="H_09D098C1"></a>
# Writing the images to an NWB File

Now use [**<samp>nwbExport</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/nwbExport.html) to write the file.

```matlab
nwbExport(nwb, "images_test.nwb");
```
