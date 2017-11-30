This page outlines what we expect from a library calling itself `enigma.*`.

# Principles

1. It should generated an API based on a QIX Engine schema
1. It should return generated APIs (API instances) whenever it sees a `qHandle` and `qType` reference
1. It should allow an end user to extend and/or override the generated APIs (mixins)
1. It does not handle authentication
1. A session has only one websocket, it is considered expended when closed
1. A session does not open websocket on instantiation, it is a separate action
1. A session should have these events: `opened`, `closed`, `traffic`
1. A generated API should have these events: `changed`, `closed`
1. Configuration should have at least: `url`, `createSocket`
