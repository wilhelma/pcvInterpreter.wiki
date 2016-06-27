The **CallSiteProfile** keeps track of a call_site_profile_t profile for each call site throughout the Parasite tool's computation. At the end of the computation, each call_site_profile_t is converted to a call_site_end_profile_t, which provides additional information used in the final report of each call site. 

The **work** is the total runtime of all instructions.
The **span** is the total runtime of instructions on the critical path. 
The **lock span** is the total runtime of instructions executed while one or more locks are engaged. 
The **count** is the number of invocations of a call site. 

Variables not marked with "top" or "local" indicate the total work, span, or count for all executions of s that are not recursive _executions_ of s.

Variables marked with **top** indicate the total work, span, or count for all executions of s that are not recursive _invocations_ of s.

Variables marked with **local** indicate the total span, work, or count for a call site s that calls or spawns a function f, but only from instructions executed under s, not including instructions executed under f’s call sites.










