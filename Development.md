Instead of running the whole simulation with the expression ```docker-compose up```, 

it is possible to just start the local blockchain ganache.
To do that, use the following expression: 
```
docker-compose up ganache
```

Once the ganache container is started, it is possible to develop and test the python application without starting the whole simulation itself.

To do that, open a new window in your terminal and go into the ```pyapp``` directory 
```
cd /path/to/lem_sim/pyapp
```
Now, you need to set up the python virtual environment. Therefore, type in the following expression:
```
make requirements
```
This expression will create a virtual environment in the folder ```env``` and install all required python packages into this virtual environment.
After the successful set up, type in the following expression to run the python simulation:
```
make simulate
```