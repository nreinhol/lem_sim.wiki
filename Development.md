To run the whole simulation from scratch with the expression ```docker-compose up``` would be very clunky in the development process. Hence, in this section a workflow for the development process will be explained.

First of all, for this workflow further requirements are needed, which are explained in the [requirements](https://github.com/nreinhol/lem_sim/wiki/Requirements) section. If everything is properly installed, open your terminal, go into the ```lem_sim``` directory and type in:

```
docker-compose up ganache
```

This expression will just start the local blockchain. Now, you can move on to the python application.
Open a new window in your terminal and go into the ```pyapp``` directory 
```
cd /path/to/lem_sim/pyapp
```
Now, you need to set up the python virtual environment. Therefore, type in the following expression:
```
make requirements
```
This expression will create a virtual environment in the folder ```pyapp/env``` and install all required python packages into this virtual environment.
After the successful set up, type in the following expression to run the python simulation:
```
make simulate
```

Now you can make changes in the python code and test your code with just running this expression. 