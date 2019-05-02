Welcome to the rembrandt wiki!

Design aspects will be documented here.

Resoure type hierarchy:

paper from Schuster et. al. 
base types and attributes:
tbd

implementation:
Resource Types and Instances have Meta-Types

ResourceType:

    name: string
    abstract: boolean
    parentID: id
    ListOfAttributes:[Attr1:Type1; Attr2:type2]

ResourceInstance:

    ResourcetypeID
    ListOfAttributes[value1:type1; value2:type2]

they are saved in mongodb in two seperate documents.

All parent attributes are inherited.