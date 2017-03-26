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

### Notes
- Development is being made on Microsoft Visual Studio 2017 (2015 should work too).
- Don't use the Mono- build settings.
- The latest stable version of PKHeX.Core is used for building, if you user newer commits there might be some bugs or the program will not compile at all.
- To revert to a previous commit, open PKHeX source in Visual Studio, go to _Team Explorer_, select _Sync_. Pull all recent commits and then go to _Actions_ -> _View History_. Search for the commit listed below and reset your local repository deleting all changes.
- **Current stable version of PKMN-NTR was built using the following PKHeX commit:**
  - Number: 9106896
  - Name: Update 170318
  - Commit ID: 910689690931abb0fd0978ef2ad07d13126175f6
  - Date: 17/03/2017 11:27:59 p. m.
  - URL: https://github.com/kwsch/PKHeX/commit/910689690931abb0fd0978ef2ad07d13126175f6