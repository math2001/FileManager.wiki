This page will list every command available and explain what they do with *every single* options.

<!-- MarkdownTOC -->

- [Create \(`fm_create`\)](#create-fm_create)
    - [Right click on a file/folder in the side bar and choose `New`](#right-click-on-a-filefolder-in-the-side-bar-and-choose-new)
    - [With a shortcut `alt+n`](#with-a-shortcut-altn)
        - [Changing the symbol \(`>`\)](#changing-the-symbol-)
        - [Changing the default index](#changing-the-default-index)
        - [The Auto Completion system](#the-auto-completion-system)
    - [The log in the status bar](#the-log-in-the-status-bar)
    - [The "browser"](#the-browser)
    - [Templates](#templates)
    - [Examples](#examples)
- [Rename \(`fm_rename`\)](#rename-fm_rename)
- [Move \(`fm_move`\)](#move-fm_move)
- [Duplicate \(`fm_duplicate`\)](#duplicate-fm_duplicate)
- [Delete \(`fm_delete`\)](#delete-fm_delete)
- [Create from selection \(`fm_create_from_selection`\)](#create-from-selection-fm_create_from_selection)

<!-- /MarkdownTOC -->


# Create (`fm_create`)


You can access it from 2 different ways:

## Right click on a file/folder in the side bar and choose `New`

![FileManager::create from sidebar context menu](imgs/create-multi.gif)

With this option, you will create *from where you click*. If it was a file, you will create from its *containing folder*.

You should see an input at the bottom of sublime text. You can type a file name or a path, and it will create it for you. You can use what I call [user friendly path][type-of-path]

##### Example:

`folder/file.py`

If `folder` does not exists, then it will create it for you.
If `file.py` exists, it will open it, otherwise it will create it, and then open it.

## With a shortcut `alt+n`

![FileManager::create from shortcut](imgs/relative.gif)

When you use a shortcut, the plugin does not explicitly know from where you want to create. Here's how it **guesses**:

1. If there is some folders open in Sublime Text, it will create from the top one
2. Otherwise, if there is file open, it will create from its containing folder
3. Finally, it will choose `~` . You can change this fall back by adding to your settings the key `path_fallback` with the path you want

> If there is some folders open in Sublime Text, it will create from the top one

If you want to select which folder you want to create from, you can just add this prefix: `nb>`

##### Example

- `0>file.py` Creates from the first folder, starting from the top. Here the prefix is useless, because it's the default value (you could have just typed `file.py`)
- `1>file.py` Creates from the second folder, starting from the top
- `-1>file.py` Creates from the first folder, starting from the **bottom**

You get the idea.

**Note**: Watch out, they're "code lists", which means that they start from `0`. `0` is the first one, `1` is the second, `2` is the third, etc...

### Changing the symbol (`>`)

I personally don't like typing the `>`, because I have to move my hand a lot. So, I add an option to change it. For my part, I chose a space. The problem is that if I have the following structure:

```
test/
    1 python/
samples/
    hello/
    index.html
```

And that I want to create a file in the folder `1 python`, I'm going to type something line this `1 python/afile.py`. But, it's going select in `samples`. **So**, you would have to explicitly say that you want to create from the first folder, so: `0 1 python/afile.py` would work.

But, it's not that much of a big deal, because you rarely get a folder starting with a number and then a space, and as you saw, the solution is really simple.

Why isn't `>`  a problem to? On windows at least, you can not have a file are a folder that has `>` in it.

So, if you want to change the symbol, add this to your settings user (it can be, of course, whatever you want):

```json
"index_folder_separator": " "
```

### Changing the default index

As I said earlier, the default index is `0`. You can change this by adding this to your settings

```json
"default_index": 1
```

### The Auto Completion system

All the input that are created from File Manager have an auto completions system. If you want to learn more about about it, [here's the page dedicated to it][Auto-Completion]

## The log in the status bar

As you probably noticed, when you create a file, there is in the side bar a message, like this

`Creating at <path>`

And the path is in *computer friendly form* ([more info][type-of-path]), but you can change it so it is in a *user friendly form*.

```json
"log_in_status_bar": "user" // either "computer", "user", or false
```

If it is set to `false`, it will be disabled.

## The "browser"

If you try to create a file that already exists, it will simply open it. But what happens if you try to create a **folder** that already exists? Well it's going to show up a quick panel with the folders and the files listed. If you pick a file, it will open it. If you pick a folder, it will reopen the browser listing all the items of this folder.

There is two more option. The first one is `..`, to go up of one folder, and the other one is: `create form here`. If you pick this option, it will simply reopen the input panel from your position in the browser.

## Templates

You can specify templates so that when you create a new file, the content will be the content of you template. For more information, see [the page dedicated to the templates](Templates)

![FileManager the file browser](imgs/browser.png)

## Examples

For those examples, let's admit that you have the following structure.

*working in progress*

# Rename (`fm_rename`)

There is not much to explain here.

You can only rename **1** file at a time.

If you put a slash in your name, it will automatically create a sub-folders to it, and then move the file. For example, if you try to rename a file like this: `hello/world.py` and your file is called `something.py`, it will create the folder `hello` (if it doesn't already exists) and then rename `something.py`.

**Note**: If your name is `../hello.py`, it will move your file one folder above.

# Move (`fm_move`)

Much better to move items. You can move several item at a time. If they aren't in the same folder, the path shown in the input will be the common path they have. Once you'll move them, **they'll be in every cases in the same folder**.

To move a file, you're oblige to use the browser, because you have to choose a folder, so it will automatically pop up. But if you have a look, instead of having `[cmd]: create from here`, you have `[cmd]: move here`. As you probably guessed, you have to select this option to move your file/folder

# Duplicate (`fm_duplicate`)

You can duplicate folders and files, but, once again, one at a time.

# Delete (`fm_delete`)

File Manager doesn't delete permanently your files/folders, it only throws them to the bin.

**Note**: When other commands needs to overwrite a file or a folders, they throw them to the bin *before* and then simply write.

# Create from selection (`fm_create_from_selection`)

As the name says, this command allows you to create a file from text. For example, in `html`, if you right click on the value of an `src` or `href` attribute, an option will appear called `Create <the path to you file>` (it will be shorten if it's too long). You don't even need to select anything.

If you do select something, then it will propose you to create the file using the path you've selected.

Here's an example:

![FileManager::create_from_selection](imgs/create_from_selection.png)

*Font: Droid Sans Mono; Theme: Boxy; Color Scheme: Boxy Yesterday*

In every cases, the file will be created *from* the current file (so this command does not work if you're file is not saved on the disk).

*For now, the "auto selection" only works in `HTML`. If you wish to see it added in others languages, just [submit a new issue](https://github.com/math2001/FileManager/issues/new)*

[auto-completion]: https://github.com/math2001/FileManager/wiki/Auto-Completion
[type-of-path]: https://github.com/math2001/FileManager/wiki/type-of-path
