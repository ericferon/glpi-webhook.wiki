# How-to create a webhook 

1. Go to menu Setup>Webhooks configuration
2. Create an entry
![](https://github.com/ericferon/glpi-webhook/blob/master/webhook-screenshot1.png)
* Select the operation type : POST or PUT
* Enter the URL where to execute the operation
* Select the authentication type : Basic Authentication or Encoded Basic Authentication
* Enter the authentication details : user and secret
* Save
3. Go to menu Setup>Notifications
![](https://github.com/ericferon/glpi-webhook/blob/master/webhook-screenshot2.png)
* Enable notifications via webhook
4. Go to menu Setup>Notifications>Notification
* Add a new notification
![](https://github.com/ericferon/glpi-webhook/blob/master/webhook-screenshot5.png)
5. Go to menu Setup>Notifications>Notification templates
* Add a new template
![](https://github.com/ericferon/glpi-webhook/blob/master/webhook-screenshot3.png)
* Select a type (StatecheckRule, User, Ticket, ...)
* Save
5. Go to menu Setup>Notifications>Notification templates>Template translations
* Add a new translation
6. Fill in the translation, with tags if needed, in the "Email text body"
![](https://github.com/ericferon/glpi-webhook/blob/master/webhook-screenshot4.png)
This translation will be sent as HTTP body
