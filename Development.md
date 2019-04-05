Instead of running the whole simulation with the expression

```docker-compose up```

it is possible to just start the local blockchain ganache.
To do that, use the following expression:

```docker-compose up ganache```

Once the ganache container is started, it is possible to develop and test the python application without starting the whole simulation itself.

To do that, go into the 'pyapp' directory 
```cd /path/to/lem_sim/pyapp```