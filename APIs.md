**HTML 2 PDF Rocket**  
https://www.html2pdfrocket.com/

The previous group used used HTML 2 PDF Rocket, a service that converts HTML pages into PDFs, invoked via pure Javascript. The service has a free payment model at low volumes of conversions, with 200 free conversion credits per month. This was more than enough for the use case of our letter generator and our current expected number of users. The strategy to convert letters into PDFs is to first display the completed letter on the letter preview page. Then, an API call to HTML 2 PDF Rocket converts the preview page into a PDF and then downloads it.

**Google Sign-in & Authentication (Passport)**  
http://www.passportjs.org/

The previous group used passport, which provides easy authentication in node.js. It's completely free and allows us to access the user's authentication token so we can gain access to certain parts of his/her google account (like email) as well as save user info to the database. In order to set this up again, you have to set up a new application on the google cloud console and copy the new client ID/secret into the app's config file. There are many online tutorials to help with this, such as: https://scotch.io/tutorials/easy-node-authentication-**google

**Trix Editor**  
https://github.com/basecamp/trix  

The current text editor for the template body utilizes the Trix Editor. Trix editor provides a variety of limited functionality for the text, such as Bolding and Italicizing text. However, due to its tight control of the HTML, a few features that previously existed from the Spring 2018 team have been disabled or changed. Nonetheless, this is a useful text editor for now.

**Sortable**  
https://rubaxa.github.io/Sortable/

In order to make the questions have sorting abilities, we used the Sortable API, which could be installed through npm (instructions [here](https://www.npmjs.com/package/sortablejs)). This allows the questions to switch move up and down through clicking, holding, and dragging a question.

**Hummus Recipe**  
https://www.npmjs.com/package/hummus-recipe  

Hummus Recipe is used to upload PDFs and used them when creating the final letter pdf. It parses the uploaded pdf template to utilize it and later parses the letter data to generate the pdf.

**Express-fileupload**  
https://www.npmjs.com/package/express-fileupload  

This is used to get the uploaded file in the `template-editor` page.