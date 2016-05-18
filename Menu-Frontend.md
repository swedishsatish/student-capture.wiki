
Used to navigate the site by changing the content of the `courseContent`-div. The menu has a tree structure.
## User Guide
First you'll see a list of courses. If you click a course it will drop down a list of assignments and change the `courseContent`-div to display information about the course. If you click the same course again it will retract the dropdown-menu. If you instead click one of the assignments the `courseContent`-div will display info about the assignment.
## Developer Guide
The menu is defined in the file `Frontend_src/src/desktopNavigation.js` and works by parsing JSON-data. What actually happens in the `courseContent`-div is decided in the `Frontend_src/src/courseContent.js`-file and the menu will just send as much info as possible about the clicked element as props and  `courseContent` will decide what to display.
