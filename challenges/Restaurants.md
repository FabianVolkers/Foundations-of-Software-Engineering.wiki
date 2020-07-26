## Restaurants Explanation

To do this, we suggest the following:
1. First, create a new repository called foundations-restuarants. Make this a git repository (git init), create a repository on GitHub, push your local repository to GitHub, and submit the GitHub link here to this assignment. We will work with this more next week. 

1. Ok, now that you have a repository, the goal is to start generating a website using Python. This is similar to what we did last week with color check. You can structure your files however you like, but the key will be to use Python to read in a text file and generate HTML with that. Here is a suggestion: 

   1. create a file called restaurants.txt which will have your "data": the restaurant names and neigborhoods. I suggest structuring this file as comma separated value file. Each line will have a restaurant name followed by its neighborhood, with a "," in between. For instance, "Horus,Alt-Treptow". 
   1. create a file called server.py, which reads in the contents of restaurants.txt and creates some HTML from it, which is then served. Consider the idea of a Class, which we discussed last week: you can model a restaurant has having two properties, a name and a neighborhood. You can then create a list of restaurants, and loop over this to create your HTML. One way to do this is to write a function which creates a file called index.html, and then another function which runs a Python web server to serve this. Another way to do this is to generate the HTML in-memory, never writing a file, but responding to requests with the HTML (like we did in the color-check response). 
   1. create a css file for styling of your choice, which can be included as usual in the HTML header. 

3. In order to check if you have created a dynamic website, do the following: 
   - close your webserver in the terminal 
   - add a new restaurant to your restaurants.txt file 
   - restart the webserver, and navigate to your page in the browser. Did the new restaurant appear?

A [reference solution](../tree/master/challenges/ch-03-restaurants-textfile/) to this problem can be found in the solutions repository.