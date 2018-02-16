# Task Basics

### US01.01.01 
##### Use Case 1:  Add Task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester|
| **Goal** |Requester adds a task to his tasks assigned list with <br> details  |
| **Trigger** |  Requester select add option on Home Screen |
| **PreCondition** |Requester logged in  |
| **PostCondition**|On success, a new task is added to the task requester's <br> task list |
| **Flow** |1. Requestor selects the add option <br> 2.System required fields to be filled by task requester <br> detail <br> 2. Task requester confirms to add new task <br> 3. System saves information to database <br> 4. System displays success message  |
| **Exceptions** |2.1 Invalid information entered <br> 2.2 Required information is empty <br> 3. Task already exists |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### US 01.02.01, 05.02.01, 05.04.01, 06.01.01, 06.02.01
##### Use Case 2: View List
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester  |
| **Goal** |A list of requester's task displayed with titles and <br> statuses   |
| **Trigger** |Requester wants to view his list of tasks with titles and <br> statuses |
| **PreCondition** | Requester logged in |
| **PostCondition**|On success, a list of requester's task is displayed with title <br> and status of each task.  |
| **Flow** |1. Task requester requests information from system <br> 2. System fetches information from database <br> 3. System displays success message   |
| **Exceptions** |2.1 Fetching information from database fails <br> 2.2 No matched information <br> 3. Requester has no task to be displayed |
| **Includes**|  |
| **Extends** |10. Bid on task|
| **Related Artifacts** | |

### US 01.03.01, 05.06.01, 05.07.01
##### Use Case 3: Edit Task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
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
##### Use Case 4: Remove Task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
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
### US 02.01.01, 05.05.01
##### Use Case 5: View Task Details
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Shows details like title, description, status and lowest bid etc.  |
| **Trigger** | Requester wants to view details of a task |
| **PreCondition** | Requester has task(s) in his task list and is selected. |
| **PostCondition**| On success, the selected task shows its details |
| **Flow** |  1.    Requester selects a task from his list<br>2.    Requester chooses to view details of the task<br>3.    System fetches information from database<br>4.    System displays task details |
| **Exceptions** |1.1 No task on the list<br>3.1 Fetching information fails, a fail message is displayed |
| **Includes**|  |
| **Extends** |3.Edit task |
| **Related Artifacts** | |

# Searching 
### US 04.01.01, 04.02.01
##### Use Case 6: Search
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Provider |
| **Goal** | Show a list of matched tasks with specified keywords  |
| **Trigger** | Provider wants to see all tasks satisfied keywords provided |
| **PreCondition** | Keywords provided |
| **PostCondition**| Any tasks with status: requested or bidded matches the keywords provided is shown in a list |
| **Flow** | 1.    Provider specifies keywords<br>2.    Provider presses ‘Search’ button<br>3.    System fetches information from database<br>4.    System displays tasks information |
| **Exceptions** | 3.1 Fetching error, fail message is displayed<br>4.1 No task matches. A “No result.” message is displayed|
| **Includes**| View list |
| **Extends** | Search via geo|
| **Related Artifacts** | |

### US 02.02.01, 07.01.01, 07.02.01
##### Use Case 7: Set Task Status
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester  |
| **Goal** | Set status of a task  |
| **Trigger** | Requester wants to set status of a task he has. |
| **PreCondition** | Requester has a task on his list selected |
| **PostCondition**| On success, status of the task satisfies requester’s expectation |
| **Flow** | 1.    Requester chooses to set status<br>2.    Requester selects a status from a list<br>3.    System saves information to database|
| **Exceptions** |2.1 Illegal status is chosen, fail message is displayed, no saving occurs<br>3.1 Fails to save information to database, fail message is displayed and no saving occurs.|
| **Includes**| View details; Notify |
| **Extends** | |
| **Related Artifacts** | |

