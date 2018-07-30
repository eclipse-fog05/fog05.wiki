For the interact with fog05 nodes it is possible to use the Python3 API described in this page:


### API object

To get the API just:
```
from fog05 import API
api = API()
```

***


### Onboarding and Offloading

#### api.manifest.add(manifest)
#### api.manifest.onboard(manifest)
This method allow you to onboard a complete entity and start all of their components in one call

Parameters:
 - _manifest_: is a dictionary containing the JSON manifest of the entity

Return: 
 - dictionary `{'entity': {entity_uuid: [{component_uuid:instance_uuid}]}, 'networks': networks_uuid}`

#### api.manifest.offload(entity_uuid)
#### api.manifest.remove(entity_uuid)
This method allow you to offload a complete entity and stop, clean and undefine all their components

Parameters:
 - _ entity_uuid_: uuid of the entity you want to remove

Return: 
 - boolean

***


### Manifest

#### api.manifest.check(manifest,manifest_type)
This method allow you to check if a manifest is write in the correct way

Parameters:
 - _manifest_: is a dictionary containing the JSON manifest you want to check 
 - _manifest_type_: the type of the manifest, is a API.Manifest.Type 

Return: 
 - boolean


***


### Node

#### api.node.list()
This method allow you to check if a manifest is write in the correct way

Return:
 - list of tuples (uuid, hostname)

#### api.node.info(node_uuid)
Provide all information about a specific node

Parameter:
 - _node_uuid_: the uuid of the node you want info

Return:
 - dictionary with all information about the node


#### api.node.plugins(node_uuid)
Get the list of plugin installed on the specified node

Parameter:
 - _node_uuid_: the uuid of the node you want info

Return:
 - list of the plugins installed in the node with detailed informations


***

### Plugin

#### api.plugin.add(manifest, node_uuid=None)
Add a plugin to a node or to all node in the system/tenant

Parameter:
 - _manifest_: the dictionary representing the plugin manifest
 - _node_uuid_: optional the node in which add the plugin

Return:
 - boolean

#### api.plugin.remove(plugin_uuid, node_uuid=None) 
NOT YET IMPLEMENTED
Will remove a plugin for a node or all nodes

Parameter:
 - _plugin_uuid_: the plugin you want to remove
 - _node_uuid_: optional the node that will remove the plugin

Return:
 - boolean

#### api.plugin.list(node_uuid=None) 
Same as `api.node.plugins` but can work for all node un the system, return a dictionary with key node uuid and value the plugin list

Parameter:
 - _node_uuid_: node you want to list the plugins

Return:
 - dictionary {node_uuid, plugin list }


***

### Network

#### api.network.add(manifest, node_uuid=None) 
Add a network element to a node o to all nodes

Parameter:
 - _manifest_: dictionary representing the manifest of that network element
 - _node_uuid_: optional the node uuid in which add the network element

Return:
 - boolean


#### api.network.remove(net_uuid, node_uuid=None) 
Remove a network element form one or all nodes

Parameter:
 - _net_uuid_: uuid of the network you want to remove
 - _node_uuid_: optional node from which remove the network element

Return:
 - boolean
 
#### api.network.list(node_uuid=None) 
List all network element available in the system/teneant or in a specified node

Parameter:
 - _node_uuid_: optional node uuid

Return:
 - dictionary {node uuid: network element list}

 

***

### Entity

#### api.entity.define(manifest, node_uuid=None, wait=False) 
Defines an atomic entity in a node, this method will check the manifest before sending the definition to the node

Parameter:
 - _manifest_: dictionary representing the atomic entity manifest
 - _node_uuid_: destination node uuid
 - _wait_: if wait that the definition is complete before returning

Return:
 - boolean


#### api.entity.undefine(entity_uuid, node_uuid, wait=False) 
This method undefine an atomic entity in a node

Parameter:
 - _entity_uuid_: atomic entity you want to undefine
 - _node_uuid_: destination node uuid
 - _wait_:  if wait before returning that the entity is undefined

Return:
 - boolean

#### api.entity.configure(entity_uuid, node_uuid, instance_uuid=None, wait=False) 
Configure an atomic entity, creation of the instance

