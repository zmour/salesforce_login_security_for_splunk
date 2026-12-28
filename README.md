# Salesforce Login Security for Splunk

**Download:** [salesforce_login_security_for_splunk-1.0.0.tgz](https://github.com/zmour/salesforce_login_security_for_splunk/raw/main/dist/salesforce_login_security_for_splunk-1.0.0.tgz)

![Overview, with demo data](.github/overview.png)

Logons to Salesforce: failures, sources, applications, single sign-on, new connected apps. Reads the data of the official Splunk add-on. 3 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Splunk Add-on for Salesforce, with the inputs Login History and User

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- The app never calls Salesforce: it reads what the official add-on collects
- Salesforce is a trademark of Salesforce, Inc., which has no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- sf_index: index IN (main, salesforce)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Apps](.github/screenshots/2_apps.png)

![Sources](.github/screenshots/3_sources.png)

![Guide](.github/screenshots/4_guide.png)
