# Task Basics

### US01.01.01 
#### As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.
##### Use Case 1:  Add Task
|  Category | Description |   
|---|---|  
| **Participating Actors** |Requester|
| **Goal** |Requester adds a task to his tasks assigned list with <br> details  |
| **Trigger** |  Requester wants to assign a new task |
| **PreCondition** |Requester logged in  |
| **PostCondition**|On success, a new task is added to the task requester's <br> task list and able to be made bid on by task providers  |
| **Flow** |1. System prompts task requester to provide required <br> detail <br> 2. Task requester confirms to add new task <br> 3. System saves information to database <br> 4. System displays success message  |
| **Exceptions** |2.1 Invalid information entered <br> 2.2 Required information is empty <br> 3. Task already exists |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### US 01.02.01
#### As a task requester, I want to view a list of my tasks, with their titles and statuses.
##### Use Case 2: View List
|  Category | Description |   
|---|---|  
| **Participating Actors** |Requester  |
| **Goal** |A list of requester's task displayed with titles and <br> statuses   |
| **Trigger** |Requester wants to view his list of tasks with titles and <br> statuses |
| **PreCondition** | Requester logged in |
| **PostCondition**|On success, a list of requester's task is displayed with title <br> and status of each task.  |
| **Flow** |1. Task requester requests information from system <br> 2. System fetches information from database <br> 3. System displays success message   |
| **Exceptions** |2.1 Fetching information from database fails <br> 2.2 No matched information <br> 3. Requester has no task to be displayed |
| **Includes**|  |
| **Extends** |10. Bid on task|
| **Related Artifacts** | |

### US 01.03.01
#### As a task requester, I want to edit the details for any one of my tasks.
##### Use Case 3: Edit Task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** |Requester adds a task to his tasks assigned list <br> with details   |
| **Trigger** | Requester wants to edit a task |
| **PreCondition** |Reuqester has task(s) in his task list and is selected  |
| **PostCondition**|On success, the selected task shows changes according to <br> the editing  |
| **Flow** |1. System prompts task requester to provide required <br> details <br> 2. Task requester confirms to add new task <br> 3. System saves information to database <br> 4. System displays success message  |
| **Exceptions** |2.1 Invalid information entered <br> 2.2 Required information remains empty <br> 3.1 Task already exists |
| **Includes**|5. View details |
| **Extends** |7. Set status |
| **Related Artifacts** | |

### US 01.04.01
#### As a task requester, I want to delete a task of mine.
##### Use Case 4: Remove Task
|  Category | Description |   
|---|---|  
| **Participating Actors** |Requester |
| **Goal** |Delete a task from requester's list   |
| **Trigger** |Requester wants to delete a task from his task list  |
| **PreCondition** |Requester logged in and has a task to be removed on his <br> list. The task must not be assigned (or done) |
| **PostCondition**| On success, the removed task no longer exists   |
| **Flow** |1. Requester selects a task from his list <br> 2. Requester chooses to delete the task <br> 3. Requester confirms to delete the task <br> 4. System removes information of the task in database <br> 5. System display success message |
| **Exceptions** |3.1 The task is not allowed to be removed (assigned or <br> done), proper message displayed |
| **Includes**|  |
| **Extends** |6. Search |
| **Related Artifacts** | |


# Task Details
### US 02.01.01
#### As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).
##### Use Case 5: Task Details
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Shows details like title, description, status and lowest bid etc.  |
| **Trigger** | Requester wants to view details of a task |
| **PreCondition** | Requester has task(s) in his task list and is selected. |
| **PostCondition**| On success, the selected task shows its details |
| **Flow** |  1.    Requester selects a task from his list<br>2.    Requester chooses to view details of the task<br>3.    System fetches information from database<br>4.    System displays task details |
| **Exceptions** |1.1 No task on the list<br>3.1 Fetching information fails, a fail message is displayed |
| **Includes**|  |
| **Extends** |3.Edit task |
| **Related Artifacts** | |

### US 02.02.01
#### As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done. Bidded means at least one provider bidded on the task.
##### Use Case 6: Task Status
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |   |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |   |
| **Exceptions** | |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

# User Profile
### US 03.01.01
#### As a user, I want a profile with a unique username and my contact information.
##### Use Case 7: User Profile
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |   |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |   |
| **Exceptions** | |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### US 03.02.01
#### As a user, I want to edit the contact information in my profile.
##### Use Case 8: Edit Contact
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |   |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |   |
| **Exceptions** | |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### US 03.03.01
#### As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.
##### Use Case 9:
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |   |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |   |
| **Exceptions** | |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

# Searching 
### US 04.01.01
#### As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.
### US 04.02.01
#### As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).
##### Use Case 10: Keywords Search
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |   |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |   |
| **Exceptions** | |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

# Task Bidding
### US 05.01.01
#### As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.
##### Use Case 11: Make Bids
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |   |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |   |
| **Exceptions** | |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### US 05.03.01
#### As a task requester, I want to be notified of a bid on my tasks.
##### Use Case 12: notification 
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |   |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |   |
| **Exceptions** | |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### US 05.02.01
#### As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.
##### Use Case 12: Bidding list
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |   |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |   |
| **Exceptions** | |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |







