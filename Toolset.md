# ClusterManager

CusterManager is a command line application to help you run, monitor, or stop clusters of nodes running key-value stores implemented by DKVF. Using ClusterManager, you are also able to run YCSB experiments without directly dealing with YCSB; you only need to specify machines that you want to run your servers and clients on, and ClusterManager takes care of running YCSB experiments and gathering results for you. 

## Running a Cluster 

We explained how to write a server using DKVF [here](https://github.com/roohitavaf/DKVF/wiki/Creating-Key-value-Stores-using-DKVF#server-side). We have to create a class with a `main` function that creates an instance of our server class, and run it. We, then, create a runnable jar file that run our main class. This jar file is our server file. 

## Monitoring a Cluster

## Stopping a Cluster 

## Running a YCSB Experiment
### Experiment Descriptor 
# ClusterDesigner