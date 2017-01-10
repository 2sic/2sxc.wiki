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
? Consider
```

* **Consider** guidelines should generally be followed. If you fully understand the meaning behind the guideline and have a good reason to deviate, then do so. Please strive to be consistent.

```diff
- Avoid
```
* indicates something you should almost never do. Code examples to avoid have an unmistakeable red header.

## Table Of Contents

1. General Principles
2. Solution Architecture
3. Content Types
4. Fields
5. Using Items as Content
6. Using Items as Data
7. Working with Presentation
8. Working with Demo-Data
9. Querying Data
10. Templates
11. Tokens
12. Razor
13. JavaScript



## General Principles

### Use an International Naming Strategy

#### Style 01.01
Use English names for everything to improve understanding between developers and to avoid special characters/words of other languages. 

```diff
+ Do
```
* english words for all content-types, fields, file-names, folder-names and variables

```diff
? Why
```
* easier to share both code and partial solutions
* consistent setup, as often other languages will be added and English is the best shared language
* fewer problems when writing code using English variable names and english property names

#### Style 01.02
Provide localized (translated) names for everything the editor sees, to improve his user experience. 
```diff
+ Do
```
* after creating the english-named items you can translate them into any other culture to improve the end-user experience




## How it works
[//]: # "Some explanations on the functionality"
...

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