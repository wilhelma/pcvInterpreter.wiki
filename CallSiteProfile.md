The **CallSiteProfile** keeps track of a call_site_profile_t profile for each call site throughout the Parasite tool's computation. At the end of the computation, each call_site_profile_t is converted to a call_site_end_profile_t, which provides additional information used in the final report of each call site. 

The **work** is the total runtime of all instructions.
The **span** is the total runtime of instructions on the critical path. 
The **count** is the number of invocations of a call site. 










