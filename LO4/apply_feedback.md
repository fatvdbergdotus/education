# The Feedback Model – Hattie and Timperley Applied to First-Year C# Students

The **Feedback Model**, developed by John Hattie and Helen Timperley (2007), explains how effective feedback can improve student learning and achievement.

In a first-year C# programming course, the model provides a structured approach to helping students understand what they are expected to learn, how well they are progressing and what they can do to improve their programming skills.

Learning to program is a gradual process that involves experimentation, problem-solving, debugging and continuous improvement. First-year students often encounter difficulties understanding programming syntax, translating problems into algorithms, selecting appropriate programming constructs and identifying errors in their implementations.

Consequently, feedback should not simply tell students whether their code is correct or incorrect. It should help them understand programming concepts, recognise mistakes, improve their problem-solving strategies and gradually become independent programmers.

Effective feedback provides students with information they can use to bridge the gap between their current programming abilities and the intended learning outcomes.

## 1. The Three Fundamental Feedback Questions

Hattie and Timperley identify three fundamental questions that effective feedback should answer:

1. **Feed Up:** Where am I going?
2. **Feed Back:** How am I going?
3. **Feed Forward:** Where to next?

These questions provide a framework for communicating expectations, monitoring student progress and supporting further development.

### 1.1 Feed Up – Where Am I Going?

Feed Up focuses on communicating learning objectives, assignment requirements and assessment expectations.

First-year students need to understand what they are expected to achieve, which programming concepts they should demonstrate and what constitutes a successful implementation.

Programming assignments can be particularly challenging for beginners because students may understand individual programming concepts but struggle to understand how these concepts contribute to a complete application.

Teachers should therefore communicate learning objectives and assessment criteria before students start programming.

**Example: Developing a Book Management Application**

Students receive an assignment to develop a simple C# console application for managing a collection of books.

The application should allow users to:

- Add books to a collection.
- Display all available books.
- Search for a particular book.
- Remove books from the collection.
- Exit the application.

The learning objectives are to demonstrate that students can:

**Programming fundamentals**
- Declare and use variables.
- Select appropriate data types.
- Use arithmetic and logical operators.
- Apply selection statements (`if`, `else`, `switch`).
- Implement iteration using `for`, `foreach` and `while` loops.

**Methods and problem decomposition**
- Define and call methods.
- Use parameters and return values.
- Divide programming problems into smaller components.
- Avoid unnecessary code duplication.

**Data structures**
- Use arrays and lists.
- Retrieve and manipulate collection elements.
- Iterate over collections.

**Object-oriented programming**
- Define classes and create objects.
- Use constructors and properties.
- Apply encapsulation.
- Understand the relationship between objects and classes.

**Code quality**
- Use meaningful variable and method names.
- Apply consistent indentation and formatting.
- Write readable and understandable code.
- Handle invalid user input appropriately.

The teacher communicates the assessment criteria, explaining how the application will be evaluated.

For example:

| Assessment criterion | Expected performance |
|---|---|
| Functionality | All required features work correctly. |
| Programming logic | Appropriate selection and iteration structures are used. |
| Methods | Functionality is divided into logical methods. |
| Data structures | An appropriate collection is used to store books. |
| Object-oriented programming | Classes and objects are used appropriately. |
| Input validation | Invalid user input is handled correctly. |
| Code quality | Code is readable, structured and consistently formatted. |

Students should also understand the relationship between the assignment and the learning objectives of the course.

For example, the teacher explains why using methods is important for managing complexity and why classes are introduced when applications become more complicated.

**Purpose:** Students understand what they need to learn, why they need to learn it and what successful performance looks like.

### 1.2 Feed Back – How Am I Going?

Feed Back provides information about a student's current performance in relation to the intended learning objectives.

It helps students understand what they are doing well, which programming concepts they have understood and which aspects of their implementation require improvement.

In a first-year C# course, teachers can provide feedback through:

- Programming exercises.
- Practical assignments.
- Code reviews.
- Automated tests.
- Debugging exercises.
- Classroom observations.
- Individual discussions.
- Peer reviews.
- Demonstrations of student applications.

Feedback should be specific, constructive and understandable. It should focus on the programming task, the student's approach or their understanding rather than making general judgements about the student.

**Example: Book Management Application**

A student develops a C# application that successfully displays a list of books. However, the application contains duplicated code, does not validate user input and uses a large method to implement several different functionalities.

Instead of simply assigning a grade, the teacher provides feedback:

**What is working well:**
- The application successfully displays the books.
- The student correctly uses a `List<Book>`.
- The student understands how to iterate over a collection.
- The main functionality is implemented correctly.

**What needs improvement:**
- The application does not validate user input.
- Several sections of code are duplicated.
- The main method contains too many responsibilities.
- Some variable names are difficult to understand.

The teacher explains why these aspects should be improved and connects the feedback to previously introduced programming concepts.

For example, the teacher might explain that methods help divide complex problems into smaller components and make code easier to understand, test and maintain.

**Purpose:** Students understand their current performance, recognise their strengths and identify specific areas that require improvement.

### 1.3 Feed Forward – Where to Next?

Feed Forward focuses on the next steps students should take to improve their learning and programming performance.

Feedback becomes meaningful when students understand how to use it to improve their work.

Teachers should therefore translate observations into concrete suggestions, practical exercises and achievable learning goals.

**Example: Improving the Book Management Application**

Following feedback on their application, students are encouraged to:

- Implement input validation using `int.TryParse()` or `decimal.TryParse()`.
- Extract duplicated code into reusable methods.
- Improve variable and method names.
- Divide responsibilities into separate methods.
- Introduce appropriate classes and objects.
- Write additional test cases.
- Use the debugger to investigate unexpected behaviour.

