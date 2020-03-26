## Resources localization

DBeaver is multi-language application. We have translations for big number of UI messages/labels for many languages (including German, French, Chinese, Russian and others).
But some UI labels are still hardcoded in Java sources.

This task is about localization (l10n) and internationalization (i18n) of such hardcoded strings.

### l10n instructions

1. Fork DBeaver CE repository to your personal GitHub (do NOT clone dbeaver/dbeaver repo directly).
1. Setup DBeaver dev environment (https://github.com/dbeaver/dbeaver/wiki/Build-from-sources, https://github.com/dbeaver/dbeaver/wiki/Develop-in-Eclipse)
1. Run DBeaver from Eclipse, make sure you can modify sources
1. Read localization tutorial (https://github.com/dbeaver/dbeaver/wiki/Localization). You don't need to follow all steps in this tutorial but it explains how resource localization works in Java and in DBeaver.
1. Localize following strings in class `org.jkiss.dbeaver.tasks.ui.wizard.TaskConfigurationWizard`:
   - "Save task"
   - "Open Tasks view"
   - "Show view"  
   1. As a result you have to have new Java constants in `TaskUIMessages` class and new strings in appropriate i18n property files.  
   1. Follow our standard naming convention for resource localization (you can find big number of examples in `DTMessages` class).  
1. Translate these strings to at least one language (e.g. Chinese or Russian)
1. You can check results on the last page of Data Transfer wizard (https://github.com/dbeaver/dbeaver/wiki/Data-transfer). Right click on any table, click `Export Data`, choose `CSV` format and click `Next` till the last page of wizard. You don't need to run data export itself, just see labels on the screen.  
 After translation you have to see translated labels instead of English ones (by default DBeaver starts in your local OS language).   
You can use sample database which is included in DBeaver CE (SQLite) to test your changes.
1. Make pull request with your changes (in your personal GitHub repository, not in dbeaver/dbeaver)
1. Add a screenshot of localized wizard page in PR comment
1. Send link to your PR to us
