Please note that I am not much familiar with linux so this may not be the proper approach. But it works for me :) I will be happy for contributions.

Required prerequisites to get started:

### Home Assistant:
- HACS

### Screenshot server:
- Samba
- Chromium
- NodeJS
  - Puppeteer
  - Imagemagic

One server can be used for both Home Assistant and Screenshot server.

### HASS Setup
1) Create user inkroller (disable admin permissions for this user)
2) Create new dashboard "E-ink" (Configuration -> Lovelace Dashboards) and you can set icon to mdi:tablet
3) Empty E-ink dashboard should pop up in the left menu, you can edit it and add Views. Make sure the dashboard is visible for inkroller user.
4) Set inkroller as trusted user and allow it to bypass login when accessed from screenshot server IP. 
https://www.home-assistant.io/docs/authentication/providers/#trusted-users-examples
5) Reset Home Assistant.

### Screenshot server Setup
TODO