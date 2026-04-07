# CBS Problem

## Problem definition

The *Cyclic Bandwidth Sum* (CBS) problem for graphs is a well-studied combinatorial optimization problem whose main objective is to embed a $n$-vertex undirected and unweighted graph into the cycle $C_n$, such that the sum of (cyclic) difference of labels of adjacent vertices is minimized. It was first studied by Yuan in 1995 who demonstrated that it is a NP-hard problem [1]. The CBS problem arises in some important application areas like VLSI designs [2,3], code design [4], simulation of interconnection networks for parallel computer systems [5] and scheduling in broadcasting based networks [6].

The CBS problem can be defined formally as follows. Let $G=(V,E)$ be a finite undirected graph (the guest) of order $n$ and $C_n$ a cycle graph (the host) with vertex set $|V_H|=n$ and edge set $E_H$. Given an injection $\varphi : V\rightarrow V_H$, representing an embedding of $G$ into $C_n$, the cyclic bandwidth sum (the cost) for $G$ with respect to $\varphi$ is defined as:

$$Cbs(G,\varphi)=\sum\limits_{(u,v)\in E}|\varphi(u)-\varphi(v)|_n,$$ 

where $|x|_n=\min\{\,|x|, \text{\space} n-|x|\,\}$ (with $1\leq |x| \leq n - 1$) is called the *cyclic distance*, and the label associated to vertex $u$ is denoted $\varphi(u)$. 

The CBS problem consists in finding the optimal embedding $\varphi^\ast$, such that $Cbs(G,\varphi^\ast)$ is minimum.

## Benchmark instances

- **instances-PPSN2018.zip:** A set of 25 topologically diverse and representative instances belonging to three diﬀerent types:
Cartesian products, paths, cycles, and Harwell-Boeing graphs. It was reported in the [7] and contains instances whose size ranges from 24 to 425 vertices and from 46 to 3,720 edges. 

- **instances-IEEEAccess2019.zip:** A set of 40 topologically diverse graphs reported in [8]. The set includes 6 Cartesian products
of graphs, 24 sparse matrices from the Harwell-Boeing collection, 2 paths, 2 cycles, 2 wheels, and 4 $k$-th powers
of cycle ($k \in \\{2,10\\}$). The instances size varies from 24 to 715 vertices and from 59 to 3,720 edges.

- **instances-EJOR2019.zip:** A set of 20 benchmark instances used in [9]. These instances were previously reported in the CBS literature. They
are grouped into four different subsets which include: six Cartesian products of graphs with known upper bounds, five standard graphs with known optimal solution values, five graphs arising from scientific and engineering practical problems coming from the Harwell–Boeing Sparse Matrix Collection, and four random graphs constructed with the Erdös–Rényi generator provided by [NetworkX 1.11](https://networkx.org/en/). The instances size varies from 200 to 240 vertices and from 199 to 13,827 edges.


## Source codes

- **Dynamic multi-armed bandit algorithm, DMAB+MA (DMAB-MA-Mar2019.zip).** Please cite [8]. 

- **Memetic algorithm, MA (MA-Ago2018.zip).** Please cite [7].

## Computational results

- **Detailed Results (bestResults_Summary_dmab.pdf).** This file contains a sumary of the results from our experiments with the DMAB+MA algorithm reported in [8].

- **Detailed Results (bestResults_Summary_ppsn2018.pdf).** This file contains a sumary of the results from our experiments with the MA algorithm reported in [7].


## References

1. J. Yuan, Cyclic arrangement of graphs, Graph Theory Notes of New York, New York Academy of Sciences (1995) 6-10.
2. S. N. Bhatt, F. T. Leighton, A framework for solving VLSI graph layout problems, Journal of Computer and System Sciences 28 (1984) 300-343.
3. J. D. Ullman, Computational Aspects of VLSI, Computer Science Press, 1984.
4. L. Harper, Optimal assignment of numbers to vertices, Journal of SIAM 12 (1964) 131-135.
5. B. Monien, I. H. Sudborough, Embedding one interconnection network in another, Computational Graph Theory, Computing Supplementum 7 (1990) 257-282.
6. V. Liberatore, Multicast scheduling for list requests, in: Proceedings of the 21st Annual Joint Conference of the IEEE Computer and Communications Societies, volume 2, IEEE, 2002, pp. 1129-1137 vol.2.
7. E. Rodriguez-Tello, V. Narvaez-Teran and F. Lardeux. Comparative study of different memetic algorithm configurations for the cyclic bandwidth sum problem, Proceedings of the PPSN 2018, Coimbra, Portugal, Lecture Notes in Computer Science, 11101:82-94, DOI: [10.1007/978-3-319-99253-2_7](https://doi.org/10.1007/978-3-319-99253-2_7), Springer 2018.
8. E. Rodriguez-Tello, V. Narvaez-Teran and F. Lardeux. Dynamic multi-armed bandit algorithm for the cyclic bandwidth sum problem. IEEE Access, 7(1):40258-40270, DOI: [10.1109/ACCESS.2019.2906840](https://doi.org/10.1109/ACCESS.2019.2906840), IEEE Press, March 2019.
9. E. Rodriguez-Tello, F. Lardeux, A. Duarte, and V. Narvaez-Teran. Alternative evaluation functions for the cyclic bandwidth sum problem. European Journal of Operational Research, 273(3):904-919, DOI: [10.1016/j.ejor.2018.09.031](https://doi.org/10.1016/j.ejor.2018.09.031), Elsevier, February 2019.
