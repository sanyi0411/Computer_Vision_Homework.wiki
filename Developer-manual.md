# Why did I choose this task
Most of today's high end cars already have the capability to detect road signs, specially speed limit signs, detect what number is written on them and even set the cruise control according to this. And with self-driving cars becoming more and more a thing it is an interesting topic how to best detect different signs and how can the car change it's behaviour according to these informations. I set out to try to replicate a possible way to detect speed limit signs. I choose to only include speed limit and not any kind of road sign because, in my opinion, they are one of the most important of all and also they are fairly easy the detect since they all come in the same shape: a black number on white background, inside a red cricle. I know, this isn't true for the U.S. (for example) but I live in Europe, so that's what we are going to work with.

# How the program works
- We are using the open-source computer vision library, called OpenCV
- For the language I choose C++
- OpenCV has library for python as well, in which it is arguably easier and faster to develop, but I'm more familiar with C++
- For better testing possibilities I was told to make it so that it reads in several, preferably hundreds of images and returns a number telling how accurate it was, so we are working with still images here. I have uploaded the sample images I used, with the source code
- The program has 3 main parts, which you can see in the *main.cpp*

## Read the commands
- OpenCV has a built in [CommandLineParser](https://docs.opencv.org/master/d0/d2e/classcv_1_1CommandLineParser.html) class
- I have wrapped this in my own *CLParser* class to better suit my needs. This class has methods to return the path to the folder, containing the images we want to work on, the mode, in which we want the program to run, this can either be *user* or *developer*, a kind of switch, which determines if the user wants to see the intermediate images, like where did the program detected circles and how it cropped them, and the speed limit value that should be detected on all images, in case it is run on images, whose values is known. In this case a the program will return a percentage, how accurate it was
- These "queries" are put in a try-catch block, because for example if the user doesn't provide a folder path, which is always mandatory, we throw an error, stating what the problem was
- The path has to a folder. If you want to read only one image, put it in a separate folder
- If the user doesn't provide any other argument, the program will silently run on the given picture and return the detected value
- This is called *user mode*
- The other mode is called *developer mode*
- You can switch to this mode by using the `-dev` flag
- In this case, at the end of the run, the program will calculate a percentage, how effective it was and print it on the command line
- But what data does it use to calculate this number?
- First of all this case you should run the program on images with known values
- You tell this known value to the program by using the `-limit=` flag

[[/images/dm1.jpg]]

- For example: if you put a 100 images in a folder and in all of them there is a `30` speed limit sign, type `-limit=30` after the `-dev` flag and at the end you will get a percentage telling you how accurate the program is
- For debugging purposes you can use the `-show` flag. This will print out all the intermediate pictures that are made while the program is running.

## Load images
- The ImageLoader class takes care of loading the images into [cv::Mat](https://docs.opencv.org/master/d3/d63/classcv_1_1Mat.html). Mat stands for matrix. This is format in which OpenCV stores images. Since we can load in hundreds of images, I used the standard C++ vector to store these Mats.
- In this case too, OpenCV has a built in function we can use. The [cv::glob](https://docs.opencv.org/master/db/de0/group__core__utils.html#gaf91b7f383218e2d3f760939140942297) function goes a folder and stores each and every name of all the files within this folder, include their full path. I used this the get the names of the images stored in the given folder.
- With this I could easily use the [cv::imread](https://docs.opencv.org/master/d4/da8/group__imgcodecs.html#ga288b8b3da0892bd651fce07b3bbd3a56) function in a for loop to load all the images and stored them in a vector
- At the end this vector of Mats is returned

## Read the signs
- The last big unit of the program is the *ReadSpeedLimit* class
- This takes one image from that many images, which were loaded in the previous step, tries to find the sign and within that sign, tries to read the number
- This step can be further divided into step sub-steps:

### Detecting circles
- Within the *execute* process, first we make an instance of the *DetectCircles* class
- This class has only one method, used to detect RED circles in the image
- The *ReadSpeedLimit* class passes the received Mat to this class
- First we blur the image to reduce errors due to uneven edges
- The images are usually coded in BGR (blue-green-red) format. We need to convert it to HSV (hue-saturation-value)
- Then we use thresholding in the image. Red colors are in a specific hue range. The [cv::inRange](https://docs.opencv.org/master/d2/de8/group__core__array.html#ga48af0ab51e36436c5d04340e036ce981) function discards any information outside the given ranges and keep only what's in them

[[/images/dm2.jpg]]

- As I mentioned and as you can see in the code the red colors are in two specific hue range. In the next step [combine these images](https://docs.opencv.org/master/d2/de8/group__core__array.html#gafafb2513349db3bcff51f54ee5592a19). As a result we get a binary image: it only consists of black and white pixels, no grayscale. The resulting image will be white where the original image had red pixels and black everywhere else.

[[/images/dm3.jpg]]

- In OpenCV there is a built in function that finds circles in the image. It is the [cv::HoughCircles](https://docs.opencv.org/master/dd/d1a/group__imgproc__feature.html#ga47849c3be0d0406ad3ca45db65a25d2d)
- It calculates the x and y coordinates of the center point of circle and it's radius and puts these in a *cv::Vec3f*
- Since there can be more than one circle in the image, we need to use a vector of these
- The results will be put in the variable we supplied as the second argument
- After that, in a for cycle, I use these informations the crop the images around the circles
- This is needed to that in the next step the text detector has an easier time to detect and read the text
- As there can more than one circle, there will be equivalent number of cropped images
- You can check these images out if you run the program with the `-show` flag
- The cropped will be returned in a vector

[[/images/dm4.jpg]]

[[/images/dm5.jpg]]

### Reading the numbers
- The *ReadText* class has one function. It's job is to read whatever is written on the image
- This function receives a list(vector) of cv::Mats. These are the cropped images from the previous step
- The [Tesseract](https://docs.opencv.org/3.4/d7/ddc/classcv_1_1text_1_1OCRTesseract.html) is a standalone library for OpenCV, used for text detection and processing
- First we need to make a small border for the image. This way Tesseract has easier job, because the text won't fill out the entire image
- Since the cropped images are made from the original color image, here we need to make it grayscaled
- Then threshold to get a binary image, just like we did in the previous step
- Then use Tesseract to read the text
- It receives the binary cv::Mat and returns a string
- Hopefully this string is what is written on the image
- Tesseract uses pre-trained models to identify characters. You can have different models for different purposes (e.g. different language). You can choose whichever you want to use in the *Init* function

## Evaluation
- We do the evaluation in the *main.cpp*
- After receiving the results (the texts that were detected on the images) we compare them to what was given by the user with the `-limit=` flag
- We count how many we detected correctly
- Then we divide it by the number of the original images to get a proportion(percentage)
- We print the result on the command line only if the program is run in *developer mode*

# Testing
- To test the accuracy of the program I was told to use still images
- I could find big collections of pictures of speed limit signs online but they were way too low resolution to use so I collected all the pictures individually
- I put all of them in the [images](https://github.com/sanyi0411/Computer_Vision_Homework/tree/master/images) folder
- At the end I was able to collect **171** images
- For testing I run the program in *developer mode* for all three folders (sample30, sample50, sample60)
- Different pictures have different shades and compositions of red in them, so I run the program several times, with different settings every time
- In the *readText.cpp* I changed the threshold value (3rd parameter) from 10 to 80 by increments of 5 every time
- In the *detectCircles.cpp* I changed the hue ranges by increments of 5
- If I run with the same settings, it was very consistent, no changes in accuracy
- The best accuracy I got was 79%, on the *sample30* folder

[[/images/dm6.jpg]]

- In total, averaging the results, with all the different settings I got 70.1876% accuracy
