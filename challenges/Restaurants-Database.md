## Restaurants Explanation

Here are some detailed instructions:
1. Create a new repository called restaurants for this assignment.

1. For the webserver, you can use one of the "server.py" files we have used in the past.

1. For the part where python reads from a database, you can use the code we used in class today, from the [Foundations/databases GitHub repository](https://github.com/DrAdamRoe/Foundations/tree/master/databases).

1. In order to "connect" these 2 things, consider how we have done it with the color-check assignment: when a user does something specific, you trigger a Python script. In this case, that "action" can be going to the index page; you do not need to have a button to trigger this. In this case, you need to read the database into memory, and then process the data a bit. The attached resource on String Formatting in Python may help.

1. When writing the SQL, it is good to consider flexibility in the code. Right now, I am asking you to display one page with a list of all restaurants in Kreuzberg. For this query, you can run a single SQL query which selects on a certain, hard-coded foreign key, corresponding to the neighborhood. What if a user is allowed to first select a neighborhood from a list - do you really want to hard-code an SQL query for each neighborhood in Berlin, or is there a way to make it more flexible? What if you want to show a new page with all of the restaurants in Neukölln - how much of the code would you have to copy-paste?

A [reference solution](../tree/master/challenges/W4C1-restaurants-database/) to this problem can be found in the solutions repository.