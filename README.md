<h1>
  <span class="headline">Python Application Project</span>
  <span class="subhead">Project Requirements and Guidance</span>
</h1>

## Overview

**Objective**:

Choose one of these two options for your project:

**Option No. 1:
Budget Tracker**
Your cousin's lemonade stand wants to enter the 21st century and track their budget using a Python application that stores data in a .csv file.  Broadly speaking, develop a comprehensive tracking application to help a small business manage its finances across multiple accounts, categories, and time periods

**Option No. 2:
Study Review App**
Finally, it's the most exciting season of the year: standardized testing season! Create an app that allows users to create and manage review questions in preparation for an upcoming exam.

This project will deepen your Python skills and provide extensive practice with file handling, data analysis, and user interaction.

## Deliverables

No matter what project you choose, you will submit a Jupyter Notebook or python (.py) file(s) containing:
- A Python application that accepts user input to interact with users
- A README.md file that explains the application to a new user

If you choose to make a Jupyter Notebook a user should be able to enter inputs and manage their records from the notebook.

Stretch goal is to make a terminal-based application, meaning users will interact with it entirely through the terminal with a system that tracks records in greater detail, providing analytical insights, and offering a flexible interface for different types of users. 

Users could navigate through the application using text-based menus and commands, making it essential to focus on creating a clear and user-friendly terminal interface.

**Requirements for Each Application**:

**_Your project's code must be substantially yours_**. Do not copy code from similar projects or other sources. However, using code from the internet to accomplish generic tasks is okay - for example, a line of code that replaces a character at a specific position in a string.

----
## Budgeter Technical requirements

### Minimum requirements
Your Application should have the following functionality:

When I start up the application, I am given the following options:
1. **Add a New Entry**: Users can add a new budget item (income or expense).
2. **Display Account Balance**: Calculate and display the net balance for selected accounts or categories.
3. **View All Entries**: Show all previous budget entries.
4. **Exit**: Safely exit the application.

If I choose to add a new entry, I am asked to provide:
- A title describing the budget item
- Whether the budget item is Income or Expense
- The total amount of the budget item
- The date of the transaction in "MM-DD-YYYY" string format

If I choose to display the total account balance:
- The program adds all income and subtracts all expense items to display the net balance

If I choose to view all previous entries:
- The program prints all details of all previous entries in a human readable format

All entries must be stored in a .csv file

Load the previously created entries when the user initializes the application

### Stretch Goals

You are encouraged to add as much functionality as you can as stretch goals, for example you could add more functionality to the start up menu with things like:
- **Search Entries**: Search for specific entries by title, date, or category.
- **Generate Reports**: Create financial reports based on custom parameters (ex: date range, category, account).
- **Manage Accounts and Categories**: Add, edit, or delete accounts and categories.

Or these ideas:
- The program allows you to track multiple accounts
- The program can analyze profit and loss for a specific month or year
- The program can provide high level stats, such as average transaction size
- The program can track and analyze transactions by specific customers or vendors


## Study Review Technical requirements

### Minimum requirements
Your Application should have the following functionality:

When I start up the application, I am given the following options:
1. **Begin a Review Session**: Use the program to quiz yourself.
2. **Add a New Entry**: Users can add a new question and answer to the list.
3. **Exit**: Safely exit the application.

If I choose to add a new question, I am asked to provide:
- The question text
- A list of possible responses separated by commas
- Designation of which response is correct
- A list of topic tags separated by commas

If I choose to start a review session:
- The program presents a random question from the question list
- I am provided the question text and all response options with labels 
- I am prompted to provide my response using the labels presented
- The program informs me of the correct answer
- I am prompted to choose whether to continue the session or quit

Store the list of created questions in a .csv file

Load the previously created questions when the user initializes the application

### Stretch Goals

You are encouraged to add as much functionality as you can as stretch goals, for example you could add more functionality to the program with things like:
- The program allows you to limit the session to questions from a specific topic
- The program keeps track of your right and wrong answers to each question
- The program uses some logical system for giving you questions you've answered wrong
- The program allows you to load questions from different tests, tracked in different files
- The program tracks the average time you've taken to answer each specific question

----
## Code convention requirements

- The code must be well-organized and modular, with functions handling specific tasks.
- The code should follow Python best practices and be well-documented with comments where necessary.
- The terminal interface should be user-friendly and intuitive, with clear prompts and instructions.
- The application must validate user input to ensure that it is correct and within expected parameters.
- Error messages should be clear and informative, guiding users to correct their input.

----
## README requirements

The `README.md` file within the repo currently holds these instructions.  Since the README file is automatically rendered as the home page in a repo, you must replace the content of this README with your own README that will help a user interact with your application and introduce a user to its purpose.  It should include:
- The app's name.
- A brief description of your app and its functionality.
- A _Getting started_ section. This section should include instructions on how to interact with your app.
- A _Technologies used_ section. This section should list the principal technologies used by your application, for example, Python and any major frameworks or libraries.
- If necessary, an _Attributions_ section. This section should include links to any external resources (such as libraries or assets) you used to develop your application that require attribution. You can exclude this section if it does not apply to your application.

----
## Evaluation

Your instructional team will evaluate your project after the project's due date. This is a pass/fail project, so we will use the above guidelines to determine whether or not your project meets the minimum requirements.

### Getting started

Here are some quick tips to get your project started:

- **_Keep it simple._** Minimum Viable Product (MVP) functionality that works well is better than extra functionality added to an app with bugs
- Prioritize and implement functionality step-by-step, one at a time. Develop features in a way that allows you to test as you go - try your best to follow the flow of data through your app.
- Regularly review the project requirements to ensure you're on track to pass the project. 
- Add comments to your code where it makes sense to do so. Most code is self-documenting, and you shouldn't add comments explaining the obvious. Ideally, comments should explain the **_why_** of code where it's necessary.

### Project assistance

You may of course reach out for help during the project.
