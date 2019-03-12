	1. Install and/or run mongodb
	2. Install and/or run a redis server
	3. Clone the bot connector repo at **https://github.com/SAPConversationalAI/bot-connector.git**
	4. Install yarn (recommend globally) with npm install -g yarn
	5. Once yarn has been installed, run yarn install in bot connector folder (this takes some time)
	6. Open the folder in VS Code (code .) 
	7. Create a new file called development.js in the subfolder config
	8. Copy the contents of config/test.js to config/development.js
	9. Install ngrok, and create a port for http 8080 with ngrok http 8080
	10. Copy the https ngrok tunnel address
	11. Open config/development.js and paste the https ngrok address to value of the base_url parameter
	12. In config/development.js , change the value for the port in the server object to 8080
	13. Create a local bot, and host it. Example bot from SAP CA github is running on localhost, 5000
	14. Run the bot-connector. Option: type yarn start:dev. Other options are available, e.g. from VS Code
	15. Create a new connector in the bot-connector by POSTing the following JSON to http://localhost:8080/v1/connectors { 
		"url" : "http://localhost:5000"
	}This will point the connector to use our local bot logic. Note the channel id returned as a GUID ; we will need it later
	16. Create a Kik bot by following directives at https://dev.kik.com
	17. Note the api key and the bot name. We will need it when creating our kik channel
	18. Create a channel by POSTing the following JSON to http://localhost:8080/v1/connectors/<<connectorguid>>/channels
	{   "slug" : "<<your bot name, make one up>>" ,
	"isActivated" : "true" ,
	"type" : "kik", 
	"apiKey" : "<<kik apikey>>"
	"webhook" : "<<url from step 10>>" ,
	"userName" : "<<kik botname>>" 
	}Please note, userName is case sensitive. Also, webhook must be HTTPS otherwise kik won't accept it
	
	19. Make sure everything is running, then post a message to the bot via kik messenger on your phone. 