# User Profile
### US 03.01.01, 03.03.01
##### Use Case 8: View User Profile
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** | See profile of a user  |
| **Trigger** | A user wants to see profile of a user |
| **PreCondition** | User knows the username of whose profile he wants to view |
| **PostCondition**| The profile of the username provided is shown |
| **Flow** | 1.    User chooses to view user profile by providing username<br>2.    System fetches information from database<br>3.    Matched profile is shown|
| **Exceptions** |2.1 No matched user profile in database, a “Not found.” Message is displayed<br>2.2 Fails to fetch information from database. An error message is displayed. |
| **Includes**|  |
| **Extends** | Edit profile|
| **Related Artifacts** | |

### US 03.02.01
##### Use Case 9: Edit User Profile
|  Category | Description |   
|---|---|  
| **Participating Actors** | User  |
| **Goal** |  User saves changes to his own user profile |
| **Trigger** | User wants to modify his profile |
| **PreCondition** | User logged in |
| **PostCondition**| On success, changes made by user is saved to database |
| **Flow** | 1.    User chooses to view his profile<br>2.    User chooses to edit his profile<br>3.    User made changes to his profile<br>4.    User confirms the changes<br>5.    System saves the changes to database  |
| **Exceptions** |4.1 Illegal changes entered. User is notified and nothing is saved |
| **Includes**| View profile |
| **Extends** | |
| **Related Artifacts** | |

# Task Bidding
### US 03.02.01
##### Use Case 10: Make Bids
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Provider |
| **Goal** | Bid on a task using a monetary amount  |
| **Trigger** | Provider wants to bid on a task |
| **PreCondition** | A requested or bidded task is selected by provider |
| **PostCondition**| On success, a bid is made. Amount bidded by provider is shown to the selected task. Status of task is now bidded if it’s requested initially. |
| **Flow** |  1.    Provider selects a task<br>2.    Provider chooses to bid on the task<br>3.    System prompts to enter a monetary amount<br>4.    Provider enters an amount<br>5.    System saves information to database |
| **Exceptions** |2.1 Task is not biddable. No saving occurs and provider is notified<br>4.1 An illegal amount is entered. No saving occurs and provider is notified<br>5.1 Fails to save information. Error message is displayed.|
| **Includes**| View list |
| **Extends** | |
| **Related Artifacts** | |

### US 05.03.01
##### Use Case 11: Notify
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | User is notified by a notification  |
| **Trigger** | when status of one of his task is changed. Either bidded or accepted |
| **PreCondition** | User has a task that is biddable or acceptable |
| **PostCondition**| On success, user received a notification indicating status of task is changed |
| **Flow** |  1.    Status of a task of user is changed and noticed by system<br>2.    Notification is sent to user<br>3.    User received the notification|
| **Exceptions** |1.1 System does not acknowledge the change, no notification is made|
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### US 08.01.01
##### Use Case 12: Draft Task
|  Category | Description |   
|---|---|  
| **Participating Actors** |  Requester|
| **Goal** | Requester adds or edits a task of his when offline. The draft is synchronized once reconnected.  |
| **Trigger** | Requester adds or edits a task offline. |
| **PreCondition** | Requester knows details of a task |
| **PostCondition**| On success, a draft task is made and saved. Once the requester is connected, the draft is synchronized. |
| **Flow** |  1.    Requester provides details of a task<br>2.    Requester confirms to save the draft<br>3.    Draft is saved<br>4.    Draft is synchronized once requester is reconnected|
| **Exceptions** | 4.1 Draft is in illegal form such as missing required information. Synchronization fails, requester is notified.|
| **Includes**|  |
| **Extends** | 1. Add task; 3. Edit task|
| **Related Artifacts** | |

