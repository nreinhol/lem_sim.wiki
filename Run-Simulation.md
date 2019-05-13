A few [requirements](https://github.com/nreinhol/lem_sim/wiki/Requirements) are needed, to run the simulation. 
Check the [requirements](https://github.com/nreinhol/lem_sim/wiki/Requirements) section for more informations.
If everything is properly installed, open your terminal and go into the ```lem_sim``` directory.

```cd /path/to/lem_sim```


First of all, we have to start the local blockchain. For this type in:

```docker-compose up ganache```

After that, we need to deploy the smart contract into the running loca blockchain. Therefore, we open another terminal window and change the directory to:

```cd /path/to/lem_sim/dealer```

To deploy the smart contract type in the following expression:

```truffle migrate --network development```

After these steps, the blockchain and the smart contract are ready for communication. 
Now, we move to the python application. Therefore, change the directory to:

```cd path/to/lem_sim/pyapp```

Now, you need to set up the python virtual environment. Therefore, type in the following expression:

```make requirements```

This expression will create a virtual environment in the folder ```pyapp/env``` and install all required python packages into this virtual environment.
After the successful set up, type in the following expression to run the python simulation:

```make simulate```

Now you can make changes in the python code and test your code with just running this expression. 