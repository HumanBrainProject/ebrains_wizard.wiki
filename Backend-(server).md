## Environment variables

The backend server require the following environment variables to be set:

  - RELAY_HOST (production only)
  - EMAIL_ADDRESS_SENDER (production only)
  - EMAIL_ADDRESS_CURATION_SUPPORT (production only)
  - OIDC_CLIENT_SECRET (see also [OIDC client](https://github.com/HumanBrainProject/ebrains_wizard/wiki/OIDC-Service-account))


To set environment variables locally
  - <a href="https://docs.oracle.com/en/database/oracle/machine-learning/oml4r/1.5.1/oread/creating-and-modifying-environment-variables-on-windows.html#GUID-DD6F9982-60D5-48F6-8270-A27EC53807D0"> Set environment variables on Windows</a> - [See also this](https://learn.microsoft.com/nb-no/windows/win32/procthread/environment-variables?redirectedfrom=MSDN)
  - <a href="https://youngstone89.medium.com/setting-up-environment-variables-in-mac-os-28e5941c771c"> Set environment variables on Mac</a>

    
Note for mac users: if you are using zsh ("Z shell") and not bash, use `.zshrc` instead of `.bash_profile`

## Sending emails during development
In order to send emails during development, it is possible to make a copy of the [mail_credentials_template.js](https://github.com/HumanBrainProject/ebrains_wizard/blob/main/server/mail-setup/mail_credentials_template.js), rename it to `mail_credentials.js` and add your preferred email username and password. Note: the `mail_credentials.js` is added in the .gitignore, but take extra care that you don't accidentally commit this file to GitHub. 

Note: This could potentially also be changed to use environment variables instead

