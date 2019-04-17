# fog05 CLI interface

To interact with the nodes deployed you can use the fos cli interface

    $ fos -h [ to get the help]
    usage: fos [-h] {start,node,network,entity,manifest} ...

     Fog05 | The Fog-Computing IaaS

    positional arguments:
    {start,node,network,entity,manifest}

    optional arguments:
    -h, --help            show this help message and exit

    
List all nodes:

    $ fos fim node list
    
List all fdu:

    $ fos fim fdu list
    
List all networks:

    $ fos fim network list
    
Simple lifecycle of an fdu entity:

    $ fos fim fdu onboard -d <path to fdu descriptor>
    $ fos fim fdu define -n <nodeuuid> -f <fdu uuid> 
    $ fos fim fdu configure -i <instance id>
    $ fos fim fdu start -i <instance id>
    $ fos fim fdu stop -i <instance id>
    $ fos fim fdu undefine -i <instance id>
    $ fos fim fdu offload -f <fdu uuid> 

There are also all-in-one function


    $ fos fim fdu onboard -d <path to fdu descriptor>
    $ fos fim fdu instantiate -n <nodeuuid> -f <fdu uuid> 
    $ fos fim fdu terminate -i <instance id>
    $ fos fim fdu offload -f <fdu uuid>
    

