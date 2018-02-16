# Task Basics

### Use Case 1:  Add Task
##### US01.01.01 
##### See TaskMagic.png -> Create Task Flow
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester|
| **Goal** |Requester adds a task to his tasks assigned list with <br> details  |
| **Trigger** |  Requester select add option on Home Screen (see Create Task section on storyboard)|
| **PreCondition** |Requester logged in  |
| **PostCondition**|On success, a new task is added to the task requester's  <br> task list |
| **Flow** |1. Requestor selects the add option <br> 2.System displays required fields to be filled by task requester<br> 3. Task requester confirms to add new task <br> 4. System saves information to database <br> 5. System displays success message  |
| **Exceptions** |2.1 Invalid information entered <br> 2.2 Required information is empty <br> 3.1 Duplicate task 3.2 System displays warning message |
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### Use Case 2: View List
##### US 01.02.01, 05.02.01, 05.04.01, 06.01.01, 06.02.01
##### See TaskMagic.png -> Home
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester  |
| **Goal** |A list of requester's task displayed with titles and <br> statuses   |
| **Trigger** |Requester selects My Task option on Home Screen (See view My Tasks section on storyboard)  <br> statuses |
| **PreCondition** | Requester logged in |
| **PostCondition**|On success, a list of requester's task is displayed with title <br> and status of each task.  |
| **Flow** |1. Requester selects My Task popupmenu option on Home Screen <br> 2. System retrieves information to display <br> 3. System displays Task list for requestor to view |
| **Exceptions** |2.1 Fetching information from server fails <br> <br> 2.2 Requester has no task to be displayed |
| **Includes**|  |
| **Extends** |10. Bid on task|
| **Related Artifacts** | |

### Use Case 3: Edit Task
##### US 01.03.01, 05.06.01, 05.07.01
##### See TaskMagic.png -> Edit Task Flow
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** |Requester edits details on current requested Task <br>    |
| **Trigger** | Requester selects the edit option on task popupmenu (see Edit Task Section on storyboard)|
| **PreCondition** |Requester has task(s) in his task list and is selected  |
| **PostCondition**|On success, the selected task details are updated <br>   |
| **Flow** |1. Requestor selects task edit option 2.System retrieves task's details from database<br> details <br>  3. Requester enters required fields to be updated<br> 3. System saves information to database <br> 4. System displays success message  |
| **Exceptions** |2.1 Invalid information entered <br> 2.2 Required information remains empty <br> 3.1 fetching information from server fails |
| **Includes**|5. View details |
| **Extends** |7. Set status |
| **Related Artifacts** | |

### Use Case 4: Remove Task
##### US 01.04.01
##### See TaskMagic.png -> My Task Flow -> MyTasks -> drop down menu
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** |Delete a task from requester's list   |
| **Trigger** |Requester selects delete option from popup menu (See MyTasks page on storyboard)  |
| **PreCondition** |Requester logged in and has a task to be removed on his <br> list. The task must not be assigned (or done) |
| **PostCondition**| On success, task is removed from the My Tasks list   |
| **Flow** |1. Requester selects a task's delete option from list <br> 2. System displays message to alert this action <br> 3.Requester confirms action<br> 4. System removes information from list of tasks <br>  |
| **Exceptions** |1.1 No tasks shown in list |
| **Includes**|  |
| **Extends** |6. Search |
| **Related Artifacts** | |


# Task Details
### Use Case 5: View Task Details
##### US 02.01.01, 05.05.01
##### See TaskMagic.png -> View Task Flow -> ViewTask; Also see View Bids on Task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Shows Task details such as title, description, status and lowest bid.  |
| **Trigger** | Requester selects view details option on task popup menu (see My Task section on storyboard)  |
| **PreCondition** | Requester has task(s) in his task list and is selected. |
| **PostCondition**| On success, the selected task shows its details |
| **Flow** |  1. Requester selects a task's view details option<br>2.System fetches information to display<br>3. System displays task details |
| **Exceptions** |1.1 No tasks on my task list<br>2.1 Fetching information fails, a fail message is displayed |
| **Includes**|  |
| **Extends** |3.Edit task |
| **Related Artifacts** | |

# Searching 
### Use Case 6: Search
##### US 04.01.01, 04.02.01
##### See TaskMagic.png -> Search Keyword Flow
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Provider |
| **Goal** | Show a list of matched tasks with specified keywords  |
| **Trigger** | provider selects the search option on Home screen (see Search section on Storyboard) |
| **PreCondition** | Keywords provided |
| **PostCondition**| Any tasks with status: requested or bidded matches the keywords provided is shown in a list |
| **Flow** | 1. Provider selects Search option on HomeScreen <br>2. Provider enter keywords in the search box   <br>3.System fetches matching information to display<br>4. System displays matching tasks in a list |
| **Exceptions** | 3.1 Fetching error, fail message is displayed<br>4.1 No task matches. A “No result.” message is displayed|
| **Includes**| View list |
| **Extends** | Search via geo|
| **Related Artifacts** | |

