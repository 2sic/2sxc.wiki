## How to contribute to this documentation
This documentation is a wiki, stored in a github repository. This means that

### Edit online
You can edit the documentation online directly if you want to - this is ideal for new pages, small changes, correction etc. All you need is a valid github account, and you're ready to go. Just use the edit-button on every page.

![Edit buttons](assets/contribute/Edit-in-a-page.png)

## Edit offline
You can download the entire documentation as a git repository, make loads of changes, and commit these again. The git repository is called `https://github.com/2sic/2sxc.wiki.git`

Right now I'm using [Visual Studio Code][vs-code] to edit this, and I must say I like the fact that I can make many changes and commit in one go, + the instant preview while typing is really nice: 

![Edit in Visual Studio Code](assets/contribute/edit-in-vs-code.png)

## Working with images and asset-files
Adding images is very difficult when editing online (there's no upload feature) but it's very easy when editing offline, because you can create folders and push them back. Please use the following structure for now

* assets (contains all the assets)
  * logos (contains various logos, for re-use)
  * contribute (assets for the page _Contribute_)
  * \[page-name\] (assets for each specific page)

If you have any other image/file needs which need different structure, please discuss with Daniel [@iJungleboy](/iJungleboy).

## About the Markdown Syntax
If you're new to wikis or github comments / documentation, you may be a bit lost when it comes to markdown. I think the most important things you need to know are:

* Headers have 1-6 hashes in front, like `## Header 2`
* **\*\*bold\*\*** uses two \* chars, _\_italic\__ uses one \_ char, escapting chars uses the \ slash (so any character right after a \\ is shown and doesn't format)
* Inline code starts and ends with a "\`" character - like \`code\` - it will then look nice
* Multi-line code blocks start with three of these, like  
\`\`\`  
  // code  
\`\`\`
* Multi-line code with syntax highlighting needs you to specifiy the language c#:  
\`\`\`c#  
  // c#-code  
\`\`\`
* Linking has many options, better read the [manuals][git-manual]
* Lists have many options, better read the [manuals][git-manual]
* Images use a \!\[alt-text\](assets/path/file.ext) syntax

## Copyright and more
All docs are licensed as [CC0-1.0][cc0] - meaning simple creative commons. By contributing, you agreed that your contributions are also CC0-1.0.

[vs-code]:https://code.visualstudio.com/
[git-manual]:/adam-p/markdown-here/wiki/Markdown-Cheatsheet
[cc0]:https://creativecommons.org/publicdomain/zero/1.0/