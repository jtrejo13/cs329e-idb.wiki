# User Stories
## 1: Develop three models to be the main pillars of the webpage
Story estimate: 1 hour

Actual implementation time: 1 hour

The main thing for this story was to choose the most relevant pillars for music. We thought that this wouldn't take long, as the choice of pillars was relatively intuitive (songs, albums, and artists).  Once we chose the pillars, we created the preliminary models using Flask and HTML. We created routing for each pillar using Flask, which would then render an HTML template. This resulted in a table produced for each model. The contents of the table were the subject of the then story.

## 2: For each model, have a page that contains a table with at least 5 attributes
Story estimate: 5 hours

Actual implementation time: 4 hours

After choosing the main pillars in the first story, we needed to choose attributes and then make tables for each model using these attributes. After choosing several songs to fill preliminary tables, we created the HTML templates for Flask to render.

## 3: Have a beautiful splash page with a way to navigate the pages
Story estimate: 8 hours

Actual implementation time: 8 hours

In order to make the splash page beautiful, we needed to develop both a logo and a background image. After browsing some other websites for inspiration, we came up with the idea to make the background have different album covers. After using some simple photo editing effects, we had a satisfactory image. We used JavaScript to make a button to "start exploring" the website, which took the user to artists pillar. We also created sections for featured items on the website and for the team members on the splash page. These elements were styled with CSS and Bootstrap to make them responsive to screen size.

## 4: Collect data from the web to fill up a database with information on chosen attributes
Story estimate: 5 hours

Actual implementation time: 10 hours

We needed to scrape our own data based on the models we chose. However, this took longer than expected because the API's we found did not have the attributes we originally chose for each model. Eventually, we decided to scrape the data directly from iTunes. We were able to get most of the information we originally wanted from this website, and we changed a few of the attributes in our model tables to reflect the data we could easily access.

## 5: Develop about page with team member information (stats, relevant links, unit tests)
Story estimate: 5 hours

Actual implementation time: 10 hours

The about page used the same Flask and HTML structure as the model pages. This story took somewhat longer to implement than expected because of issues with styling and with the unit tests. We addressed styling with CSS and Bootstrap as usual, but had to change some things once we deployed on GCP. We also had to debug the unit tests when deployed on GCP, because sometimes the tests would cause the database to go down, crashing the entire website.

## 6: Write a 3000 technical report detailing technologies and methodologies used in the development of the webpage
Story estimate: 5 hours

Actual implementation time: 8 hours

The technical report needed to detail the many tools and technologies that we used. This entailed looking up official documentation of each tool, including front end, back end, and database information.

## 7: Make tables sortable in ascending or descending order
Story estimate: 3 hours

Actual implementation time: 3 hours

We used JavaScript to make the tables sortable, using existing JavaScript packages. These packages were jquery.tablesorter.widgets.js, jquery.tablesorter.pager.js, and jquery.tablesorter.pager.js.bak. The HTML files referenced the JavaScript files, along with a configuration file. The tables were made sortable with any of the attribute columns in each model.

## 8: Add a search functionality that enables user to easily find data within the website
Story estimate: 5 hours

Actual implementation time: 5 hours

We used the same JavaScript packages to add search functionality to the tables. This made the process relatively straight forward, as the HTML tables already referenced the configuration file for the JavaScript. We simply updated the configuration and included some additional HTML to make the search bar with a drop-down list of attributes to search within.

## 9: Create links between each of the models between the tables
Story estimate: 5 hours

Actual implementation time: 8 hours

We needed to make it easy to navigate between the models and instances of the models by linking them to each other. To easily navigate between the model tables, we created a navigation bar that would appear on every page. This connected to the home, song, album, artist, and about pages. We also wanted to link individual instances in the tables to each other. The problem we encountered was that the reference links for each instance were based on the name of the instance (song, artist, or album) in all lowercase with no spaces. This made searching the database for the matching information in order to create the instance page slightly more difficult, but we were able to work around it.

## 10: Large tables should be split into multiple pages
Story estimate: 3 hours

Actual implementation time: 5 hours

We were able to use the same JavaScript packages to give the tables pagination. However, this story took longer to implement than expected due to some styling issues that came up with the CSS. Although the tables worked, we had to adjust the CSS to make it visually appealing.