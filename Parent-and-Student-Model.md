# Parent and Student Model

![Parent Student Data Model](diagrams/family-model.svg)

Rich Tutor separates authentication identity from family relationships.

A parent and student are both users, while their relationship is represented separately.

This allows:

- one parent to be linked to multiple students;
- students to retain their own accounts;
- relationships to be changed without deleting users;
- parent access to be managed independently.

## Administrator Controls

The administrator can:

- create parents;
- create students;
- link a parent;
- unlink a parent;
- link students from a parent account;
- disable an account;
- reset passwords.

This model is designed to support family-oriented education rather than treating every login as an unrelated independent user.
