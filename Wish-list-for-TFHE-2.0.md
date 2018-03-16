# Wish list for TFHE 2.0

We will soon start the development of the second version of TFHE.

On this page, you can put thoughts, feature requests and API changes that you would like to see in the next version of the library.

Feel free to edit !

## Additional features

* Public key support
* LUT and Automata evaluation
* Packing/Unpacking in Torus-RingLWE ciphertexts
* multibit mux/demux
* Windows support
* multithreading

## multithreading

From a user's perspective, there are multiple threading models. Which one do we want to support?
* manual pthread single-use threads?
* threadpooling (pthread or openmp)?
* asynchronous with callbacks?
* dependency graph (makefile like)?

## Internal Changes

* move to a C++11 internal API, support C/C++ user-level API
* (parallel) encryption noise generation via cSHAKE standard
* Gaussian noise -> binomial noise? (as per New Hope?)
