## Resources localization

DBeaver is a multi-language application. We have translations for a big number of UI messages/labels for many languages (including German, French, Chinese, Russian and others).
But some UI labels are still be hardcoded in Java sources.

This task is about localization (l10n) and internationalization (i18n) of such hardcoded strings.

### l10n instructions

1. Fork DBeaver CE repository to your personal GitHub (do **NOT** clone dbeaver/dbeaver repo directly).
1. Setup DBeaver dev environment (https://github.com/dbeaver/dbeaver/wiki/Build-from-sources, https://github.com/dbeaver/dbeaver/wiki/Develop-in-Eclipse).
1. Run DBeaver from Eclipse, make sure that you can modify sources.
1. Read the localization tutorial (https://github.com/dbeaver/dbeaver/wiki/Localization). You don't need to follow all steps in this tutorial but it explains how resource localization works in Java and in DBeaver.
1. Localize all strings in class `org.jkiss.dbeaver.tools.transfer.ui.pages.database.DatabaseConsumerPageLoadSettings`.
   1. As a result you have to have new Java constants in the `DTUIMessages` class and new strings in appropriate i18n property files.  
   1. Follow our standard naming convention for resource localization (you can find a big number of examples in the `DTMessages` class).  
1. Translate these strings to at least one language (e.g. Chinese or Russian)
1. You can check results on the database load settings page of Data Transfer wizard (https://github.com/dbeaver/dbeaver/wiki/Data-transfer). Right click on any table, click `Import Data`, choose the `CSV` format and click `Next` till the data load settings page of wizard. You don't need to run data export itself, just to see labels on the screen.  
 After translation you have to see translated labels instead of English ones (by default DBeaver starts in your local OS language).   
You can use the sample database which is included in DBeaver CE (SQLite) to test your changes.
1. Make a pull request with your changes in your personal GitHub repository, **not** in dbeaver/dbeaver.
1. Add a screenshot of localized wizard page in the PR comment
1. Send a link of your PR to us.
