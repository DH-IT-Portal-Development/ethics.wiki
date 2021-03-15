# CDH - UiL OTS
Author: Michael

Date: 25-02-2020

## Ethics portal

Here I'll describe things to improve on the portal. This includes content updates, bugfixes, and feature requests. These points have been aggregated from the Github issue tracker, mails from Desiree and Iris, and personal discoveries and ideas.

### Content updates / typos

These should be quick to fix, and usually don't need testing. Right now everything in this section has been fixed.

* Types of research: English translations, missing spaces
* Overview and self-assessment of the entire study: missing translations
* Study Assessment: Who are the comments for? Make this clearer. Comments are for the FETC and other reviewers.
* "You are trying to change one of your decision, but the assessment period has expired." Decision should be plural
* First page, uncapitalized U (in Dutch).
* "De deelenemers": extra "die" in wilsonbekwame description
* "behavioral- and/or reaction time registration": No dash
* Informed consent pages: Mix of je and u.
    * Only communications to external parties should be in the polite form, otherwise stick to regular form for UU employees.
* Request for submitters to use a intentionally vague language in the title to not give away information that might influence participants (needs opinions)


### Bugs

These are programming errors or unwanted effects of the website logic, and need to be fixed. Fixing these can have side effects in other parts of the code so these need to be tested.

* Mails not being sent: Draft application has been submitted. Supervisors don't receive an email when submitting them (although they may be told they will). Some supervisor emails have now been added.
* Multiple supervisors: "er gaan dingen niet goed", "opeens aanvraag ingediend" (needs clarification/research)
* In the application process, invalid fields are not saved, for example if a user leaves blank a field previously filled in. (needs refactor)
* Error messages during the application process sometimes appear on the first visit, when the user has not (yet) done anything wrong. After saving, they occasionally appear twice. (needs refactor)
* The current foldout detail display is very annoying and doesn't facilitate copying text well.
* Sometimes multiples of the same email are sent (needs research)


### Requested features

This is a wishlist of features which would improve the effectiveness of the portal and the user experience within it. Of the three categories these are the least pressing but are important nonetheless. These improvements also require more testing.

* More (preferably all) correspondence should be facilitated through the portal, so that it is recorded and information is not lost in intermediate emails. For example by implementing forum-style comments visible to both parties. (needs refactor)
* Searching proposals based on type of research / Full text search
* Project number for financing should be recorded, as well as the actual financier (rather than just the category such as direct government funding) (needs opinions)
* Automatically send PDF to submitter via E-mail on submission
* Reminders for reviewers
* Redesign of preassessment process (needs discussion / clear requirements)
* Assign reviewers 
* User-facing method for assigning another (temporary) secretary 
* A user-facing statistics page
* Mark documents which are unchanged since a previous revision to aid in the review process
* Recode the downloading of PDF's in a way that is consistent between reviewers and submitters, and provides filename hints
* A way to hide inactive/abandoned proposals from lists
* New categories:
  * Proposals sent back for revision which have not yet been resubmitted
  * Proposals waiting for decision or review *per route* (long/short)
  * All *revisions* waiting for decision or review 
  * These might be best implemented through some kind of advanced search.