# General concepts

## Issues

* A **rule** is the equivalent of a general success criterion, it has a code made of three numbers (the principle, the guideline and the criterion)
* An **issue** is a rule broken by a web page in specific locations

Issues are first detected (manually or automatically by an engine), then assessed and assigned to a role, then resolved.

The **resolution** of an issue indicate how it has been handled:
* **TODO**: the issue has been reported, it needs to be assigned, assessed or addressed
* **in progress**: the issue is been addressed by someone
* **addressed**: someone things the issue has been fixed
* **won't**: the issue cannot feasibly be fixed (at this stage or ever)
* **fixed**: an issue which was no longer detected during the last automated evaluation

Note that manual issues can never be 'fixed', they are, at best, 'addressed'.

An issue is either:
* **Open** = todo, in progress or addressed (if automated)
* **Closed** = addressed (if manual), won't or fixed

An **annotation** is a categorisation or description of an issue, it contains the following fields:
* **role**: the role the issue is assigned to for assessment or resolution
* **resolution**: see above
* **complexity**: 
   * **Small**: up to one hour to resolve it; 
   * **Medium**: up to one day; 
   * **Large**: a day or more
* **comment**: explanations to rest of team about the categorisation of the issue

## Evaluation

An **evaluation** is the automated detection of issues by one or more engines on a collection of web pages. At the end of an evaluation:
* previously detected issues which are no longer detected are marked as 'fixed' and marked as Closed Issue 
* all other issues still detected are visible as Open Issues for review
* all existing annotations will keep their annotations

An evaluation never removes issues. It only adds new issues or mark existing ones as open or closed.

