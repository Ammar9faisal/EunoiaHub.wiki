# ToDo List
Feature that is designed for task management. It allows the user to add, remove and edit tasks. It includes interactive buttons to carry on the elements of adding, removing and editing. 

To add tasks users can click the '+' button on the side of the input text box. 
To remove tasks users can click the '-' button next to the added task in the list.
To edit tasks users can click the task itself and it gives them an input text box and a check button to finalize the edited task.

The feature was built on react to incorporate interactive UI, styled using CSS, and javascript for functionality and state management.

tasks - array that stores the lists of tasks
newTask - the current task that is in the input text box
editingIndex - index of the task that is being edited
editingText - temporary state for the task that is being edited with the text being edited

addTask(): checks if input text is empty, else adds the input task to the list and resets the input field
removeTask(index): removes tasks at a given index and updates the task state with the filtered array
startEditing(index, task): sets the editing index to the task being edited and sets the editing text to the current index value
saveEdit(index): updates the task at the editing index with the editing text and resets both after updating