### US 09.01.01
##### Use Case 13: Set Photograph
|  Category | Description |   
|---|---|  
| **Participating Actors** |  Requester|
| **Goal** | Attach a photo as further details of a task.  |
| **Trigger** | Requester wants to add a photo as further description to a task. |
| **PreCondition** | Requester has a task to add on and is able to provide a photo by either choosing from photo album or taking a new photo. |
| **PostCondition**| Photo is attached to the task details and saved to database. |
| **Flow** |  1.    Requester chooses a task<br>2.    Requester chooses to add a photo<br>3.    Requester selects a photo from album or takes a photo through camera<br>4.    Requester confirms to add<br>5.    Changes is saved to database|
| **Exceptions** | 3.1 Photo size is too large. Requester is notified and no changes saved
5.1 Fails to save the photo, requester is notified|
| **Includes**| 1. Add task; 3. Edit task |
| **Extends** | |
| **Related Artifacts** | 15. Restrict photograph size|

### US 09.02.01
##### Use Case 14: View Photograph
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** | View a selected photograph of a task. |
| **Trigger** | User wants to view a photograph of a task.|
| **PreCondition** | User knows which photograph he want to view. |
| **PostCondition**| Photograph selected is shown. |
| **Flow** |  1.    User indicates which photograph he wants to view<br>2.    System loads photograph from database<br>3.    The selected photograph is shown|
| **Exceptions** | 2.1 System fails to load the selected photo, an error message is displayed.|
| **Includes**| |
| **Extends** | |
| **Related Artifacts** ||

### US 09.03.01
##### Use Case 15: Restrict Photograph Size
|  Category | Description |   
|---|---|  
| **Participating Actors** | SysAdmin|
| **Goal** | Limit the size of photograph uploaded under 65536 bytes. |
| **Trigger** | Sys admin wants to set a restriction on uploading photograph. |
| **PreCondition** | Sys admin knows the restriction he wants to set up. |
| **PostCondition**| On success, uploading photograph to database has to keep the size under 65536 bytes. |
| **Flow** |  1.    Sys admin specifies details of restriction<br>2.    Restriction is applied|
| **Exceptions** | |
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | 13. Set photograph |

### US 10.01.01
##### Use Case 16: Set Location
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester|
| **Goal** | Set a location information to a task of his. |
| **Trigger** | Requester wants to set a location as further information to a task of his. |
| **PreCondition** | Requester has a task to add the location information and knows what location he wants to add. |
| **PostCondition**| On success, a location is added as further information to the selected task. |
| **Flow** |  1.    Requester selects a task of his<br>2.    A map pops up<br>3.    Requester selects a geo location on the map<br>4.    Requester confirms the geo location to set up<br>5.    System saves information to database|
| **Exceptions** | 3.1 Requester does not specify a geo location. Confirm to save is not available and no saving occurs. |
| **Includes**| 1. Add task; 3. Edit task|
| **Extends** | |
| **Related Artifacts** | |

### US 10.02.01
##### Use Case 17: Search Via Geo
|  Category | Description |   
|---|---|  
| **Participating Actors** | Provider |
| **Goal** | View all available tasks having geo location within 5km of provider’s current location |
| **Trigger** | Provider wants to view all available tasks near him. |
| **PreCondition** | Provider’s current geo location is available. |
| **PostCondition**| On success, all tasks (requested or bidded) within 5km of provider’s current geo location is shown on a map. |
| **Flow** |  1.    Provider chooses to search via geo<br>2.    System gets provider’s current geo location<br>3.    System fetches information from database<br>4.    A map of all available tasks is shown |
| **Exceptions** | 2. Fails to get current location<br>2.1 Provider is notified through a message<br>3. Fails to fetch information from database<br>3.1 An error message is displayed<br>4. No matched result<br>4.1 A “No available task nearby.” is displayed. |
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 10.03.01
##### Use Case 17: View Location
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** | View geo location of a task on a map. |
| **Trigger** | Requester or provider wants to know geo information of a task. |
| **PreCondition** | User knows which task he wants to know about geo location. |
| **PostCondition**| On success, a map indicating geo location of a task is displayed. |
| **Flow** |  1.    User indicates which task he wants to view<br>2.    System fetches information of the task from database<br>3.    Geo location on a map is shown |
| **Exceptions** | 2. No geo location of the selected task is found in database<br>2.1 User is notified that no geo location of that task is found |
| **Includes**| 6.Search |
| **Extends** | |
| **Related Artifacts** | |