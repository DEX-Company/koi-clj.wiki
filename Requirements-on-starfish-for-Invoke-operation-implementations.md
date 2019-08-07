Implementations of Invoke services need the following APIs to be supported

- Get the content of a ocean asset (referenced by a DID).
  - The implementation needs to access the input asset to perform the computation.
- Register an asset with a certain metadata (which includes provenance)
- Upload the content of a registered asset. 
- The namespace needs to be added to the list of ahead-of-time compiled namespaces (by adding it to :aot in the project.clj)