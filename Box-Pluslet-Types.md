Boxes (also known as Pluslets) are content chunks that you can drag or drop onto your page.  Some of them are editable; some of them are fixed.  Your friendly neighbourhood developer can create custom boxes for you, we have instructions here:  [[Creating Custom Pluslets]].  If you don't have a friendly neighbourhood developer, you can make suggestions for new content types to the [http://groups.google.com/group/subjectsplus Google Group] or add them as enhancements to [https://github.com/subjectsplus/SubjectsPlus/issues Github] on the issues page.

Your SP admin can turn on or off any boxes via Admin > Config Site, so you can decide which you'd like to use.

The examples below are all shown in the default, rather grey theme that ships with SP4.  Someday we'll ship with a beautiful theme--once someone feeds us one!

# Editable Boxes

## Editable box

This is the box you will probably use the most.  It allows you to enter a mix of text and links and images, much like in Microsoft Word.  This is what we used in Steps 2.2 and 2.3 of [[Using the Guides Tab]]

**Editable Box -- Back End** 

![Alice-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/faeebbfe-5df9-4735-bc39-ce6676a0b548)

**Editable Box -- Front End**

![Alice-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/68e0f4ff-6da2-4a44-ab74-19e1ed6f9065)


## Heading 

This is a minimal box--just a title field.  Your webmaster can style this heading however they like.  You can also achieve the same sort of thing with an Editable Box by selecting "hide body text" in the box flyout.

**Heading Box--Back End**

![Heading-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/e336aa01-e250-48b8-a600-509520393a4e)

**Heading Box--Front End**

![Heading-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/fcd463cd-76b1-4510-bbc9-dea6df4a0a2c)


## Image Card

This allows you to create a fancy card where an image is front and center.  Of course, you can use an image in any box, but this is one formatted differently, with a focus on an image and brief associated text.

**Image Card--Back End**

![Imagecard-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/b4094174-eb67-4fad-a633-e42f34a6573c)

**Image Card--Front End**

![Imagecard-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/9f498944-d108-4095-9cd4-789183f62f90)


## RSS  

You can use this box to pull in an RSS feed, for instance, the latest news from Scientific American.

**RSS Box--Back End**

![Rss-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/de1eacca-37f6-4421-81ea-2741a003021a)

**RSS Box--Front End**

![Rss-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/3352a1aa-d09d-42a5-b7a9-40e15e35f44b)

## Social Media

This allows you to create a box with links to social media accounts.  This information may also be added to your Subject Specialist box, but you might want to have accounts that are separate from the person.

**Social Media Box--Back End**

![Social-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/13311cca-dc2c-447a-9f8a-f5c3ebaeb7a7)


**Social Media Box--Front End**

![Social-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/279c049a-fdef-48a1-b916-f6748764f917)


## Video

You can create tidy, responsive (i.e., grow/shrink to fill available space) video boxes with this.

**Video Box--Back End**

![Video-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/aed193bd-dd1c-4006-a1fd-edf28a891e7e)

**Video Box--Front End**

![Video-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/43611a56-9441-434a-b564-254904c25c83)


# Lightly Editable Boxes

## Subject Specialist

This box will create contact information for people listed as owners of the guide (staff from the Metadata screen).  You may tick on/off various pieces of information, and there is a free text area underneath.


**Subject Specialist Box--Back End**

![Ss-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/3c0228e3-d494-4b61-a416-ad279edfb264)

**Subject Specialist Box--Front End**

![Ss-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/9de57045-68d4-4361-b1b0-acfc01e5c9f5)


## Table of Contents (TOC)  

