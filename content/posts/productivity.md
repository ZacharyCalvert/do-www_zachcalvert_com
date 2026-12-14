+++
date = '2026-12-14T11:45:00-05:00'
draft = false
title = 'Productivity'
tags = ["automation", "engineering"]
+++

## Favorite Productivity Habit

Out of all the productivity tips and tricks I share with teammates and colleagues, my favorite is the abuse of alias in my terminal and keyword bookmarks in the browser.

When I'm working on a project or website, acronyms and short labels will naturally occur.  For Planned Wallet, I use "pw" for short.  From there, I have "pwc" for code, "pwi" for infrastructure, "pws" for the staging environment, "pwl" for local environment, and "pw" for prod.  

In my terminal, I have an alias list for the local code directories wired into the terminal loading via ~/.zshrc
```
alias pwc='pushd ~/github.com/plannedwallet-ai'
alias pwi='pushd ~/github.com/plannedwallet-azure-iac'
```

so I can navigate to my code base by smashing ```pwc<ENTER>```.  Going back to wherever I was before is a simple ```popd```, enabling fast context switching for quick fixes and changes.  In the browser, I have the same pwc alias but for GitHub:

![pwc](/images/pwc.png)

The same goes for bookmarks for Local (pwl), Stage (pws), and prod (pw).  Example, ```pws```:
![pws](/images/pws.png)

These bookmarks and terminal alias allow for minimal impact on context switching.  I hope other engineers find this as useful as I have.