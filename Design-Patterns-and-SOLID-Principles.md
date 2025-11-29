# **Design Patterns Implemented:**

## Observer Pattern
The Observer pattern was essential for our Jeopardy game because we needed comprehensive game tracking for reporting and analytics. Every player action, selecting categories, answering questions, score changes needed to be logged for both the event log CSV and game reports. This made the observer pattern an obvious choice to implement as it did just that. The **GameNotifier** and **GameObserver** interface implement the Observer pattern for game event notification. The **EventLogService** acts as a concrete observer that logs all game activities. This pattern follows the **Single Responsibility Principle** by separating event logging concerns from core game logic. The **Dependency Inversion Principle** is enforced as both notifier and observers depend on the **GameEvent** abstraction rather than concrete implementations.

## Factory Pattern
The Factory pattern was implemented to help with file type detection. Instead of having complex if-else chains throughout the code checking file extensions and creating appropriate parsers, we centralized this logic in QuestionParserFactory. When the game loads a question file, the factory (QuestionParserFactory) automatically determines whether it's CSV, JSON, or XML and provides the right parser. This made the main game initialization much cleaner and allowed us to easily add support for new file formats as needed. This pattern adheres to the **Open/Closed Principle** as new parser types can be added by extending the factory without modifying existing code. The factory returns the **QuestionParser** interface type, ensuring clients depend on abstractions rather than concrete implementations.

## Template Method Pattern
For file parsing, we noticed that all parsers shared common steps; opening files, handling errors, loading questions into memory but differed in the actual parsing logic. The Template Method allowed us to define this common algorithm skeleton in **AbstractQuestionParser** while letting each format-specific parser handle the unique parsing details. The **AbstractQuestionParser** implements the Template Method pattern by defining a skeleton parsing algorithm in the parse() method while delegating format-specific operations to abstract methods (parseFromStream(), getSupportedFormat()). This enforces the **Single Responsibility Principle** by separating common file handling logic from format-specific parsing. The template method is declared final to prevent subclasses from altering the algorithm structure, ensuring consistent behavior across all parser implementations.

## Strategy Pattern
The Strategy pattern directly addressed our file format diversity needs. For input, support was needed for multiple question file formats (CSV, JSON, XML) as was provided. For output and reporting, as required, a txt file and pdf file was needed. Strategy allowed for the flexibility to swap parsing and reporting algorithms without changing game logic. Two distinct Strategy patterns are employed in the system. The **ReportGenerator** interface and its implementations (TextReportGenerator, PDFReportGenerator) define interchangeable reporting algorithms. Similarly, the **QuestionParser** interface with concrete parsers (CSVQuestionParser, JSONQuestionParser, XMLQuestionParser) provides swappable parsing strategies. This pattern supports the **Open/Closed Principle** by allowing new strategies to be added without modifying client code that depends on the strategy interfaces.

## Facade Pattern 
Initially one massive UI class was implemented that handled everything - player setup, gameplay interactions, and results display. This became unmanageable as the game grew. The Facade pattern allows for breaking the UI into specialized components: PlayerSetupUI for player creation, GameplayUI for in game interactions, and ResultsUI for score display. The **ConsoleUI** class serves as a Facade that simplifies interactions with the UI subsystem. It coordinates between the specialized UI components (PlayerSetupUI, GameplayUI, ResultsUI) while implementing the **GameUI** interface. This pattern provides a unified, simplified interface for the UI, which adheres to the **Interface Segregation Principle** and makes the program much more maintainable.

# **SOLID Principles Enforcement**

## Single Responsibility Principle
Each class has a clearly defined, single responsibility: **GameService** handles game logic, **EventLogService** manages event logging, **QuestionParser** implementations handle specific format parsing, and UI components are segregated by functional areas (setup, gameplay, results).

## Open/Closed Principle
The system is open for extension but closed for modification. New parser formats can be added by implementing **QuestionParser**, new report types by implementing **ReportGenerator**, and new observers by implementing **GameObserver**, all without modifying existing code.

## Liskov Substitution Principle
All implementations can substitute their base types seamlessly. **CSVQuestionParser**, **JSONQuestionParser**, and **XMLQuestionParser** can all be used interchangeably as **QuestionParser** implementations, and both report generators satisfy the **ReportGenerator** contract.

## **Interface Segregation Principle**
The interfaces are focused - GameUI contains only related UI methods, QuestionParser only has parsing methods and **ReportGenerator** handles only reporting functionality. This keeps things simple and prevents classes from having methods they don't need.

## Dependency Inversion Principle
High-level modules depend on abstractions rather than concrete implementations. **Main** depends on **QuestionParser** interface, **GameService** depends on **GameNotifier** abstraction, and the factory returns interface types. The **GameConfig** centralizes configuration, reducing scattered dependencies.

## Other Architectural Components

The **GameSession** model serves as the central game manager, composing **Player **and **Question **objects while managing game state. The **GameEvent** model supports comprehensive activity tracking through the observer system. **GameConfig **centralizes configuration settings and validation logic, keeping all game rules and file paths organized in one place. The clear separation between domain models (Player, Question, GameSession), services (GameService, EventLogService), and infrastructure components (parsers, factories, observers) was designed to have a well-organized architecture that supports maintainability and testability.