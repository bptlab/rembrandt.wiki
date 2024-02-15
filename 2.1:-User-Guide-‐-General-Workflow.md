# General Workflow
The following steps will guide you through a complete resource cycle in Rembrandt.

To take full advantage of Rembrandts functionality, we recommend using a BPMN modeling tool. (e.g. [Gryphon](https://github.com/bptlab/gryphon)) and a business process managment system (BPMS) (e.g. [Chimera](https://github.com/bptlab/chimera)).
Working with Rembrandt follows a certain sequence of steps:

1. model the optimization problem
1. register Algorithms
1. create transformers
1. build the recipe
1. model the BPMN process including resource instantiation and allocation tasks
1. deploy the modeled process to the BPMS
1. execute the process

Below you can see the workflow using the BPMN modeling tool Gryphon and the BPMS Chimera.
![Workflow including the modeler Gryphon and the BPMS Chimera](https://github.com/bptlab/rembrandt/assets/1167788/6ad8f9ce-5334-4491-a823-1c104ebc4068)

## Resource Modeling and Management
The organization component in Rembrandt is used to:
- model resource types
- instantiate resources
- modify resources 
- delete resources and types
See [Resource Modeling and Management](https://github.com/o/-LeJ6ft6Md-bWfmr_Qdh/s/-LeJ6kGUyZS2zT96wHZ3/~/changes/47/concepts/resource-modeling-and-management) for further information.

## Resource Assignment
Resource Assignment is done in the optimization component.
Here you can:
- register algorithms
- create transformers
- build recipes
See [Resource Assignment ](https://github.com/o/-LeJ6ft6Md-bWfmr_Qdh/s/-LeJ6kGUyZS2zT96wHZ3/~/changes/47/user-guide-1/resource-assignment)for further information.

## Resource Allocation
The Allocation is normally done during run-time but can be started manually from the recipe view.
The Executions tab in the optimization section shows the current status of all started resource allocations.
See [Resource Allocation](https://github.com/o/-LeJ6ft6Md-bWfmr_Qdh/s/-LeJ6kGUyZS2zT96wHZ3/~/changes/47/user-guide-1/resource-allocation) for further information.

## REST API
Communication between Frontend and Backend is handles via REST requests, which are documented in a [swagger file](https://github.com/bptlab/rembrandt-backend/blob/master/src/swagger.json). This means that all queries and tasks can be started without use of the front end.