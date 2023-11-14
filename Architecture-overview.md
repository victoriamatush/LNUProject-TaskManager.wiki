The app utilizes the .NET and React stack, which provides a powerful and flexible framework for developing web applications. The combination of these technologies allows for the creation of a responsive and user-friendly interface, ensuring a seamless user experience.

### ORM
To ensure data access and manipulation, the app leverages Entity Framework, a popular object-relational mapping (ORM) framework. Entity Framework simplifies the process of interacting with the database by providing a high-level abstraction layer, allowing developers to work with objects rather than raw SQL queries. This greatly enhances productivity and reduces the complexity of data access code.

### Data storage
For data storage and management, the app employs the SQL Server database management system. SQL Server is chosen for its exceptional performance, scalability, and reliability. It can handle large amounts of data and concurrent users without compromising on speed or stability. Additionally, SQL Server adheres to SQL standards, ensuring compatibility and interoperability with other systems and tools.

### MVC
From an architectural standpoint, the application utilizes a Model-View-Controller (MVC) architectural pattern with React views. By using the MVC architectural pattern, the application separates concerns and promotes code reusability and maintainability. The model encapsulates the data and logic, the view handles the UI rendering, and the controller manages the interaction between the model and the view. This separation of concerns allows for easier testing, debugging, and scalability of the application. Additionally, using React views enhances the performance and user experience by efficiently updating the UI based on changes in the model.

In the MVC architecture, the application is divided into three interconnected components that work together seamlessly.

* Model represents the data structure and business logic of the application. It takes care of managing and processing data, ensuring its accuracy and integrity. It acts as the "brain" of the application, handling business rules and responding to requests for information from the View and Controller components.
* View is responsible for presenting the data to the user and receiving user input. It represents the graphical interface or user interface elements of the application. Views are passive and reflect the state of the application as dictated by the Model. Any changes in the Model trigger updates in the View to maintain a synchronized representation of the data.
* Controller acts as a mediator between the Model and the View. It handles user inputs and updates the Model accordingly. It processes user actions, communicates with the Model to update data, and interacts with the View to reflect these changes. By separating user input handling from data manipulation, the Controller enhances the maintainability and extensibility of the application.

![image](https://github.com/victoriamatush/LNUProject-TaskManager/assets/150855497/a83a09fd-43aa-48f8-9457-7096cd042a80)

### Programming Principles
In order to make sure that the codebase is simple to maintain, modular, and scalable, the application adheres to various important principles of software development. The SOLID principles offer a set of recommendations for producing well-designed, maintainable code. Additionally, the DRY (Don't Repeat Yourself) principle stresses the significance of avoiding repetition in code by encouraging code reuse.
