## **Question：What is Object Oriented Programming (OOPs)?**
> Java OOP (Object-Oriented Programming) refers to the programming paradigm in Java that is based on objects and classes. It follows four main principles:
1. Encapsulation – Bundling data and methods into a single unit (class) and restricting direct access to some of the object’s details.
for example :
We create a DriverManager class that initializes and encapsulates WebDriver.


`import org.openqa.selenium.WebDriver;`
`import org.openqa.selenium.chrome.ChromeDriver;`

`public class DriverManager {`
    `private WebDriver driver;`

    `// Constructor to initialize WebDriver`
    `public DriverManager() {`
        `System.setProperty("webdriver.chrome.driver", "path/to/chromedriver");`
        `this.driver = new ChromeDriver();`
    `}`

    `// Getter for WebDriver`
    `public WebDriver getDriver() {`
        `return driver;`
    `}`

    `// Method to close driver`
    `public void quitDriver() {`
        `if (driver != null) {`
            `driver.quit();`
        `}`
    `}`
`}`

1. Inheritance – Allowing a class (subclass/child) to inherit attributes and methods from another class (superclass/parent), promoting code reuse.
1. Polymorphism – Enabling a single interface to represent different underlying data types, allowing method overloading and method overriding for flexible code design.
1. Abstraction – Hiding implementation details and exposing only the necessary functionalities using abstract classes and interfaces.

## **Question: How can you use the Strategy pattern, and how does it support data management in test automation?**
**Answer**: The Strategy pattern defines a family of algorithms with interchangeability at runtime. It is useful for test automation where multiple strategies are needed to handle different types of data sources (e.g., CSV, database, JSON). Example: Strategy pattern for test data input:
<img width="973" alt="image" src="https://github.com/user-attachments/assets/f67c15d0-bea5-4f8e-a286-c579d244064b" />


## Question: How can the Strategy pattern manage different configurations in test automation?
**Answer:** The Strategy pattern allows dynamically switching between configurations (e.g., different test environments or data sets) by implementing different configuration strategies.


