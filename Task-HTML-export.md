## Overview

DBeaver is an open-source application written on Java and based on the Eclipse platform.  
It is a universal database management tool which supports all sorts of tools to operate with data, metadata and database servers.  
It is used by millions people globally.  

## Configure background color in HTML export format

There is a data export tool in DBeaver (https://github.com/dbeaver/dbeaver/wiki/Data-transfer). You can export table data in different formats. One of the supported formats is HTML document.  

You need to add a new configuration parameter for the HTML format "Background color".  
The HTML exporter (Java class) must use this parameter to specify background color for the HTML document. Currently it uses hardcoded color `D0E3FA`.  

**Note**: To test this task you will need some database with tables. You can use a sample SQLite database which comes along with DBeaver Community.  

## Development environment

- Fork repository https://github.com/dbeaver/dbeaver.  
- Install Java 11 and Maven. Instructions how to build DBeaver from source are here: https://github.com/dbeaver/dbeaver/wiki/Build-from-sources
- Instructions how to setup Eclipse dev environment are here: https://github.com/dbeaver/dbeaver/wiki/Develop-in-Eclipse  

Use Eclipse to write code and run/debug application.  All changes has to be done in your forked repository.

## Test results

- Make a pull request with your changes in your personal forked GitHub repository.
- Add a screenshot of the HTML format export configuration page.
- Send us a link to your PR.

**Important**: Do NOT make PR in repository dbeaver/dbeaver.
