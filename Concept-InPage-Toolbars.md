# Concept: In-Page Toolbars and Buttons

## Purpose / Description
2sxc provides super-fast in-page buttons and toolbars for the content-editor to manage and edit everything. The system is very advanced, so what at first may seem trivial can become very complex as you go deeper into customizing it. This is why we are providing an overview. 

![toobar example](./assets/inpage-toolbars/demo-with-2-hover-toolbars.jpg)

## Short Example
The toolbar system is 100% JavaScript but offers special helpers to improve the experience in other dev-environments. Here's a simple example using Razor: 

```Razor
@Edit.Toolbar(Content)
```

This creates a toolbar at the right position, with all the buttons for this item - but only if the user has necessary permissions. The next example is similar, but instead of all default buttons it only shows the edit-button:

```Razor
@Edit.Toolbar(Content, actions: "edit")
```

## Toolbar features
1. each toolbar is specific to a content-item 
1. a page can have many toolbars, each for a different element / purpose
1. usually toolbars are invisible until the mouse hovers over the area to be edited (configurable)
1. various show and hover/float behaviors
3. each toolbar is fully customizable - both in regards to which buttons are shown as well as how they are grouped, how they look etc.
4. toolbars are multi-language
5. easy to add in your template or to your JS Apps
1. mobile capable with [shake support](http://2sxc.org/en/blog/post/introducing-shake-mobile-content-editing-just-turned-sexy)

## How to Use
We'll try to provide you with full details of the toolbars for advanced use cases. But in most cases you will need the default toolbars minimal or no customizations. For these common cases you should continue on.

* [Razor @Edit.Toolbar object](Razor-Edit.Toolbar) (preferred)
* [Token Toolbars](http://2sxc.org/en/Learn/Token-Templates-and-Views) (using simpler placeholder templates)


## Core JavaScript Architecture Parts
### Commands
This is what is executed when a button is clicked. Commands are things like `edit`. Some commands need additional parameters like `EntityId`, resulting in a command more like `run('edit', {EntityId: 27})`.  Commands can also be run without toolbars, for example from _edit_ links in tables etc. 

You can read more about Commands, incl. the full list of current command, parameters and how to create custom commands in the [Commands](Html-Js-Commands) section. 


### Buttons
This is a square thingy with an icon, which is will run a _Command_. When the button is created, it is fully configured with icon, commmand and command-parameters. 

3. **Button-Group**: This is a set of one or more -Buttons_ which are shown together. Often there will be a `more` button at one end of the set, which will show another button-group when clicked. 

4. **Toolbar**: This is a set of one or more _Button-Groups_. 

5. **Toolbar Builder**: This is an API-layer which builds the HTML for the _Toolbar_. 

6. **Toolbar Bootstrapper**: This will pick up HTML placeholders for toolbars and run the _Toolbar Builder_ for these. 

7. **Defaults**: For the entire chain to work properly, various 




## Auto-Disabled Module-Quick-Edit on Details Pages
By default quickE will change it's behavior if it finds inner-content blocks. The reason is that often inner-blocks are found on **child** pages of something, for example in blog-post details. If the user could insert both modules and inner-content on a details page, then the user would often _by accident_ insert modules (instead of content-blocks). The user would believe that he did the right thing, when in reality the newly added module would now show up on all other details-pages as well. 

Now there are cases where this auto-disable shouldn't happen - for example in accordeon-style modules which are used on normal pages. This can be configured as explained below:

## Configuring quickE Quick-Edit
Since quickE 2.0 (released in 2sxc 8.7) you can now also configure it a bit. Here are the most important features

1. enable / disable the entire quickE
1. enable / disable module quick-edit
1. enable / disable inner-block quick edit

Read more about this in the [Html Js documentation](Html-Js-$quickE) page

## Read also
* [Inner Content Blocks](http://2sxc.org/en/blog/post/designing-articles-with-inner-content-blocks-new-in-8-4-like-modules-inside-modules) - blog about inner content-blocks

## Demo App and further links
You should find some code examples in this demo App
* [2sxc blog](http://2sxc.org/en/apps/app/dnn-blog-app-for-dnn-dotnetnuke)

## History
1. quickE 1.0 in 2sxc v08.04
2. quickE 2.0 with move/delete dnn module and configurable in 2sxc 08.07.00

[//]: # "The following lines are a list of links used in this page, referenced from above"
[somethingnotused]:innerlink