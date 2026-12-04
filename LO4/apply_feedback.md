# The Feedback Model – Hattie and Timperley Applied to First-Year C# Students

The **Feedback Model**, developed by John Hattie and Helen Timperley (2007), explains how effective feedback can improve student learning and achievement.

In a first-year C# programming course, the model helps students understand what they are expected to learn, how well they are progressing and what they can do to improve their programming skills.

Feedback should not simply tell students whether their code is correct or incorrect. It should help them understand programming concepts, recognise mistakes, improve their problem-solving strategies and gradually become independent programmers.

## 1. The Three Fundamental Feedback Questions

Hattie and Timperley identify three fundamental questions that effective feedback should answer.

### 1.1 Feed Up – Where Am I Going?

Feed Up focuses on communicating learning objectives and expectations. First-year students need to understand what they are expected to achieve and what successful programming looks like.

Teachers should explain the learning objectives, assignment requirements and assessment criteria before students start programming.

**Example:**

Students receive an assignment to develop a simple C# console application for managing a collection of books.

The learning objectives are to demonstrate that they can:

- Declare and use variables.
- Apply selection statements (`if`, `else`, `switch`).
- Implement iteration using `for` and `while` loops.
- Write and call methods.
- Use arrays or lists.
- Apply basic object-oriented programming concepts.
- Write readable and structured C# code.

The assessment criteria explain what is expected, such as correct functionality, appropriate use of programming constructs, readable code and handling of invalid input.

**Purpose:** Students understand what they need to learn and what they are working towards.

### 1.2 Feed Back – How Am I Going?

Feed Back provides information about a student's current performance in relation to the learning objectives.

Teachers can provide feedback through programming exercises, code reviews, practical assignments, demonstrations and individual discussions.

Feedback should be specific and constructive rather than simply assigning a grade.

**Example:**

A student develops a C# application that successfully displays a list of books. However, the application contains duplicated code and does not validate user input.

Instead of simply saying that the implementation is incorrect, the teacher explains:

- The application successfully displays the books.
- The student correctly uses a `List<Book>`.
- The input validation is missing.
- Some functionality is unnecessarily duplicated.

**Purpose:** Students understand what they are doing well and which aspects of their programming skills need improvement.

### 1.3 Feed Forward – Where to Next?

Feed Forward focuses on the next steps students should take to improve their programming skills.

Teachers provide concrete suggestions, exercises and guidance that students can use to improve their current implementation and future assignments.

**Example:**

Following feedback on their book management application, students are encouraged to:

- Implement input validation using `TryParse()`.
- Extract duplicated code into reusable methods.
- Improve variable and method names.
- Separate responsibilities into different classes.
- Write additional test cases.

The teacher may provide smaller programming exercises to help students practise these concepts.

**Purpose:** Students understand what actions they can take to improve their programming skills.

## 2. The Feedback Cycle

The three questions are interconnected and form a continuous feedback cycle.

```mermaid
flowchart TD
    A["FEED UP<br/>Where am I going?<br/><br/>Learning objectives<br/>Assignment requirements<br/>Assessment criteria"]
    B["FEED BACK<br/>How am I going?<br/><br/>Code correctness<br/>Programming skills<br/>Areas for improvement"]
    C["FEED FORWARD<br/>Where to next?<br/><br/>Programming exercises<br/>Improved implementation<br/>Next learning activities"]

    A --> B
    B --> C
    C -->|"Further learning and development"| A

    D["Student Learning<br/>and Development"]
    C --> D
    D -.->|"New evidence of progress"| B
