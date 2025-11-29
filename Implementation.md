# Prerequisites
* Java JDK 8 or higher
* Maven 3.6+ for dependency management

# Environment Setup

## Option 1: Using GitHub Codespaces (Recommended)

1. Click the "Code" button in the repository
2. Select "Create codespace on main"
3. Wait for the environment to initialize
4. Install Java Extension Pack in the Codespace:
* Go to Extensions (Ctrl+Shift+X)
* Search for "Extension Pack for Java"
* Install the extension

## Option 2: Using VS Code Locally

1. Clone the repository 
2. Open the project in VS Code
3. Install Extension Pack for Java
4. Navigate to Main.java (jeapordygame/src/main/java/com/comp3607/Main.java)
5. Click the Run button (▶️) in the editor to run the main application

## Option 3: Using Maven from Terminal

```bash
cd ./jeapordygame
mvn clean install
mvn exec:java -Dexec.mainClass="com.comp3607.Main"
```

## Running the tests
## Option 1:With extension pack for Java installed (Recommended)
* Navigate to test folder (jeapordygame/src/test) to run all test
* Right click and click run tests
* For individual test, navigate to test file eg src/test/java/com/comp3607/unit/model/PlayerTest.java
* Right click and click run test

## Option 2: Using Maven from Terminal

**Run all tests:**
```bash
cd ./jeapordygame
mvn test
```

**Run specific test class:**
```bash
mvn test -Dtest=PlayerTest
```

# Project Structure

```
jeapordygame/
├── src/
│   ├── main/java/com/comp3607/
│   │   ├── Main.java                    # Application entry point
│   │   ├── config/                      # Configuration management
│   │   ├── factory/                     # Factory pattern for question parsers
│   │   ├── model/                       # Core game models (Player, Question, GameSession, etc.)
│   │   ├── observer/                    # Observer pattern for game notifications
│   │   ├── parser/                      # Question parsers (CSV, JSON, XML)
│   │   ├── service/                     # Business logic (GameService, EventLogService)
│   │   ├── strategy/                    # Strategy pattern for report generation
│   │   ├── template/                    # Template method pattern for parsing
│   │   └── UI/                          # Console UI components
│   ├── main/resources/                  # Sample game data files
│   └── test/
│       ├── java/com/comp3607/
│       │   ├── integration/             # Integration tests
│       │   │   └── GameIntegrationTest.java
│       │   └── unit/                    # Unit tests
│       │       ├── model/               # Model tests (PlayerTest, QuestionTest)
│       │       ├── parser/              # Parser tests (CSVQuestionParserTest, etc.)
│       │       ├── service/             # Service tests
│       │       └── strategy/            # Strategy tests
│       └── resources/                   # Test data files (test-questions.csv, etc.)
└── pom.xml                              # Maven configuration
```

# Game Data Files

The game includes provided sample files in the main directory:

CSV Format: sample_game_CSV.csv
JSON Format: sample_game_JSON.json
XML Format: sample_game_XML.xml

Note: The XML parser is configured as the default option. The game will automatically detect and load questions from these files.

# Running the Game

## In Codespaces or VS Code (Easiest):

1. Navigate to src/main/java/com/comp3607/Main.java
2. Click the Run button
3. Alternatively From Terminal:

```bash
cd ./jeapordygame
mvn exec:java -Dexec.mainClass="com.comp3607.Main"
```

4. Follow the on-screen instructions to play

## Gameplay:
* Select number of players 1 to 4
* Enter names
* Player1 takes turn
* Select category 
* Select value 
* Answer question
* Answer validated and score updated.
* Next player turn with same format , category to value to question
* Game continues until all questions are answered or a player types QUIT
* Player with the highest score wins. 

## Generated Outputs

After gameplay, check the project root for:
* game_report.txt - Text summary of the game
* game_report.pdf - PDF version of the report
* event_log.csv - Process mining event log

The system automatically creates these files during normal game execution.# Setting up the environment