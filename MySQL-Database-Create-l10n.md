## Resources localization

DBeaver is multi-language application. We have translations for big number of UI messages/labels for many languages (including German, French, Chinese, Russian and others).
But some UI labels are still hardcoded in Java sources.

This task is about localization (l10n) and internationalization (i18n) of such hardcoded strings.  
It is also a practical task for Eclipse RCP development environment configuration and Database connection configuration.  

In order see MySQL database create dialog you will need to create a database connection to MySQL in DBeaver. If you don't have any database which you can use for testing then you can install MySQL or MariaDB server on your local machine (https://dev.mysql.com/downloads/mysql/).  

### l10n instructions

1. Fork DBeaver CE repository to your personal GitHub. **Important:** do not clone dbeaver/dbeaver repo directly.
1. Setup DBeaver dev environment (https://github.com/dbeaver/dbeaver/wiki/Build-from-sources, https://github.com/dbeaver/dbeaver/wiki/Develop-in-Eclipse).
1. Run DBeaver from Eclipse, make sure you can modify sources.
1. Read localization tutorial (https://github.com/dbeaver/dbeaver/wiki/Localization). You don't need to follow all steps in this tutorial but it explains how resource localization works in Java and in DBeaver.
1. Localize all strings in class `MySQLCreateDatabaseDialog`. Follow our standard naming convention for resource localization (you can find examples in  *Messages classes around the project).  
1. Translate these strings to at least one language (e.g. Chinese or Russian)
1. You can check results in the Create Database dialogs. Expand MySQL database connection, right click on the "Databases" folder -> choose "Create New Database". You don't need to perform any special actions, just see labels on the screen.  
 After translation you have to see translated labels instead of English ones (by default DBeaver starts in your local OS language).   
1. Make pull request with your changes. **Important:** make PR in your personal GitHub repository, not in dbeaver/dbeaver.
1. Add a screenshot of localized dialogs in PR comment.
1. Send us link to your PR.
