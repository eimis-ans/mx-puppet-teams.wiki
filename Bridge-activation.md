This procedure is used to enable the link between the Matrix account and the Microsoft Teams account. 

In the same browser:
* in a first tab connect to [Teams](https://teams.microsoft.com/) with a Contoso Tenant account
* in a second tab:  
connect to your matrix instance ( for example https://element.preprod.eimis.incubateur.net/) with your account then
  * Open a chat with the bot: @_teamspuppet_bot:matrix.preprod.eimis.incubateur.net
  * send him some first text so that the discussion "gets activivated"
  * (optional) send some commands to check that the bot is working properly. For example: "help" or "listusers"
The discussion should then look something like this: 
![image](https://github.com/eimis-ans/eimis-synapse/assets/6680053/8049ff77-e97d-41d8-bde6-b11a9d1c67c4)
* in a third tab connect the MS Teams bridge to your Teams account via the following address:  https://bridgemsteams.preprod.eimis.incubateur.net/login
If all goes well, as we are already connected to MS Teams via the first tab (session sharing) the page displayed should give the following instructions
![image](https://github.com/eimis-ans/eimis-synapse/assets/6680053/65c46a3c-55ef-429e-9062-99f335a457f0)
* return to the Matrix tab and 
  * transmit to the bot the instruction provided by the previous screen. If the bridge is working correctly, it must indicate that it has created a link and provide the link ID.
  * (optional) it may be interesting to wait a few minutes (5 minutes max) and ask the bot again to list the users ("listusers"). They should then list the conversations they have already opened on the Teams side and have listed. 
If all goes well, the displayed page should look like this: 
![image](https://github.com/eimis-ans/eimis-synapse/assets/6680053/2f263e2e-98a3-4692-9076-702174da8189)
Discussions between the user on Matrix and Teams can begin !

If it does not work properly, you should check the logs of the bridge.