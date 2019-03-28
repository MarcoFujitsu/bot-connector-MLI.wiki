*  Install and/or run mongodb
*  Install and/or run a redis server
*  Install a local webserver. IIS on windows will do fine
*  Clone the bot connector repo at [[https://github.com/SAPConversationalAI/bot-connector.git]]
*  Install yarn (recommend globally) with npm install -g yarn
*  Once yarn has been installed, run yarn install in bot connector folder (this takes some time)
*  Open the folder in VS Code (code .) 
*  Create a new file called development.js in the subfolder config
*  Open config/development.js and paste the following code
```
tbd
```
*  Create a bot on the SAP CAI Bot Builder. Once created, copy the request token for later use
*  Run the bot-connector. Option: type yarn start:dev. Other options are available, e.g. from VS Code
*  Create a new connector in the bot-connector by POSTing the following JSON to [[http://localhost:8080/v1/connectors]] This will point the connector to use our local bot logic. Copy the channel id returned as a GUID ; we will need it later<br/><code>{ "url" : "https://api.cai.tools.sap/build/v1/dialog" }</code>
*  Create a channel by POSTing the following JSON to http://localhost:8080/v1/connectors/<<connectorguid>>/channels<br/>
```
{
  "type" : "webchat",
  "isActivated" : "true",
  "slug" : "<<make a name "
}
```
*  Clone the webchat github repo at https://github.com/SAPConversationalAI/Webchat.git
*  Build the webchat project, and copy the webchat.js and webchat.js.map to your local webserver folder. Usually c:\inetpub\wwwroot

