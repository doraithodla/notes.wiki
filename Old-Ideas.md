## Company Intelligence
There are many reasons to gather open source intelligence (OSINT) about a company. If you are building a product or service, you need to find other companies in the space and learn more about them. This will help you figure out whether you are complementing or competing with companies in this space. In emerging markets, gathering, aggregating intelligence may be one of the most powerful tools for market intelligence. If you are selling products in a specific industry segment, it helps to know about the segment as a whole. This will give you a sense of how big the problem is and provide some idea about the potential size of the total available market (TAM). 

Tools for gathering information about companies
You can use several freely available tools for gathering information about the company. Let us start with a few. 


Goal
Potential Tools
Notes
To find a list of companies in a given industry segment
Search, directories, associations, publications (ezines, magazines, blogs and others), market maps (if available), analysts reports and others. 
You start with a broader search and keep narrowing down till you get a list of websites/urls. Then you switch to tools like InfoMinder to track specific web pages. 
To gather information from the company website
Web Scrapers, Web page analyzers, Web page change detection services.
There are open source scrapers. An example of an analyzer is a website grader. Infominder is the web page detection service.
To gather information about the company from outside
Search for mentions of the company from a variety of sources including web, twitter, facebook, linkedin
Company specific searches, Google alerts, Job alerts, Social media searches. 
The image the company is trying to create
A company markets itself through advertisements, content marketing (blogs), micro-content (tweets and posts in social media), talks at events (meetups, conferences) and advertisements
RSS feeds, keyword searches, tweet tracking, LinkedIn profiles and posts. 




List of sources

Here is a partial list of sources. The sources provide both information about the company and with some careful analysis meta information from which you can draw inferences. 

