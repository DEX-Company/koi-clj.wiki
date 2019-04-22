The APIs required by callers are:

- operation.invoke() 
  - if asynchronous, it might return a job id. It is up to the calling API to define a mechanism for asynchronous operations.
- operation.get_response(job_id)

In detail: 

Koi (the reference implementation)  serves a REST API as documented in DEP-8. Starfish clients need to provide an API for the client be able to:

##  Pre-invoke stage

- Find the operation (in the same manner as finding an asset).

## Invoke stage

at this stage, invoke the operation, with support for:

- one or more inputs
- one or more outputs
- the operation may be synchronous (return in the same thread), or
- asynchronous (return a job id, which need to be subsequently queried)

## Post Invoke

- get the result of the operation, given a job id.