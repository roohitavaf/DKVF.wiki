# ClusterManager

CusterManager is a command line application to help you run, monitor, or stop clusters of nodes running key-value stores implemented by DKVF. Using ClusterManager, you are also able to run YCSB experiments without directly dealing with YCSB; you only need to specify machines that you want to run your servers and clients on, and ClusterManager takes care of running YCSB experiments and gathering results for you. 

## Managing Clusters 
First, let's see how we can use ClusterManager to manage clusters! 

### Writing a Cluster Descriptor

We explained how to write a server using DKVF [here](https://github.com/roohitavaf/DKVF/wiki/Creating-Key-value-Stores-using-DKVF#server-side). As we saw, we have to create a class with a `main` function that creates an instance of our server class, and runs it. We, then, create a runnable jar file that runs our main class. This jar file is our server-side file that we give to the ClusterManager to run it on our nodes. 

To run a cluster, we have to describe it for the ClusterManager. For example, we describe what are the addresses of machines that we want to run our servers, how servers are connected with each other, what are protocol related parameters, etc. To describe a cluster for ClusterManger, we have to write an XML file according to [ClusterDescriptor.xsd](https://github.com/roohitavaf/DKVF/blob/master/Tools/XSDs/ClusterDescriptor.xsd). 

So, let's see an example! The following XML describes a cluster of two nodes running and eventually consistent key-value store that we implemented in this tutorial: 

```XML
<cluster>
	<name>Eventual-2-1</name>
	<defaults>
		<server_jar_file>jars/eventual_server.jar</server_jar_file>
		<username>mohammad</username>
		<password>dkvfuser</password>
		<protocol_properties>
			<property key="num_of_datacenters" value="2" />
			<property key="num_of_partitions" value="1" />
		</protocol_properties>
	</defaults>
	<servers>
		<server id="0_0" ip="127.0.0.1">
			<config>
				<server_port>2000</server_port>
				<control_port>2001</control_port>
				<client_port>2002</client_port>
				<working_directory>/cygdrive/c/dkvf/eventual2-1-ws1
				</working_directory>
				<protocol_properties>
					<property key="dc_id" value="0" />
					<property key="p_id" value="0" />
				</protocol_properties>
			</config>
		</server>
		<server id="1_0" ip="127.0.0.1">
			<config>
				<server_port>3000</server_port>
				<control_port>3001</control_port>
				<client_port>3002</client_port>
				<working_directory>/cygdrive/c/dkvf/eventual2-1-ws2
				</working_directory>
				<protocol_properties>
					<property key="dc_id" value="1" />
					<property key="p_id" value="0" />
				</protocol_properties>
			</config>
		</server>
	</servers>
	<topology>
		<connect>
			<id>0_0</id>
			<id>1_0</id>
		</connect>
	</topology>
</cluster>
```

The above XML, describes a cluster of two server nodes. The `<defauls>` block, specify default parameters that will apply on all servers unless we overwrite them for individual servers. The `<server_jar_file>` specify the default jar file that we want our servers to use. The `<username>` and `<password>` blocks are for authentication to `ssh ` to the machiens running our servers. We can alternatively use a private key using a `<key>` block. For example, when you create an Ubuntu instance on Amazon EC2, the default username is `ubuntu`, and it gives you a _pem_ key file to connect to the instance. For this case, you can use following blocks to connect to your server: 

```XML
<username>ubuntu</username>
<key>YOURKEYNAME.pem</key>
```
In the above example, we are running our server on the local Windows machine with username _mohammad_, and passord _dkvfuser_. Note that, when you want to run a server on your local machine, you have to install an ssh server on your local machine. For Windows, you can use [OpenSSH](https://www.mls-software.com/opensshd.html). EC2 ubuntu instances have their SSH server ready and there is no need to install it. 

The `<protocol_properties>` describes protocol-specific parameters as a set of key-values. For our eventually consistent key-value store designed in this tutorial, the only protocol-specific protocols that apply to all servers are the number of datacenters and the number of partitions. 

Now, we describe our servers using `<servers>` block. For each server, we have a `<server>` block. For each server, we set the id of the server using `id` property, and address of the machine hosting the server using `ip` property. In this example, we want to run our server on the local machine, so we used 120.0.0.1 as the ip address. The `<server_port>`, `<client_port>`, and `<control_port>` specify the port number for server-to-server, server-to-client, and control communications, respectively. 

The `<working_directory>` specify the working directory for the server. All server files will be stored in this location. If the hosting machine of the server is a windows machine, start the address with exactly `/cygdrive/DIRVENAME/`. For example, if you want to use `C:/dkvf` as your working directory, use `/cygdive/c/dkvf` as the address (make sure to include the leading `/` before `cygdrive`!). If the hosting machine is a Linux instance, use normal Linux address, e.g., `/home/USERNAME/myServer`. Make sure that the specified destination already exists. Also, be careful not to run more than one server in a destination. 

The `<protocol_properties>` here specify protocol-specific parameters that only apply to this server. We define datacenter and partition ids for each server. 

Similarly, we define our other server using another `<server>` block. We use different port numbers for our second server. We also use different datacenter and partition ids for this server. 

All right! we are done with describing our servers. Now, we define for ClusterManager, that how our servers are connected with each other. We want to connect our servers 0_0 and 1_0, so they can transfer updates to each other. To do that, we use the  `<topology>`. All servers specified in a `<connect>` block will be connected to each other. Thus, we create a `<connect>` block and add both 0_0 and 1_0 to it. 

### Running a Cluster 

Now, we run our servers using ClusterManager. Get the ClusterManager from [Tools ](https://github.com/roohitavaf/DKVF/tree/master/Tools) folder on the gitHub repository. Run ClusterManger jar file. Now, load the XML file describing your cluster, as we explained above: 

```
load_cluster YOUR_XML_FILE 
```

If there is any problem in reading your cluster descriptor file, you can read the error using `read_cluster_error` command. 

Next, we upload necessary files to the servers using `upload_cluster` command. ClusterManager tries to upload all file using SSH. It uses ip addresses and the authentication information you provided in the descriptor file. Sometimes, we do not want to update the jar file of our server, and we only want to update the config file for our server. In this situation, we can use `config` option for `upload_cluster`. Thus, instead of just `upload_cluster`, we call `upload_cluster config`. 

Now, you are ready to run your cluster! Just type `start_cluster`. If everything is right, at this point all of your servers will start, and all connection will be established. 


### Monitoring a Cluster

After running our cluster, we want to make sure all the servers are running and they are connected to each other properly. Using `cluster_status` command, we can see the status of our cluster. 

![](https://github.com/roohitavaf/DKVF/blob/master/docs/figs/cluster_status.png)

For each server, the `cluster_status` shows the RTT to the server, and its connections to other servers, and the number of clients connected to the server. In our example, each server is supposed to connect to one server. 1/1 shows that our servers are properly connected to each other. 

### Stopping a Cluster 

To stop the server, you can use `stop_cluster` command. stop_cluster tries to shut down servers elegantly by sending shut down message. In some cases, for example, during experiments, we want to just kill servers if they cannot be elegantly shut down. In this situations, you can use `kill_java_cluster` to kill all java processes on the servers. Of course, since this command is very aggressive and kills all java applications, you should use it only for experimental machines, or machines where you are OK to kill all java processes on them. 

## Running YCSB Experiments
Now, let's see how we can conduct YCSB experiments with ClusterManager. As said before, using ClusterManager, you do not need to deal with YCSB directly. Instead, ClusterManager takes care of running YCSB clients and gathering results for you. 

### Writing an Experiment Descriptor 
Like running cluster, we need to describe our experiment for ClusterManager. For example, we describe what are the addresses of machines that we want to run our client, how cleints are connected with to the servers, what are protocol related parameters, etc. Moreover, we have to describe YCSB experiment parameters. To describe a cluster for ClusterManger, we have to write an XML file according to [ExperimentDescriptor.xsd](https://github.com/roohitavaf/DKVF/blob/master/Tools/XSDs/ExperimentDescriptor.xsd).

Let's see an example! The following XML describes a YCSB experiment to run on our cluster that we defined above. 

```XML
<experiment>
    <name>ev-2-1-exp</name>
    <defaults>
        <os>windows</os>
        <client_jar_file>eventual_client.jar</client_jar_file>
        <client_class_name>edu.msu.cse.eventual.client.EventualClient</client_class_name>
        <workload>properties.txt</workload>
        <username>mohammad</username>
        <password>dkvfuser</password>
        <framework_std_log_level>severe</framework_std_log_level>
        <protocol_properties>
            <property key="num_of_partitions" value="1"/>
            <property key="num_of_datacenters" value="2"/>
        </protocol_properties>
    </defaults>
    <clients>
        <client id="0" ip="127.0.0.1">
            <config>
            <working_directory>/cygdrive/c/dkvf/eventual-ycsb-1
				</working_directory>
                <protocol_properties>
                    <property key="dc_id" value="0"/>
                </protocol_properties>
            </config>
            <connect_to>
                <server id="0_0" ip="127.0.0.1" port="2002"/>
            </connect_to>
        </client>
        <client id="3" ip="127.0.0.1">
            <config>
               <working_directory>/cygdrive/c/dkvf/eventual-ycsb-2
				</working_directory>
                <protocol_properties>
                    <property key="dc_id" value="1"/>
                </protocol_properties>
            </config>
            <connect_to>
                <server id="1_0" ip="127.0.0.1" port="3002"/>
            </connect_to>
        </client>
    </clients>
    <workload_variations>
        <variation name="0">
            <property key="readproportion" value="0"/>
            <property key="insertproportion" value="1"/>
        </variation>
        <variation name="100">
            <property key="readproportion" value="1"/>
            <property key="insertproportion" value="0"/>
        </variation>
        <variation name="25">
            <property key="readproportion" value="0.25"/>
            <property key="insertproportion" value="0.75"/>
        </variation>
        <variation name="50">
            <property key="readproportion" value="0.50"/>
            <property key="insertproportion" value="0.50"/>
        </variation>
        <variation name="75">
            <property key="readproportion" value="0.75"/>
            <property key="insertproportion" value="0.25"/>
        </variation>
    </workload_variations>
</experiment>
```
Like cluster, the `<defaults>` block define defauls parameters that apply on all client, unless we specify individual parameters for the clients. For experiments, we have to define the OS for client. You can choose `windows` or `linux` (for Mac, choosing linux is the best option, but it is no fully tested on Mac). `<client_jar_file>` specifies the client jar file. This is the jar file that we have two create including our client-side implementation. `<client_class_name>` specifies the class name of our client-side implementation. Note that you have to include the whole class name with its package. 

`<workload>` specifies the YCSB properties file. To learn about possible YCSB parameters, read [here](https://github.com/brianfrankcooper/YCSB/wiki/Core-Properties). For example, consider the following properties file. It describes an experiment with value of 16 bytes, 100 operations to perform, 100 record, 0.5:0.5 GET:PUT ration, etc. You can write your own workload generator, or use DKVF workload generator that has amplifiend insert operations. To use DKVF workload generator, add `workload=edu.msu.cse.dkvf.ycsbWorkload.DKVFWorkload` to your properties file. 

```
fieldlength=16
operationcount=100
recordcount=100
workload=edu.msu.cse.dkvf.ycsbWorkload.DKVFWorkload

readallfields=false

readproportion=0.5
updateproportion=0
insertproportion=0.5
ampinsertproportion=0
rotxproportion = 0

threadcount=30

ampfactor=10
requestdistribution=zipfian
```

The `<clients>` describes our YCSB client. We specify address of the hosting machines and individual client configurations for each client in this block. 

When we are doing our experiments, usually, we need to run a set of experiments with different values to parameters. Writing properties files, and redoing experiments manually is tedious. ClusterManager allows us to conduct a set of experiments autmatically. For this purpose, we can use `<workload_variations>` block. Inside this block, we can define a set of `<variation>` block to alter YCSB parameters defined by our original properties file. To change a property we can use `<property>` block. For example, in the above experiment discriptor file, we want to study the effect GET:PUT ratio on performance of our system. We have defined a set of variations for different read proportions. 


### Running an Experiment 

To run an experiment, we first load the XML file describing the experiment using `load_experiment` command. Next, we upload the necessary files to the client machines using `upload_experiment` command. In the first time that we want to run an YCSB experiment in a working directory, we want to upload all necessary files to the client machine. Thus, we use `all `optitions. However, in future upload, we can only upload config file or client jar file and avoid upload YCSB jar files that could be heavy. To do that we can use `config` or `client `optitions.

After uploading experiment files, we can run our experiments using `start_experiment` commnad. You should give this command the delay between redoing experiments for different variations in milliseconds. 
 
### Getting the Results!

After starting our experiment using `start_experiment` command, ClusterManager commands all clients to start they operations. It waits for all client to respond with the results. After sucessuflly finishing the experiments, the YCSB results will be downloaded to the generated_files/EXPERIMENT_NAME/exp_results folder. 

ClusterManager also help you aggregate the resutls. To do that, first we need to parse the results using `parse_results` command. as follows: 
```
parse_results MEASURE_NAME     MEASURE_NAME    MEASURE_NAME ...
```

For example, suppose we want to parse results for read and insert operations: 

``` 
parse_results  read insert 
````
If you don't specify any arugment for `read_agg_results`, it runs by the above argumants by default. 

After parsing the results, you can aggregate the results using `read_agg_results` command as follows: 

```
read_agg_results   sum/avg   [throughput | MEASURE_NAME.averageLatency] sum/avg  [throughput | MEASURE_NAME.averageLatency]  .... 
```

For example, suppose we want to sum the throughput of all clients, and take average of latency of all clients, we can call `read_agg_results` as follows: 

```
read_agg_results sum throughput avg read.averagelatency avg insert.averagelatency 
```

If you don't specify any arugment for `read_agg_results`, it runs by the above argumants by default. 

You can alternatively see the results of all client for a specific variation. For example, you want to see how your client have performed individually for a variations. To do that, you can use `read_var_results VARITATION_NAME`.  

# ClusterDesigner

Although ClusterManager is a convenient tool that can significantly reduce time and headache of debugging and benchmarking our protocol, writing cluster and experiment descriptor files can be a tedious and error-prone task for larger clusters. To solve this issue, we provide ClusterDesigner tool. ClusterDesigner is a graphical tool that allows us to define our cluster and experiments visually. The tool provides an area where we can add servers and clients. We can connect servers and clients by lines to specify network connections. When we have several components that need to be all connected to each other, we can use **hubs** to avoid connecting them one-by-one. 

![](https://github.com/roohitavaf/DKVF/blob/master/docs/figs/ClusterDesigner.png)

After definging our cluster, we can create cluster XML descriptor file simply by `File> Export Cluster`. Simiarly, after adding our clients, we can create experiment XML descriptor file by `File > Export Experiment`. 

When we are running our experiments on commerical cloud platfroms such as Amazon AWS, we might want to terminate our instances to save money. However, it is cumbersome, as we need to update our cluster and experiment description with the updated ip addresses. We can rent fixed ip addresses to avoid that, but ClusterDesigner helps to easiy update the ip addresses of your machine by its ip mapping feature. By `Connections > Set IP table File `, you can specify a text file describing your server and clients machine names to their actual addresses. You can assing each name in a line and separte the name and address with a space. For example, 

``` 
client0 34.234.91.152
client1 34.224.65.1
client2 52.91.15.203
client3 34.229.121.4
client4 34.229.126.228
client5 54.236.22.224
server00 34.207.163.175
server01 54.145.182.9
server02 54.161.66.219
server10 54.161.149.218
server11 34.229.7.171
server12 52.90.132.50
```

Now, inside ClusterDesinger use names such as client0, etc. for ip fileds. Make sure the `Use IP Mapping` is checked in the main page. When it is checked, ClusterDesinger uses your ip table file to map names to actual ip addresses during exporting cluster and experiments files.  


Update (8/28/2018): For java 9/10, if you get following error, 

`java.lang.NoClassDefFoundError: javax/xml/bind/JAXBException`

run ClusterManager and ClusterDesinger as follows:

`java --add-modules java.xml.bind -jar ClusterManager.jar `

`java --add-modules java.xml.bind -jar ClusterManager.jar `