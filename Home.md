Welcome to the RustRay wiki!

## Quick Start

You'll want to install any dependencies for the Rust Piston Library.
I suggest going to their [quick start page](https://github.com/PistonDevelopers/Piston-Tutorials/tree/master/getting-started) to find out what you need to install. 
You'll definitely need FreeType if you don't want a build error. Otherwise, just clone
this repo and then Cargo build --release and you're set.

The RayTracer takes command line args to position the camera and the look at position.
Navigate to the target/release folder after you build and execute the program.

You can optionally have 0, 3 or 6 command line args. 0 defaults to a preset camera position.
3 args will specify the Eyes X , Y and Z coords.
6 args will specify the EYE and LOOKAT XYZ coords respectively as X Y Z X Y Z
You call the code like so ./rust_ray X Y Z X Y Z and you are set.

Using Cargo to pass args is tricky because it won't accept negative string values easily as it treats the '-' character as a linking flag. Also, if your args can't be parsed as an f64 value, the program will panic and exit. 