#Glossary
   * 1 Cultural Heritage Item: A multimedia or text item that somehow connected to culture and heritage.
   * 2 Annotations: Any further info regarding an any cultural heritage item as elaboration, translation, meta in- formation, question, and answer.
   * Tag: #(hashtag) predefined words that helps categorize and search heritage items and searches.
   * Meta Information: Informations that defines the cultural heritage item as title, geo-tag tag, creator and so forth. 
   * 3 User:
      * 3.1 Guest user: Any user that visits the web-site without any registration who can view but not edit any heritage items and annotations.
      * 3.2 Registered User: Users that passed the log-in process and can edit or create annotation and heritage items in addition to guest user privileges.
   * 4 Score: Difference between the number of up-votes and down-votes
##1.Functional
###1.1 Users

   * 1.1.1 Guest Users
      * 1.1.1.1 Guest users shall be able to search for heritage items.
      * 1.1.1.2 Guest users shall be able to register and become a registered user.
          * 1.1.1.2.1 Guest users shall be able to register via their email address.
          * 1.1.1.2.2 Guest users shall verify their email address in order to have their registrations confirmed.
      * 1.1.1.3 Guest users shall be able to view the content of a cultural heritage item.
   * 1.1.2 Registered Users
      * 1.1.2.1 Registered users shall be able to create cultural heritage items.
      * 1.1.2.2 Registered users shall be able to create annotations.
      * 1.1.2.3 Registered users shall be able to edit and delete the cultural heritage items and annotations that they have created.
      * 1.1.2.4 Registered users shall be able to search for cultural heritage items.
      * 1.1.2.5 Registered users shall be able to update their profile.
          * 1.1.2.5.1 Registered users shall be able to change their password.
          * 1.1.2.5.2 Registered users shall be able to change their email address.


### 1.2.Heritage Items

   * 1.2.1 Heritage items shall have a description.
      * 1.2.1.1 Heritage items shall have a title.
      * 1.2.1.2 Heritage items shall have a description.
   * 1.2.2 Heritage items shall support media representations.
      * 1.2.2.1 The system shall support voice records.
      * 1.2.2.2 The system shall support pictures.
      * 1.2.2.3 The system shall support voice videos.
      * 1.2.2.4 The system shall support text records.
      * 1.2.2.5 Heritage items`s media representations shall be able to exist in our platform.
      * 1.2.2.6 Heritage items`s media representations shall be able to exist in other platforms if the user has permission to share.
   * 1.2.3 Heritage items shall have a search procedure
      * 1.2.3.1 All users shall be able to search for cultural heritage items.
      * 1.2.3.2 Users shall be able to search using the heritage items' name, creator, location, date or semantic tags.
      * 1.2.3.3 Search results shall be sorted according to the specified filter.
   * 1.3.5 Each heritage item can be up-voted or down-voted by any registered user.


### 1.3 Annotations

   * 1.3.1  A registered user shall be able to annotate cultural heritage item for elaboration, translation and meta information of that item.
   * 1.3.2 A registered user shall be able to comment on an existing cultural heritage item for asking and answering questions.
   * 1.3.3 Annotations shall contain different media items.
      * 1.3.3.1 Annotations shall support text records.
         * 1.3.3.1.1 Text records shall support URLs.
      * 1.3.3.2 Annotations shall support pictures.
         * 1.3.3.2.1 Pictures shall be able to exist in our platform.
         * 1.3.3.2.2 Pictures shall be able to exist in other platforms if the user has permission to share.
   * 1.3.4 A web browser plugin (Firefox) that enables users to create and visualize annotations for cultural heritage must be provided
   * 1.3.5 Each annotation can be up-voted or down-voted by any registered user.

### 1.4 Comments
   * 1.4.1 Registered users shall be able to commit comments.
       * 1.4.1.1 Registered users shall comment on cultural heritage items.
       * 1.4.1.2 Registered users shall comment on other comments.
   * 1.4.2 All users shall be able to read comments.
   * 1.4.3 Comments shall support different media items.
       * 1.4.3.1 Comments shall support text records.
         * 1.4.3.1.1 Text records shall support URLs.
       * 1.4.3.2 Comments shall support pictures.
         * 1.4.3.2.1 Pictures shall be able to exist in our platform.
         * 1.4.3.2.2 Pictures shall be able to exist in other platforms if the user has permission to share.
   * 1.4.4 Registered users shall be able to edit and/or delete their own comments.

### 1.5 Up-voting/Down-voting System
   * 1.5.1 System should help low quality/wrong posts deleted in a crowd sourced manner.
       * 1.5.1.1 Annotations that got more down-votes than the up-votes should be deleted from the heritage item if the situation remains the same for more than 24 hours.
       * 1.5.1.2 Heritage items that got more down-votes than the up-votes should be removed from the site if the situation remains the same for more than 72 hours.
   * 1.5.2 System should make high quality posts grow.
       * 1.5.1.1 Heritage items that got relatively higher score will stay higher in the heritage item feed.
       * 1.5.1.2 Annotations that got relatively higher score will stay higher in the annotation feed of the heritage item.

### 1.6 Recommendation System
   * 1.6.1 There is gonna be recommended heritage items for each heritage item for each user.
      * 1.6.1.1 Recommended heritage items should be depended on the heritage item.
         * 1.6.1.1.1 Heritage items with similar tags as the original heritage item shall be recommended.
         * 1.6.1.1.2 Heritage items with similar annotation tags shall be recommended.
      * 1.6.1.2 Recommended heritage items should be depended on user history.
         * 1.6.1.2.1 Heritage items that has similar tags to the original heritage item and the previously up-voted heritage items`s tags shall be prioritized in the recommendation.
   * 1.6.2 There is gonna be recommended heritage items for each user.
      * 1.6.2.1 Heritage items that have similar tags to the previously up-voted heritage items by the user shall be recommended to the user, if it is not seen yet.
      * 1.6.2.2 Heritage items that have similar tags to the previously down-voted heritage items by the user shall not be recommended to the user.

##2. Non-Functional

### 2.1 Language
   * 2.1.1 Language of the web site shall be English.
   * 2.1.2 Language of annotations and heritage items shall be in any language. 

### 2.2 Performance
   * 2.2.1 No search request should last longer than a second.
     * 2.2.1.1 The system shall respond to requests within 1 second.

### 2.3 Availability
   * 2.3.1 The system shall be available to users 99% of the time.
   * 2.3.2 In the event of a failure, the system shall be up within 2 hours. 

### 2.4 Portability
   * 2.4.1 The system shall have both Android application and Web version.
   * 2.4.2 The users shall be able to enter the system from a smart phone, tablet or pc.
   * 2.4.3 The Website should support most recent versions of Google Chrome, Mozilla Firefox, Opera, Internet Explorer, Safari browsers.

### 2.5 Security
   * 2.5.1 All passwords stored in the database must be encrypted.

### 2.6 Privacy
   * 2.6.1 User's informations(password, location etc.) shall not be shared with any other applications.

### 2.7 Protocols and Models
   * 2.7.1 To annotate heritage items W3C Web Annotation Data Model proposed recommendation shall be used.
      * 2.7.2 To store and retrieve annotations Web Annotation Protocol shall be used.   
      * 2.7.3 JSON-LD should be used for annotation representation as described in the W3C documentation.

### 2.8 Plug-in Requirements
   * 2.8.1 Web browser plugin shall enable users to create and visualize annotations.


