# Courses
The menu has different options for handling courses.

## Creating courses

#### User guide
When clicking add new course in the menu the forms with the changable course information is shown. For the course description the user can select to change differen formats on the text. By clicking create the written information will be posted and the item is added to the menu under teacher courses.

#### Developer guide
The input fields contains placeholders describing the field. For the course description tinyMCE is used to make the textarea into being formated as the user pleases. The source code is in `src/main/resources/static/src/g2/CreateCourse.js`

## Viewing courses

#### User guide
When selecting a course in the menu the course description is shown in the main page container.

#### Developer guide
The course description is stored in the database as HTML. Therefor the description is rendered as an innerhtml field. The source code is in `src/main/resources/static/src/g2/courseInfo.js`

## Editing Courses

#### User guide
To edit a course select that option under a course in the menu. The same fields that was shown when you created a course will be shown. The user can then edit the course in the same way as when it was created.

#### Developer guide
This page is basically the same as the create course page but sends the course object to a different url. The source code is in `src/main/resources/static/src/g2/EditCourse.js`