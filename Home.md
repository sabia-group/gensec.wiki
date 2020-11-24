# GenSec Tutorial
Life is much better if it is sampled enough

## Introduction
Structure search for organic/inorganic interfaces is a challenging task due to large amount of degrees of freedom that presented by high flexibility of biomolecules. We develop structure search sampling package intended to explore conformational spaces of flexible molecules also with respect to fixed surroundings. In the package we implement flexible way for preconditioning of geometry optimization BFGS algorithm based on Exp (cite), vdW (cite) and FF (cite) like terms.

Authors: Dmitrii Maksimov

! This page is under construction ! 

## Installation
```sh
$ git clone https://github.com/sabia-group/gensec.git
```
We recommend to install dependensies with use of anaconda environments.
Numpy
ASE
networkx

If you want to use gensec as a python library add it to PYTHONPATH and then
import gensec