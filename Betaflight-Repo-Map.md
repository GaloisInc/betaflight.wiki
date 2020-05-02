# The purpose of this document
Betaflight is a large open-source software project that supports dozens of flight controllers. The project has been around for years, with thousands of commits from hundreds of volunteer developers. Because of the sheer scale of the project the Betaflight repo is quite complex, and can take some time to become familiar with.

The purpose of this document, and its ‘sub-documents’, is to give the user a general understanding of what can be found where within the repo. This document will begin by describing the basic file structure of the repo from the top-down perspective. Additional ‘sub-documents’ are provided to give users more detail about individual folders and files.

# The top level folders
The top level of the Betaflight repo contains several large folders, each of which has its own unique purpose. See below for a brief explanation of each folder and a link to that folder’s own document:
### Capstone: 
This folder was created by our capstone team and is not part of the original Betaflight repo. It includes project management documents from our 2020 capstone project. Documents like the PDS, project addendum, weekly progress reports, and others can be found here.
### Docs: 
This folder contains original Betaflight documentation created by the project’s volunteer developers. It includes useful information for everyone; from casual drone hobbyists, to incoming project developers. While there is a lot of useful information here, the Docs folder doesn’t come close to covering every aspect of the project. It’s useful to become familiar with the Docs folder, but don’t expect it to reveal all of Betaflight’s inner workings.
### Lib: 
This folder contains microcontroller-specific libraries for each type of controller that is used on Betaflight-compatible flight control boards. There are currently five primary ARM microcontroller models which Betaflight fully supports: STM32F1, STM32F3, STM32F4, STM32F7, STM32G4, STM32H7. Each of these models has its own set of drivers and middlewares. The lib folder is where these model-specific libraries are stored.
### Make: 
This is a very important folder in the Betaflight repo. It contains all of the makefile ‘fragments’ which Betaflight uses to build executable files for the dozens of supported flight controller models. Each of these ‘fragments’ serves its own purpose, and each gets called by Betaflight’s primary Makefile (see section below), in a tree-like hierarchical structure. See the Makefile sub-document for more details about the structure of the make process.
### [Src:](https://github.com/GaloisInc/betaflight/wiki/Src-Folder) 
This is also a very important folder - it includes all of the project's .c source files. This file is by far the deepest within the repo - it contains many sub-folders, each of which contain many, many subfolders of its own. Each of the relevant subfolders takes some explaining, so please see the sub-documents for more details.
### Makefile: 
This isn’t a folder persay, but it is just as important as any of the folders listed above. This is Betaflight’s top-level Makefile - it is used to build executable files for the dozens of supported flight controller models. As mentioned above, Betaflight employs tree-like hierarchical structure during the make process. During the make process, execution is routed through several makefile fragments - other .mk files used to accomplish specific tasks during the make process. These files are called from this top-level makefile. The top-level makefile is responsible for the overall execution flow of the make process - i.e. everything starts and ends here. It’s quite large, so please see the makefile sub-document for more details.

This is the end of the top-level discussion of Betaflight’s repo hierarchy. For more information about any of the folders above (including information about each folder’s sub-folders), please follow the hyperlink for each folder, or see the wiki sidebar for direct access.
