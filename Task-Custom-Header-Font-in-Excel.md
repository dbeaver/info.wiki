## Overview

DBeaver is open-source application written on Java and based on Eclipse platform.  
It is universal database management tool which support all sorts of tools to operate with data, metadata and database servers.  
It is used by millions people around the globe.  

## Configure font name in Excel export spreadsheets

This task must solve (at least partially) ticket https://github.com/dbeaver/dbeaver/issues/8119

There is a data export tool in DBeaver (https://github.com/dbeaver/dbeaver/wiki/Data-transfer). You can export table data in different formats. One of supported formats is Excel spreadsheet (XLSX).  

You need to add new configuration parameter for XLSX format "Header font name".  
XLSX exporter (Java class) must use this parameter to specify font name for spreadsheet header.  

**Note 1**: To test this task you will need some database with tables. You can use sample SQLite database which comes along with DBeaver Community or any other database server (like MySQL or PostgreSQL).  

**Note 2**: you don't need to install Microsoft Excel - any office spreadsheet application will understand this format (e.g. Open Office or Libre Office).  

## Development environment

- Fork repository https://github.com/dbeaver/dbeaver and do all changes in your forked repository.  
- Install Java 11 and Maven. Instruction how to build DBeaver from source: https://github.com/dbeaver/dbeaver/wiki/Build-from-sources
- Instructions how to setup Eclipse dev environment: https://github.com/dbeaver/dbeaver/wiki/Develop-in-Eclipse  

Use Eclipse to write code and run/debug application.

## Test results

- Make pull request with your changes. **Important**: make PR in your personal forked GitHub repository, not in dbeaver/dbeaver.
- Add a screenshot of XLSX export configuration page.
- Send us link to your PR.