The teacher might suggest the following learning activity:

"Your application currently contains a method that handles displaying, searching and removing books. Try separating these responsibilities into three different methods. Consider what information each method needs and whether it should return a value."

This suggestion encourages students to apply their existing knowledge rather than simply copying a solution.

The teacher can also provide additional exercises to help students practise specific programming concepts.

For example:

- Exercise 1: Practise extracting code into methods.
- Exercise 2: Implement input validation.
- Exercise 3: Create a class with properties and a constructor.
- Exercise 4: Manipulate a collection of objects.

**Purpose:** Students understand what actions they can take to improve their programming skills and how they can apply their learning to future assignments.

## 2. The Feedback Cycle

The three fundamental questions are interconnected and form a continuous feedback cycle.

```mermaid
flowchart TD
    A["FEED UP<br/>Where am I going?<br/><br/>Learning objectives<br/>Assignment requirements<br/>Assessment criteria"]
    B["FEED BACK<br/>How am I going?<br/><br/>Current performance<br/>Programming skills<br/>Strengths and weaknesses"]
    C["FEED FORWARD<br/>Where to next?<br/><br/>Actionable suggestions<br/>Additional exercises<br/>Improved implementation"]

    A --> B
    B --> C
    C -->|"Further learning and development"| A

    D["Student Learning<br/>and Development"]
    C --> D
    D -.->|"New evidence of progress"| B
```

For first-year C# students, this cycle should be applied throughout the semester rather than exclusively at the end of an assignment.

The cycle consists of three interconnected activities:

1. **Establishing expectations:** The teacher explains the programming concepts students are expected to master and communicates the learning objectives and assessment criteria.

2. **Monitoring progress:** Students practise programming, while the teacher observes their progress and provides feedback about their implementations and understanding.

3. **Supporting improvement:** Students use the feedback to improve their code, practise difficult concepts and apply their knowledge to new programming problems.

The cycle then repeats as students encounter increasingly complex programming concepts and assignments.

For example, students might initially learn how to write simple methods. Later, they apply this knowledge when implementing classes and objects. Feedback from earlier exercises can help them understand how to structure more complicated applications.

Importantly, the cycle also provides teachers with information about the effectiveness of their instruction. If several students struggle with the same programming concept, the teacher may need to revisit the explanation or introduce additional exercises.

## 3. Four Levels of Feedback

In addition to the three fundamental questions, Hattie and Timperley distinguish between four levels at which feedback can operate.

These levels describe the focus of feedback and help teachers determine what type of information is most useful for improving student learning.

### 3.1 Task-Level Feedback

Task-level feedback focuses on the correctness and quality of a specific programming task.

It helps students understand whether their implementation meets the assignment requirements and identifies errors or omissions.

For beginning programmers, task-level feedback is particularly useful when students are learning programming syntax, basic constructs and simple algorithms.

**Example:**

A student writes the following C# code:

```csharp
int age = int.Parse(Console.ReadLine());
```

The teacher explains:

"The code works when the user enters a valid number. However, the application crashes when the user enters text instead of a number. You need to validate the input."

The teacher might demonstrate the following alternative:

```csharp
Console.WriteLine("Enter your age:");

if (int.TryParse(Console.ReadLine(), out int age))
{
    Console.WriteLine($"Your age is {age}");
}
else
{
    Console.WriteLine("Please enter a valid number.");
}
```

The student can compare the two implementations and understand why input validation is necessary.

**Focus:** What is correct or incorrect in the programming task?

### 3.2 Process-Level Feedback

Process-level feedback focuses on the strategies, methods and thinking processes students use to solve programming problems.

Rather than concentrating exclusively on the final implementation, teachers help students understand how to approach programming problems more effectively.

This is particularly important for first-year students who may initially try to solve an entire problem in one large block of code.

**Example:**

A student implements a long method containing several different responsibilities.

The teacher suggests:

"Try dividing this method into smaller methods. For example, create separate methods for reading user input, calculating the result and displaying the output."

The teacher could introduce the following structure:

```csharp
static void Main()
{
    int number = ReadNumber();

    int result = CalculateSquare(number);

    DisplayResult(result);
}

static int ReadNumber()
{
    Console.Write("Enter a number: ");
    return int.Parse(Console.ReadLine());
}

static int CalculateSquare(int number)
{
    return number * number;
}

static void DisplayResult(int result)
{
    Console.WriteLine($"The result is {result}");
}
```

Students learn that breaking a problem into smaller components makes the implementation easier to understand, test and maintain.

**Focus:** Which programming strategies and problem-solving approaches can improve the implementation?

### 3.3 Self-Regulation-Level Feedback

Self-regulation feedback focuses on students' ability to monitor, evaluate and manage their own learning.

Students are encouraged to review their code, identify mistakes, evaluate their programming decisions and determine whether their implementation satisfies the requirements.

This level of feedback is particularly important in programming education because debugging and testing are essential activities in software development.

**Example:**

After completing a programming exercise, the teacher asks students to review their own implementations.

Students consider the following questions:

- Have you tested your program with different inputs?
- What happens when the user enters an invalid value?
- Can you identify duplicated code?
- Does each method have a clear responsibility?
- Are your variable and method names understandable?
- Can you explain how your algorithm works?
- How could you improve your implementation?

Students are encouraged to identify improvements before asking the teacher for help.

The teacher can also introduce a simple self-assessment checklist that students complete before submitting an assignment.

**Focus:** How can students evaluate and regulate their own learning?

### 3.4 Self-Level Feedback

Self-level feedback focuses
