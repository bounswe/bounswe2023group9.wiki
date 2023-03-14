### Glossary 
* **Node:** An object that stores any bit of knowledge, proof, or stage of the progress. It can be a theorem, conjecture, or a corollary. 
* **Edge:** Reference between nodes.
* **Scientist:** User who can submit nodes and link external or internal materials to nodes.
* **Reviewer:** User who can review the submitted nodes to be accepted or rejected.
* **Visitor:** User who can only view the platform content.
### General Requirements
1. Platform should have different types of users such as reviewers, admins, visitors, scientists.
   * 1.1 Scientist profiles should be authenticated
      * 1.1.1 Scientists should be able to submit nodes and references to some previous nodes
      * 1.1.2 Scientists should be able to link external and internal scientific materials to support his/her claim.
   * 1.2 Reviewers should be able to review the submitted nodes before being published
   * 1.3 The platform should be organized by an authority.
      * 1.3.1 Admins should be able to add, edit, delete nodes or reference edges.
   * 1.4 Visitors should be able to only view other users' posts.
   * 1.5 A user should be able to create annotations for a part of the node’s content.
   * 1.6 A user should be able to add links for communication. 
   * 1.7 A user should be able to request the reevaluation of a theorem
2. The platform should have nodes.
   * 2.1 Nodes should have semantic Wiki tags related to the node’s subject.
   * 2.2 Theorem and proof nodes should be linkable to their derived theorem and proof nodes.
   * 2.3 Scientific claim nodes should be falsifiable.
   * 2.4 Theorem nodes should be able to be worked by multiple users.
4. The platform should have a control structure for errors.
5. The platform should have a resolution structure for disputes. 
6. Annotations should be compliant with W3C annotation standards.
