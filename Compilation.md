Starting in 3.0, PKMN-NTR uses [PKHeX.Core](https://github.com/kwsch/PKHeX) for Pokémon editing, legality checking and other functions. This dependency was added as a project reference, so the Core is now independent from the application, so you can now access to the latest commits in PKHeX by just updating the application and then compiling again the program.

**However, this change makes it mandatory to have PKHeX source alongside with PKMN-NTR source in order to open the project and compile it.**

In Visual Studio, if you have the [GitHub Extension](https://visualstudio.github.com/) installed, you can easily add both sources in the _Team Explorer - Connect_ window, just go to Local Git repositories and clone the two repositories using the following URL's:

* https://github.com/kwsch/PKHeX.git
* https://github.com/drgoku282/PKMN-NTR.git

Or you can go to [PKMN-NTR](https://github.com/drgoku282/PKMN-NTR) and [PKHeX](https://github.com/kwsch/PKHeX) GitHub pages, click on _Clone or download_ and select _Open in Visual Studio_, it will open the application to clone the repository. After cloning both, you can open the PKMN-NTR solution and compile it.

At the end, in order to make PKMN-NTR recognize PKHeX source the folder structure should be the next one:

* Common parent folder
  * PKMN-NTR
    * License and Readme files, and other PKMN-NTR folder
  * PKHeX
    * License and Readme files. also other PKHeX folders

PKMN-NTR also uses the following dependencies, if you have the NuGet package manager already installed, it will download them automatically:

* Fody
* Costura.Fody
* Octokit

**Note:** Compilation has only been performed on Visual Studio IDE. Don't use the Mono- build settings. Also development is being held using the last stable version of PKHeX, if you user newer commits there might be some bugs.