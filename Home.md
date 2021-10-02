
***
Welcome to the New-Random-Model-D-n-p-q wiki!

This project is based on **The New Random model D(n,p,q)** introduced in [this paper](https://www.ijcai.org/Proceedings/2017/0071.pdf).

This model introduces a new parameter (q) to the existing random model [Erdos-Renyi D(n,p)]. The introduced parameter q will model the symmetric attacks of the random graph.

As per the paper, if q > q*, the generated random model will always have an admissible set where q* is be based on p as mentioned below:

`[4q/(1+q)^2]=p`

This project compared the performance of the MiniSat with the following branching heuristics:
1. VSIDS (default MiniSat branching)
2. BRmcha-BH3 branching (described in [this paper](https://www.ijcai.org/Proceedings/2017/0071.pdf))
3. a new branching technique - AROFS - Attack Relation Occurrence Factor Summation


As an initial performance measure, the time taken to compute the admissible set using the MiniSat solver with the above three branching for the same graph instance is compared for various values of n, p and q.

_**Sample graph output for the average value of 25 graph instances for n=512, p = 0.75 is shown below:**_

![image2](https://user-images.githubusercontent.com/29046579/119862659-5b8c6980-bf36-11eb-9fd8-3fb94a306b57.png)

The depicted threshold in the research paper worked exactly as mentioned. Near the theoretical threshold value of 0.331 for p = 0.75, all the graph instances have admissible set.