RabbitDB is an open source OR/M tool originally written by Albert Slupianek. It was released in November 2013.

An OR/M tool is a programming technique for converting data between incompatible type systems in object-oriented programming languages and it abstracts away the access to the database for the client (enduser).

## Features
* Session ([[DbSession]]) based command execution
* [Alternative primary keys](https://github.com/PowerMogli/RabbitDB/wiki/Attributes#alternative-primary-keys)
* [[Attributes]] can - but must not - be used ([Convention over configuration](https://github.com/PowerMogli/RabbitDB/wiki/Attributes#convention-over-configuration))
* Simple POCOs (see [Convention over configuration](https://github.com/PowerMogli/RabbitDB/wiki/Attributes#convention-over-configuration))
* All table information are gathered from db server
* [Custom mappings](https://github.com/PowerMogli/RabbitDB/wiki/Custom-mapping)
* [Multiple resultsets](https://github.com/PowerMogli/RabbitDB/wiki/Dbsession#multiple-resultsets)
* [Lambda expression (LINQ)](https://github.com/PowerMogli/RabbitDB/wiki/Dbsession#command-execution)
* A collection of entities ([[EntityCollection]])
* [[Entity]] class to inherit from
* Change tracking (only for classes which inherit from [[Entity]])
* Execution of [[Stored Procedures]]
* [Transactional execution support](https://github.com/PowerMogli/RabbitDB/wiki/Dbsession#transactional-execution-support)