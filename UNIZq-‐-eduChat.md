# eduChat


##  System Requirements
This section describes functional and non-functional system requirements of our app.


###  Functional requirements


The system must allow for three user roles: User, Faculty Administrator and App Administrator. <br>
The system must allow users to create accounts using email, username and password. <br>
The system must allow users to login/sign up with existing Google account.

The system must enable users to post and respond to posts, which are divided into questions and tutoring (instructions) posts. <br>
The system must allow users to select faculties. <br>
The system must allow users to post posts under selected faculties. <br>
The system must allow users to respond (answer) under posts from their selected faculties. <br>
The system must provide users the ability to search and filter posts by type and content. <br>
The system must include a voting system (upvotes and downvotes) for posts. <br>
The system must display a "liked by author" message under the liked answer when the author of the post likes the answer. <br>
The system must enable the author of the post to close the post for answers.

The system must enable users to access their profile page, where they can view and edit personal details, see their posts and change the theme of the app.

The system must allow faculty administrator to create or delete faculty years and subjects for their faculty. <br>
The system must allow faculty administrator to delete posts and answers. <br>
The system must allow faculty administrator to view all users in their faculty. <br>
The system must allow faculty administrator to block users on the faculty they are administrators of. <br>
The system must allow faculty administrator to post important information that is relevant to the entire faculty. <br>
The system must allow faculty administrator to perform all the functions of a user.

The system must allow the app administrator to create or delete faculties. <br>
The system must allow the app administrator to approve faculty administrators and remove their administrator privileges if necessary. <br>
The system must allow the app administrator to perform all the functions of a faculty administrator.

The system must integrate Google Maps to display locations relevant to students (Student Center, faculty locations, faculty events, etc.). <br>
The system must allow faculty administrators to add events for their faculty. <br>
The system must allow users to send questions to faculty administrators about upcoming events, posted news etc.

The system must allow users to report inappropriate content and notify the faculty administrator via e-mail. <br>
The system must integrate with API that uses LLM (Large Language Model) to generate an answer for the given question.


###  Non-functional requirements


The system shall be simple and intuitive by enabling users to easily create posts and answers. <br>
The system shall be easy to navigate by allowing them to search and filter posts. <br>
The system shall be customizable by enabling users to personalize their apply changing the app's theme. 

The system shall be scalable by supporting a large number of users including students, high schoolers, faculty administrators and app
administrators.

The system shall be secure by ensuring user authentication through email and password, with optional Google authentication. <br>
The system shall be integrated with OAuth2 for external authentication. <br>
The system shall be able to allow administrators to remove user privileges when/if necessary.

The system shall be capable of quickly generating AI-based answers of questions. <br>
The system shall be easy to update by allowing administrators to easily add faculty years, subjects and events. 