### Use Case 7: Set Task Status
##### US 02.02.01, 07.01.01, 07.02.01
##### See TaskMagic.png -> Edit Task Flow -> Edit Task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester  |
| **Goal** | Set status of a task  |
| **Trigger** | Requester selects a task's edit option on popupmenu (See edit details section on storyboard)  |
| **PreCondition** | Requester has a task on his list selected |
| **PostCondition**| On success, status of the task satisfies requester’s expectation |
| **Flow** | 1. Requester select task's edit option on My task page<br>2.System retrieves details to display<br> 3. Requester updates status field <br>4.Requestor selects saves option<br> 5.System displays success message|
| **Exceptions** |2.1 System fails to retrieve details display error message<br>5.1 System fails to save data display error message.|
| **Includes**| View details; Notify |
| **Extends** | |
| **Related Artifacts** | |

# User Profile
### Use Case 8: View User Profile
##### US 03.01.01, 03.03.01
##### See TaskMagic.png -> Home, Edit Profile, also otherUserProfile
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** | a user sees another user's profile details  |
| **Trigger** | Select username on notifications page or view Task details page.(see Notifications Section and View Task section on storyboard)|
| **PreCondition** | Logged in.|
| **PostCondition**| On success,The profile of the username provided is displayed |
| **Flow** | 1.User selects view user option on notifications page <br>2. System fetches information to display <br>3.System displays Matched profile|
| **Exceptions** |2.1 No matched user profile in database, a “Not found.” Message is displayed<br>2.2 Fails to fetch information from server(i.e. No internet connection). An error message is displayed. |
| **Includes**|  |
| **Extends** | Edit profile|
| **Related Artifacts** | |

### Use Case 9: Edit User Profile
##### US 03.02.01
##### See TaskMagic.png -> Home -> Edit Profile
|  Category | Description |   
|---|---|  
| **Participating Actors** | User  |
| **Goal** |  User makes changes to his own user profile |
| **Trigger** | User selects edit profile option on Home screen (see Edit Profile section on storyboard)|
| **PreCondition** | User logged in |
| **PostCondition**| On success, changes made by user is saved to database |
| **Flow** | 1. The user selects edit profile option on Home Screen<br>2. The system retrieves profile information to display<br> 3.User updates fields on Profile<br>User<br>4.The user confirms changes<br>5. System displays success message | 
| **Exceptions** |2.1 System fails to retrieve information display error message 4.1 Illegal changes entered. User is notified and nothing is saved |
| **Includes**| View profile |
| **Extends** | |
| **Related Artifacts** | |

# Task Bidding
### Use Case 10: Make Bids
##### US 03.02.01
##### See TaskMagic.png -> Make Bid Flow
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Provider |
| **Goal** | Bid on a task using a monetary amount  |
| **Trigger** | Provider selects make bid option on task popupmenu (see Make Bid Section on storyboard)|
| **PreCondition** | A requested or bidded task is selected by provider |
| **PostCondition**| On success, a bid is made. Amount bidded by provider is shown on the selected task. Status of task is now bidded if it’s requested initially. |
| **Flow** |  1.    Provider selects a task<br>2. Provider chooses to bid on the task<br>3.System transitions to make bid page <br> 4.Provider enters a monetary amount<br>5.Provider confirms bid<br>6. System displays success message |
| **Exceptions** |2.1 Task is not biddable. No saving occurs and provider is notified<br>4.1 An illegal amount is entered. No saving occurs and provider is notified<br>5.1 Fails to save information. Error message is displayed.|
| **Includes**| View list |
| **Extends** | |
| **Related Artifacts** | |

### Use Case 11: Notifications
##### US 05.03.01
##### See TaskMagic.png -> Notification Flow
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | User is notified by a notification  |
| **Trigger** | When a bid is made on users task (see Notifications section on story board) |
| **PreCondition** | User is logged in |
| **PostCondition**| On success, user received a notification indicating bid made on task |
| **Flow** |  1. User selects notification section on home screen<br>2. System retrieves a list of notifications to display<br>3.User selects notification to view bid user's profile<br> 4.System retrieves profile info for display|
| **Exceptions** |2.2 System fails to retrive information from server error message is displayed|
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

### Use Case 12: Draft Task
##### US 08.01.01
##### See TaskMagic.png -> Create Task Flow
|  Category | Description |   
|---|---|  
| **Participating Actors** |  Requester|
| **Goal** | Requester adds or edits a task of his when offline. The draft is synchronized once reconnected.  |
| **Trigger** | Requester adds or edits a task offline (see Create Task and My Tasks Section on storyboard) |
| **PreCondition** | Requester knows details of a task |
| **PostCondition**| On success, a draft task is made and saved. Once the requester is connected, the draft is synchronized. |
| **Flow** |  1. Requester selects create task or edit task option on display<br>2. Requester enters required fields<br> 3. Requester confirms to save the draft<br>4. Draft is synchronized once requester is reconnected|
| **Exceptions** | 4.1 Draft is in invalid format such as missing required information. Synchronization fails, requester is notified.|
| **Includes**|  |
| **Extends** | 1. Add task; 3. Edit task|
| **Related Artifacts** | |

