# User Stories
## 1:  Large tables should be split into multiple pages
Story estimate: 3 hours
Actual implementation time: 

## 2:  Create links between each of the models between the tables
Story estimate: 5 hours
Actual implementation time: 
We needed to make it easy to navigate between the models and instances of the models by linking them to each other. To easily navigate between the model tables, we created a navigation bar that would appear on every page. This connected to the home, song, album, artist, and about pages.

## 3:  Add a search functionality that enables user to easily find data within the website
Story estimate: 5 hours
Actual implementation time: 

## 4:  Make tables sortable in ascending or descending order
Story estimate: 3 hours
Actual implementation time: 

## 5:  Write a 3000 technical report detailing technologies and methodologies used in the development of the webpage
Story estimate: 5 hours
Actual implementation time: 

## 6:  Develop about page with team member information (stats, relevant links, unit tests)
Story estimate: 13 hours
Actual implementation time: 

## 7:  Collect data from the web to fill up a database with information on chosen attributes
Story estimate: 5 hours
Actual implementation time: 

## 8: Have a beautiful splash page with a way to navigate the pages
Story estimate: 8 hours
Actual implementation time: 
In order to make the splash page beautiful, we needed to develop both a logo and a background image. After browsing some other websites for inspiration, we came up with the idea to make the background have different album covers. After using some simple photo editing effects, we had a satisfactory image. We used JavaScript to make a button to "start exploring" the website, which took the user to artists pillar. We also created sections for featured items on the website and for the team members on the splash page. These elements were styled with CSS and Bootstrap to make them responsive to screen size.

## 9:  For each model, have a page that contains a table with at least 5 attributes
Story estimate: 5 hours
Actual implementation time: 

## 10:  Develop three models to be the main pillars of the webpage
Story estimate: 1 hour
Actual implementation time: 
The main thing for this story was to choose the most relevant pillars for music. We thought that this wouldn't take long, as the choice of pillars was relatively intuitive (songs, albums, and artists).  Once we chose the pillars, we created the preliminary models using Flask and HTML. We created routing for each pillar using Flask, which would then render an HTML template. This resulted in a table produced for each model. The contents of the table were the subject of the story 9.