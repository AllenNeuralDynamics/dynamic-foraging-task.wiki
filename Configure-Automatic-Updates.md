1. Open Start.
2. Search for Task Scheduler, and click the top result to open the app.
3. Right-click the "Task Scheduler Library" branch and select the New Folder option.
4. Create a folder, if it doesn't already exist, called "GUI Automation"
5. Click OK
6. Expand the "Task Scheduler Library" branch, and select the "GUI Automation" folder.
7. Click the Action menu
8. Select the "Create Basic Task" option.
9. In the "Name" setting, title the task either "update to main" or "update to production testing". Depending on which task you are configuring.
10. In the "Description" setting, enter "Automating updates from github"
11. Click the Next button.
12. Select the Weekly option.
13. Click the Next button.
14. Using the "Start" settings, specify when the task should run and time (6am on wednesdays for updates to main, 6am on mondays for updates to production testing)
15. Click the Next button.
16. Select the "Start a program" option. 
17. Click the Next button. 
18. Enter the path as `C:\Users\svc_aind_behavior\dynamic-foraging-task\src\foraging_gui\update_from_github_to_main.bat` or `C:\Users\svc_aind_behavior\dynamic-foraging-task\src\foraging_gui\update_from_github_to_production_testing.bat`
19. In the "Start in" field enter `C:\Users\svc_aind_behavior\dynamic-foraging-task\src\foraging_gui'
20. Click Finish.
21. In the top window, you should see the task you just created. Right click on the task and select properties. 
22. In the "General" tab, select "Run whether user is logged on or not", and "Run with highest privileges" 
23. In the "Conditions" tab, uncheck "Start the task only if the computer is on AC power", and check "Wake the computer to run this task"
24. In the "Settings" tab, check the following: "Allow task to be run on demand", "Run task as soon as possible after a scheduled start is missed", "Stop the task if it runs longer than: " (and set to 1 hour), "If the running task does not end when requested, force it to stop"
25. Click "OK", you may be prompted to enter the svc_aind_behavior account password

