# Short Avoiding Words for Automata with a Long Cycle and One Fixed Point

**Author:** Xinyi Zhou (周心怡)  
**Affiliation:** School of Intelligent Software and Engineering, Nanjing University  
**Date:** December 3, 2026

## Overview

This repository contains the manuscript and supplementary materials for the study of short avoiding words in synchronizing automata.

We consider strongly connected binary automata in which one letter acts as a long cycle on all but one state, fixing the remaining state, while the other letter is a singular transformation.

The main objective is to establish sufficient conditions under which every state admits an avoiding word of length at most \(2n-2\), in connection with the avoiding threshold conjecture of Kisielewicz, Kowalski, and Szykuła.

## Main Results

The manuscript establishes several sufficient conditions for the avoiding-length bound.

1. **Low-rank case:** The bound holds for transformations of rank at most four.
2. **Predecessor-density bound:** For arbitrary rank \(r\geq 4\), the bound holds when
   \[
   (r-2)k\leq m,
   \]
   where \(k\) is the number of cycle states mapped to the fixed point.
3. **Exact-density boundary:** The equality case is treated using exact translational tilings, reflection arguments, and cyclic-gap estimates.
4. **Rank-five extensions:** Additional parameter ranges are established through combinatorial counting and difference-set conditions.
5. **Arbitrary-rank reduction:** A multiplicative reduction provides another sufficient condition when the complement of the predecessor set is small.

The results also give bounds on the number of occurrences of the singular letter required in the constructed avoiding words.

## Methods

The proofs combine techniques from:

- Combinatorics on finite cyclic groups;
- Translational tilings and periodicity;
- Additive and difference-set arguments;
- Counting and recurrence relations;
- Rank reduction in finite transformations.

## Manuscript

The main manuscript is:

`KKS_Avoiding_Words_Zhou.tex`

It can be compiled using XeLaTeX.

## Scope

This work establishes sufficient conditions for the avoiding-length bound within a structured class of binary automata. It does **not** claim to resolve the general KKS avoiding threshold conjecture.

## Reference

A. Kisielewicz, J. Kowalski, and M. Szykuła, *Experiments with Synchronizing Automata*, CIAA 2016, Conjecture 5.

M. Szykuła, *Synchronizing Automata: Open Problems*, 2026.

## Author

Xinyi Zhou (周心怡)  
School of Intelligent Software and Engineering  
Nanjing University
