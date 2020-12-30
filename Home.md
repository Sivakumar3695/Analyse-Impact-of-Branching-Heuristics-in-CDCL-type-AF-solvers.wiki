Welcome to the New-Random-Model-D-n-p-q wiki!

This project is based on **The New Random model D(n,p,q)** introduced in [this paper](https://www.ijcai.org/Proceedings/2017/0071.pdf).

This model introduces a new parameter (q) to the existing random model [Erdos-Renyi D(n,p)]. The introduced parameter q will model the symmetric attacks of the random graph.

As per the paper, if q > q*, the generated random model will always have an admissible set where q* is be based on p as mentioned below:

`[4q/(1+q)^2]=p`

The mentioned research paper also described a custom recursion based solver for computing extensions and as future work, the author described using state-of-the-art solvers to get a better understanding about which solvers will be of great use for the society as a whole. As the output performance of the custom recursion based solver is better explained in the research paper, this project aims to compare the output performance of the Modern SAT solver (MiniSAT) with the used solver.

As an initial performance measure, the time taken to compute extension using the two different solvers for the same graph instance is compared for various values of n, p and q.

Sample graph output where the average value of 100 graph instances is shown below:



