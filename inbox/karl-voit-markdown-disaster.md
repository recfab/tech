---
created: 2025-09-12T15:07:49-07:00
day: "[[2025-09-12]]"
title: '"Markdown Is a Disaster: Why and What to Do Instead" by Karl Voit (2025)'
url: https://karl-voit.at/2025/08/17/Markdown-disaster/
tags:
  - SourceNotes
---
- I've read Karl Voit's post on why he recommends [[2025-09-12-orgdown|Orgdown]] but I don't think I've read his post on why markdown sucks
- _§ Why you should bother_ starts strong: "By using Markdown syntax to write down information, you decide on the form of this information for future (re)use."
	- Yeah. That's part of why I want to learn org-mode and why I kinda would like to use it for one of my side projects. 
	- The only real options for remixing are small notes with lots of frontmatter
- Lays out the requirements for a decent LML
	- easy to be read by humans
		- he argues this is the most important one
	- easy to learn by humans
		- because new people start using LML workflows everyday
		- and because people pop in once a year to update their tax notes or whatever and shouldn't have to relearn basic things again
	- easy to type by human 
		- even without tool support
		- friction in a workflow builds up, even if you aren't aware of it
	- easy to process by tools
- of these, the last is the main issue I have with Markdown
	- The other things don't bother me so much, although maybe that just comes down to having used Markdown for a couple decades at this point. which is a point that Karl makes explicitly.
- use case for tool support: turning your notes into a blog post
	- "The general rule should be that a text must not be manually re-written when reused in different contexts."
	- reminds me very much of the promise of Zettlekasten: writing publishable text by linking together various atomic notes
- The baseline Markdown syntax as originally defined by Daring Fireball is sufficient for emails, comments and simple text documents; but insufficient for more complex documents. That's why "flavors" exist: to fill in gaps with the syntax.
- inconsistencies in markdown that make markdown difficult to learn
	- urls with descriptions
		- I don't actually find the "which order" problem that much of an issue, but that's likely because I mostly write markdown in obsidian which has a hotkey for it
		- oddly not mentioned, is ref links which muddy the syntax further.
	- multiple syntaxes for heading
	- emphasis: asterisk or underscore both the same, but how many changes it 
	- multiple table syntaxes with different capabilities and tables aren't part of the original definition
- Mentions Obsidian and vendor lock-in due to syntax extensions via Obsidian itself or a community plugin
	- I do use some syntax extensions in my vault, but keep it light to avoid _too much_ vendor lockin. 
	- calls out that articles like https://amerpie.lol/2024/06/12/useful-obsidian-plugins.html wouldn't be necessary if the syntax were better out of the box
- cannot fix Markdown and links to the 14 competing standards xkcd
- links out to a few articles comparing different LMLs, then champions orgdown
- "My own static site generator (there are many of them to choose from!) generates the HTML pages you see here in one go. **I don't need to differentiate between notes, tasks, projects or blog entries.** [It's a totally different way of working with a computer](https://karl-voit.at/2017/02/10/evolution-of-systems)."
	- I've long felt that this was an arbitrary distinction, at least with "posts" on my website.
- A lot of the end of this article is a paraphrase/rehash of his orgdown article.