### Use Case 13: Set Photograph
##### US 09.01.01
##### See TaskMagic.png -> Create Task Flow -> CreateTask -> Photots
|  Category | Description |   
|---|---|  
| **Participating Actors** |  Requester|
| **Goal** | Attach a photo as further details of a task.  |
| **Trigger** | Requester selects attach option on photo section of task details.(see create Task or edit details section on storyboard) |
| **PreCondition** | Requester has a task to add on and is able to provide a photo by either choosing from photo album or taking a new photo. |
| **PostCondition**| Photo is attached to the task details and saved. |
| **Flow** |  1.    Requester chooses a task<br>2.    Requester chooses to add a photo<br>3.    Requester selects a photo from album or takes a photo through camera<br>4.    Requester confirms to add<br>5.    System displays success message|
| **Exceptions** | 3.1 Photo size is too large. Requester is notified and no changes saved
5.1 Fails to save the photo, requester is notified|
| **Includes**| 1. Add task; 3. Edit task |
| **Extends** | |
| **Related Artifacts** | 15. Restrict photograph size|

### Use Case 14: View Photograph
##### US 09.02.01
##### See TaskMagic.png -> View Task Flow -> ViewImage
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** | View a selected photograph of a task. |
| **Trigger** | User selects photograph to view.|
| **PreCondition** | User knows which photograph he want to view. |
| **PostCondition**| Photograph selected is displayed. |
| **Flow** |  1.    User indicates which photograph he wants to view<br>2.    System retrieves photograph to display<br>3.    The selected photograph is shown on view image page.|
| **Exceptions** | 2.1 System fails to load the selected photo, an error message is displayed.|
| **Includes**| |
| **Extends** | |
| **Related Artifacts** ||

### Use Case 15: Restrict Photograph Size
##### US 09.03.01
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

### Use Case 16: Set Location
##### US 10.01.01
##### See TaskMagic.png -> Create Task Flow -> Set Location -> Map
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester|
| **Goal** | Set location information for a requestor's task. |
| **Trigger** | Requester selects set location option on create task and edit task page(see storyboard for further information) |
| **PreCondition** | Requester has a task to add the location information and knows what location he wants to add. |
| **PostCondition**| On success, a location is added as further information to the selected task. |
| **Flow** |  1.    Requester selects a task to create or edit<br>2. Requestor selects set location option<br> 3.    Requester selects a geolocation on the map<br>4.    Requester confirms the geolocation to set up<br>5.    System displays success message|
| **Exceptions** | 3.1 Requester does not specify a geolocation.  |
| **Includes**| 1. Add task; 3. Edit task|
| **Extends** | |
| **Related Artifacts** | |

### Use Case 17: View Location
##### US 10.02.01
##### See TaskMagic.png -> View Task Flow -> ViewTask -> Map
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | View geolocation of a task on a map |
| **Trigger** | Requester selects view location option on view task page (see View Task Section on storyboard) |
| **PreCondition** | User is logged in and is online |
| **PostCondition**| On success, a map indicating geolocation of a task is displayed. |
| **Flow** |  1.    The user selects which task he wants to view<br>2.   The system retrieves information of the task to display<br>3. The user selects the view location option on view task page <br> 4.System retrieves geolocation to display on map  |
| **Exceptions** | 4.1 No geolocation of the selected task is found in database <br>4.2 The user is notified that no geolocation was found for the task.<br> 4.3 return to 3 |
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### Use Case 18: Search Via Geo
##### US 10.03.01
##### See TaskMagic.png -> Map Flow
|  Category | Description |   
|---|---|  
| **Participating Actors** | Provider|
| **Goal** | View all available tasks having geo location within 5km of provider’s current location |
| **Trigger** | Provider selects map option on home screen (see Map section on storyboard) |
| **PreCondition** | Provider’s current geo location is available |
| **PostCondition**| On success, all tasks (requested or bidded) within 5km of provider’s current geo location is shown on a map |
| **Flow** |  1.    Provider chooses to search via geo<br>2.    System gets provider’s current geo location<br>3.    System fetches information from database<br>4.    A map of all available tasks is shown |
| **Exceptions** | 2.1 Fails to get current location<br>2.2 Provider is notified through a message<br> <br>3.1 An error message is displayed<br>3.2. “No available tasks nearby.” is displayed. |
| **Includes**| 6.Search |
| **Extends** | |
| **Related Artifacts** | |