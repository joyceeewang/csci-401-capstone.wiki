This project was started in Spring 2018 and continued in Fall 2018.  
If you wish to view the initial code based that was worked upon, please go [here](https://github.com/cherriewang/csci-401-capstone/wiki/Web-Framework), where the first team has described their code.

# **Front-end (Javascript, EJS, CSS)**  
Our client-side scripts are written in pure Javascript, and located in `public/javascripts`. Page views are built with EJS, which dynamically renders the page with information received from the route's GET response. These views are located in `views/pages`. View components that are shareable among multiple pages (such as the header and side navigation bar) are located in views/partials. Stylesheets are written in CSS and located in `/public/css`.

## **`/login`**
A sign-in page that is the default "index" of the web app and is the redirect if a user tries to access any other route without getting an authorization token via Passport. A single "Log in with Google" button will redirect to a Google account login page. A successful login will redirect to the recommender dashboard.

## **`/recommender-dashboard`**
The dashboard page that shows pending letters of recommendation. Each pending letter shows its completion status, what email it was sent to, and a deletion option. When a letter is completed, the recommender can also preview the letter (redirecting to letter-preview page) and download the letter as a pdf. Recommenders can also send new letter of recommendation forms after inputting a target email and a preexisting template to use. A new page (/form-entry) is generated with URL parameters unique to the form.

## **`/template-dashboard`**
The dashboard page that shows the available templates built for the recommender. The dashboard allows editing of preexisting templates or creation of new ones.

## **`/template-editor`**
The template editor page allows the creation of a new template or the editing of a preexisting one. A template consists of a name, a boilerplate body, a set of questions with associated tags and fill-text (which are inserted into the body after form completion), and upload options for letterheads and footers. Questions can be in the form of a short answer Text question, a Radio Button question, or a Checkbox question*. Questions can be toggleable to be optional or required. Upon clicking the submit button (and passing validation checks for form completion), a POST request is sent to save the template and the user is redirected to template dashboard. The template editor consists primarily of client-side code which can be found in template-editor.js in /public/javascripts.

*Because Checkbox questions can have multiple selections, each selection has its own tag and fill-text.

## **`/form-entry`**
The form page for recipients to fill out, based off the template that the recommender chose when sending the initial email. The page contains a URL parameter that is unique to the form. The way this parameter is generated can be found in the recommender-dashboard route upon sending a form in a POST request:

email_lines.push('To: ' + toEmail);
email_lines.push('Content-type: text/html;charset=iso-8859-1');
email_lines.push('MIME-Version: 1.0');
email_lines.push('Subject: Invitation to Fill Recommendation Letter Questionairre');
email_lines.push('');
var url = encodeURI('http://localhost:3000/form-entry/' + form.getLink());
email_lines.push('<p>Please click the following questionairre <a href = "' + url + '">link.</a></p>');

var email = email_lines.join('\r\n').trim();
var base64EncodedEmail = new Buffer(email).toString('base64');
base64EncodedEmail = base64EncodedEmail.replace(/\+/g, '-').replace(/\//g, '_');

## **`/form-completed`**
A page that replaces form-entry when the form has been completed once. A person who tries to access the link of a submitted form will be redirected to this page as well.

## **`/letter-preview`**
When a form has been completed, the letter can now be previewed. When rendered, the boilerplate body of the template is parsed twice, replacing discovered tags with the associated question answer's fill-text. The multiple parsing allows for recommenders to nest tags within the fill-texts of other questions. This page also allows for post-edits on the generated letter through a standard text-editor. Most functionality is client-side and would be found in letter-preview.js in /public/javascripts.

# **Back-end (Node, Express, MongoDB)**
## **Express**
As stated above, this is a Node.js application. We used Express.js as our web framework and placed all routing Express files for our project in the routes directory.

## **MongoDB**
We are using MongoDB for our database. MongoDB is a NoSQL database that takes a document-oriented approach to organize data. Instead of storing data in key-value pairs, data is stored in flexible JSON documents. We decided that this would be best for our project for two primary reasons, the first of which is that it is very easy to dynamically modify schemas without incurring any downtime or invalidating any existing data. This means that we can change the way we store our data as we see fit during the development process if we decide it would be better to take a different approach later on. The second reason we opted for MongoDB is because it makes it simple to store and combine data of varying and complex structure, which will allow us to represent data with complex JSON objects without worrying about how they will be stored.

Our database stores four basic objects: Users, Templates, Forms, and Links. Users simply store references to the templates they have created and forms that have been generated from these templates that are sent out to recommendees. This data will be used in the corresponding dashboard to show recommenders the status of all active forms and allow them to view, edit, and create templates.

Templates will contain a “text” field that will store the text of the letter of recommendation with all tags within the body of the letter. This will be used later to parse the text for tags and replace them with responses from the completed form. Because schemas are created using the Mongoose framework for Node, schemas can contain complex objects (essentially any JSON object). Indentations like this represent a complex object with several fields, each with their own type. The field “questions” contains the data for the question’s number, the question text that will serve as the prompt for whoever fills in the form, and the tag associated with the question. The field “letterheadImg” stores the image for the letterhead to be used for this template, if the user has opted to use one.

Forms (and their corresponding personalized links) will be created whenever an email is sent to recomendees inviting them to fill out the form. The form has a “status” field, which is an enumerated type with options “Sent”, “Submitted”, and “Complete”. The form will have a reference to the underlying template that was used to create it as well as the link that was generated to accompany it. Once a recomendee fills out a form and submits their response, their response will be parsed and used to populate the “responses” field, which associates the recommendee’s question response with its respective tag. Finally, forms will keep track of metadata about when the form was sent out, when the recommendee submitted responses, and when the final letter of recommendation was generated. This can be used to sort and filter items in the user’s dashboard.

Finally, links store the generated personalized links that are created for each form when it is sent out to the recommendee. The field “link” contains the text of the link and createdAt is used to keep track of expiry time for the link. This field does not represent a complex type, but instead is a simple type (Date) with additional options specified. The option “expires” tells Mongoose to remove this entry from the database 72 hours after creation. Setting “default” to Date.now will set “createdAt” to the current system time whenever a new link is added to the database. This will be used to check for collisions when we generate new personalized links.

## **Mongoose**
We are using Mongoose to provide object modeling and schema design. Mongoose allows developers to define schemas, which can be used to create models. These models can query for data within the database, create and modify documents in the database, and validate data added to the database. Mongoose schemas also allow developers to add functions to models, which can perform complex, chained queries. All of our object models are located in the models directory. The root level db.js file initializes Mongoose and exports it for use in the rest of the application.

## **Passport**
Configuration files used for Passport are found in the config directory.