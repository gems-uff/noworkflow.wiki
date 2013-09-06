## The NoWorkflow project

The NoWorkflow project aims at allowing scientists to benefit from provenance data analysis and execution caching even when they don't use a workflow system. Also, the goal is to allow them to avoid using naming conventions to store files originated in previous executions. Currently, when this is not done, the result and intermediate files are overwritten by every new execution of the pipeline.  

###Goals 
* Allow scientists to use pipelines written in any programming language and still benefit from provenance information.  
* Capture provenance to allow answering questions like: what were the parameter used to generate this file?; what files were generated in the executions of user vanessa?; what algorithm generated the best result? 
* Allow caching previous results, so re-executing expensive computation can be avoided whenever possible. This includes both memory cache and persistent cache.   

###Approach 
* Use Aspect Oriented Programming (AOP) to instrument code and capture prospective and retrospective provenance.
* Use program slicing to capture dependencies between method and function calls. 
* Use hash codes to detect when a method needs to be re-executed -- if its hash remains the same, there is no need to re-execute it, unless it is non-deterministic. 

###Ideas and Open Problems

**HASH**

* Extract a signature for each file (method?) via SHA1 and instrument every method call using AOP, registering the exact caller and callee versions (SHA1), and the input and output data.
* Is it possible to compose hash signatures to precisely identify data? For instance, we have the program (method) signature, the parameter signatures, the file signatures, etc.
* What defines the behavior of an activity (module, method, etc.) is not the upstream activities, but the inner activities. This way, we should compute the hashing recursively considering this chain of activities inside an activity.
* How to store hash and results in the most transparent way possible? Use an embedded BD in Python? 

**NON DETERMINISM**

* Due to the existence of non-deterministic methods, it would be necessary to ask developers to annotate when reuse behavior applies or not. Possible reasons of non-determinism: use of files, network, database, change in lib versions.
* Try to capture file manipulation and instrument those in the code.
* Could we use program slicing or fine grained hashing (methods) to capture the exact impact of a file edit? This could avoid invalidating all methods if a line is changed in a file. We could approach this as an evolution of a coarse grained approach to have something useful fast.
* How to detect that a lib used by the program code has changed? This invalidates de cached results. Use the ``info`` Python method to get the lib version?
* We could transparently intercept the file read/write calls to check if the file is available in the versioned store.But how to map file name with different hashes created for each file version?
* Differently from String Links, we should not be in a SWfMS and we should not require the specification of which files are stored or not by the user. Maybe in a first implementation we could define a special file type and make users use them every time they need to capture all versions of that file. 
* Is it possible to add some decision via AOP to choose weather to run again or reuse cached results? Probably yes: [http://stackoverflow.com/questions/1371104/advise-in-aspectj-to-change-control-flow](http://stackoverflow.com/questions/1371104/advise-in-aspectj-to-change-control-flow)
* How to handle exceptions? 
  