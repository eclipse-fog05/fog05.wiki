# fog05 CLI interface

To interact with the nodes deployed you can use the fos cli interface

    $ fos -h [ to get the help]
    usage: fos [-h] {start,node,network,entity,manifest} ...

     Fog05 | The Fog-Computing IaaS

    positional arguments:
    {start,node,network,entity,manifest}

    optional arguments:
    -h, --help            show this help message and exit

Start a node

    $ fos start -p <path_to_plugins> [-v to get verbose output]
    
List all nodes:

    $ fos node list
    
List all entities:

    $ fos entity list
    
List all networks:

    $ fos network list
    
Adding a plugin to a node:


    $ fos node -u <node uuid> -a -p -m <path to plugin manifest>

Information about a node:

    $ fos node -u <node uuid> [-i detailed information | -p information about plugins]

Add a network to a node

    $ fos network -u <node uuid> -a -m <network manifest>


Simple lifecycle of an atomic entity:

    $ fos entity -u <node_uuid> --define -m <atomic entity manifest>
    $ fos entity -u <node uuid> -eu <atomic entity uuid> --configure -iu <instance_uuid>
    $ fos entity -u <node uuid> -eu <atomic entity uuid> --run -iu <instance_uuid>
    $ fos entity -u <node uuid> -eu <atomic entity uuid> --stop -iu <instance_uuid>
    $ fos entity -u <node uuid> -eu <atomic entity uuid> --clean -iu <instance_uuid>
    $ fos entity -u <node uuid> -eu <atomic entity uuid> --undefine
    
Migration of an atomic entity

    fos entity -u <current node uuid> -eu <entity uuid> -du <destination node uuid>  -iu <instance_uuid> --migrate
    
Static Onboard entity (DAG of Atomic Entities)

    $ fos entity --add -m <entity manifest>

Only static and simple resource managment is available at the moment, so the destination nodes need to be written in the entity manifest
