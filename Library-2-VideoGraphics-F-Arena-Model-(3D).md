The Arena Model is connected to a _TArenaEngine_ and uses it to access 3D drawing resources. It is responsible for holding:

* List of vertices
* List of Indexes
* Topology
* Location
* direction
* textures
* pipe color (for testing or possibly selection)
* token pointing to the shader to use.

While the Model does not hold the shader itself, it should be generated with a specific shader in mind or a shader should be provided with it.