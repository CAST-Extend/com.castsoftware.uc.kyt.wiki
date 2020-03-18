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
* [Getting started with Webgoat sample](#getting-started-with-webgoat-sample)


## Description
TBW

## In what situation should you install this extension ?
TBW

## CAST AIP platform compatibility
This extension is compatible with CAST AIP v8.3.15+.
It may work with previous version as well.

## Supported DBMS servers
This extension is compatible with the following DBMS servers:
Cast Storage Server 3Windows and Linux.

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
TBW

## Usage
1. Create a configuration file or copy/paste template one in bin folder (try.config.json.template)
Mandatory options:
* keep "config":":default:" part, and update only the gviz-distrib-path with the location where graphviz has been installed (see [Installation instructions](#installation-instructions)).
* create (or reuse an existing) config part
`enable` shall be set to `true`
`bd-server`, `dp-port` and `db-schema-prefix` shall be set with analysis configuration
`output-root-folder` shall be the root location of outputs. Parent folder must exist.
transactions part shall list the transactions to be processed. Two options:
1. for each transaction fullname shall indicate the fullname of transaction object, enable set to to true and subfolder shall contains of the ouput folder to be created under output-root-folder for the transaction
2. Use automatic generation by putting only one generic item in the table:
       ` { "automatic":true, "limit-rob":5, "limit-eff":6, "limit-sec":6 }`
That will indicate to KyT to extract the top five riskiest transactions regarding Robustness, the top six for Efficiency and the top 7 for Security.
Transaction's output folder will be named [ROB]_01..., [EFF]_01..., [SEC]_01...

IMPORTANT: be sure to follow JSON syntax (especially double the '\' symbol, and don't put a ',' for last item of a table)
2. Use one of the .cmd provided in bin folder:
* kyt.cmd will run the whole process
* kyt-extract.cmd will run the Software Intelligence facts only
*

## Expected results
Visualisatons of transactions paths with critical violations.
Sometimes, some algorithms will not highlight anything.

## Known issues
Does not support application analysed with CAST AIP version prior to 8.3.15

## Limitations and potential enhancements
Error management not fully covered, some uncaught exception might occur.
Currently KyT uses direct access to CAST CSS to get Software Intelligence facts; REST API could be used instead.

## Release notes
1.0.0 : First version of KyT extension.

## Getting started with Webgoat sample
TBW