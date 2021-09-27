# In Class Programming (ICP-5):

### Video Link:

### Github Link:

### To-do application:

Develop a basic to-do list application using Angular (not AngularJS)elements which are discussed and used in Use Case.

### Countdown Timer:
Develop a basic countdown timer application using Angular (not AngularJS)elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously incrementing display of the months, days, hours, minutes, and seconds to a user-entered event. If possible, combine both the To-do and Countdown Timer in a single application.

### Source Code:
Initially, I have installed node.js and angular as mentioned then I have created a new project and created a new component 'To-do' using the 'ng generator component ' and added the component created to the root using the selector of the component. I have combined both the applications and built them as a single application and below is the source code for it.

For the ### To-do application, we need to specify the task to be accomplished we need to add the task. Then all these saved tasks will appear in an array of tasks. We can add any number of tasks or delete them using the selective options. Once the task is completed on clicking check the task will turn to green color.

In the ###countdown timer task user selects a specific date using the calendar Icon. Using the date function of the javascript we calculate the difference between the user-specified date and today's date and split the difference between these two days into days, hours, minutes, and seconds.

The app.component.html file contains the html for Todo and app.component.css contains the CSS for todo. app.component.ts is the typescript file that describes the behavior of the application. It contains functions for the operations performed in the To-do application such as completeItem, deleteItem.

The app.timer.component.html file contains the html for timer and app.timer.component.css contains the CSS for Timerapplication. app.timer.component.ts is the typescript file that describes the behavior of the application. It contains functions for the operations performed in the To-do application such as updateTime.

## Below are the code snippets and output:



