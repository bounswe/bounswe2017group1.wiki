#Glossary
   * 1 Cultural Heritage Item:
   * 2 Annotations:
   * 3 User:
      * 3.1 Guest user:
      * 3.2 Registered User:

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

### 1.5 Design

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

### 2.6 Protocols and Models
   * 2.6.1 To annotate heritage items W3C Web Annotation Data Model proposed recommendation shall be used.
      * 2.6.2 To store and retrieve annotations Web Annotation Protocol shall be used.   
      * 2.6.3 JSON-LD should be used for annotation representation as described in the W3C documentation.

### 2.7 Plug-in Requirements
   * 2.7.1 Web browser plugin shall enable users to create and visualize annotations.


