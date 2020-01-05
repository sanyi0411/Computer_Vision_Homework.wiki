# 1. Environment
- To compile this code you will need [Visual Studio](https://visualstudio.microsoft.com/downloads/) and OpenCV.
- On how to install OpenCV check out my [How to install OpenCV](https://github.com/sanyi0411/Tutorials/tree/master/How%20to%20install%20OpenCV) generic tutorial

# 2. Compilation
- Clone the repo using *git clone [url]*
- To get the url, click the green *Clone or download* button on the Github page:

[[/images/um1.png]]

[[/images/um2.jpg]]

- Open the *SpeedSignRecognitionSolution.sln* file with Visual Studio
- Press *Ctrl + Shift + B* to build the solution (or click *Build* in the top row, then *Build solution*)
- This will generate an *.exe* file. You can find this at *SpeedSignRecognitionSolution/x64/Debug* or *SpeedSignRecognitionSolution/x64/Release* depending on which version to built

# 3. Arguments
- You will need to supply arguments from the command line
- It is always mandatory to give the path, where the program can find the image or images to work on. It has to be a folder. For this use the `-path=` flag. You can give a relative path, like in the picture below, or absolute path. If you want it to work on a single image, put it in a separate folder

[[/images/um3.jpg]]

- If you don't supply any other argument, the program will run using the given picture(s), and return the number(s) detected on them
- You can switch to *developer mode* with the `-dev` flag
- In this case you can tell the program what number should it see on the image(s) with the `-limit` flag
- For example: if you put a 100 images in a folder, and in all of them there is a `30` speed limit sign, type `-limit=30` after the `-dev` flag and at the end you will get a percentage telling you how accurate the program is

[[/images/um4.jpg]]

- For debugging purposes you can use the `-show` flag. This will print out all the intermediate pictures that are made while the program is running.

[[/images/um5.jpg]]

[[/images/um6.jpg]]

- If you don't want to always run this exe from command line, you can supply arguments from Visual Studio, just like if you were from command line
- For this, right click on the project in the *Solution Explorer*, than click *Properties* at the bottom of the list
- On the left select the *Debug* tab
- In the **Command line arguments** write whatever arguments you would give in the command line

[[/images/um7.jpg]]

# 4. Brief theoretical background
- For more in-depth info see: [Developer manual](https://github.com/sanyi0411/Computer_Vision_Homework/wiki/Developer-manual)
- The first idea to use here is that speed limit sign always have a red circle around, a white background and a black number in them
- We try to find these red circles by keeping only the red pixels in the image and discarding all the others
- After that we use an algorithm called Hough transform. It was first by Hough in 1959 and later further improved by many others. It has many different subsets, one is for detecting circles. These subsets are already implemented in OpenCV
- Using the the HoughCircle detection we can find all the (red) circles
- After that we do another transformation: since the numbers are all black, we can discard all non black pixels and only leave whats black
- Finally we try read the number: for this we use a module called Tesseract. This uses pre-trained modells to 'read' text. These model were previously trained by machine learning.</br></br>
- More info:
- [Wikipedia](https://en.wikipedia.org/wiki/Hough_transform)
- [Official OpenCV site](https://docs.opencv.org/master/d9/df8/tutorial_root.html)
- 