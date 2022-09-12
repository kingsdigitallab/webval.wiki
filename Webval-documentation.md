# General concepts

* A **rule** is the equivalent of a general success criterion, it has a code made of three numbers (the principle, the guideline and the criterion)
* An **issue** is a rule broken by a web page in specific locations

Issues are first detected (manually or automatically by an engine), then assessed and assigned to a role, then resolved.

The **resolution** of an issue indicate how it has been handled:
* TODO: the issue has been reported, it needs to be assigned, assessed or addressed
* in progress: the issue is been addressed by someone
* addressed: someone things the issue has been fixed
* won't: the issue cannot feasibly be fixed (at this stage or ever)
* fixed: the issue is no longer present as confirmed by a detection engine

Note that manual issues can never be 'fixed', they are, at best, 'addressed'.

An issue is either:
* **Open** = todo, in progress or addressed (if automated)
* **Closed** = addressed (if manual), won't or fixed
