This project uses [Node.js](https://nodejs.org/en/).  
This project was started in Spring 2018 and continued in Fall 2018.  
If you wish to view the initial code based that was worked upon, please go [here](https://github.com/cherriewang/csci-401-capstone/wiki), where the first team has described their code.

# **Front-end (Javascript, EJS, CSS)**  
Our client-side scripts are written in pure Javascript, and located in `public/javascripts`. Page views are built with EJS, which dynamically renders the page with information received from the route's GET response. These views are located in `views/pages`. View components that are shareable among multiple pages (such as the header and side navigation bar) are located in views/partials. Stylesheets are written in CSS and located in `/public/css`.

### **`/login`**
A sign-in page that is the default "index" of the web app and is the redirect if a user tries to access any other route without getting an authorization token via Passport. A single "Log in with Google" button will redirect to a Google account login page. A successful login will redirect to the recommender dashboard.

### **`/recommender-dashboard`**
The dashboard page that shows pending letters of recommendation. Each pending letter shows a timestamp, email, the organization that was requested, template that was used, completion status, and a few icons. Each icon does different actions; first one links to `pages/history` where you can see the history of sent emails if they exist. The second icon leads you to `pages/email-letter-preview` where the user can send an email using pre-made email templates. The third icon sends you to `pages/responses` where the user can view and edit the responses entered through the questionnaire. The fourth icon will send you to `pages/letter-preview` where you can see the preview o f the letter and download it. The last icon (trashcan) will send the form to the archive, which can be seen in `pages/archive`. When a letter is completed, the completions status icon will change from a red 'X' icon to a green checkmark.  
Also, users can press the +create recommendation icon on the top right to send a form to a student, using a selected pre-made template. The text that can be filled is the email text that would be sent to the student. The form sent would be loaded through the `/form-entry` page.

### **`/template-dashboard`**
The dashboard page that shows the available templates built for the recommender. The recommender can create a Recommendation Template, which is used to generate the letter of recommendation, and can also create an email template which is used for sending emails after the letter has been complete. The dashboard also allows the deletion of templates, but instead of actually deleting them from the database, it would move them to the archive, which can be viewed in the `pages/archive`.

### **`/template-editor`**
The template editor page allows the creation of a new template or the editing of a preexisting one. A template consists of a name, a boilerplate body, a set of questions with associated tags and fill-text (which are inserted into the body after form completion), tag buttons that are used to insert tags into the body, and an upload option for the template of the letter. Questions can be in the form of a short answer Text question, a Radio Button question, or a Checkbox question*. It also has a custom question type specific for creating a organization question that asks the organization and degree the people apply to. Questions can be toggle-able to be optional or required. Upon clicking the submit button (and passing validation checks for form completion), a POST request is sent to save the template and the user is redirected to template dashboard. The template editor consists primarily of client-side code which can be found in `template-editor.js` in `/public/javascripts`. 

*Because Checkbox questions can have multiple selections, each selection has its own tag and fill-text.

### **`/form-entry`**
The form page for recipients to fill out, based off the template that the recommender chose when sending the initial email. The page contains a URL parameter that is unique to the form. The way this parameter is generated can be found in the `recommender-dashboard.js` route upon sending a form in a POST request.

### **`/form-completed`**
A page that replaces form-entry when the form has been completed once. A person who tries to access the link of a submitted form will be redirected to this page as well.

### **`/letter-preview`**
When a form has been completed, the letter can now be previewed. When rendered, the boilerplate body of the template is parsed twice, replacing discovered tags with the associated question answer's fill-text. The multiple parsing allows for recommenders to nest tags within the fill-texts of other questions. This page also allows for post-edits on the generated letter through a standard text-editor. Most functionality is client-side and would be found in `letter-preview.js` in `/public/javascripts`. The user can select a date to be added in the final document, and then press the create button to generate a pdf.

### **`/response`**  
This page renders the questions and answers after the form has been complete by the student. The recommender can check this page and edit responses that may have errors.

### **`/archive`**  
The archive page is to keep track of preview recommendations, templates, and email templates. All data that is 'deleted' is shown here. The user can view their templates, but cannot edit them. The user can restore the templates and recommendation back tot the recommendation-dashboard and templates-dashboard, incase they want to use it again. 

### **`/history`**  
The history page serves to show a history of sent emails for that specific form. The user can see the a timestamp, the used template, and subject and body for that email, in case the user wants to check if he/she has sent an email to the recommendee.

# **Back-end (Node, Express, MongoDB)**
## **Express**
As stated above, this is a Node.js application. We used Express.js as our web framework and placed all routing Express files for our project in the routes directory.

## **MongoDB**
We are using MongoDB for our database. MongoDB is a NoSQL database that takes a document-oriented approach to organize data. Instead of storing data in key-value pairs, data is stored in flexible JSON documents. We decided that this would be best for our project for two primary reasons, the first of which is that it is very easy to dynamically modify schemas without incurring any downtime or invalidating any existing data. This means that we can change the way we store our data as we see fit during the development process if we decide it would be better to take a different approach later on. The second reason we opted for MongoDB is because it makes it simple to store and combine data of varying and complex structure, which will allow us to represent data with complex JSON objects without worrying about how they will be stored.

Our database stores four basic objects: Users, Templates, Forms, and Links. Users simply store references to the templates they have created and forms that have been generated from these templates that are sent out to recommendees. This data will be used in the corresponding dashboard to show recommenders the status of all active forms and allow them to view, edit, and create templates.

Templates will contain a “text” field that will store the text of the letter of recommendation with all tags within the body of the letter. This will be used later to parse the text for tags and replace them with responses from the completed form. Because schemas are created using the Mongoose framework for Node, schemas can contain complex objects (essentially any JSON object). Indentations like this represent a complex object with several fields, each with their own type. The field “questions” contains the data for the question’s number, the question text that will serve as the prompt for whoever fills in the form, and the tag associated with the question. 

Forms (and their corresponding personalized links) will be created whenever an email is sent to recommendees inviting them to fill out the form. The form has a “status” field, which is an enumerated type with options “Sent”, “Submitted”, and “Complete”. The form will have a reference to the underlying template that was used to create it as well as the link that was generated to accompany it. Once a recommendee fills out a form and submits their response, their response will be parsed and used to populate the “responses” field, which associates the recommendee’s question response with its respective tag. Finally, forms will keep track of metadata about when the form was sent out, when the recommendee submitted responses, and when the final letter of recommendation was generated. This can be used to sort and filter items in the user’s dashboard.

Finally, links store the generated personalized links that are created for each form when it is sent out to the recommendee. The field “link” contains the text of the link and createdAt is used to keep track of expiry time for the link. This field does not represent a complex type, but instead is a simple type (Date) with additional options specified. Originally, the previous team made the link "expire" by making Mongoose to delete it from the database after 72 hours. We decided that this is not necessary and removed the time limit because it could take more than three days till we get a response from the student. 

## **Mongoose**
We are using Mongoose to provide object modeling and schema design. Mongoose allows developers to define schemas, which can be used to create models. These models can query for data within the database, create and modify documents in the database, and validate data added to the database. Mongoose schemas also allow developers to add functions to models, which can perform complex, chained queries. All of our object models are located in the models directory. The root level db.js file initializes Mongoose and exports it for use in the rest of the application.

## **Passport**
Configuration files used for Passport are found in the config directory.