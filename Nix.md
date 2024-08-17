
# Nix
Means the language and the implementation of the language (interpreter).
The interpreter implements all the semantics of the Nix language (caching etc).
 
# Nixpkgs
A package manager that has a collection of software (and expressions of how to build software) implemented/expressed in Nix the language.
Users can use the software within, and developers can contribute and create software in Nixpkg. 

# Nix expression
Nix the language. 
#### Running Nix expressions
Installing Nix: https://nix.dev/install-nix#install-nix
Simple Nix expressions that can be run in Terminal, with command 
```
$ nix repl
```
https://nix.dev/tutorials/nix-language


# NixOS
A standalone operating system builds on Nixpkgs, which is another set of expressions that define and configure the OS, and lives in the Nixpkg repository. 
It is Linux and uses the same set of software that are available on Linux. 
https://cache.nixos.org is where the caching is stored. 


# BioNix 
Similar to NixOS, sits on top of Nixpkgs and uses the software provided by Nixpkgs to run bioinformatics workflow. 
It is written in Nix, but not part of Nix. 


