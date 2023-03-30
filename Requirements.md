### Glossary 
* **Node:** An object that stores any bit of knowledge which is referenceable by other nodes. It may be a theorem, conjecture, corollary, experience, observation, proof, law, formula.
* **Edge:** A reference or link between nodes.
* **Contributor:** A user who can submit nodes, link external or internal materials to nodes, ask and answer questions after being authenticated.
* **Reviewer:** A contributor user who can review the submitted nodes or objections to be accepted or rejected.
* **Guest:** A user who can only view the platform content by not signing up.
* **Basic User:** A logged-in user who can view the platform content and ask questions about nodes.
* **Admin:** An admin user who can create/delete/edit all users, nodes, edges, questions and answers.
* **Annotation:** A note that can be added to content of a node.

# Requirements
## 1. Functional Requirements

### 1.1 User Requirements
 * 1.1.1 User Types
	* There should be 5 types of users: guests, contributors, reviewers, admins and basic users.
  
	* 1.1.1.1 Guests
   	    * 1.1.1.1.1 Guests shall be able to view the nodes and reference edges.
   	    * 1.1.1.1.2 Guests shall be able to view the contributors of nodes.
  	    * 1.1.1.1.3 Guests shall be able to view the questions, answers and annotations for each node.

	* 1.1.1.2 Basic users
		* 1.1.1.2.1 Basic users shall be able to ask questions about a node.
		* 1.1.1.2.2 Basic users shall be able to create annotations for a node.
		* 1.1.1.2.3 Basic users shall be notified when their questions are replied.
		* 1.1.1.2.4 Basic users shall be able to vote for nodes.
                * 1.1.1.2.5 Basic users shall be able to vote for questions.
                * 1.1.1.2.6 Basic users shall be able to perform the same actions as guests.

	* 1.1.1.3 Contributors
		* 1.1.1.3.1 Contributors shall be able to create nodes.
		* 1.1.1.3.2 Contributors shall be able to link their nodes with existing nodes.
		* 1.1.1.3.3 Contributors shall be notified.
			* 1.1.1.3.3.1 Contributors shall be notified when a node which he/she contributed is referenced by another contributor.
			* 1.1.1.3.3.2 Contributors shall be notified when his/her contribution is reviewed.
			* 1.1.1.3.3.3 Contributors shall be notified when his/her objection is reviewed.
			* 1.1.1.3.3.4 Contributors shall be notified when another contributor sends a collaboration request.
			* 1.1.1.3.3.5 Contributors shall be notified when a user asks a question about his/her node.
		* 1.1.1.3.4 Contributors shall be able to create annotations for a node.
		* 1.1.1.3.5 Contributors shall be able to issue an objection against a node.
		* 1.1.1.3.6 Contributors shall be able to link external scientific materials to support his/her claim/node.
		* 1.1.1.3.7 Contributors shall be able to track the progress of their work and edit them.
		* 1.1.1.3.8 Contributors shall be able to perform the same actions as basic users.
		
	* 1.1.1.4 Reviewers
		* 1.1.1.4.1 Reviewers shall be able to accept or reject the nodes which are submitted by contributors
		* 1.1.1.4.2 Reviewers shall be able to accept or reject the objections issued by contributors.
		* 1.1.1.4.3 Reviewers shall be able to add annotations regarding to the review process.
		* 1.1.1.4.4 Reviewers shall be able to perform the same actions as contributors.
	
	* 1.1.1.5 Admins
		* 1.1.1.5.1 Admins shall be able to remove nodes or edges.
		* 1.1.1.5.2 Admins shall be able to delete user accounts.
		* 1.1.1.5.3 Admins shall be able to remove questions.
        * 1.1.1.6.4 Admins shall be able to remove answers.
     
	
* 1.1.2 User Interactions
	* 1.1.2.1 Contributors shall be able to send a collaboration request to another contributor.
	* 1.1.2.2 Contributors shall be able to accept or reject a collaboration request.
	* 1.1.2.3 Contributors shall be able to edit the nodes of collaborated contributors.
	* 1.1.2.4 Users shall be able to ask questions to other contributors' nodes.
	* 1.1.2.5 Contributors shall be able to reply asked questions about his/her nodes.
    

* 1.1.3 Sign up & Login
	* 1.1.3.1 Users shall provide their real names, e-mail addresses, passwords to sign up.
	* 1.1.3.2 E-mail addresses shall be unique.
	* 1.1.3.3 User passwords shall meet safety criteria
	* 1.1.3.4 E-mail addresses shall be confirmed.
	* 1.1.3.5 Users shall provide some documentation that demonstrates their proficiency in order to contribute to a scientific field.
	* 1.1.3.6 Documentation shall be verified.
	
