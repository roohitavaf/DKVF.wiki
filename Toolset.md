# ClusterManager

CusterManager is a command line application to help you run, monitor, or stop clusters of nodes running key-value stores implemented by DKVF. Using ClusterManager, you are also able to run YCSB experiments without directly dealing with YCSB; you only need to specify machines that you want to run your servers and clients on, and ClusterManager takes care of running YCSB experiments and gathering results for you. 

## Running a Cluster 

We explained how to write a server using DKVF [here](https://github.com/roohitavaf/DKVF/wiki/Creating-Key-value-Stores-using-DKVF#server-side). As we saw, we have to create a class with a `main` function that creates an instance of our server class, and runs it. We, then, create a runnable jar file that runs our main class. This jar file is our server-side file that we give to the ClusterManager to run it on our nodes. 

To run a cluster, we have to describe it for the ClusterManager. For example, we describe what are the addresses of machines that we want to run our servers, how servers are connected with each other, what are protocol related parameters, etc. To describe a cluster for ClusterManger, we have to write an XML file according to [ClusterDescriptor.xsd](https://github.com/roohitavaf/DKVF/blob/master/Tools/XSDs/ClusterDescriptor.xsd). 

So, let see an example! The following XML describes a cluster of two nodes running and eventually consistent key-value store that we implemented in this tutorial: 


 

## Monitoring a Cluster

## Stopping a Cluster 

## Running a YCSB Experiment
### Experiment Descriptor 
# ClusterDesigner