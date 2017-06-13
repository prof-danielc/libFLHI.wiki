Welcome to the libFLHI wiki!

TODO list:
- [ ] fix all IEEE 754 floating point issues
- [ ] define explicit default move constructor for class Region
- [ ] fix public / private.
- [ ] apply const correctness.
- [ ] code currently treats each row as a coordinate, where each column is a single coordinate. both Eigen and Matlab are column-major by default so this impacts performance (cache locality). change columns to coordinate sets (this will be a big change!).