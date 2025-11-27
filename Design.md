The Design patterns used in the implementation of this project are:
**Strategy Pattern** – For File Loading (CSV, JSON, XML)
The game must load question data from multiple file formats. Each format requires a different parsing approach, but the game should not change its core logic every time a new format is added.The Strategy Pattern allows you to define a common interface  and create separate strategies for CSVLoader, JSONLoader, and XMLLoader.


**The Observer Pattern**, the game engine acts as the subject, while the UI components (scoreboard, question grid, player status) act as observers. When the game state changes, observers are notified instantly.


**Command Pattern** – For Player Actions (Select Question, Answer, Score Update)
Each player action—choosing a question, submitting an answer, updating points—can be treated as a command. This is especially useful since you generate a Process Mining event log, which tracks all actions.With the Command Pattern, each action is encapsulated as an object 

All 3 patterns follows the same SOILD Applications:
# Single Responsibility Principle (SRP)
Each loader class (e.g., CSVLoader, JSONLoader, XMLLoader) has one responsibility only which is Parsing one specific file format.This prevents a single class from becoming bloated with multiple parsing algorithms.

# Open/Closed Principle (OCP)
The system can be extended without modifying existing code.You simply create a new strategy class and plug it in.
During the game, changes happen frequently—scores update, questions become unavailable. These changes must be reflected in the UI or console automatically.