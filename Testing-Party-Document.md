Link for the application: http://django-tutorial-test-before-deploy2.eba-n75bixnu.us-west-2.elasticbeanstalk.com/

Testing Accounts:

username, password

* prof_test, prof_pwd

* ta_test, tata_pwd

* test_user_1, user_1_pwd

* test_user_2, user_2_pwd

* test_user_3, user_3_pwd

* test_user_4, user_4_pwd

* test_user_5, user_5_pwd


### What should work:

* Users will not be able to check out the forum, or use any functionalities without logging in.

* User can login into the website using the username and password provided to them.

* Users can make a post after logging in.

* Users can see their profile details.

## View Rentals

* Users can click on the ‘View Rentals’ button to navigate to the Apartment listings webpage.

* Users can post an apartment listing by clicking on 'Post An apartment' on top right corner of the page.

* Users can select what kind of listing they want( full or partial apartment) and add other details. 

* Users can add one image(less than 1 Mb size) and submit the listing. It will show up on the apartment listings page.

* Users can edit or delete a post only if they are the owner of a post.

* Users can view specific apartment details by clicking on 'View details' under individual post.

* Users can view additional details about the apartment. 

* Users can comment on a post and reply to any comments already present under the post. They can only delete their own comments.

* Users can rate a post and can only rate a post once. They can also clear the rating after they rated a post. The average rating for a post will be reflected.

* Users can add the listing to their favourites, which will show up on their profile pages. User can delete the listings added as favourites from their profile.

* Users can go back to the home page to explore other functionalities.

## Find Roommates

* Users can click on the ‘Find Roommates’ button to navigate to the Roommate listings webpage.

* Users can search people from the search bar based on hobbies and location.

* Users can create a Roommate posting from 'Post a Roommate Search'.

* Users can view additional details about the person. 

* Users can comment on a post and reply to any comments already present under the post. They can only delete their own comments.

* Users can add the listing to their favourites, which will show up on their profile pages. User can delete the listings added as favourites from their profile.

## Discussions

* Users can click on the 'Discussions' button to navigate to the Discussions webpage.

* Users can see a list of discussions posted by other users.

* Users can click on different topics to filter the discussions by topic.

* Users can search discussions by keyword using the search bar.

* Users can click on any discussion to see more details.

* Users can reply to discussions.

* Users can start a new discussion by clicking the 'Start a Discussion' button at the top right, then providing a topic, title, and content.

### What not to test:

* Sorting discussions by Latest, Top or Hot should not be tested.

## View Map

* Users can see all the rental postings available on the website on google maps and explore the neighborhood.

## Chat with AI

* Users can select a specific borough and neighborhood and inquire about the area. Some prompts are provided on the top of the chatbox.


What not to test:
* Images not available up in the apartment and roommate post.

* Search bar not filtering based on Gender in Roommate listing

* Being able to see the Google API in the javascript file on the browser

* Not being able to see the map present in the property posting with title "1". It is for the reference and it was created before the location for this posting is stored in the database

* Chatbot is not working through the buttons in the UI. We are currently working on it such that there will be a simple button which leads to the chatbot page. If you try querying from the home-page, it will redirect to the chatbot page and just pass the question, but you can't get the response for the question you tried asking from the UI.