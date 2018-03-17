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
* simulated mode to estimate the noise propagation, and validate the parameters wrt. security.

* circuit bootstrapping? (how the user can use it?)

## multithreading

From a user's perspective, there are multiple threading models. Which one do we want to support?
* manual pthread single-use threads?
* threadpooling (pthread or openmp)?
* asynchronous with callbacks?
* dependency graph (makefile like)?

Idea:
* initialization -> thread context
* all subsequent calls pass the thread context in argument
* different thread context => can run in parallel, but the thread itself is not managed by TFHE.

## HE Standards homomorphicencryption.org
* review the parameters selection and ensure it conforms to the new standard specification (homomorphicencryption.org)
* Make sure that TFHE is not left out by the API standard draft (backend API of TFHE)

## Internal Changes

* move to a C++11 internal API, support C/C++ user-level API
* pass allocator in argument.
* (parallel) encryption noise generation via cSHAKE standard (parallel version)
* Gaussian noise -> binomial noise? (like in New Hope?)
