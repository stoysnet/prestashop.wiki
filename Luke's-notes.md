- How are new sites created currently?
	Fresh install, manually

- How are modules deployed currently?
	Manually

- Should it be an installer that comes bundled with modules?
	That was the idea or something like newsite that has the default
	stuff already in place.

- Are you planning on selling the modules to people who are not on your
- platform?
	Some modules yes. But the STN model will still be hosting the site
	as well as support.

- For right now automating installation of a new site complete with a 
- standard template and a custom modules is the big draw though,
- correct?
	Yes and being able push updates to them. Much like 1.0
	After that is figured out then we look at the modules necessary for
	our members and then add them in and push.

- What is the largest source of revenue?
	As of right now new sign ups and memberships are the largest source of revenue.

==================
Best long run plan
==================
- Base Vanilla PrestaShop, deployed as is, version of deployment tightly
	controlled
- STN core modifications applied via PrestaShop's customization avenues
- STN template as an installable, does not track a versioned template
	(for flexibility)
- All modules are installable by default, but have a setting that will
	keep them up to date automatically
- Automate these steps via a command-and-control software
	(like the 'stn' and 'push' software on the current plesk server)
------ Pros ------
- Highly controllable
- Easily maintained
- Highly customizable
- Base software will track the public code as closely as possible
------ Cons ------
- Control apparatus may be opaque until time for refinement is available
- Time until things are functioning smoothly may be longer than a short
	run plan

===================
Best short run plan
===================
- STN core modifications are applied to a forked version of PrestaShop
- STN template as an installable, does not track a versioned template
	(for flexibility)
- Modules are applied to the source in the same way that core 
	modifications are
- Command and control software basically just has two functions
	clone, and update
------ Pros ------
- Not as time consuming
------ Cons ------
- Not as flexible
- Costly to maintain fork
- Core modifications that are out of step with the public core will 
	prevent code sharing
- Modules will not be salable outside of your platform