Company website (home page, press releases, partner pages, location pages, jobs/career pages, testimonials, references, stories (via blogs)
Google Alerts and other similar services (mentions of company)
Twitter searches and alerts (tweets from and about the company and its products)
Hubspot website grader and other website analyzers including builtwith
Following company tweets and analyzing the followers
Company influence through Social mention, kred and other sources
Company participation in the professional associations in their space
Talks given by company in their industry events
Podcasts and other interviews in which the company founders participate
Social media - Twitter, LinkedIn, Facebook, Instagram and others
Topics and terms the company uses in all their communications
Analysis of About Page and Product/Service pages
Coverage of company in their industry specific publications
Company ads
Tracking a list of competitors for the company

Summary
There are many ways to track a company's information, analyze it and build a knowledge base. Historical analysis will provide information about the evolution of the company. Everyday you can add to the knowledge base through a set of alerts. 

Big companies listed publicly are tracked by analysts. These tools can be used by analysts as well. But it will be useful for any business if you want to understand your prospects, potential partners, current competitors and influencers in your space. 

The goal of InfoAssistants is to automate some of the boring parts of information gathering and perform some simple analysis. One of the tools we recommend you use is a Research Assistant (a chatbot where you can interactively ask for information about the company, draw your inferences and store your knowledge for others to benefit from). A research assistant can be a good tool for marketing, sales, customer service and the management of the company especially when augmented with internal (already gathered information). 

Gathering Company Intelligence is a process. Tools can help but humans must be in the loop to derive true benefits. 



## Job Tracker
The first step in doing research on a topic is to gather information. We can do this manually through a series of searches. We can also automate a lot of it. Topic tracker helps you find information from the web using simple tools for collecting information daily. We call these tools InfoAssistants. 

InfoAssistants help you gather information using some of the most popular tools like Google Search, Twitter, RSS feeds and others. This information is gathered, cleaned (duplicates removed) and stored in a knowledge base. A set of analyzers will comb through this information and discover entities, relationships and provide a means of searching through them. You can also extract topics and related terms and use them to recursively improve search. 

Here is how it works. Let us say that I am interested in finding out who is hiring Machine Learning developers. This is how I go about tracking the topic. 

Start with a search for Machine Learning Jobs (we will refine this search later)
Add this search results page to InfoMinder
InfoMinder will repeat this search every day and gather new entries in the top 100 search results
Store the search results along with the snippets.
Extract entities - in this case we are interested only in the companies and job titles
Store the companies and job titles.
Periodically, analyze the results (create a unique list of companies, a frequency of job titles, locations and any other information you can find about the company and jobs). You are now slowly building a job knowledge base of your own.

You can use the job KB in several ways, depending on your needs. If you are a recruiter, you have a list of companies and jobs in a specific area as cold leads. You can prospect them.

If you are a developer or a consultant, you can use this job KB to find prospects. But you can also find out whether jobs trends and demand trends. 

If you are a researcher, you can start finding information about the adoption of Machine Learning, the rate of adoption, the gap between demand and supply. 

If you are a vocational training company, you can research the skills gap and create skill development programs. 

Others who can use this information are Universities, authors (for books), bloggers and publishers who serve this marketplace for Machine Learning Talent. 

Project Log

01/01/2021, 05:46:26 project: job tracker
"machine learning jobs" - Google Search https://bit.ly/382ZWts 
problem adding search results page to Infominder
using search assistant to get the top 100 results for ML
Analyzing the titles of the results
Observations
1. There were only 63 entries in a Google search (normally it yields millions)
2. "jobs" is interpreted by Google in two different ways. One is what I intended, jobs that people can perform. The other is somewhat unrelated - jobs or steps in the process of executing machine learning processes
Found that the results contain other terms (in the titles) like "AI Jobs" 
Searched for "AI Jobs" and saved the results for analysis. 
Started searching for ML jobs in Dice. 
Adding the Dice search result page to InfoMinder created the same problem "access forbidden"


To do:
Classify results into two clusters and extract company jobs
Extract organizations (entities) from the titles - this will be mostly recruiters.
Extract organizations from the list (which may be the actually companies hiring

----

30th July
Analyze news 
Get one para from each news article (get articles from RSS feeds of major news papers)
Calculate the stats
Topics (keywords)
length of para (sentences, words, characters)
readability score
correlation with the title (does the first para expands on the title or talks about something entirely different)?
Why?
topic analysis of news paper
Candidate for micro-app challenge
A component of MyNewsPaper


29th July

Custom Tweet Client 
with automated filtering based on topic relevance, sentiment markers and auto tagged topics. 
A custom Tweet client (like tweet deck) that has an outline view (similar to EverNote)
Lists on the left - Tweets on the right
Tweets are ranked by relevance (green highly relevant to the list, yellow somewhat, red not). For example if I follow PaulGraham for information about startups and he tweets about his 11yo, that tweet will be marked with low relevance. 
Relevance is defined by a set of topics/keywords for each list (defined by the user) 


In50Words

How much can you convey in 50 words? How long does it take to read 50 words? Why should it be 50? Why not 100 or 200? 

Find a bunch of reading material (say news items)
Find the length of the first paragraph
An English reading tool - only 50 words
A comprehension too - tell me what you remember about the 50 words you read
The new kwyk




28th July 2020

MyNews Maker (MIcroApp Challenge Candidate)

A product that creates your own news source from RSS feeds
Some examples: alltop.com, news.google.com
Why? Because I am not particularly happy with Google News or Alltop’s flexibility in both the front end and back-end.
I would like a snippet view of the news
I would like to choose my own list of  newspapers to get the news from
I would like to choose my own topics about which I want to get news
I would like to tweet select news items

How does it work?
Setup.
User selects a set of news sources
The app checks and finds the RSS feeds for the news and presents the user a list
User chooses one or more feeds
The app creates a simple news stream and presents it to the user
The news stream consists of the news title, the source, the date/time and a snippet (typically the first paragraph)
User can make some changes to the layout - a list view, a grid view or a split view
User can save the setup
User can specify the frequency (daily, twice a day, weekly)

Regular operation
User gets an alert (email everyday with a list of new items of news)
User can click on a link to see his news page
User can click a particular item to go directly to the news source and view the news
In the new page, user will find the title of the news and a snippet extracted from the real news item and a link to the source
User can click on the source link and read the full news
User can book mark news items for later reading
User can forward the news item to a friend
User can add tweet or post the news to various social media
User can share the news on Google document
User can extract keywords (auto-tags)



Moving this from the spreadsheet since it is easier to copy paste ideas from my Evernote.

Date: 17th July 2014


Interview test creator

We build a set of tests for interview for various positions. We allow customers to customize the tests and use this as a filter before sending CVs to customers. 
We can either do this by licensing existing online interview tools or creating our own. 


Database Analyzer
A tool that looks at a relational database and points out redundancies and design issues. 
 


Using natural language debating skills (like Watson) for augmenting the interview process. 

Inspired by 
 

doraithodla.com/ibm-watson-augmenting-human-knowledge/


Idea: This is what we know about you

1. Given a name or email and find all professional information about the developer.
2. Ask them to fill up rest of the information.


Ideas: Testing Software Knowledge
An interactive application to test the conceptual knowledge of a developer based on their experience. 

Let the developer choose areas of strength 1-5 areas. Do both the conceptual and programming abilities in each one of these areas. 


Conceptual Knowledge:
Testing programming concepts
Testing database concepts
Testing operating system concepts
Adaptive testing (adjust questions based on the skill level)

Programming Knowledge:
Levels of difficulty
Give pieces of code and ask them to fix bugs
Ask them to replace the functionality of a few functions with their own
Ask them to improve certain piece of code (algorithmic knowledge)
Ask them to formulate some database queries



Feb 6
Centipedes and sea snakes for robotic design.



When GPUs become the new CPUs what are the hundreds of job opportunities. Worth researching a bit.

Is this it? Still a lot to think about.



Feb 5
Twitter Explorer

A tool to explore tweets. Allows you to look at a tweet stream, do searches, parse tweets, sum them up etc.


Idea: Job Skills 

-  A set of tools and process to improve your skills at the job (a product/service offering)
1. Career Guidance Service
2. Course and Product Guidance
3. Project Internships
4. Paid internships
5. Jobs

Individual - Targeted to students and job seekers at an early stage. Also can be used to help people who want to go from one field to another.
Academic - Targeted to academic institutions. Packages as pers students (10, 20, 50)
Business - Targeted towards businesses who do not have their internal training department.


Idea - Job Knowledge
Inspired by: Reading an article about Google Knowledge Graphs
It occurred to me that building a KG around a particular area may be the best way to understand it at a deeper level. So I went and registered a domain name knowledgegraph.in


Feb 1


Data Explorer - a spreadsheet-like interface for manipulating data.

 Supports:
- filters
- sorting
- term clouds
- Trend clouds
- Topic Clouds

Project Ideas




Talent Builders 

A place to build specific talents (in this case software development) in students. 





Tools or Mini-projects - Feb 1, 2014
1. Simple Website Builder - needed for both iMorph and students
2. Tweet Analyzer
3. Webtracker  - InfoMinder Lite
4. Topic Pages
5. One learning game
6. Data Browser
7. Intelliweb - a semantic web site built on top of 1.
-- A WebApp DSL - Creates apps using Django
A DSL is  a high level language that automatically creates webapps using high level constructs and is closer to a business language than a programming language. It is declarative (mostly)



TweetCloud App

startpage is WebTC
WebTC has header
WebTC has formInput
webTC has formDisplay
webTC has footer
header is imageTC
formInput has tweet-id
formInput has settings
formDisplay has CloudDisplay
formDisplay has List
List is TweetList
CloudDisplay has Tweetcloud
List has related Tweets
footer has menu
menu items are About, Contact
footer has copyright
copyright is "imorph 2013"

tweet id is default login id
on tweet id change refresh CloudDisplay

On CloudDisplay Change update TweetList

- What are some warm niches for vertical products?
1. Industry Tracker
2. Topic Tracker
3. Product Management Tools
4. Startup Research Tools
5. Productivity Applications for Mobile Users
6. Company Tracker
7. Content Analysis
- Competitive Intelligence
- Legal Research
- Special Librarians
- web designers



#idea #bookmarktools #studentprojects

1. Save history in json format (take hourly snapshots and remove duplicates)
2. Do analysis on bookmarks - extract links, ignore links to frequently used products, produce a timeline
3. Selective synch and transfer bookmarks
4. bookmark db
#idea http://dorai.me/2010/12/26/what-are-some-of-the-significant-emerging-technologies-to-pay-attention-to/

- #idea how about combining bigrams with google suggest words and matching them with the document words to extract high information words? See #highinfowords
- tagcloud for site #idea (extending the current page based tag cloud to the next level)



Scracth like environment for Data Analysis
A visual programming environment inspired by Scratch (may actually take code from Snap) and create a VL for data analysis.


 	1. Identify the component types - control, data, display come to mind
 	2. Control - nested if-then-else, for, while, do loops
 	3. data - nested filters, transformers, mergers
 	4. display - formatters, visual display elements
 	5. pipelines - parallel execution engines
 	6. libraries (numpy, scipy, scikit)
 	7. data sources - RSS feeds, twitter streams, databases, files, processes

Some questions to think about?

 	1. Development platform- Desktop? Web?
 	2. python? For both client/server? Flask?
 	3. Javascript?
 	4. Client side JS and server side Python?
 	5. Java (since most of scratch is written in Java



Careers in Tech as a TWitter App

 	1. It provides a way for people to post their resume (LinkedIn Profile)
 	2. Get career advice
 	3. Search for jobs
 	4. Search trends
 	5. Apply for jobs



TweetNote
What?
A tweet note is a product that allows you to collect a set of tweets into an ever note (periodically) and edit them for a blog post or for a report. The InfoBot will automatically post to Evernote through an API or email.

Why?
I would rather work with Evernote as a client for Tweets than any of the existing twitter client since I can do so much more with tweets.

Features:
User subscribes to a time line or list or a search
Infobot pulls those tweets at regular intervals and adds them to a specific note (one page for each day)

User can look at them and edit them and do some analysis.



Watch Signals - Find early entrants in a given space

What?
How do you find the early entrants in a given space say IOT or Social Media? Some times the space is not even named when they enter.

Why?
To detect early signals

How?
We can probably start with twitter and look at trends in specific places.  For example we can just track twitter lists and new lists being formed

We can track new hashtags
We can look at hubs of startup activities

There may be others. Need to think about it.



Ecosystem Tracker

How do you track an ecosystem (especially the early emerging ones)?


 	* Who are the early entrants (how do you find them)?
 	* What happens to them - are they burning through venture capital, announcing the same customers over and over, going out of business, merging with other small players, or getting acquired?
 	* What is the level of funding activity - angels, VCs and crowdfunding
 	* What is the level of M&A activity especially from industry leaders
 	* What is birth/death of community portals, ezines, magazines and other publications
 	* What is the workshop/conference activity
 	* What is the book publishing activity
 	* What are the skills required
 	* What kinds of jobs are being created
 	* Are there professional organizations being formed
 	* What are the topics
 	* What is the buzz in social media
 	* What is the activity in marketing channels
 	* Are there discussion groups, facebook groups, LinkedIn groups, twitter hashtags, tweet chats?
 	* who are the bloggers blogging about the topic
 	* Who are the columnists writing about the topic
 	*




Synergy
Whenever someone follows you on Twitter send them a tag cloud (yours + theirs) and show matching items/interests.

See whether they would like to use it



We looked at your past 100 tweets and mine and we seem to share the following:

- Similar topic interest in these areas
- We follow these people in common
- We seemed to be followed by the same people

-- Social Dashboard is a product that brings together your social activities but also helps you slice/dice through them.

-- Tweet Mining
Can we do what we do with LinkedIn using Twitter? For example, find jobs? Or find employee skills? or interests?

I think there is an app idea in this. Here are a few things to think about.

Find a person and get their tweets (timeline)
Get the retweet pattern (whom does he follow and what does he retweet)
Find some reading habits (which twitter links do people click on)
Find who follows him/her (their sphere of influence)
Extract facts (purchases, likes, dislikes)

Some questions:
- Can we get click data from Twitter?
- Can e find both explicit and implied retweets and patterns
- Can we discern interests?

TRigered by - http://t.co/GQHmiFYqiV



Keeping a Programmer's Journal



In the mid 90s I read an article about keeping a programmer’s journal. I don’t know where the article went, but recall sharing it with a couple of my friends. I knew it had something to do with the original wiki. I finally found it. It was an entry in one of my 2001 posts in a yahoo group. I don’t think it is the original, but this one is good enough to share.

I am trying to get a young project team to keep a learning log and project log. But I need to tell them how and why. This page does a good job. But I don’t want to lose it again. So I put it everywhere I can think of (lots of redundancy). Here is a copy.

* Start slowly; some log is better than no log. (AnyXisBetterThanNone)
* Don’t postpone writing something down. Somebody else will come along, and you’ll forget your bright idea.
* Put a date on every entry.
* Number the pages so that you can easily reference them.
* Use a consistent format so that you can easily go back and find something.
* Use a horizontal separator line and a project name to separate individual subjects (e.g., music, theorem proving, or language research).
* Use secondary headings that include the date and the subject (for example: “980425, Ideas on extending Java with laziness”).
* Different kinds of entries, each with a special symbol in the margin: remarks, questions, definitions, to do items, MetaRemarks.
* After every entry, leave at least a single empty line. This can be used for last-minute additions, the answer to a question, or a forward reference to more thoughts on the same subject.
* Make it readable for yourself and others.
* Log meetings with dates, attendees, topics and results.
* Keep a separate ToDoList, or put it in a special place. Do not scatter ToDoItems? throughout your notebook.
* LetYourLogsBecomeYourPlans

What are the current tools to keep a journal?

1. Google Notebook
2. Twitter - a couple of sentences on the thoughts as they occur with a special marker
3. A wiki (which is what we are using now, with private spaces for each member of the project team)
4. Your blog (if you want to write a lot more)

1 and 4 may work even for private info that you may not want to share publicly. What kind of items can you log? At the risk of repeating some from the list above, here is mine:

1. Questions
2. Resources
3. How-tos
4. Problems and How I solved them
5. Idioms I learned (or used)
6. Things to Research (like Questions)
7. Why did I/we make a certain decision? What were the options?
8. what did we learn - LearnLog
9. List of things to do - TodoList
10. Open Issues - Things to think about (no immediate action known)
11. Ideas - IdeaLog

If there is one thing to remember, it is “Start slowly; some log is better than no log”.

More resources:

LogBook

Self Improvement Patterns - Slightly related but fun to read

-- Inspired by Programmer's Journal, we can try something like Recruiter's Journal.



Website Builder

User behavior


 	1. Chooses an existing layout
 	2. Can create one using drag drop
 	3. Pre-defined containers- header, footer, menu, main page, sidebar
 	4. Drags and drops containers on a blank canvas
 	5. Adds components to containers - text, image, video, link, actions (buttons), sliders, feeds (RSS, search, twitter)
 	6. Launches website to one of the existing platforms

Need to think about live editing (versioning), hosting in Google Drive or other hosting facilities

Implementation

A JSON representation of website
Contents in a zip file
Technology - a python framework or GAE

Resources:



Competitive research tools

Help you automate portions of your competitive research

Get information about:

 	* products and product categories
 	* Market segments
 	* Industry segments
 	* Direct and indirect competitors
 	* Influencers


by
analyzing news
company websites (that may not show up in news)
trade publications (that cover industries, market segments)
social media (Twitter, LinkedIn, Facebook, Blogs)

and
aggregating into one useful, customizable format
- weekly alerts
- newsletter (customized for you)
- sharing it on a portal

Goal #1000 customers @$1000/year




Twitter Product Ideas

A better Twitter client

This has been a wish for a long time. Here are some thoughts.


 	1. When I hover over a twitter account, it shows me a tag cloud of recent tweets.
 	2. lets me subscribe and add to a list easily (or auto add to multiple lists)

Tag Cloud of Recent tweets requires:
1. A way to retrieve the past 100 tweets
2. Eliminate noise words (or filter interest words)
3. Follow Analysis
4. Follower Analysis
5. Social Score
6 Topic Relevance (interested in the same topics as I am?)
7. Klout Score
A Twitter account categorizer

A tool that can read a Twitter account description and some sample tweets to automatically classify Twitter accounts.

Related products

TwitterStore (account, tweets)
Tweet Analyzer (effective words)
Tweet Tagger (tag twitter accounts)
TweetRDF - Create a queryable RDF store for twitter accounts

http://www.evernote.com/shard/s1/sh/8ba81e40-5b49-495e-a23f-9427eed89d07/6f58ff1db2ae1eed433c2409b3653ca5




Checkpage
- this is a tiny infominder for a single page

Ran pretty good for a while but seems to get stuck periodically. Need to go back and take a look at what happened and whether it can be fixed.

This may be a good lead generator for InfoMinder. However, I don't it is a good idea any more with all these twitter restrictions.

I think the modern version can be very simple

1. A user enters a url to track the page
2. Setups a filter (like google alerts) optionally
3. If the page changes, he gets an email alert or a tweet
4. clicks on the link and sees changes in the page.

One advantage is that we can track changes to common pages (like ycnews) and cache it.

- More Tag Clouds
People cloud
Sentiment cloud
Talk ti twitter dev group


Twitter Client as a Facebook App

What if we create a twitter client as an application of Facebook.  This would make sense if we can also do the following:

1. Suggest follows of all Facebook friends who are also on twitter
2. Allow retweets (convert like/comments) in Facebook stream on Twitter
3. Ability to store your timeline on Facebook and make it searchable
4. Build additional apps that retrieve URLs and other useful fragments from the tweets
5. Have discussions on FB generated from tweets
6. Make FB groups as twitter ids
7. Make the tabs in twitter clients as FB tabs

And more....


TopicNews Paper.

Saw Freolle, a social newspaper for a city. The only problem with it is that it does not provide me with any additional filters. http://yourstory.in/2011/11/frrole-a-social-newspaper-built-on-twitter-less-noise-more-useful-tweets-city-by-city/

This gives me a slightly different idea which is synergistic with my products - TopicNews Paper.

Should it be just a wiki? How do you extract the first para from the link instead of merely reproducing a tweet?
-- In the case of FFI, the news paper can be internal (for recruiters and BDs) and external on Job/Career Opportunities



A FB Group Scanner 

that takes information from FB groups and populates a wiki or a database. For example, I can take Chennai Biz group contents, parse it and list all the companies in a database or create a wiki page.


 A Thought tracker

 show (two people will be having a normal conversation and the inner thoughts will be as popups)



Code Explainer

 - as you step through the line of code, some explainer text is displayed on the side related to the code. This is done for chunks of code. Useful for teaching.
-- 

Stick figure story

 - Create a story with a few stick figures (no words). Probably a good use of Comics creator.
--  Stick figure animation - a small app for animating various human behaviours (standing, sitting, kneeling, walking, running, jumping, dancing). Programming exercises for students.


-- Command driven stick figure behaviour (all the human behaviour actions as commands). Useful for teaching kids words

-- 

Group behaviour Animations

 - interaction between a group of people (ideal for this would be various sports starting with Golf or Tennis or TT, boxing)


-- 

StoryScript - 

what if we can have an app read a story script and create an animation (with speech/sound)

-- 

SnapShots  
for physical processes as well as abstract things. A lion chasing a deer or a student's thought process for solving a quadratic equation

-- What happens when an expert writes a program? What are the snapshots? Are there higher level and lower level snapshots?

-- Can bots make teaching programming interesting? Can we have a bot do the tutorial - go from problem to solution in a series of steps?

--

Games for Intelligence

. look at the various g factors being tested and create games that let people develop those types of intelligence.

-- Ideas for chatbots

-- How to pitch with explanations on why for certain recommendations

-- How to find the skills for a job title (convert what Faizal is working on)

-- How to find the emerging tech opportunities (for startups)

-- How to create a resume (an interactive chatty client) For job seekers

-- 

TopicMinder -
Topic Minder Feed Suggest as a browser extension

-- 

A search proxy
What?
A search proxy is a proxy app that takes over your search and finds stuff for you. It looks like a new search engine or a meta search engine or an enterprise search but does the following in addition:
1. Tracks all searches
2. Analyzes searches (with a view to improve them and cache content)
3. Sends most frequently searched topics to a specialist ( a corporate librarian)

Why?
People do repeated searches. Some are good at it and some are not so good at it. This will help people who waste a lot of time in search.


Related
Special Search Engines
Audacious Ideas
Discovery Engine
Company Intelligence Toolkit



Mini Projects for students

1. Parse a sentence
2. Extract nouns (and noun forms)
3. Create a database table
4. Create a simple UI to edit terms
- add description
- add url (if it is relevant)
- add related terms

Use Text Blob
https://textblob.readthedocs.org/en/latest/

TextBlob is an alternative to NLTK and is a lightweight version. The idea is to parse sentences and extract nouns (of all forms)


-- 

Ideas for Mobile Apps


Typically ones that either show up on top lists or reviewed by some one 

My ideas

Product Idea: Improve English
Fable Builder
IdeaLog: Prototyper
Idealog: InfoScripter
AppGlue
Idea Mobile Apps - Mirror
Idea: Mobile App - Sketch it
Scribble
TraceIt

Links to Popular Apps
Popular Mobile Apps

Monetizing Mobile Apps

Monetizing Mobile Applications




An app that converts your phone into a mirror.

You can do that by switching the camera. Idea Mobile Apps - Mirror However, the angle is not very good and may not serve the purpose. For example,after eating food and washing my mouth, I want to check my teeth. Here the mirror needs to focus on my teeth instead of my entire face.

May want to check the eyes or under the eyes
May want to check up makeup run (lipstick)
May want to check that hair is combed properly

Looks like many of these ideas require a more flexible camera that operates by software commands.

Zoom
Pan
tilt

Todo:
Research Mobile cameras
Research Mobile camera vendors
Look at the microlens that I supported in crowd funding


Why?
Useful tool for many ladies who do not have access to a mirror when they are traveling.






Mini Project ideas

-- Grab the First Para - Extracting the first para of an article

Why?
To use in Topic Pages

What?
Given a link to an article, we would like to grab the first para and some metadata (author, date etc.)

What next?
Do it manually first and study and document various things we need to do.




Grab a Table
Why
I see tables frequently in web pages and would like to grab the information and store it. Typical examples include:

 	* http://www.techmeme.com/lb - tech meme leaderboard
 	* http://www.techmeme.com/lb - sponsored posts (who advertises there)
 	* Google Search Results - ( a little smarts of paging through the results would be great)

What
A user goes to a page, selects the region and chooses export. The export option will allows him to configure the table using drag and drop and save it.

An optional (premium) feature may allow him to track the fragment at regular intervals.




Tech Job Alerts (to be integrated into FFI Website)

A simple app that asks people what kind of jobs they want to find and alerts them to these positions. It is a free service. It helps us with the following:


1. Allows us to talk to hiring managers and get some information about job trends
2. Allows us to get a lot of information from users on their skill levels, job preferences, company preferences, location preferences

We make it really easy.


1. Click on a link - I am looking for a Job
2. or I am looking for a change in career
3. provide some inputs - preferred job location, preferred job type, skills, experience (something like a linkedin profile)
4. Provide email for alerts
5. Provide weekly alerts (free)
6. Provide immediate alerts (for fee)
7. Provide a job trends newsletter
8. Ask them 'is someone you know, looking for a job?' call us for free consultation

careeroptions.com



Ideas to pull in early users

Videos:



7 ways to find the job you like


-- 

Companion Bots

Teaching children
School assistant
Elderly companion

-- 

Kids App Ideas

Anika says sqrrl and Arati says 'yeah Squirrel' (pronouncing it correctly).

The squirrel shows up on the ipad screen.
Anika touches it and the squirrel jumps and runs

Find it Anika, says Arati. Anika tries to chase the squirrel (touch it on the screen). She accidentally touches a tree. 'Tree says the app'. Yeah that is a tree says Arati and Anika repeats 'Three' (she cant' pronounce t yet).  The squirrel just appears right next to the tree and Anika touches it (catch it says Arati). Caught it says Anika.

This is a kid's game with animals, birds and things they see in their surroundings. These are in their natural habitat. Like crows, blue jays and other birds, cats, dogs (of various kinds), bugs, trees, cars, bikes and even toys and water and taps and the things that Anika sees every day.

When Anika gets to read she can spell Squirrel, pronounce it properly and may even feed it some nuts (virtual stuff).

This app can be called Little Things.

Parents can send us a list of little things in and around the house and we can add them. These may be couches, settees, tables, high chairs, pans, eggies (eggs), cookies  and in the case of Anika even brooms and mops (she seems to be fascinated by them).

Here are a list of things I observed in her life



Duplicate news detector

Inspired by News Duplication Detection article
Will be useful for TopicMinder


Tools for understanding customers

What kind of tools would you need to understand your customers better. We will start with the case that they arrive at your site. What is their journey like. 

Analysis of search terms for blogs and websites


What are people looking for when they land on your site? What do they look to find once inside?

Blogs and searches are slightly different so let us deal with each one of them

I am always curious about what my readers want. So I frequently check the most clicked posts and occasionally look at the search terms. 

A bit of NLP can help. Take the terms and titles and cluster them (an ML problem) Then try to correlate. it will help if you also know how much time they spent on some of the posts/pages. 

A similar analysis can be done for the website too. The analysis is at two levels. 

1. What search terms led them to your site?
2. What did they search for when they were on your site?

IN the case of 2, it may be a good idea to find out searches that were both successful and searches that fail. 

For searches that were successful another clustering exercise will help. For searches that fail, it may be a good idea to put in the pages if the search was relevant to your app. 



9/19/2016
idealog - Publishing Slack pages to a website
Let users select pages, documents of Slack and convert them to web pages.
7/6/2016
A twitter wiki
A twitter wiki - Collect tweets. Create a wiki (interlinked)
7/6/2016
DABots
A set of bots for data analysis
7/17/2014
Interview Test Creator
interview test creator (funny that this idea occurred to me in 2014 - see the date).We build a set of tests for interviews for various positions. We allow customers to customize the tests and use this as a filter before sending CVs to customers. We can either do this by licensing existing online interview tools or creating our own.
7/17/2014
Database Analyzer
A tool that looks at a relational database and points out redundancies and design issues.
7/17/2015
Natural Language Debating skills
Using natural language debating skills (like Watson) for augmenting the interview process. Inspired by - http://doraithodla.com/doraime/2014/05/12/ibm-watson-augmenting-human-knowledge/
7/17/2016
What we know (about you)
Idea: This is what we know about you - 1. Give a name or email and find all professional information about the developer. 2. Ask them to fill out the rest of the information.
7/17/2017
Thatha Jump
Tatha Jump, Patti Jump, Both Jump. This is Anika calling out to her grandparents to jump and do other things. The grandparents respond. Jump, Dance, sing, walk, spin, run, skip, puff cheeks, hide, pikaboo, high five. are all things they can do. And do pretty easily. This is an app. You can take it and customize it for your grandkids. You can go to the next step when they grow up. You can tell them stories too. Now you can make it a voice bot. And connect to holo lens. 











--







