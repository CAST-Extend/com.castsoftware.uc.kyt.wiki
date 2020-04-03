## Content
* [Description](#Description)
* [In what situation should you install this extension ?](#in-what-situation-should-you-install-this-extension-)
* [CAST AIP platform compatibility](#cast-aip-platform-compatibility)
* [Supported DBMS servers](#supported-dbms-servers)
* [Prerequisites](#prerequisites)
* [Installation instructions](#installation-instructions)
* [Usage](#usage)
* [Expected results](#expected-results)
* [Known issues](#known-issues)
* [Limitations and potential enhancements](#limitations-and-potential-enhancements)
* [Release notes](#release-notes)
* [Configuration file options](#configuration-file-options)



 

## Description
KyT is based upon analysis results performed by CAST and its system level capabilities.

Given a transaction, KyT will explore all the paths from the entry point and depending on the algorithm used, it will select one or more 'paths of interest': paths that start from transaction's entry point, and end at transaction's end points, and that go throught critical violations of the transactions.

Several exploration algorithms are executed:

  - algorithm 00: explore paths that end at table end points only, and select the longest path having the highest number of critical violations. Only one path is then highlighted and it is therefor normal that not all paths are presented (you might be interested in all-0 algorithm to get that view).
  - algorithm 01: same as algorithm 0, but handles differently cycles. Result is very similar except when cycle are found in call graph.
  - algorithm 02: similar to algorithm 0, but doesn't restrict end points to be table (can be java method, COBOL program, web service calls, ...)
  - algorithm 03: similar to algorithm 2, but handles differently cycles.

  - algorithm 04: experimental algorithm that is variant from previous one. May not produce anything, and will probably be removed in future versions. May highlight interesting path.

Then there are several 'all' algorithms that highlight more than one path. They can take some time to compute (KyT will automatically stop the exploration if it lasts more than 6 seconds however) and the views they produce can be complex depending on transaction's complexity (in terms on number of objects, links and critical violations):

  - algorithms all-00/all-01: similar to algorithm 0 and 1 but highlight all the riskiest paths to table: paths that start from transaction's entry point, end at transaction's tables and that go throught critical violations.
  - algorithms all-02/all-03: similar to algorithm 2 and 3, but highlights all riskiest paths.
  - algorithm all-04: similar to algorithm 04...
Variant algorithms differ in the way they treat end points: some restrict end points to be table; and in the way of handling cycles insides path
  - algorithms 10, 11, 12 and 13: these algorithm try to output a more complete call graph as requested by some persons.

_Note: Previous algorithms present only paths from transaction's entry point to one or more transaction's end points. Sometimes, critical violations are not on those paths and hence output views can be frustrated. This was by design however: views build with those algorithm are very often readable by a human._

_Note: algorithm 10, 11, 12 and 13 can generate big and complex views, and sometimes they even can't be render or can take significant time to render.

  - algorithm 10: highlights all paths from transaction's entry point to a critical violation. Paths end at critical violation and no longer to transaction's end points
  - algorithm 11: similar to algorithm 10 but stop at first end points met when in a path containing critical violations
    Note: if a end point is not terminal, then subsequent end points are 'hidden'
  - algorithm 12: similar to algorithm 11 plus paths to end points even if no critical violation in the path
    Node: stops at first end point found, even if it's not a terminal one. Some end points might be hidden then. 
  - algorithm 13: experimental.
some algortihms will select all riskiest paths: paths from transaction entry point to transaction's end points and going throught critical violations


Paths are then graphically illustrated: in a PNG, SVG or HTML/JS view or inserted into CAST Enligthen tool.
* Color code: visualisations use the following color code:
  - Yellow background for transaction's entry point
  - Cornsilk (some sort of yellow) background for transaction's end points
  - Red border for element with critical violations
  - Gray border for element with non critical violations

  Note: colors can be changed in the JSON config file.

## In what situation should you install this extension ?
When you wnt to illustrate transaction's risk, and when you want to 'clean' some transactions.

## CAST AIP platform compatibility
This extension is compatible with CAST AIP v8.3.15+.
It may work with previous version as well.

## Supported DBMS servers
This extension is compatible with the following DBMS servers:
Cast Storage Server 3, Windows and Linux versions.

## Prerequisites
KyT requires
* A regular and up to date in term of license of CAST AIP v8.3.15+ (including Cast Storage Service 3)
* Windows box
* Python v3.4+
* Python library pycopg2
* Graphviz distribution
* vis-network distribution
* Optionally: CAST Report Generator

## Installation instructions
   * Python version 3.4+

     Verify python version by running the following command in a command window:

       `python --version`

     If version is below 3.4 go and install python from https://www.python.org/downloads/

     Be sure to add python interpreter in path

   * Python library psycopg2
     Run the following command in a command window:

     `pip install psycopg2`

   * Graphviz distribution
     
     Download from https://graphviz.gitlab.io/_pages/Download/Download_windows.html and follow the instructions.

     Modify the default configuration file _try.config.json.template_ (in kyt extension bin folder) entry `"gviz-distrib-path"` with the folder containing dot.exe tool.

   * vis-network distribution

     It is included in the resources folder of kyt extension.


## Usage
1. Create a configuration file or copy/paste template one in bin folder (try.config.json.template)

   Mandatory options:
   * keep `"config":":default:"` part, and update only the `gviz-distrib-path` with the location where graphviz has been installed (see [Installation instructions](#installation-instructions)).
   * create (or reuse an existing) `config` part
     - `enable` shall be set to `true`
     - `bd-server`, `dp-port` and `db-schema-prefix` shall be set with analysis configuration
     - `output-root-folder` shall be the root location of outputs.
       
       NB: Parent folder must exist.
     - `transactions` table shall list the transactions to be processed.

       Two options:
       1. for each transaction fullname shall indicate the fullname of transaction object, enable set to to true and subfolder shall contains of the ouput folder to be created under output-root-folder for the transaction. Like:

          `{"#": "ROB, 1, TRI=2919", "subfolder": "[ROB]_01", "fullname": "C:\\Onboarding_Automation\\Webi-Install\\AipNode\\data\\deploy\\webgoat\\main_sources\\webgoat-release-v8.0.0.M26\\WebGoat-release-v8.0.0.M26\\webgoat-lessons\\sql-injection\\src\\main\\resources\\html\\SqlInjection.html", "enable": true, "enable-enlighten": true, "root-object-id": null},`

          Note: `"#"` is a comment; more generally as JSON doesn't support comment, add a '#' at beginning of values to comment them out

       2. Use automatic generation by putting only one generic item in the table:

          ` { "automatic":true, "limit-rob":5, "limit-eff":6, "limit-sec":6 }`

          That will indicate to KyT to extract the top five riskiest transactions regarding Robustness, the top six for Efficiency and the top 7 for Security.

          Transaction's output folders will be named [ROB]_01..., [EFF]_01..., [SEC]_01...

IMPORTANT: be sure to follow JSON syntax (especially double the '\' symbol, and don't put a ',' for last item of a table)

2. Use one of the .cmd provided in bin folder:
   * kyt.cmd will run the whole process except the creation of view in Enlighten
   * kyt-extract.cmd will run the Software Intelligence facts extraction only
   * kyt-extract+process.cmd will extract facts and generates graphviz files
   * kyt-process.cmd will generates graphviz files (assuming extract steap has already been done)
   * kyt-render.cmd will generate PNG, SVG and HTML/JS views
   * kyt-enlighten.cmd will generate a simple Enlighten view
     
     **IMPORTANT: that will execute sont INSERT queries to CAST schema, and generate around 10 views per transaction declared in JSON configuration file.**

     **It is strongly recommended to do a backup of schemas prior to execute that command**
   * kyt-enlighten2.cmd will generate Enligthen view similar tp PNG and SVG ones

     **IMPORTANT: that will execute sont INSERT queries to CAST schema, and generate around 10 views per transaction declared in JSON configuration file.**

     **It is strongly recommended to do a backup of schemas prior to execute that command**

## Expected results
Visualisations of transactions paths with critical violations.
Sometimes, some algorithms will not highlight anything.
Kyt will produce the following folder under the `output-root-folder` :

  * one folder [_kyt-viewer]: containing viewers for visualisation; one per type of output format
  * one folder per transaction: if automatic mode was used, folder are named like [ROB]_01 ..., [EFF]_01 ..., [SEC]_01 ...

    Otherwise, `subfolder` entry of the transaction's declaration in config file is used as subfolder name.

    Folder `_gviz `contains visualisations: PNG, and SVG files.

## Known issues
Does not support application analysed with CAST AIP version prior to 8.3.15

## Limitations and potential enhancements
Error management not fully covered, some uncaught exception might occur.
Currently KyT uses direct access to CAST CSS to get Software Intelligence facts; REST API could be used instead.

## Release notes
  * 1.0.0 : First version of KyT extension.
  * 1.0.2 : Fixes issues:
    - Views are not visible in Enlighten for CAST v8.3.19+
    - Missing " in some .cmd files
    - Wrong CSS database name in try.config.json.template and missing "with-critical-violations" in default options
    - layout of root node in legacy Enlighten views for views with multiple paths
  * 1.0.3 :
    - factorisation of config.json filename in one cmd script called by all cmd scripts in bin folder
    - add ugly icon
    - set exploration timeout to 6 seconds (was 5 minutes) for some algorithms
    - fix small issues with cached transaction list file
    - removal of pyc files and __pycache__ folders


## Configuration file options
TbW