Parameter:
 - _entity_uuid_: entity you want to configure
 - _node_uuid_: destination node uuid
 - _instance_uuid_:  optional if present will use that uuid for the atomic entity instance otherwise will generate a new one
 - _wait_:  optional wait before returning

Return:
 - instance_uuid or none in case of error

#### api.entity.clean(entity_uuid, node_uuid, instance_uuid, wait=False) 
Clean an atomic entity instance, this will destroy the instance

Parameter:
 - _entity_uuid_: entity for which you want to clean (delete) an instance
 - _node_uuid_: destination node uuid
 - _instance_uuid_:  instance you want to clean
 - _wait_:  optional wait before returning

Return:
 - boolean

#### api.entity.run(entity_uuid, node_uuid, instance_uuid, wait=False) 
Starting and atomic entity instance

Parameter:
 - _entity_uuid_: entity for which you want to run the instance
 - _node_uuid_: destination node uuid
 - _instance_uuid_:  instance you want to start
 - _wait_:  optional wait before returning

Return:
 - boolean


#### api.entity.stop(entity_uuid, node_uuid, instance_uuid, wait=False) 
Shutting down an atomic entity instance

Parameter:
 - _entity_uuid_: entity for which you want to shutdown the instance
 - _node_uuid_: destination node uuid
 - _instance_uuid_:  instance you want to shutdown
 - _wait_:  optional wait before returning

Return:
 - boolean

 
#### api.entity.pause(entity_uuid, node_uuid, instance_uuid, wait=False) 
Pause the exectution of an atomic entity instance

Parameter:
 - _entity_uuid_: entity for which you want to pause the instance
 - _node_uuid_: destination node uuid
 - _instance_uuid_:  instance you want to pause
 - _wait_:  optional wait before returning

Return:
 - boolean

 
#### api.entity.resume(entity_uuid, node_uuid, instance_uuid, wait=False) 
Resume the exectution of an atomic entity instance

Parameter:
 - _entity_uuid_: entity for which you want to resume the instance
 - _node_uuid_: destination node uuid
 - _instance_uuid_:  instance you want to resume
 - _wait_:  optional wait before returning

Return:
 - boolean

#### api.entity.migrate(entity_uuid, instance_uuid, node_uuid, destination_node_uuid, wait=False) 
Live migrate an atomic entity instance between two nodes

The migration is issued when this command is sended, there is a little overhead for the copy of the base image and the disk image

***_WARNING: this works only for certain types of atomic entitites (KVM VMs and LXD Containers)_***

Parameter:
 - _entity_uuid_: entity for which you want to migrate the instance
 - _instance_uuid_: instance you want to migrate
 - _node_uuid_: source node for the instance
 - _destination_node_uuid_: destination node for the instance
 - _wait_:  optional wait before returning

Return:
 - boolean

 
#### api.entity.list(node_uuid=None) 
List all entity element available in the system/teneant or in a specified node

Parameter:
 - _node_uuid_: optional node uuid

Return:
 - dictionary {node uuid: {entity uuid: instance list} list}

***

### Image
 
#### api.image.add(manifest, node_uuid=None)
Add a image to a node or to all node in the system/tenant

Parameter:
 - _manifest_: dictionary representing the manifest for the image
 - _node_uuid_: optional node in which add the image

Return:
 - boolean

#### api.image.remove(image_uuid, node_uuid=None) 
Remove an image for a node or all nodes

Parameter:
 - _image_uuid_: image you want to remove
 - _node_uuid_: optional node from which remove the image

Return:
 - boolean

***

### Image
 
#### api.flavor.add(manifest, node_uuid=None)
Add a flavor to a node or to all node in the system/tenant

Parameter:
 - _manifest_: dictionary representing the manifest for the flavor
 - _node_uuid_: optional node in which add the flavor

Return:
 - boolean

#### api.flavor.remove(image_uuid, node_uuid=None) 
Remove an flavor for a node or all nodes

Parameter:
 - _image_uuid_: flavor you want to remove
 - _node_uuid_: optional node from which flavor the image

Return:
 - boolean
