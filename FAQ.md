Drop any frequently asked questions you have to yourself in this page, along with their answers! It would be of help to future interns who have the same questions.
***
# FAQ

**Why do we have to wrap software for BioNix?**

Among its other functions, BioNix is a library which contains commonly used bioinformatics tools. However, this doesn’t include all bioinformatics software. Thus, it is necessary for making new software available in BioNix.

**What is a nix build command?**

It builds the derivations described by the Nix expressions in paths. If the build succeeds, it places a symlink to the result in the current directory. The symlink is called result. If there are multiple Nix expressions, or the Nix expressions evaluate to multiple derivations, multiple sequentially numbered symlinks are created (result, result-2, and so on).

If no paths are specified, then nix-build will use default.nix in the current directory, if it exists. If an element of paths starts with http:// or https://, it is interpreted as the URL of a tarball that will be downloaded and unpacked to a temporary location. The tarball must include a single top-level directory containing at least a file named default.nix.

**Distinguishing between Nixpkgs, NixOS, BioNix and Nix.**
* Nix is a package manager and build system that is designed to handle package management in a way that ensures reproducibility, isolation, and flexibility across different systems and environments. It forms the foundation of the NixOS Linux distribution, though it can also be used on other Linux distributions and even macOS.
* NixOS is a Linux distribution built around the Nix package manager. It is unique in its declarative configuration and reliable system management.
* Nixpkgs is a collection of packages for the Nix package manager. It allows users to build software in a reproducible manner across different platforms.
* BioNix is a bioinformatics pipeline management system that leverages the power of the Nix package manager to create reproducible, flexible, and scalable **bioinformatics** workflows.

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
