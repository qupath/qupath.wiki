Before we can start with image analysis, we first need to briefly consider what is an image... and the different types of image that QuPath can handle.

## Images & pixels

Digital images are composed of **pixels**. The word **pixel** is derived from **pic**ture **el**ement, and, as far as the computer is concerned, each pixel is just a number.

When the image data is displayed, the values of pixels are usually converted into squares of particular colors or shades of gray – but this is only for our benefit to allow us to get a fast impression of the image contents, i.e. the approximate values of pixels and where they are in relation to one another. When it comes to processing and analysis, we need to delve into the real data: the numbers.

#### An image as it is displayed
![Cell image](images/fundamentals_image.jpg)

Typically, images are shown on screen with colors and shades of gray.  However...

#### An image with its pixel values
![Cell image with pixel values](images/fundamentals_image_magnified.jpg)

...underlying the display is a large array of numbers - which are the **pixel values**.

The pixel values (numbers) are the raw data of the image.  The goal of **image analysis** is to make sense of these values, and find meaningful patterns within them.


## Different types of image

Interpreting pixel values isn't straightforward.

(see [here](Fluorescence-handbook.md) for more information about this)


### Brightfield images


### Fluorescence images


### Comparison of fluorescence & brightfield images

Additive vs. subtractive

Quantitative vs.... not so Quantitative

Separating stains
