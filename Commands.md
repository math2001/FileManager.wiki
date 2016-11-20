This page will list every command available and explain what they do with *every single* options.

# Create

You can access it from 2 different ways:

## Right click on a file/folder in the side bar and choose `New`

With this option, you will create *from where you click*. If it was a file, you will create from its *containing folder*.

You should see an input at the bottom of sublime text. You can type a file name or a path, and it will create it for you. You can use what I call [user friendly path][type-of-path]

##### Example:

`folder/file.py`

If `folder` does not exists, then it will create it for you.
If `file.py` exists, it will open it, otherwise it will create it, and then open it.

## With a shortcut `ctrl+n`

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

### Changing the `>`

I personally don't like typing the `>`, because I have to move my hand a lot. So, I add an option to change it. For my part, I chose a space. The problem is that if I have the following structure:

```
test/
    1 python/
samples/
    hello/
    index.html
```

And that I want to create a file in the folder `1 python`, I'm going to type something line this `1 python/afile.py`. But, it's going select in `samples`. So, you would have to explicitly say that you want to create from the first folder, so: `0 1 python/afile.py` would work.

Why isn't `>`  a problem to? On windows at least, you can not have a file are a folder that has `>` in it.

So, if you want to change the symbol, add this to your settings user:

```json
"index_folder_separator": " " // whatever you want
```

### Changing the default index

As I said earlier, the default index is `0`. You can change this by adding this to your settings

```json
"default_index": 1 // for example
```

All the input that are created from File Manager has an auto completions system. If you want to learn more about about it, [here's the page dedicated to it][auto-completion]

## The log in the status bar

As you probably noticed, when you create a file, there is in the side bar a message, like this

`Creating at ...`



[type-of-path]: https://github.com/math2001/FileManager/wiki/type-of-path
[auto-completion]: https://github.com/math2001/FileManager/wiki/Auto-Completion
