# Contribute to 2sxc / EAV - Setup

2sxc / EAV consists of many parts (JS, C#, etc.) and various github repositories. This brief manual should help you setup the parts you want to work on, or everything. 

_Important: If you only want to work with 2sxc / EAV, then you do NOT need this. This is meant for people who want to contribute to the source code of 2sxc and EAV._

## Basics
The full solution pulls together many projects, some responsible for server-code, some for UI, some for in-page JS and some just containing translations. We separated these to make it easier to contribute to a specific part without worrying about the rest. 

If you only want to contribute to something small - like the languages / translations - then you only need to download that repository. 

In the complex scenarios each project can build into the other target, so if you want to work full-stack and use all of the automation, you will want to put everything in `C:\Projects\`.

## Example when helping with translations
The github repo for translations is https://github.com/2sic/2sxc-eav-languages

1. with the command line, go to `C:\Projects\` (of course you may want to create that folder first)
1. clone the github repo with `git clone https://github.com/2sic/2sxc-eav-languages` - this will create a folder for you called `C:\Projects\2sxc-eav-languages` containing all the languages
1. work in that project
1. commit back 

Note: as you probably won't have write permissions on the main language repo, you probably can't commit back. The correct procedure then is to fork the main repo into yours, and push into your own online repo. Then start a pull request, which we can then process. 

## Full Scale Setup
The full-scale setup is meant for people, who want to work with all the pieces. As of now (December 2017) you should clone all these projects into the following folders:

### Start by Installing your DNN 
Installing DNN Please install a DNN - ideally a 7.4.2 version or similar so you wont use APIs which don't exist in that version in the path above. Steps are approx. like this:

* Download the minimal DNN version that 2sxc supports and extract it to C:\Projects\2SexyContent\Web (the exact folder is important, because the grunt/gulp tasks refer to this path)
* Configure the website in IIS (use binding 2sxc.dev)
* Use a default ASP.NET 4 / 4.5 application pool with Network Service account
* Add entry to local hosts file: 127.0.0.1 2sxc.dev
* Setup an empty database in SQL Management Studio
* Start the website and configure DNN to use the previously created database
also install form-and-list - this is an old dynamic-content style module and you need it because 2sxc has a datasource. Not needed at runtime, but necessary if you want to compile: https://dnnfnl.codeplex.com/
* Then install 2sxc as a normal installable module (to get all the tables etc. setup)

1. install a local 
1. put it in `C:\Projects\2SexyContent\Web`
1. it doesn't matter where the database is located for now

1. in a command line, go to `c:\Projects\`
1. run `git clone https://github.com/2sic/eav-server` - the EAV server system
1. run `git clone https://github.com/2sic/eav-ui` - the EAV UI (javascript dialogs, etc.)
1. run `git clone https://github.com/2sic/2sxc-ui` - the 2sxc / DNN UIs
1. run `git clone https://github.com/2sic/2sxc-eav-languages` - the languages
1. run `git clone https://github.com/2sic/2sxc-icons` - our custom icon-fonts




Introtext - then code:

```c#
    // Some Code

```
Short explanation for the code

```javascript
    // maybe more code

```
More explanations 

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