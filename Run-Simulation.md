### Presetting
A few [requirements](https://github.com/nreinhol/lem_sim/wiki/Requirements) are needed, to run the simulation. 
Check the [requirements](https://github.com/nreinhol/lem_sim/wiki/Requirements) section for more informations.
If everything is properly installed, open your terminal and go into the ```lem_sim``` directory.

```cd /path/to/lem_sim```


***
### Main Steps

1. First of all, we have to start the local blockchain. For this type in:

```docker-compose up ganache```

2. After that, we need to deploy the smart contract into the running loca blockchain. Therefore, we open another terminal window and change the directory to:

```cd /path/to/lem_sim/dealer```

3. To deploy the smart contract type in the following expression:

```truffle migrate --network development```

4. After these steps, the blockchain and the smart contract are ready for communication. 
Now, we move to the python application. Therefore, change the directory to:

```cd path/to/lem_sim/pyapp```

5. Now, you need to set up the python virtual environment. Therefore, type in the following expression:

```make requirements```

6. This expression will create a virtual environment in the folder ```pyapp/env``` and install all required python packages into this virtual environment.
After the successful set up, type in the following expression to run the python simulation (Step 1-3)

```make simulate```


***

### Tipps

* To redeploy the contracts without making any changes in the contracts code, use the following command:  
```truffle migrate --reset --network development```  
Otherwise, you have to restart the local blockchain and deploy the contract (Step
