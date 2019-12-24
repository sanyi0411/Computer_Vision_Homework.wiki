# 1. Environment
- To compile this code you will need [Visual Studio](https://visualstudio.microsoft.com/downloads/) and OpenCV.
- On how to install OpenCV check out my [How to install OpenCV](https://github.com/sanyi0411/Tutorials/tree/master/How%20to%20install%20OpenCV) generic tutorial

# 2. Compilation
- Clone the repo using *git clone [url]*
- To get the url, click the green *Clone or download* button on the Github page:

[[/images/d1.png]]
[[/images/d2.jpg]]

- Open the *SpeedSignRecognitionSolution.sln* file with Visual Studio
- Press *Ctrl + Shift + B* to build the solution (or click *Build* in the top row, than *Build solution*)
- This will generate an *.exe* file
- You will need to supply argument from the command line (these will be described later)
- If you don't want to always run this exe from command line, you can supply arguments from Visual Studio, just like if you were from command line
- For this, right click on the project in the *Solution Explorer*, than click *Properties* at the bottom of the list
- On the left select the *Debug* tab
- In the **Command line arguments** write whatever arguments you would give in the command line
