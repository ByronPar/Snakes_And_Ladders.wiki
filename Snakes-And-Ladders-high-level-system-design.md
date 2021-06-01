# Snakes And Ladders high level system desig

### Index

- [Definitions and acronyms](#glossary----)
- [Definition of the solution](#definition-of-the-solution)
  - [Goal/Objectives](#goalobjectives----)
  - [Scope of the project](#scope-of-the-project----)
  - [Initial system requirements](#initial-system-requirements----)
    - [Functional requirements](#functional-requirements----)
    - [System attributes](#system-attributes---)
- [Relational entity model](#relational-entity-model----)
- [Use Cases](#use-cases)
  - [Use case diagram](#use-case-diagram----)
  - [High level use cases](#high-level-use-cases----)
  - [Extended use cases](#extended-use-cases----)
- [Sequence diagram](#sequence-diagram----)
- [State diagram](#state-diagram----)
- [Class diagram](#class-diagram---)
- [Completed conceptual model](#completed-conceptual-model---)
- [Activity diagram](#activity-diagram----)
- [Deployment diagram that includes components](#deployment-diagram-that-includes-components---)
- [Database script](#database--script----)
- [System mockups](#system-mockups----)
- [Planning used](#planning-used----)

### Glossary [↑](#Index)

## Definition of the solution

### Goal/Objectives [↑](#Index)

> #### General

- Establish the necessary points for software development (Snakes and Ladders), analysis and design of the system based on the given game requirements.
- Time optimization, user interaction with the gaming platform.

> #### Specific

- Define a planning for the development of the project.
- Creation of comfortable visual aspect for the players.
- Determine and detail the main functions of the game.
- Define competencies for the different players.
- Establish animation in the presentation of the game board.
- Determine and define the logic of the game.
- Creation of a beta version of the software platform.
- Apply knowledge of modular programming.
- Abstract the flow diagram of the application's functionalities.
- Extend knowledge of control structures in Java.

### Scope of the project [↑](#Index)

> The software to be built is based on the logic of snakes and ladders, it is a simple console application, in which you can interact in a friendly way within the application. It will start with 3 simple options where we can start a game, return to the last game played **(if available)** and exit the application. The game is multiplayer with a maximum of 3 players and a minimum of 2 players. Players only need to register their name to play. The game has a configuration to start each game. It is intended that it is connected to a MySQL Server database in which the new users who play the application will be stored, as well as the registered positions of snakes and ladders within the board, the records will be for reports and data visualization used later. A virtual game modality is proposed, for this it would be implemented under a MEAN technology, for its development, currently the project only handles a local executable version for the developer **(Byron Par)**.

## Initial system requirements [↑](#Index)

<br>

### Functional requirements [↑](#Index)

<br>

| Id   | Name              | Description                                                                                                                                         | Priority |
| ---- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| REF1 | User Registration | You will have the module to request personal data for the creation of a new player, who will be able to access all the functionalities of the game. | High     |
| REF2 | Game Loading      | Part of the platform that will have the possibility to load the positions of the snakes and ladders by means of coordinates.                        | High     |
| REF3 | Save Games        | The platform will save all the games created.                                                                                                       | High     |
| REF4 | Random Number     | A random number will be generated between 1 and 12. Which will print on the screen.                                                                 | High     |
| REF5 | Selected Number   | The user will select the number that he wishes to advance in boxes, this must be within a range of 1 - 12.                                          | High     |

<br>

### System attributes [↑](#Index)

<br>

| No  | Attribute        | Development                                                                                                                                                                                                                                                                                                                     |
| --- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Safety           | When a user tries to use the system, they must enter their name, the system must verify that they are a new or registered user. If necessary, the user will be registered in the application's database.                                                                                                                        |
| 2   | Compatibility    | The user interface will be implemented for web browsers using MEAN technology.                                                                                                                                                                                                                                                  |
| 3   | Intuitive        | The user interface should be intuitive for ease of use by end users.                                                                                                                                                                                                                                                            |
| 4   | Process Response | All the functionality of the system and transactions are based on an object paradigm, therefore, it makes the response of the processes to be carried out efficient.                                                                                                                                                            |
| 5   | Availability     | The system will only be unavailable when the server where it is hosted has problems and when you want to maintain the system.                                                                                                                                                                                                   |
| 6   | Maintainability  | Both the approach to the solution to the problem, as well as the development of the program itself, will be created, leaving precise instructions in each process carried out, this was planned for the future and the developers who must give the system adequate maintenance, this makes it easy to understand the solution. |

<br>

### Relational entity model [↑](#Index)

<br>
<img src="https://firebasestorage.googleapis.com/v0/b/serpientes-y-escaleras-81974.appspot.com/o/ENTIDAD%20RELACION.png?alt=media&token=91819281-a687-4080-9e35-700d4477c223" alt="drawing" width="550"/>

> Img 1. Relatinal entity model

## Use Cases

### Use case diagram [↑](#Index)

### High level use cases [↑](#Index)

### Extended use cases [↑](#Index)

### Sequence diagram [↑](#Index)

### State diagram [↑](#Index)

### Class diagram [↑](#Index)

### Completed conceptual model [↑](#Index)

### Activity diagram [↑](#Index)

### Deployment diagram that includes components [↑](#Index)

<br>

<img src="https://firebasestorage.googleapis.com/v0/b/serpientes-y-escaleras-81974.appspot.com/o/arquitectura.png?alt=media&token=c2a8aefd-b57a-4553-a61d-2b77382f2316" alt="drawing" width="550"/>

> Img 5. System architecture

<br/>

### Database script [↑](#Index)

<br/>

```
DELETE FROM jugador_tablero;
DELETE FROM tablero;
DELETE FROM jugador;
DELETE FROM posicion;
DELETE FROM tipo;


Alter TABLE jugador_tablero auto_increment = 0;
Alter TABLE tablero auto_increment = 0;
Alter TABLE jugador auto_increment = 0;
Alter TABLE posicion auto_increment = 0;
Alter TABLE tipo auto_increment = 0;

```

<br/>

### System mockups [↑](#Index)

<br/>

### Planning used [↑](#Index)

<br/>
