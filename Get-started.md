# Get started with SDN-WISE-Contiki & Java-based Controller 

**Clone the remote repository **

`git clone https://github.com/hieu1204/sdn-wise-trickle.git`
`cd sdn-wise-trickle/`

Update the _mspsim_ submodule which is required for running Cooja

`git submodule init`

`git submodule update`

Run Cooja and create new simulation

`cd contiki/tools/cooja/`

`ant run`

file:///home/hieunq/Pictures/Screenshot%20from%202019-02-09%2017-28-34.png

Open new terminal and move to _sdn-wise-trickle/node_ directory, then run _RUNME.sh_ file to build node and sink firmware. This will create two new files _node.z1_ and _sink.z1_ in _sdn-wise-trickle/node/cooja_firmwares_ directory

`./RUNME.sh `

Move back to Cooja simulator and add nodes from newly created firmwares. Let's add one sink node and some other nodes. E.g. 1 sink and 5 nodes.

file:///home/hieunq/Pictures/2.png

Go to _Simulation control_ window and set _Speed limit_ to 100% and Start the simulation.

Go to Tools -> _SDN WISE_, click Start controller button on the newly opened window.

file:///home/hieunq/Pictures/3.png

Two new windows will be added, _WISE Controller_ and _GraphStream_ windows. Enter the network configure into WISE Controler window, i.e. _size=6_ -> Enter, this will inform the Controller the network's size (number of nodes).
When all the nodes participated in the network, Controller will display the Shortest path tree on _GraphStream_ window and also send Open Path packets to sensor nodes.

file:///home/hieunq/Pictures/5.png

Find more about Controller's work in _contiki/tools/sdnwise-controller_








