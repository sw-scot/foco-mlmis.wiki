Naser Sedaghati, Te Mu, Louis-Noël Pouchet, Srinivasan Parthasarathy and P. Sadayappan.
**Automatic Selection of Sparse Matrix Representation on GPUs.**
In ACM International Conference on Supercomputing (ICS'15). ACM Press, Newport Beach, CA, June 2015. 
[[pdf](http://web.cse.ohio-state.edu/~pouchet/doc/ics-article.15b.pdf)]

_Very naive paper, but an example of using decision trees and an example of analyzing the data to figure out what are good features to represent the problem._

***

Mahesh Ravishankar, Roshan Dathathri, Venmugil Elango, Louis-Noël Pouchet, Atanas Rountev, P. Sadayappan, and J. Ramanujam.
Distributed Memory Code Generation for Mixed Irregular/Regular Computations.
In 20th ACM SIGPLAN Symposium on Principles and Practice of Parallel Programming (PPoPP'15). ACM Press, San Francisco, CA, February 2015. 
[[pdf](http://web.cse.ohio-state.edu/~pouchet/doc/ppopp-article.15.pdf)]

_A compiler to optimize sparse computations, among other things, for CPUs on distributed clusters._

***

Martin Kong, Richard Veras, Kevin Stock, Franz Franchetti, Louis-Noël Pouchet and P. Sadayappan.
When Polyhedral Transformations Meet SIMD Code Generation.
In ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI'13). ACM Press, Seattle, WA, June 2013. 
[[pdf](http://web.cse.ohio-state.edu/~pouchet/doc/pldi-article.13.pdf)]

_The first paper that introduces the notion of performance contract between compiler layers, for best performance. One research problem I want to address is: can we *automatically* discover performance contracts, using machine learning? _

***

Eunjung Park, John Cavazos, Louis-Noël Pouchet, Cédric Bastoul, Albert Cohen and P. Sadayappan.
Predictive Modeling in a Polyhedral Optimization Space.
In International Journal of Parallel Programming (IJPP). Springer Verlag, 2013. In press. 
[[pdf](http://web.cse.ohio-state.edu/~pouchet/doc/ijpp-article.13.pdf)]

_A long paper on using ML and combining models to predict high-level program transformations for CPUs that will improve performance._

***

Louis-Noël Pouchet, Peng Zhang, P. Sadayappan and Jason Cong.
Polyhedral-Based Data Reuse Optimization for Configurable Computing.
In 21st ACM/SIGDA International Symposium on Field-Programmable Gate Arrays (FPGA'13). ACM Press, Monterey, California, February 2013. 
[[pdf](http://web.cse.ohio-state.edu/~pouchet/doc/fpga-article.13.pdf)]

_A tool to map effectively affine computations to FPGAs. I have a few papers on the topic, 3 being best paper awards._

***
 
Kevin Stock, Louis-Noël Pouchet and P. Sadayappan.
**Using Machine Learning to Improve Automatic Vectorization.**
In ACM Transactions on Architecture and Code Optimization (TACO). Special issue on high-performance and embedded architectures and compilers, Volume 8 Issue 4, January 2012. 
[[pdf](http://web.cse.ohio-state.edu/~pouchet/doc/taco-article.12.pdf)]

_Another example of using ML to improve the compiler, here to improve the SIMD vectorization. Some interesting work in the feature characterization, and in the rank-ordering models._

***
 
Louis-Noël Pouchet, Uday Bondhugula, Cédric Bastoul, Albert Cohen, J. Ramanujam, P. Sadayappan and Nicolas Vasilache. 
**Loop Transformations: Convexity, Pruning and Optimization.**
In 38th ACM SIGACT-SIGPLAN Symposium on Principles of Programming Languages (POPL'11). pp 549--562, Austin, TX, January 2011. Also appeared in ACM SIGPLAN Notices 46(1):549--562.
[[pdf](http://web.cse.ohio-state.edu/~pouchet/doc/popl-article.11.pdf)]

_More on the math side, it presents how to build space of program transformations in the compiler. The ML/heuristic/whatever is essentially in charge of selecting a point in such space, or a reduced version of it._

***
 
Louis-Noël Pouchet, Cédric Bastoul, Albert Cohen and John Cavazos. 
**Iterative Optimization in the Polyhedral Model: Part II, Multidimensional Time.**
In ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI'08). pp 90--100, ACM Press, Tucson, Arizona, June 2008. Also appeared in ACM SIGPLAN Notices 43(6):90--100.
[[pdf](http://web.cse.ohio-state.edu/~pouchet/doc/pldi-article.08.pdf)]

_Develop genetic algorithms (with new, custom operators) to traverse transformation space._