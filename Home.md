
***
Welcome to the New-Random-Model-D-n-p-q wiki!

This project is based on **The New Random model D(n,p,q)** introduced in [this paper](https://www.ijcai.org/Proceedings/2017/0071.pdf).

This model introduces a new parameter (q) to the existing random model [Erdos-Renyi D(n,p)]. The introduced parameter q will model the symmetric attacks of the random graph.

As per the paper, if q > q*, the generated random model will always have an admissible set where q* is be based on p as mentioned below:

`[4q/(1+q)^2]=p`

The mentioned research paper also described a custom recursion based solver for computing extensions and as future work, the author described using state-of-the-art solvers to get a better understanding about which solvers will be of great use for the society as a whole. As the output performance of the custom recursion based solver is better explained in the research paper, this project aims to compare the output performance of the Modern SAT solver (MiniSAT) with the used solver.

As an initial performance measure, the time taken to compute extension using the two different solvers for the same graph instance is compared for various values of n, p and q.

_**Sample graph output for the average value of 100 graph instances is shown below:**_

![Image Not available](https://user-images.githubusercontent.com/29046579/103363761-f39a3a00-4ae1-11eb-9e29-7d907383d58c.png)

Extension computation for various values of n (=256,512) and p (= 0.181, 0.331, 0.64) are being processed. As the computation takes too long for certain values, only 25 graph instances are used for performance analysis. The performance measure graph will be updated here once they are available.

Also, the project validates the output of SAT-based solver and custom solver by checking the instances computed by the two solvers. Extension computed will not be valid if either of the following is True: `SAT-based solver computes no extension and Custom solver computes an extension` or `SAT-based solver computes an extension and Custom solver computes no extension`. One can validate the outputs in this regard, however, no such invalid extension occurred.

Although MiniSAT is one of the best SAT solvers, the custom solver seems to work better than it. The reason for this might be because of the lack of custom branching heuristics in MiniSAT solver _(where VSIDS branching heuristic is used)_ and the use of BRmcha [most-constrained-hostile-argument] in the custom solver. The project will be extended in further works by using custom branching heuristics for SAT solver to gain further insights about the two solvers and their performance.

Note: **_satispy_** python package available for computing SAT solver is used in this project