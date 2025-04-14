# Task Trackr Application - System Tests for Documentation

These test scenarios cover all major functionality of the Task Tracker application and are designed for creating documentation videos.

## 1. Basic Task Management Tests

### Test 1.1: Adding a New Task
1. Open the application
2. Fill in the "Task Name" field with "Complete project presentation"
3. Add description: "Prepare slides and talking points for the client meeting"
4. Ensure status is set to "Pending"
5. Click "Add Task" button
6. **Expected Result**: 
   - Task appears in the task list
   - Toast notification confirms successful creation
   - Form resets for next entry

### Test 1.2: Viewing Task List
1. Add multiple tasks with different statuses
2. Scroll through the task list
3. **Expected Result**:
   - All tasks display properly with correct formatting
   - Completed tasks have different styling (green border)
   - Pending tasks show appropriate styling (blue border)

### Test 1.3: Editing a Task
1. Locate an existing task in the list
2. Click the "Edit" button
3. Change the task name to "Updated task name"
4. Modify the description
5. Change status from "Pending" to "Completed"
6. Click "Update Task" button
7. **Expected Result**:
   - Form switches to edit mode (shows "Edit Task" title)
   - Task details populate in the form
   - After update, task in list reflects all changes
   - Toast notification confirms successful update

### Test 1.4: Deleting a Task
1. Locate an existing task in the list
2. Click the "Delete" button
3. When custom confirmation modal appears, click "Delete"
4. **Expected Result**:
   - Custom confirmation modal appears (not browser default)
   - After confirmation, task disappears from list
   - Toast notification confirms successful deletion

## 2. UI/UX Feature Tests

### Test 2.1: Toast Notification System
1. Perform various actions (create, update, delete tasks)
2. **Expected Result**:
   - Toast notifications appear in the top-right corner
   - Success actions show green notifications
   - Notifications automatically dismiss after a few seconds
   - Multiple notifications stack properly if actions are performed quickly

### Test 2.2: Custom Confirmation Modal
1. Click "Delete" on any task
2. Test closing modal by:
   - Clicking "Cancel" button
   - Clicking the X in corner
   - Clicking outside the modal
   - Pressing ESC key
3. **Expected Result**:
   - Modal appears with task name in the confirmation message
   - All closing methods dismiss the modal without deleting the task
   - When "Delete" is clicked, modal closes and task is removed

### Test 2.3: Responsive Design
1. Access the application on different devices/screen sizes or use browser dev tools to simulate
2. Test at these breakpoints:
   - Mobile (375px width)
   - Tablet (768px width)
   - Desktop (1024px+ width)
3. **Expected Result**:
   - Layout adjusts appropriately to screen size
   - No horizontal scrolling needed
   - Forms and buttons remain usable at all sizes

### Test 2.4: Form Validation
1. Try to submit a new task with empty name field
2. Fill in only the name field and submit
3. **Expected Result**:
   - Form prevents submission with empty name field
   - Default values are used for other fields if not provided
   - Appropriate validation messages appear if required

## 3. Error Handling Tests

### Test 3.1: API Connection Failure
1. Stop the backend server
2. Try to perform CRUD operations
3. **Expected Result**:
   - Application displays appropriate error toast notifications
   - UI doesn't freeze or crash
   - Informative messages explain the connection issue

### Test 3.2: Form Error Recovery
1. Start filling out the form 
2. Trigger an error (e.g., by stopping the server)
3. Try submission
4. Restart the server
5. Try submission again
6. **Expected Result**:
   - Form data persists through error state
   - After server becomes available, submission works without requiring re-entry

## 4. Edge Case Tests

### Test 4.1: Long Content Handling
1. Create a task with very long name (100+ characters)
2. Create a task with very long description (500+ characters)
3. **Expected Result**:
   - UI properly handles text overflow
   - Content remains readable and accessible
   - No layout breaking

### Test 4.2: Multiple Rapid Actions
1. Add several tasks in quick succession
2. Delete multiple tasks rapidly
3. **Expected Result**:
   - All operations complete successfully
   - Toast notifications stack appropriately
   - No race conditions or UI glitches

### Test 4.3: Cancel Edit Operation
1. Click "Edit" on an existing task
2. Modify some fields
3. Click "Cancel" button
4. **Expected Result**:
   - Form returns to "Add Task" mode
   - Form fields reset to empty
   - Original task remains unchanged in the list

## 5. Documentation Video Sequence

For creating a comprehensive documentation video, the following sequence covers all major features:

1. **Introduction to the interface** (5-10 seconds)
   - Show the complete UI with explanation of layout

2. **Creating tasks** (30-40 seconds)
   - Add 2-3 tasks with different details
   - Show toast notifications

3. **Managing tasks** (30-40 seconds)
   - Edit a task and show the changes
   - Mark a task as completed
   - Show the visual difference

4. **Deleting tasks** (20-30 seconds)
   - Delete a task
   - Show the confirmation modal
   - Demonstrate cancel and confirm options

5. **Error handling** (20-30 seconds)
   - Show a brief example of error handling
   - Demonstrate recovery from error

6. **Responsive design** (20-30 seconds)
   - Show how the application works on different devices

This testing sequence provides a thorough demonstration of the Task Tracker application's functionality and user experience features for documentation purposes.