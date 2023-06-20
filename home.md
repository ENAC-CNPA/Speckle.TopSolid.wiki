<h1 align="center">
  <img src="https://user-images.githubusercontent.com/2679513/131189167-18ea5fe1-c578-47f6-9785-3748178e4312.png" width="150px"/><br/>
  Speckle connector for TopSolid : Wiki
</h1>
<h3 align="center">
   Speckle is an open source data platform for interoperability in AEC.
</h3>
<br>
<p align="center">
<a href="https://speckle.community"><img src="https://img.shields.io/discourse/users?server=https%3A%2F%2Fspeckle.community&amp;style=flat-square&amp;logo=discourse&amp;logoColor=white" alt="Community forum users"></a> 
<a href="https://speckle.systems"><img src="https://img.shields.io/badge/https://-speckle.systems-royalblue?style=flat-square" alt="website"></a> <a href="https://speckle.guide/dev/"><img src="https://img.shields.io/badge/docs-speckle.guide-orange?style=flat-square&amp;logo=read-the-docs&amp;logoColor=white" alt="docs"></a>

</p>


<br><br>

# About the connector for TopSolid

[https://github.com/ENAC-CNPA/Speckle.TopSolid](https://github.com/ENAC-CNPA/Speckle.TopSolid)


<br>
<br>


# New Features

<br>
<br>

## Topological tracking

<br>

How to identify the topological elements of a geometry (vertex, edge, face) to keep track of the modifications in Speckle ?

<br>


### A) Example of a workflow
<br>
1. Sending first v1.0 geometry (every vertex, face has is own unique ID)
<br>
<br>

![form-a](images/form-a.png)

<br>
2. Send seconding v1.0 geometry : the Face 1.1 and 1.2 are merged to create one new surface.

<br>
<br>

![form-b](images/form-b.png)

<br>

Vertices 1, 2, 5, 6, 7, 8 are not modified. Only vertex 3 and 4 are moved.

<br>

### Use case

1. Doc A:  Sending an item in Speckle (with Moniker info)
2. Doc B: In another document import the Speckle element
3. Doc B: Create a Topsolid Shape with the same Monikers
4. Doc B: Edit Geometry and Reference in Speckle
5. Doc A: Reception of the new geometry (with the links of the existing Operations: Coloring 1, etc.)

<br>

![workflow-stream-speckle](images/workflow-stream-speckle.png)

<br>

### Tracking methodology

#### Alternative :
1. Geometry comparison : Like code in Git

2. **Object tracking with ID : each ID can have a state (modified, unmodified)**

3. Other ???

<br>


<br> 

### Result with object tracking methodology (alias)

- [Commit v1 : original box](https://speckle.xyz/streams/727c048798/commits/fe0bbbe743)
- [Commit v2 : extrusion modification with face merge](https://speckle.xyz/streams/727c048798/commits/4fd4191e88)

![Geometry-Tracking](images/Geometry-Tracking.gif)

### Conclusion

All geometries that remain after the update keep the link to their modifiers (color, fillet, etc.)

<br>



<br>
<br>

## Code implementation suggestion

<br>

``` JSON

"elements": [
                {
                    "id": "83d869f2927f51530a580651ac4313cb",
                    "area": 0,
                    "bbox": {},
                     
                    // Example of new alias Class
                    "alias": {
                        // List of faces with are Moniker* (sorting matters)
                        "Faces": [
                            "F142(s132(7),0,1)",
                            "F142(s132(10),0,1)"
                        ],
                        // List of edges with are Moniker* (sorting matters
                        "Edges": [
                            "E159.1(F142(s132(7),0,1),F159(1),0)",
                            "E159.1(F142(s132(7),0,1),F159(s149(10),0,1),0)"
                        ],
                        // List of vertices with are Moniker* and a hash containing 
                        // all the Monikers* of the faces and edges that are connected
                        "Vertices": [
                            {
                                "Moniker": "V159(v149(5),2)",
                                "Hash": "00F54800373471341CF5FE075B3768CD"
                            },
                            {
                                "Moniker": "V142(v132(3),2)",
                                "Hash": "36F4019130AA9DA5066FC2B95D3D9B20"
                            }
                        ]
                    },

                    // * A Moniker is the geometry modification history,
                    //   it can be compared to a unique identifier. 

                    "units": "m",
                    "volume": 0,
                    "IsClosed": false,
                    "EdgesValue": [],
                    "FacesValue": [],
                    "LoopsValue": [],
                    "TrimsValue": [],
                }
            ]

```

<br>
<br>

