1. To release a new version of OESS, create a new branch named `<version>-release` where version is something like `2.0.6`; Ask around if you're not sure which version number to use.
2. Next, update the following files to use the new version number.
    ```
    app/Makefile
    app/oess-core.spec
    frontend/Makefile
    frontend/oess-frontend.spec
    perl-lib/OESS/MANIFEST
    perl-lib/OESS/lib/OESS/Database.pm
    perl-lib/OESS/perl-OESS.spec
    ```
3. Lastly create a database upgrade script named `perl-lib/OESS/share/upgrade/oess-<pre-version>-<version>`. Use an existing upgrade script to more quickly complete this process.