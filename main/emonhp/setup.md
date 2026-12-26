# Setup, data and accounts

## WiFi

Wired Ethernet is more reliable and is recommended. To connect to WiFi, or to change networks (for example after getting a new router):

1. Press the top button on the emonHP repeatedly until the LCD shows **Enable WiFi AP?**, then press and hold the button for 5 seconds to start the access point.
2. On a phone, tablet or computer, connect to the WiFi network **emonPi** with the password **emonpi2016**.
3. The captive portal should open the emonPi network page (if it doesn't, browse to http://192.168.42.1).
4. Select **Connect to WiFi network**, choose your network, enter its password and select **Connect**.
5. After a few moments it should show **Connected**. The WiFi status is also shown on the LCD: press the button to step through the pages.

If you are already connected to the access point and see the Emoncms login page instead, log in with the local login below and open **Network** from the menu.

## Local login

The emonHP runs its own copy of Emoncms, which you don't normally need: the data goes to emoncms.org. If we ask you to check something locally, use:

- Address: http://emonhp.local (or the IP address shown on the LCD)
- Username: `emonhp`
- Password: `emonhp`

## Viewing your data

The emonHP posts to the emoncms.org account named when the kit was ordered. Data logging on emoncms.org is included for 10 years.

- **Scan the QR code** on the emonHP to open your My Heatpump dashboard on [HeatpumpMonitor.org](https://heatpumpmonitor.org) without logging in.
- Or log in at [emoncms.org](https://emoncms.org) and go to **Apps > My Heatpump**, or log in at [HeatpumpMonitor.org](https://heatpumpmonitor.org) with the same username and password.

There's nothing to set up: the inputs, feeds, app and HeatpumpMonitor.org dashboard are already configured. Don't create a second account for the same system: the data is in the account the emonHP posts to, and the same login works on both emoncms.org and HeatpumpMonitor.org.

See an [example dashboard](https://heatpumpmonitor.org/dashboard?id=748).

## HeatpumpMonitor.org

We add your system to [HeatpumpMonitor.org](https://heatpumpmonitor.org) as standard, as a private dashboard, so you can compare its performance with other heat pumps. Log in with the same username and password as emoncms.org.

The system is private by default. To contribute it to the open dataset and show it on the public list, fill in the context form on HeatpumpMonitor.org and confirm that you agree to make the data public.

## Installers

If you tell us when ordering that you're an installer, and give your HeatpumpMonitor.org username, we can set the system up as a sub-account of your main admin account, so that you can see all your installs in one place.

The householder can view the data through the QR code or app link without a login. If they want their own login, see [Moving in, or taking over from an installer](#moving-in-or-taking-over-from-an-installer) below: we confirm the request with you and check the details against the order before registering the account to the householder's email address. 

If the householder would like their own login from the start, please give us their email address when ordering: we will register the account to it and send them a link to set their password.

## Moving in, or taking over from an installer

If your installer set up the account and you'd like to log in yourself, please ask your installer to contact us to arrange the transfer. We will need your installer to confirm your email address, postcode and order number, that they are happy for the account to be transferred, and whether you would like them to retain access. We check these details against the order record before making any change.

If you no longer have contact with your installer, please get in touch and we will try to contact them on your behalf, using the contact details we hold from the order.

Once logged in on HeatpumpMonitor.org you can edit the system's details and fill in the context form if you want to make the data public.

## Remote access and support

Remote access is enabled by default so that we can check the system and change its configuration remotely, for example when adding a meter or the DHW status sensor. Ask us if you'd like it disabled.

## Adding to the system later

- **Another meter**: tell us when ordering that it is for an existing system and we'll set its ID; once it's connected, we update the configuration remotely.
- **DHW status sensor**: see [DHW status sensor](install.md#dhw-status-sensor).
- **Room temperature and humidity**: add an emonTH wireless sensor and we'll set it up remotely. Room temperature shows on the My Heatpump dashboard; humidity is logged as a feed on emoncms.org.

## Support

- Email: support@openenergymonitor.zendesk.com
- Phone / WhatsApp: 01286 800870
- Community forum: [community.openenergymonitor.org](https://community.openenergymonitor.org)
