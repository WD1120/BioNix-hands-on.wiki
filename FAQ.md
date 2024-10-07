Drop any frequently asked questions you have to yourself in this page, along with their answers! It would be of help to future interns who have the same questions.
***
# FAQ

**What should I do first?**

Understanding the basic terminologies and processes first are crucial. Then, you can start preparing any technicalities such as installing, writing expressions, etc.

**Is there any advices to start?**

* Do not hesitate do ask questions, either to your team or the supervisors/instructors.
* Have a look through nixpkgs to grasp what an expression should look like, you do not have to start from scratch.
* Remember to fully understand the technical basic such as terms' definition and processes first before starting doing anything.
* Keep the wiki's writing tone uniform and professional.
* Most importantly, have fun!

**Why do we have to wrap software for BioNix?**

Among its other functions, BioNix is a library which contains commonly used bioinformatics tools. However, this doesn’t include all bioinformatics software. Thus, it is necessary for making new software available in BioNix.

**What is a nix build command?**

It builds the derivations described by the Nix expressions in paths. If the build succeeds, it places a symlink to the result in the current directory. The symlink is called result. If there are multiple Nix expressions, or the Nix expressions evaluate to multiple derivations, multiple sequentially numbered symlinks are created (result, result-2, and so on).

If no paths are specified, then nix-build will use default.nix in the current directory, if it exists. If an element of paths starts with http:// or https://, it is interpreted as the URL of a tarball that will be downloaded and unpacked to a temporary location. The tarball must include a single top-level directory containing at least a file named default.nix.

**Distinguishing between Nixpkgs, NixOS, BioNix and Nix.**

* Nix: A package manager that builds and manages packages in a reproducible and isolated way​ -> Manager
* Nixpkgs: The default collection of packages available through the Nix package manager, covering a wide range of software -> Collector
* BioNix: A set of Nix packages and workflows specifically tailored for **bioinformatics** applications​ -> Bioinformatics Collector
* NixOS: A Linux distribution built on Nix, providing a fully declarative system configuration and reproducibility -> Brain/System

**What is Kraken2 and TRF?**

* Kraken2: A taxonomic sequence classifier that uses exact k-mer matches to assign taxonomic labels to DNA sequences.
* TRF (Tandem Repeats Finder): A program that identifies tandem repeats in DNA sequences.

**How do I add Kraken2 and TRF to Nixpkgs?**

Steps for Adding New Packages:
* Clone the Nixpkgs repository:
```bash
git clone https://github.com/NixOS/nixpkgs.git
cd nixpkgs
```
* Create a new package definition for Kraken2 and TRF by writing a default.nix file for each software in a new directory under pkgs/applications/science/biology.
* For Kraken2: You will typically fetch the source using a fetchFromGitHub function.
* For TRF: You may need to handle any specific binary requirements, as TRF often has licensing constraints. Use fetchurl or similar for TRF binaries.
