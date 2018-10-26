[1] Resources exhaustion for different reseasons overload, inadequate system recourse planning, or transient software failures which consume resources until a crash. The article proposes a _framework_ based on machine learning techniques to predict the time to crash when the __system suffers software errors such as memory leaks which consume resources randomly and gradually__. The study does emphasis on the memory leaks. They explain that _Clustering is the most used technique to minimize outages in industry_, and today most business-critical servers apply some sort of _server-redundancy, load-balancers, and fail-over techniques_. 

They explain that on the literature the three reasons for downtime are:
+ Human o operator errors (40%)
+ Software errors (40%)
+ Hardware errors (20%)

According to [1][2], software errors can be divided into two main categories: 
+ Heinsenbugs, they manifest themselves and disappear nondeterministically. they are more difficult to analyze. These failures are related to memory, CPU time, processes, connectivity, etc. 
+ Bohrbugs, they are deterministic and easy to fix through traditional testing and debugging. 

As I explained the work proposes a framework, specifically, it's focused to predict the time until crash for the application servers to indeterministic software faults. Moreover, due they main were to make a real-time system, they only analyzed machine learning with low computation needs.

They took a set of predefined _measurements_ 

\mathcal{W}(A,f) = (T,\bar{f})


## References

+ [1] Alonso, J., Berral, J., Gavalda, R., & Torres, J. Predicting web application crashes using machine learning.