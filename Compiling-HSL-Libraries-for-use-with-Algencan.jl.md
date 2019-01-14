This page documents how to compile HSL MA57 to use with Algencan (only MA57 for now).

1. Get the source code from HSL buy heading to <http://www.hsl.rl.ac.uk/catalogue/hsl_ma57.html>. I only have access to the academic version, so this documentation is assuming that you have that version. Probably the code is the same for both the academic and paid version, so the documentation should work anyhow. After downloading the code you should have a file named `hsl_ma57-5.2.0.tar.gz`.

1. Get the latest version of 4.0.X METIS from <http://glaros.dtc.umn.edu/gkhome/fsroot/sw/metis/OLD>. In my case I got the file `metis-4.0.3.tar.gz`.

1. Put the sources obtained above in a new directory that you created only for the compilation and move there.

1. Unpackage metis and compile it with `-fPIC`. I did
```bash
tar xvf metis-4.0.3.tar.gz
cd metis-4.0.3
make COPTIONS=-fPIC
cd ..
```
``


