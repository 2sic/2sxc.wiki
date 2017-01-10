# 2sxc Style Guide - Best Practices v2017.01 DRAFT

## Purpose / Description
This _Style Guide_ should help you create best-practice solutions with 2sxc. It has the version **2017.01** so that you can reference it as your standard, and if larger recommendation changes are made or if the standard grows, we'll create a new standard. 

This is the **current version**

## How to use
This style guide is built according to our role-model the [Angular 2 style guide by John Papa](https://angular.io/docs/ts/latest/guide/style-guide.html). This style guide presents our preferred conventions and, as importantly, explains why.

## Style Vocabulary
Each guideline describes either a good or bad practice, and all have a consistent presentation.

The wording of each guideline indicates how strong the recommendation is.

```diff
+ Do
```
* is one that should always be followed. Always might be a bit too strong of a word. Guidelines that literally should always be followed are extremely rare. On the other hand, you need a really unusual case for breaking a Do guideline. testing

```diff
! Consider
```

* **Consider** guidelines should generally be followed. If you fully understand the meaning behind the guideline and have a good reason to deviate, then do so. Please strive to be consistent.

```diff
- Avoid
```
* indicates something you should almost never do. Code examples to avoid have an unmistakeable red header.

## Table Of Contents

1. [General Principles](#general-principles)
2. Solution Architecture
3. File Structure
1. [Content Types](#content-types)
2. Fields
3. Using Items as Content or Data
5. Working with Presentation and Demo-Data
3. Templates in General
1. Token Templates
2. Razor Templates
3. JavaScript Templates
4. Querying Data



## General Principles


## Use Visual Studio Code
### Style 01.11
```diff
! Consider
```
* use [Visual Studio Code](https://code.visualstudio.com/) and your preferred code editor
```diff
? Why
```
1. it's the most agile, best aligned code-editor for modern solutions on the MS-stack
2. it's great for editing all kinds of modern file formats incl. HTML, Razor, Markdown, etc.
3. it's great for quickly opening a single file or an App-folder
4. it offers full Git integration
5. there is a [2sxc code-snippet extension](https://marketplace.visualstudio.com/items?itemName=2sic.2sxc) for VS-Code



### Use Git to Version your Work
#### Style 21.01
2sxc supports git and github by placing everything in files, and also exporting the database into a git-versionable XML. 
```diff
+ Do
```
* always initialize your solution (both _App_ or _Content_) into a local git
* regularly commit your work into your local git
```diff
! Consider
```
* publish your work to a server git, like github or your company internal git-repo
* adding a readme.md for everybody who is new to your system
```diff
? Why
```
* if ever you want to undo something later on, you'll be glad you have older versions
* if ever you want to compare a deployed version with your dev-history, you'll be glad


### Use International Naming Strategy
#### Style 11.21
Use English names for everything to improve understanding between developers and to avoid special characters/words of other languages. 

```diff
+ Do
```
* use english words for all content-types, fields, file-names, folder-names and variables

```diff
? Why
```
* easier to share both code and partial solutions
* consistent setup, as often other languages will be added and English is the best shared language
* fewer problems when writing code using English variable names and english property names


### User Nice, Localized Naming for Editor UX
#### Style 11.22
Provide localized (translated) names for everything the editor sees, to improve his user experience. 
```diff
+ Do
```
* after creating the english-named items you can translate them into any other culture to improve the end-user experience
* use nice labels with spaces and more, making it easy to read
* apply this for all content-types in the main _Content_ (as they are shown in normal drop-downs)
* apply this for all view-names both in _Content_ as well as _Apps_
* apply this to all field-names and help-texts
```diff
? Why
```
* great editor user experience
* fewer editor mistakes and frustrations




## Solution Architecture
...to do...





## File Structure
### Provide an app-icon.png in each App folder
#### Style xx.xx
Create an icon for each apps and place it as app-icon.png in the main folder. 
```diff
+ Do
```
* place a nice app-icon.png file containing the app-image and place it in the main folder
* make sure it is square and at least 200x200, ideally 500x500px in size
```diff
? Why
```
1. In a future version, app-choice will also show an icon. Provide one today to be sure that it will look great.

### Place only Template-Files in the Main Folder
The main folder of your app is the most used and should be optimized for work productivity and quick-access / quick-fixes. 
#### Style xx.xx
```diff
+ Do
```
* place all templates and sub-templates in the main folder of the _App_ or the _Content_
* place all non-template files in sub-folders
```diff
? Why
```
1. This provides for a maximum overview when working on solutions
2. It ensures the developer sees all views that exist

Note: there are a few system files which will also reside in this folder, especially the `app-icon.png`. This of course will also be in this folder. 

### Use src and dist folders
#### Style xx.xx
Modern developement uses many source files and much fewer runtime files. 


## Content-Types
...to do...







### Use Singular Naming for Content-Types
#### Style 21.01
```diff
! Consider
```
* Use the singular form to name a content type, so `BlogPost` instead of `BlogPosts`, `Tag` instead of `Tags`
* The localized name can be different as your editors need it

```diff
? Why
```
* _Content-Types_ describe the type of an item, not the collection of all items. So by definition it's not the table-of-Tags but the schema-of-a-tag-item.
* consistency is key, and it helps to always do things the same way


## Fields
...to do...




## Using Items as Content
...to do...










## Notes and Clarifications
[//]: # "just add your special cases etc. here"
...

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"

* [InstancePurpose][InstancePurpose] - which tells you why the current code is running so you could change the data added
* [CustomizeData][CustomizeData]

## Demo App and further links
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* [FAQ with Categories](http://2sxc.org/en/apps/app/faq-with-categories-and-6-views)

More links: [Description of the feature on 2sxc docs](http://2sxc.org/en/Docs-Manuals/Feature/feature/2683)

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc ??.??
2. 

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[CustomizeData]:Razor-SexyContentWebPage.CustomizeData
[InstancePurpose]:Razor-SexyContentWebPage.InstancePurpose
[CustomizeSearch]:Razor-SexyContentWebPage.CustomizeSearch