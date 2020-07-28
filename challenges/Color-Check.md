## Color Check Explanation

To do this, we suggest the following: 
1. Start a new repository. Re-create (or copy) some of the files you worked on in class, and change the filenames and texts so that they make sense for this project. 

1. in your backend script (previously, `generate.py`), think about how to check if the word which a user submitted is indeed a color. You might want to start with a very short list of colors (red, green, blue), which is hard-coded into the backend file, and write some Python code which checks if the word that the user submitted through the form is in that list. 

1. Then, create a new file called colors.txt, and put the colors into that file (instead of living in the python script). You are practicing separating data from logic, an important thing to write good software! You will need to read in that file to your code; there is a link below from RealPython with more information on how to do this. 

1. Once you have done this, you might be asking yourself: do I need to write down every color that's out there? No, of course not! Somebody else already did something like that for you. There are several machine-readable lists of colors flying around in open-source code, for instance the one linked below. You can also create your own list of colors. Either way: the colors should be listed in a separate file in your directory. 

1. The bonus is to actually use that color in some CSS in the website itself. 

A [reference solution](../tree/master/challenges/W2C5-colour-check/) to this problem can be found in the solutions repository.