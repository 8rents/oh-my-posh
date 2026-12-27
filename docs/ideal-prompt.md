# Creating my ideal *Oh my Posh* Prompt

> *Attempt to feed this document to an AI to see if it can craft the ideal prompt (in YAML)*

---

## Prompt Example Template

```
 _________________________________________________________________________

Time | Command Speed

user@host:/full/directory/path
env/containers | programmimg language | git status

shell ❌
```

## Explaination of above prompt

The following is the dynamic between each of the above prompt lines


### Lines 1-3 Horizontal Rule

Blank line followed by a horizontal Rule of dark grey underscores the length of terminal width followed by another blank line,


### Line 4 System Stats

System status. Current time, Previous command speed, RAM, CPU Status and all available system options. These line segments will wrap if needed. 

### Line 5 User and Directory Path

`Username@hostname` (or system name) followed by a colon and then the current full Directory path from ~ or /. Remove certains strings like the long termux path thats not needed, like  (`/data/data/com.termux`) leaving everything after with some logic.

### Line 6(...) Project status

If nothing from this line applys to a directory remove the line. Git, Docker, Language, Kubes etc. All available types. These sections will wrap as needed.

### Line 7-8 Prompt line

Blank line followed by Shell name followed by emoji `>`. Emoji will be different colors depending on comtext: 

- `cyan` `>` for normal user
- `white` `#` for root
- `red` `X` for error on previous command

### After Prompt Submission

Show only horizontal rule seperating each previous command.

#### If previous command was error


Do not display new prompt until enter has been pressed. Show a red x in place of the prompt character.


#### If Previous command was not an error

Show Time, Command Speed then another horizontal rule and new prompt line. If there wad feedback show it within the previous horizontal rule section.

#### Example of prompt with previous prompts


##### On Previous Error & Sucsess

The following example shows root running zsh with a sucessful commamd followed by an error command followed by standard root prompt.

```
---------------------------------------------------------------------
2026-10-02 11:23:11pm | 0.3s

---------------------------------------------------------------------
2026-10-02 11:24:24pm | 0.2s | ❌ unknown command

---------------------------------------------------------------------
2026-10-02 11:25:40 | .12s | 3.32gb/4gb | 1.2ghz | 99% BAT
node.js | docker |  main ≡  ?3 ~2 |
ssh | brent@Android | ~/dotfiles/ohmyposh/docs
zsh >
```

```
																last command time
___________________________________________________________________________________

SSH | user @ host : full/directory/path									containers
																		git status
zsh >
```