You can use this to create a table of contents box.  Note that you should probably wait to do this until your guide is complete, since it will only be aware of content on the page at the time you create it.  You can customize what you see.  Note that when you click on a link, it will go to the selected box (even if it's on a different tab) and make it pulse to draw the eye...


**TOC Box--Back End**

![Toc-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/1a9bb29d-7743-43af-9b39-c39ad3423a4f)

**TOC Box--Front End**

![Toc-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/a9e1d190-3c09-4fae-aeb6-fa51a475bc65)


## Chat boxes

There are chat-with-a-librarian boxes available if your library uses either [libraryh3lp](https://libraryh3lp.com/) or [Questionpoint](http://questionpoint.org/) software.

### libraryh3lp

This requires some initial behind-the-scenes setup:

1. Identify your [http://docs.libraryh3lp.com/index.html jid and src]
2. Add the jid and src to /control/includes/config.php
3. Make sure the Chat pluslet is turned on.

### QuestionPoint

This requires some initial behind-the-scenes setup:

- Identify your institution ID.  You can do this by looking in the top right corner of [http://www.questionpoint.org/crs/servlet/org.oclc.home.BuildPage?showauthorize&language1 your dashboard] after logging in.
- Add the institution ID to /control/includes/config.php
- Make sure the QP pluslet is turned on.

Once it is set up, you can add chat boxes to your guides.  You can choose which language and color displays to your user.

Note: if your guide has multiple tabs, the Questionpoint chat box can only be shown on one of those tabs.


**Finding your Institution ID**

![Qp_id](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/481b4765-2cb3-44ae-9110-b908d0c0d5c7)


**QuestionPoint Chat--Back End**

![Qp_edit](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/4c8ebaf6-82da-44c7-99b8-66d41768edbf)


**QuestionPoint Chat--Front End**

![Qp_public_view](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/f65fdf42-82ed-42a0-ac01-ec82112ec097)


# Uneditable Boxes

These boxes are just dragged/dropped into your guide.  Your SubjectsPlus admin will need to customize some of them to work for your library.  These are just guides that we set up at UM for our own local desires.  You might very well not want them.

## All Items by Source

Once upon a time, the core functionality of SubjectsPlus (and its predecessor, Pirate Source) was to create a List of all the Records for a given subject, sorted by the material type (or source).  I'm not sure how much this is used anymore, but IF your guide has associated records, then this pluslet/box should appear in the Boxes sidebar, and you can drop this list into your guide.  Your SP admin manages the list of source types at Admin > Sources.  You can organize the order etc. of these resources by clicking "Organize Resources."

**All Items by Source Box--Back End**

![Allitems-ck](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/028122ee-8ae6-44d6-b747-86ec2fb9aaf1)


**All Items by Source Box--Front End**

![Allitems-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/82ffad31-95c8-4335-87de-1dfa54a19ddb)


## WorldCat Search


**WorldCat Search Box--Front End**

![Worldcat-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/e478e414-fb1b-471b-8b30-4d266b9e9aa8)


## Catalog Search

Your catalog search box.


**Catalog Search Box--Front End**

![Catalog-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/44747900-ec6e-46e1-aed2-2beefd8e51d0)


## Articles+ Search

This is what we call our discovery layer, which is currently Summon (but soon to be Primo). We will probably be adding a Primo box in the upcoming months.  You will probably need to get your SP admin to tweak this box for local purposes.

**Articles+ Search Box--Front End**

![Articlesplus-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/59aa81fc-4573-4af7-8d8d-4d7606b189a1)


## Google Search

**Google Search Box--Front End**

![Google-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/a439346c-3c12-4f05-9398-638defd1886a)


## Google Scholar

**Google Scholar Box--Front End**

![Googscholar-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/1c2f1cd8-6b14-425b-869e-796f0a833ce6)


## Google Books

For inserting google books search box.  Note that this one didn't have a title field filled in for the box.


**Google Books Box--Front End**

![Googbooks-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/5c164ac9-1499-4062-a337-2501c063be97)

# Layout Boxes

There are some box types that can be used to create a custom splash page.  See also [[Customization_4.0#How_to_Use_a_Guide_as_your_Guides_Index_Page|Using a Guide as a Splash Page]]

## Guide Search
A simple search box that will lead to your search results


**Guide Search Box--Front End**

![Guide-search-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/6fb0d44e-ca2e-4154-9c02-c16afdb52048)


## New DBs
This will show your five most recently added databases.  Note that they need to have the Databases A-Z flag set in Records to qualify.

**New Databases Box--Front End**

![Newdbs-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/8fff0cce-6ea1-4e9e-892d-1fb460efda5f)


## New Guides
This will show your five most recently created guides.


**New Guides Box--Front End**

![Newguides-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/5bee7b08-c159-45dd-87a8-49fdf7bec973)


## List Guides

This pluslet/box type could be used to create the main listing of guides.  Obviously, a) you would want to put it in a wider column, and b) you'd want to give it some CSS love.


**List Guides Box--Front End**

![Listguides-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/a45720e1-428e-49a0-8065-65c2ef55e880)

## Guide Collections

It doesn't look like much, but this will create a box of all your collections of Guides.


**Guide Collections Box--Front End**

![Guidecolls-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/34d753c9-62ae-4466-8158-4d91ae9222d9)


## Experts

This pluslet will randomly grab four subject specialists and for each randomly grab one subject area.


**Experts Box--Front End**

![Experts-public](https://github.com/subjectsplus/SubjectsPlus/assets/3627120/0e18329e-f0e6-4c3f-bbdb-7064bb8589c5)

