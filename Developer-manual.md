# Why did I choose this task
Most of today's high end cars already have the capability to detect road signs, specially speed limit signs, detect what number is written on them and even set the cruise control according to this. And with self-driving cars becoming more and more a thing it is an interesting topic how to best detect different signs and how can the car change it's behaviour according to these informations. I set out to try to replicate a possible way to detect speed limit signs. I choose to only include speed limit and not any kind of road sign because, in my opinion, they are one of the most important of all and also they are fairly easy the detect since they all come in the same shape: a black number on white background, inside a red cricle. I know, this isn't true for the U.S. (for example) but I live in Europe, so that's what we are going to work with

# 3. How the program works
- We are using the open-source computer vision library, called OpenCV
- The program has 3 main parts, which you can see in the *main.cpp*

## 3.1 Read the commands (and what commands you can give)
- In *user mode* the program needs only one argument: the path to the images
- This needs to be a folder. If you want to read only one image, put it in a separate folder
- You can switch to *developer mode* with the `-dev` flag
- In this case you can tell the program what number should it see on the image(s) with the `-limit` flag
- For example: if you put a 100 images in a folder, and in all of them there is a `30` speed limit sign, type `-limit=30` after the `-dev` flag and at the end you will get a percentage telling you how accurate the program is
- For debugging purposes you can use the `-show` flag. This will print out all the intermediate pictures that are made while the program is running.

## 3.2 Detect circles
- The *DetectCircles* class receives one image and tries to detect any RED circles on the image
- Usually it finds more than one, because the pictures are not perfect, so it will return several cropped images, containing only what is inside the circle
- If you run the program with the `-show` flag, you will see these cropped image

## 3.3 Read text
- The *ReadText* class receives these cropped images and tries to read anything that's written in them, using the Tesseract library
- After collecting these texts, it compares against the text you provided with the `-limit` flag and calculates a percentage of how accurate this run was