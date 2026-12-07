## Temporal Networks with Eleanor

Temporal Network Analysis with R by Alex Brey

- R is a form of Wikipedia
- programming language for statistial computing and data visualization. It is free and opensource
Start the Tutorial
- Use Colab

- sna and tsna are "Social Network Analysis"  and :Temporal Social Network analysis" For modeling and analyzing temporal social networks
- ndtv Network Dynapmpic temporal visualixations- denders temporal data into a visual

made it unimodal. Remember that historic data can be messy: a lot of dates are averaged

Static Data
- one csv file for the nodes and one for the edges or connections
- Tail and head refer to each end of the edge 
- Edge data says where to draw the line
Dynamic (temporal data):
Data now includes onset terminus and duration
Edges have ID numbers

Runtime on colab- change to R

Static Networking
- False means it does not 
- On the actual thing there is no package 
- Upload things to colab

Displayingtime animation
- choose file it gave us under the temp file. Because it is html means you need to download it and then you can open it up in your default browser

Gemini gave Eleanor a new container to make that helped with correcting the code.

Edge effects- has to do with modelling, those that are on the periffiary some is included and excluded because of your choice to chunk. 

## Knowledge Graphs
[The Behaviour Space of Stories](https://slides.com/shawngraham/dhbenelux)

Closed world assumption: If a fact is not known it is assumed to be false. 
Eg. If you look at a rail schedule and you see there is one at 10 am and 10:30 that means that there is no train at 10:15. OC Transpo operates at open world assumption- you cannot guarentee that it will show up at 10:15 or any other time, because fuck you Something not being known could be true or false. Will the bus be at 10:30 even if it is not on the schedule

Until the internet and the web the thought of looking at things as a graph with properties was unheard of. 
You would have to define links between the tables.


you add new information by adding new links to destinations- this is called a knowldege graph. This is used by Google to connect the links between a person and also their posts. New links and identifiers. we make a new link and the comment lives as its own thing somewhere else. 

Cypher- is a way of saying show me every path that connects Eleanor to the concept of arts and crafts. So it uses network analysis but not to find betweenness but rather to traverse this network. Every time you make a query of a knowledge graph you move across it and the story of it is the story of you moving across the data.

We can also make \


[[Linked Open Data]] a knowledge graph where the knowledge is grounded in identifiers that make a certain id


LINCS- [Home | LINCS](https://portal.lincsproject.ca/) Building a knowledge graph so that we can point to some sort of authority as linked between people, places, museums, etc. all cultural objects

why don't we use as much linked open data? Because it is so fucking hard to do and read.

[The Hunt for Dark Breakfast – Ryan Moulton's Articles](https://moultano.wordpress.com/2026/02/22/the-hunt-for-dark-breakfast/)


No one knowledge graph gives you complete representation of the knowledge.

## Git Hub Pages

This tutorial is okay. I am honestly just so done.

Elizabeth and I met one of the writers for Max and Ruby and Timothy Goes to School. He wrote the episode Yoko when she brings sushi to school. His name is Patrick  "Paddy" Granleese. We met at the Glebe Happy Goat.

Elizabeth and I need to make a Github organization in order to both actually work on our website. This is bull shit but okay. It almost made us PAY.

Whelp we both cannot work on it at the same time and things kept breaking (build was not working) so now we are going to PIVOT and just focus on laying things out and interpretation.

Turns out the issue is that we do not have a Gemfile which can host the jekyll plugin and has the just-the-docs theme.

## Some Thoughts
Honestly I am just so tired. I don't feel good about myself and I am not sleeping well. 


Static Website Generation

- There are security reasons for why we have static websites. Dynamic websites open the door for bad actors

## December 3
## GitHub
- Jekyll is a lothesome beast because it has a lot of hidden gotchas

You need to install Ruby, a package manager to get Ruby gems, then you use that to install Jekyll which installs Liquid

Basically you have a lot of moving pieces

A reason to develop with Jekyll is if you want to get it super cutomised

GitHub
- Container for your files with a sharing apparatus 
- github.io is when your files are in Jekyll websites
- There is a full fat Jekyll that can be downloaded to your computer, there is skim milk version of Jekyll on GitHub

Actions

Deploy from a branch it takes the one file through vs Actions does many files- THIS WAS PART OF OUR ISSUE I made the change and suddenly many of the edits Elizabeth and I had made changed

Use case and content and need habits do mean that Jekyll might not be the best site generator. Maybe use other ones like [Bad Archaeology](https://shawngraham.github.io/bad-archaeology/)

If you put a colon in the title you need to put the title in quotation marks

The underscore is important as it tells Jekyll that the file is important but not the end of the world

for blog posts you need to use the three dashes 

Config tells Jekyll how to apply the template and attaches the metadata to the entire website. It is the metadata- plugins, google tracking code, layout, etc.


### How to Add Images
Step one is add a file to your repository
Go to Index
! "["mount_everest_image"]" (image name) then hit commit



## Collection Builder with Alex

Jennifer Isasi has a chapter in "Reframing Failure in Digital Scholarship"

Collection Builder with a github template

Knowledge of Markdown  - Getting started with Markdown by Sarah Simplkin

Make sure files contain no spaces only hyphens and lower case letters

Some fields have to change column title to what is recognised by CollectionBuilder eg. objectid is recognised 


## Sources to Check Out
[resistance in the materials – Bethany Nowviskie](https://nowviskie.org/2013/resistance-in-the-materials/)
[Very basic strategies for interpreting results from the Topic Modeling Tool – Miriam Posner](https://miriamposner.com/blog/very-basic-strategies-for-interpreting-results-from-the-topic-modeling-tool/)
[Roleplaying Games in the Digital Age : Essays on Transmedia Storytelling, Tabletop RPGs and Fandom - EBSCO](https://research-ebsco-com.carletonu.idm.oclc.org/c/dniooi/ebook-viewer/pdf/fdy7w3jqsj/page/pp_59)
[Scaffolding and Play Approaches to Digital Humanities Pedagogy: Assessment and Iteration in Topically-Driven Courses - ProQuest](https://www.proquest.com/openview/99c95e5723838a2193cff12df99b8ad2/1?pq-origsite=gscholar&cbl=5124193)
[Dungeons and Dragons as Game-Based Learning - ProQuest](https://www.proquest.com/docview/3353147843?pq-origsite=primo)
[Effective learning through meaning construction in digital role playing games | IEEE Conference Publication | IEEE Xplore](https://ieeexplore-ieee-org.proxy.library.carleton.ca/document/7066566)



