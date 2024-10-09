NanoGW is an open-source Fortran package designed to calculate the excited-state properties of materials. It complements PARSEC and performs the following calculations using real-space grids based on the solution of the Casida equation: 

* Linear-response time-dependent density functional theory
* Full-frequency GW calculation, with or without LDA vertex function
* Bethe-Salpeter equation construction and solution

[The first version of NanoGW](https://doi.org/10.1103/PhysRevLett.132.126402), originally named RGWBS, was developed by Murilo L. Tiago and James R. Chelikowsky from the University of Texas at Austin between 2004 and 2009. Linda Hung, Serdar Ogut, Weiwei Gao, and Zhao Tang have been continuously improving the relevant computational methods and enhancing the software capability. In recent years, Weiwei Gao from Dalian University of Technology has implemented two significant methods: [a symmetry-adapted interpolative separable density fitting (ISDF) method](https://doi.org/10.1021/acs.jctc.9b01025) and [a Lanczos method](https://doi.org/10.1103/PhysRevLett.132.126402), drastically speeding up calculations and enabling the study of large-scale systems. 

NanoGW has been tested and optimized for molecules and nanoclusters, though its functionality for crystals remains less tested. It has been run on various Linux/Unix systems, including NERSC Perlmutter, TACC Stampede3, workstations at the Oden Institute at UT Austin, and personal computers running Ubuntu or macOS. 
