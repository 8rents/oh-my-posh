# Creating my ideal *Oh my Posh* Prompt

> *Attempt to feed this document to an AI to see if it can craft the ideal prompt (in YAML)*

---

## Prompt Example Template (no color)

```
┏---------------------------------------------------------------------
| 2026-10-02 11:25:40 | .12s | 3.32gb/4gb | 1.2ghz | 99% BAT 
| node.js | docker |  main ≡  ?3 ~2 |
| ssh | A13:~/dotfiles/ohmyposh/docs
|
└-zsh-# 
```

The above is an example of my prompt template. 

> __NOTE:__ On line 11-13, there are no pipes. the spaces inbetween the pipes will each be colored a slightly different background color.
> Random colors background colors could be interesting...
 
### Explaination of above prompt

The following is the dynamic between each of the above prompt lines


#### Lines 1-3 Horizontal Rule

Blank line followed by a horizontal Rule of dark grey und   erscores the length of terminal width followed by another blank line,


#### Line 4 System Stats

System status. Current time, Previous command speed, RAM, CPU Status and all available system options. These line segments will wrap if needed. 

#### Line 5 User and Directory Path

`Username@hostname` (or system name) followed by a colon and then the current full Directory path from ~ or /. Remove certains strings like the long termux path thats not needed, like  (`/data/data/com.termux`) leaving everything after with some logic.

#### Line 6(...) Project status

If nothing from this line applys to a directory remove the line. Git, Docker, Language, Kubes etc. All available types. These sections will wrap as needed.

#### Line 7-8 Prompt line

Blank line followed by Shell name followed by emoji `>`. Emoji will be different colors depending on comtext: 

- `cyan` `>` for normal user
- `white` `#` for root
- `red` `X` for error on previous command

### After Prompt Submission

Show only horizontal rule seperating each previous command.

#### If previous command was error 

Do not display new prompt until enter has been pressed. Show a red x in place of the prompt character.

#### If Previous command was not an error 

Show Time, Command Speed then another horizontal rule and new prompt line. If there was feedback show it within the previous horizontal rule section.

##### On Previous Sucsess, Then Error, Then Sucsess with root

> *The following example shows:*
>
> - `@ 11:23:11pm` - a sucessful commamd that took `0.3s`
> - `@ 11:24:24pm` - followed by an error: "unknown command" `0.2s`
> - `@ 11:25:40pm` - root (#) on a normal prompt that took `.12s`

```
  ---------------------------------------------------------------------
  2026-10-02 11:23:11pm | 0.3s 

  ---------------------------------------------------------------------
  2026-10-02 11:24:24pm | 0.2s | ❌ unknown command

┏---------------------------------------------------------------------
| 2026-10-02 11:25:40 | .12s | 3.32gb/4gb | 1.2ghz | 99% BAT 
| node.js | docker |  main ≡  ?3 ~2 |
| ssh | A13:~/dotfiles/ohmyposh/docs
|
└-zsh-# 

```