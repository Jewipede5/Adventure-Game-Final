# Adventure Game Final

## Project Description

Adventure Game Final is a text-based adventure game developed in C# via .NET.

The game is inspired by the text based game Zork, where the player explores different rooms, interacts with objects,
collects items, with the intent to collect treasure to achieve victory

## Game Features

- Room exploration
- Player movement
- Item collection
- Action commands
- Darkness/Grue
- Player Health
- Interactive objects
- Goblin obstacles

## Requirements

- .NET SDK
- Git
- Visual Studio Code

## Installation

Clone the GitHub repo:

'''bash
git clone https://github.com/Jewipede5/Adventure-Game-Final.git
'''

Navigate into the repo:

'''bash
cd Adventure-Game-Final
'''

## Restore dependencies

'''bash
dotnet restore AdventureGame.sln 
'''

## Build the Project

'''bash
dotnet Build AdventureGame.sln 
'''

## Run game

'''bash
dotnet run --project src/AdventureGame/AdventureGame.csproj
'''

## Run Tests

'''bash
dotnet test AdventureGame.sln 
'''

#How to player

The player enters commands to interact with the game environment

Available actions: 

- LOOK
- GO
- OPEN
- TAKE
- USE
- DROP
- INTERACT
- INVENTORY

Objective is to recover the treasure and not get eaten by the Grue

## Project Structure

- src/ - source Code
- tests/ - automated tests
- READ.md - You're reading it :^)
- RTM.md Requirements traceability matrix
- .gitignore - Git exclusion rules


