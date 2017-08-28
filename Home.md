Welcome to the PhaseSpace wiki!


We have few RNG we can test
1. Psudo RNG Mersenne twister (best out there)

2. Quasi RNG
 * The first Sobol sequence is referred to in the documentation as "Sobol (A659)". 
The first 1111 direction numbers for this sequence are based on Algorithm 659 of Bratley and Fox (1988) 

(Bratley P and Fox B L (1988) Algorithm 659: implementing Sobol's quasirandom sequence generator ACM Trans. Math. Software 14(1) 88–100)

with the extension proposed by Joe and Kuo (2003).

(Joe S and Kuo F Y (2003) Remark on Algorithm 659: implementing Sobol's quasirandom sequence generator ACM Trans. Math. Software (TOMS) 29 49–57)

For dimensions greater than 1111 the direction numbers could be randomly generated.
 
* The second sobol sequence is based on the work of Joe and Kuo (2008). 

Joe S and Kuo F Y (2008) Constructing Sobol sequences with better two-dimensional projections SIAM J. Sci. Comput. 30 2635–2654
The first 10000 direction numbers for this sequence could be based on this work 

 * The last sequence is of the Niederreiter sequence the lowest num of dims 

Niederreiter H (1988) Low-discrepancy and low dispersion sequences Journal of Number Theory 30 51–70

******Scrambling of the quasi RNG

This implementation of scrambled quasi-random sequences is based on TOMS Algorithm 823 and details can be found in the paper below, Hong and Hickernell (2003). 

Hong H S and Hickernell F J (2003) Algorithm 823: implementing scrambled digital sequences ACM Trans. Math. Software 29:2 95–109



Three methods of scrambling are available; 

1. the first a restricted form of Owen's scrambling (Owen (1995)), 

Owen A B (1995) Randomly permuted (t,m,s)-nets and (t,s)-sequences Monte Carlo and Quasi-Monte Carlo Methods in Scientific Computing, Lecture Notes in Statistics 106 Springer-Verlag, New York, NY 299–317 (eds H Niederreiter and P J-S Shiue)

2. the second based on the method of Faure and Tezuka (2000) 

Faure H and Tezuka S (2000) Another random scrambling of digital (t,s)-sequences Monte Carlo and Quasi-Monte Carlo Methods Springer-Verlag, Berlin, Germany (eds K T Fang, F J Hickernell and H Niederreiter)


3.  the last method usualy combines the first two.


To test the quality of the RNG there are 2 main test DIEHARD and TU01

1. P. L’Ecuyer and R. Simard, ACM Transactions on Mathematical Software 33, 4,
Article 1, December 2007.

The C library is :  http://simul.iro.umontreal.ca/testu01/tu01.html

2. I did not find a reference to this DIEHARD library, I think the first one should be enough