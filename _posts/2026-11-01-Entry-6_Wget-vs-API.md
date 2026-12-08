Divorcing your content from the container 
How material gets exposed online
1. First we have static websites
2. Http did you get it? Yes Can I have it? yes? 
3. You are not getting the whole document though, your computer is rebuilding based on the small pieces it has recieved.
What happened
- the entire internet using php of a certain vintage had to shut down. Because and AI pounded the php until it found the weakness
- This is why Carleton's stuff was down yesterday.
- To get a security certificate you need to buy one from a trusted source. there is a number attached to it that makes it so the number cannot be hacked. But they faffed around with AI and then put in the number 4 as a place value and then the AI started to spoof it and fucked shit up

A web browser is just the habit we have gotten into
Wget lets you see the underlying page in the history and such

When you go to the website you have 
The browser tool allows you to go look at the html. It lives in the browser cache in the browser.

## Nathan- the polite way- please order at the kiosk- API

Introduction to Populating a Website with API Data
Go Sugimoto


API = Application Programming Interface
- 0 access and dstribute open data
- development of things being human to machine and then become more dynampic and change based on users so we need more machine to machine which means we need a webservice
API offers standardized raw data a dn access methods allowing you to manipualte and sutomize data on your end. 

Websites offer both API and web pages

Tutorial aims to make and populate a website with data obtained from another website via api

What we learn:
Basic HTML- Hypertext Markup Language
PHP

European API
- where we get big source of cultural heritage information in europe
- Register for Europeana Api (personal API key, not project API)
- or Install XAMPP a free Php development platform which includes an apache webserver and php and allows us to create a website and simulate a website
- This is one way you will not be a server on the internet

wskey=APIkey&query=London
[api.europeana.eu/api/v2/search.json?wskey=rodgeddropp&query=Glasgow](https://api.europeana.eu/api/v2/search.json?wskey=rodgeddropp&query=Glasgow)

Online JSON (JavaScript Open Notation)

Notepad for windows to make a PHP file 
make plain text
 
 PHP must start with<?php and end with ?>

PHP variable are represented by the $tag
$it = 'longword'

forEach creates a loop

Main Takeaways:
- API is curcial of developers to obtain and display open source data by automating the process through machine to machine communication
- can be beneficial for scholars who want to  create web pages that dive deepr than heritage sites
- can introduce interactive websites to students
Need to have the XMPP software to pretend to be  server.
BUT you can also use python or whatever

You need to define the API url uses the key that says I just want the images nad stores all the things. 


## What if they don't have an API

In the colab- we build paramiters
pandas is for handling csv files pd
all of the tags there is a package called BeautifulSoup to help us parse the data

We pretend to be a webbrower - User-Agent : ....

We are loading it into a bucket to strip away and just get the code. 
'a' tag is a link in HTML

search through all of the data and look for 'a' tag and 

For this Shawn had to reverse engineer how the website worked 

API is data shown of all things that make it look pretty for the web. 

Canadiana is like the library webpage- you have to go one at a time. 
The colab notebook simulates you downloading and rightclicking all of the boxes and highlighting all the text and doing all the things. THIS IS NOT IDEAL. If you are putting data online you should have an API. 

## Wget with Lydia

Software package which manages downloads
automatically downloads through commandline
crawls the web to download things
makes local copies of websites

When it works well you say wget: get me this computer: here you go

But comandline interface doesn't know what wget is

Windows you have to have it in wget.exe or you have to go into the recovery path. If you bugger up your path it gets baddddddd

Open the command line as an administrator to be able to do wget.  then we have to look for wget.exe  every time. Put it in the folder that you are working from

wget.exe [options] [url]

css = formatting stuff

options
-r recursive donwload all linked pages to a depth of finve links
-np No parent do not move up the directory only download links inside/below the specified directory
-1 2, etc itsa an L Lelvel only go 2 levels deep
-w 2, etc, wait 2 seconds
--limit-rate=20k Limit download speed (this is extremely slow)

You have downloaded the wget into the folder you want to work in.

.\wget.exe  
This says "for the love of God Windows run the damn program"

In colab 
!wget - bust out of python and use this instead

You can download the entire internet
- If you tell it to recursively follow all links eg. it says all links in Canada at Wikipedia 
- Using flags like noparent will keep it a bit more in check

Don't Get Impatient, DO NOT MAD CLICK

Comannd to kill it: control c to get mouse control back then you need to. How to kill a process from the command line
