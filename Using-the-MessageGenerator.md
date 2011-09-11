## Overview
The MessageGenerator is a tool used to create and manage network messages and their data structures for use in the server and client sources. The integration and automation is mostly on the server side.
The whole purpose of the MessageGenerator is to cut down the amount of code that has to be written to introduce new messages which are sent between client and server. 

## Generated Data

For each message, the MessageGenerator generates on the server:

* a message class with serialization and de-serialization capabilities
* a message handler in the form of a function stub which already includes the high level message object as a parameter
* an entry in the message registry which links the message id to the generated handler

On the client: 

* the message id for the message is  stored into a static int in the FWGMessageIDs.java to be used by name when the message is actually composed (or received) on the client.

## Database
The message meta information which is used by the MessageGenerator and which you manipulate through its interface is persisted in the fws_messages database schema in MySQL.

Screenshot 1

## Message List

When you start the MessageGenerator, you'll see a list of existing network messages on the left. 

Screenshot 2: Ping message in list

Note how messages are divided into modules which correspond to the actual module (game logic) source files in the FWServer sources. The symbolic id is a numeric value which uniquely identifies the message. This id is used by server and client. The id is chosen manually in ascending order, roughly chronological (login request comes before login response, comes before playfield request etc.) but still arbitrary.  
The yes / no flag under in the handler column indicates whether this message has a handler. This means a handler on the server. Thus, if this flag is set to yes, this is a message which is meant to be received by the server, or, in other words, sent by the client to the server (client-originated, co).

Take as an example the ping message, id 1024 (see screenshot). The module is "Generic", the symbolic name is "game_ping", and handler is set to "yes". That means the handler was generated in Rhynn/server/FWServer/ModuleGeneric.cpp.

Here is the implementation:

	/**
	* Client ping to server (co).
	*/
	bool ModuleGeneric::handleMessageGamePing(FWClient* pCurClient, MsgGamePing& msgObj) {
		// send back pong
		MsgGamePong returnMsg;
		server.queueMessageForSending(returnMsg, pCurClient, false);
		if (pCurClient->conditionApplies(ClientCondition::character_alive) && pCurClient->conditionApplies(ClientCondition::character_active)) { 
			server.getModuleCharacters()->checkAutomaticVitalityRefill(pCurClient->getUser()->getSelectedCharacter());
		}
		return true;
	}


## Message Details and Fields

Clicking on each of the messages will show the details for that message on the right under "Message Properties". 

Screenshot3: Message properties

The description gives you a high-level overview of what this message is about.







