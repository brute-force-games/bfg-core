# BFG-CORE

This document consolidates the default project standards for a Brute Force Games project.

See [/docs](/docs/) for more details about specific topics.


## Philosophy

Brute Force Games projects should run and be deployable in as many environments as possible, with the concepts of persistence, machine communication, and interaction with hardware as fundamental and modular concepts.

Brute Force Games projects focus on tests as demonstrators of project capabilities. Tests are means of learning what a project does and how that project works. Test results should be easy to replicate and reproduce.


## Deployment

Think of applications as Unix-style utilities that take actions with optional arguments. Statelessness at the command level is ideal. If state is required across commands, it should be maintained in a simple to manage/duplicate manner.

### Type Systems

Typing systems provide invaluable metadata for other programmers about the author's intent and semantics. Serialization of types is critical for persisting and transmitting data. As such, tools and libraries that support these objectives are first-class considerations.

### Execution

Ideally, these commands can run in multiple environments and should be designed to accomodate at least these environments:
* command line
* web browser

As such, Typescript is the preferred language since it is well supported natively in these environments via NodeJS (command line) and browsers (via Typescript -> Javascript compilation). Vite is the preferred infrastructure/tooling for managing Typescript configuration.

### Persistence 
Persistence is required to maintain state and functionality across executions. Simple replication of identifiable blocks of bytes (e.g. files) for reproducibility and backup purposes is a fundamental requirements. 

### Identity
Identity of who owns data at the data-level is critically important. Owners of data should be responsible with sharing data with others as well as maintaining its versions and history. For commands that generate or update data, this means persistence should incorporate this concept as well.

Commands should be invoked with a user identity or persistence should provide a "default My User" in the event one is not provided. Commands that require a user that are invoked without one should fail with information to that effect.

Since persistence will lead to storing user identities, This leads to some user profile concepts.

#### "My User" Profiles
If persistence has access to users, there should be the concept of "my user profiles", which means the user has access to private keys to establish their identity. As such, persistence should have the concept of user profiles, ideally with one set as default.

#### "Other User" Profiles
If the concept of "other users" is important to your application, there should be the concept of "other user profiles", which means "my user" is aware of keys the other users can use to establish their identity. As such, persistence should have the concept of "other user" profiles.


## Development

### Libraries
Libraries are needed for the following tasks:
* command parsing for environment
  * terminal/command prompt
  * web browser
* hosting user interface
  * terminal/command prompt
  * web browser/HTML
* persisting data locally to environment
* sharing data with other users


#### zod Library

#### yargs library
Commands should be runnable in two modes:
* as a web app, with a named object in the dev console that can process commands and arguments
* as a compiled nodeJS project. There should also be a way to debug.

#### Tinybase (durable streams?)

#### Peer to Peer (durable streams?)


## Testing

### Test Tooling
* unit tests
* behavior-driven testing


## Tooling

### Vite

### Tanstack

### Ink/React


### Test Reporting
Tests should be runnable against a given build. Each set of test results should be stored as its own file or directory artifact in a known location. Ideally, the known location will have a "latest" artifact that stores a copy or link to the latest test result/artifact.
