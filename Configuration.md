## Configuration

Specifications about resource management are provided by the user through a **yaml** file that contains the following scopes: 

* ***Application Path***: This is the location of the application executables.
* ***Application Queue***: This is the file that represents the cluster queue. It is periodically read by the resource manager in order to locate new 
 job arrivals.
* ***Scheduling Algorithm***: The name of the algorithm to be applied.
* ***Backfilling Option***: A binary value used to determine whether backfilling should be used. A tag of **0** prohibits the use of backfilling, while a tag of **1** enables it. 
* ***Nodes***: The number of available nodes in the cluster.
* ***Sockets***: The number of sockets **per node**.
* ***Cores***: The number of cores in **each socket**.
* ***Allocation Policy***: The name of the policy to be applied.
* ***Log Directory***: The directory of the output/error files.
* ***State***: The file where, per regular intervals, the cluster's state is saved.

***

An example of such a file can be found below:

<p align="center">
  <img width="600" height="450" src="https://user-images.githubusercontent.com/57871211/162432383-062c3ea8-39a5-4f92-83c5-259de3a4dd09.png">
</p>