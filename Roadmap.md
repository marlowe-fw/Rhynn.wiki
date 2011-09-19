Here is what I think should be done and in which order. The highest priority would be to finish 1.4 to have all features implemented which were present in 1.3.:

* Items
 * Fix issues with equipment
 * Worldbuilder: Add and edit items
 * Usable items (Refill health / mana, heal, fire wall, mass heal, mass attack, curse, etc.)
* Bots
 * Basic bot class
 * Possibly allow bots to push messages to the server (create message, fill in details and pass it to FWServer::executeMessage in some way) to trigger exactly the same behavior for most actions as for normal clients, need exceptions in some cases (e.g. if client.isBot() .. or similar)
 * Basic AI, even random movement could be enough in the beginning
 * Optimize performance to make sure bots don't slow down the server
 * Add / Edit bots in the WorldBuilder
* Dialogs
 * Basic data model for dialogs
 * Implement message flow for dialogs and re-implement on the client where necessary
* Quests
 * Use Lua for quest scripting, basic Lua integration
 * Expose interface for Lua scripting
 * Implement quest trigger and advance system (quest is initiated by dialog, and advanced by events which are evaluated by scripts)
 * Quests in the worldbuilder (Lua)
* Friendlist (lower priority)
* Trading (lower priority)