* 1.1.4 Profile Preferences
	* 1.1.4.1 Users shall be able to change their passwords and e-mail adresses. 
	* 1.1.4.2 Users shall be able to become public or anonymous when they ask a question.
	* 1.1.4.3 Users shall have profile pages
        * 1.1.4.4 Users shall be able to let their profile pages show their activity and communication informations.
        * 1.1.4.5 Guests and users shall be able to view other users' profile pages.
	* 1.1.4.6 Users shall be able to edit their own profile.
	* 1.1.4.7 Users shall be able to edit their profile photos.
	* 1.1.4.8 Users shall be able to turn on or off the notifications.

 
  
### 1.2 System Requirements
* 1.2.1 Nodes
	* 1.2.1.1 Nodes shall contain bits of knowledge that can represent a type of knowledge at any step in the scientific knowledge development process.
	* 1.2.1.2 Nodes shall be referenceable/linkable to other nodes.
	* 1.2.1.3 Nodes shall have semantic Wiki tags regarding to their subjects.
	* 1.2.1.4 Nodes shall have edit history. 
	* 1.2.1.5 Nodes shall have a questions/answers section.
	* 1.2.1.6 Nodes shall be published after the approval of a review process.
	* 1.2.1.7 Nodes shall be objectable by contributors.

* 1.2.2 Reviews
	* 1.2.2.1 The platform shall assign some number of related and competent contributors for a node or objection as reviewers randomly.
	* 1.2.2.2 The platfrom shall not allow contributors and reviewers to see each others' identities when a node or an objection is being reviewed.
	* 1.2.2.3 The platform shall provide the contributors a report prepared by reviewers when a review process is rejected.

* 1.2.3 Questions
	* 1.2.3.1 Questions shall be sorted either by date or by popularity.
	* 1.2.3.2 Questions shall be repliable by the contributors of the node.
	* 1.2.3.3 Questions shall be votable by users.
* 1.2.4 Annotations
	* 1.2.4.1 Annotations shall be added by contributors of the node.
	* 1.2.4.2 Annotations should be sorted by their date.

* 1.2.5 Search
	* 1.2.5.1 Searching
		* 1.2.5.1.1 The platform shall allow users to search for users, nodes, comments under a node.
		* 1.2.5.1.2 The platform shall allow users to semantically search for nodes.
	* 1.2.5.2 Filtering
		* 1.2.5.2.1 Nodes shall be filtered by their tags.
		* 1.2.5.2.2 Nodes shall be filtered by their contributors.
		* 1.2.5.2.2 Nodes shall be filtered by their reviewers.
	* 1.2.5.3 Sorting
		* 1.2.5.3.1 Nodes shall be sorted by their date.
		* 1.2.5.3.2 Nodes shall be sorted by their popularity.
			* 1.2.5.3.2.1 Nodes shall be sorted by their votes.
			* 1.2.5.3.2.2 Nodes shall be sorted by their visits.
			* 1.2.5.3.2.3 Nodes shall be sorted by their number of references.

* 1.2.6 Scientific Process Tracking
	* The platform shall allow contributors to share the status of a node where scientific development is being conducted.
	* The platform shall allow contributors to share reports on current developments of research.

* 1.2.7 Network Visualization
  * 1.2.7.1 The platform shall visualize the network.

* 1.2.8 Notifications
	* 1.2.8.1 Notifications shall include a message which contains information about the cause or reason behind it.
	* 1.2.8.2 Notifications shall only be delivered to users who are directly concerned.
	* 1.2.8.3 Notifications shall be sent immediately after the event that triggers them occurs.
	* 1.2.8.4 Notifications should be sent only once.
	* 1.2.8.5 Notifications shall be sent via e-mail if the chooses to receive notifications via e-mail.
	* 1.2.8.6 Notifications shall be compatible with iOS and Android devices and optimized for mobile devices.
	* 1.2.8.7 Notifications intended for mobile devices shall be sent as push notifications.
 
## 2. Non-functional Requirements
* 2.1 Availability
	* 2.1.1 The system shall be available in the English language.
* 2.2 Standards
	* 2.2.1 Annotations shall be compliant with W3C annotation standards
* 2.3 Privacy
	* 2.3.1 The system shall comply with the rules defined by GPDR and KVKK.
	* 2.3.2 The system shall prevent plagiarism.
* 2.4 Security
	* 2.4.1 User passwords shall be stored encrypted in the database.
