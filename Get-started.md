# Get started with SDN-WISE-Contiki & Java-based Controller 

**Clone the remote repository **

`git clone https://github.com/hieu1204/sdn-wise-trickle.git`
`cd sdn-wise-trickle/`

Update the mspsim submodule which is required for running Cooja

`git submodule init`

`git submodule update`

Run Cooja and create new simulation

`cd contiki/tools/cooja/`

`ant run`

Open new terminal and move to _sdn-wise-trickle/node_ directory, then run _RUNME.sh_ file to build node and sink firmware. This will create two new files _node.z1_ and _sink.z1_ in _sdn-wise-trickle/node/cooja_firmwares_ directory

`./RUNME.sh `

Move back to Cooja simulator and add nodes from newly created firmwares. Let's add one sink node and some other nodes. E.g. 1 sink and 5 nodes.


Go to _Simulation control_ window and set _Speed limit_ to 100% and Start the simulation.

Go to Tools -> SDN WISE, click Start controller button on the newly opened window.


Two new windows will be added, WISE Controller and GraphStream windows. Enter the network configure into WISE Controler window, i.e. _size=6_ -> Enter, this will inform the Controller the network's size (number of nodes).
When all the nodes participated in the network, Controller will display the Shortest path tree on GraphStream window and also send Open Path packets to sensor nodes.









