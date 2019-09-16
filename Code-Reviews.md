## Code Review #1 - ToDoList app
### Sprint 2, day 2 - Thursday 12 September - mid-afternoon

**CHALLENGE:**
- [ToDoList app](https://github.com/sebastianchristopher/toDoAppJava/blob/master/README.md)

**ACTIONS:**
- Eloise - **All team members to share code** on GitHub so we can further compare code in our own time

<u>Eloise and Tuyet</u>

- ToDoList Class and ToDoList Test Class were demoed
- They felt that the New and Add methods were confusing, as there is duplicate functionality - name variable was scraped by them 
- They felt that the All and Add methods were dependent on each other
- Chris - refactoring tip - instead of create method in ToDo class, create can be refactored into a constructor, with content as a parameter variable - Alex demo-ed his code to show this refactor
- Chris - another refactoring tip - Alex can refactor his code so that the parameter variables in his constructors are private

<u>[Alex](https://github.com/AlexWarwick01/CRUDSpark)</u>
- ToDoList Class and ToDoListTest Test Class were demoed
- Mocking in ToDoListTest Test Class was demoed, using Mockito mocks
- For canHaveAnID etc, the method needs to be getid() - ‘get’ would get the data type
- Discussion about primary and foreign keys
- Tuyet asked how Alex’s code will be integrated with a database / whether it adheres to our MVC/database architecture

<u>[Parisa](https://github.com/ParisaTork/CRUDSpark)</u>
- Discussion about difference between array and array list - when we would use either - we chose to use array list, as it is more flexible as a data type
- Mocking in ToDoListTest Test Class was demoed, using Mockito mocks
- Talked about Hamcrest negate matchers (not) and how they wrap around existing matchers (contains)
- Discussion about reserved keywords in context of CRUD / greyed out methods Add and Delete
- Discussion about mysterious compiler error (javac / sun)
- Eloise asked if we can use / test / compile code in the intelliJ IDE, without internet

<u>[Chris](https://github.com/sebastianchristopher/toDoAppJava)</u>
- All Classes and Test Classes were demoed
- Mocking in ToDoListTest Test Class was demoed, using Mockito mocks
- Chris - code tip - Set default values if you don’t want to apply parameter variables in your constructors to your code
- Looking at things we can add to our wiki, by looking at previous cohorts’ wiki
- Chris’ [UML diagram](https://github.com/sebastianchristopher/toDoAppJava) for the ToDoList app was updated to reflect this discussion and to pass all business logic tests
