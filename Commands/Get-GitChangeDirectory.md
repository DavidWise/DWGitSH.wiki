# Get-GitChangeDirectory (Gcd)

Gcd acts as a 'smart' folder changing utility that lets you quickly switch between folders that use .git as a repo.  The list of available git repo folders is built over time as you navigate around doing normal work. It does not crawl or index your drive.


## Usage

`Gcd`

This form wil display a list of the folders that contain git repositories that have been used since Gcd was introduced to your system.  


`Gcd SomeNameOrAlias`

Examines the list of known repos for the best match it can find to 'SomeNameOrAlias' and if there is only one, it will change to that directory. If there is more than one then you will be prompted to choose which one you are looking for.

It looks in this order:
- Exact match on a numbered option
- Exact match on an alias
- partial match on a patha

`Gcd SomeNameOrAlias -Alias SN`

Finds the best match for 'SomeNameOrAlias' (see above) and creates an alias for it 'SN'. Once an alias exists you can simply enter `Gcd SN` to switch to that repo. There must be exactly one match in order to set the alias.

`Gcd SomeNameOrAlias -RemoveAlias`

Finds the match for 'SomeNameOrAlias' and if there is only one then it removes the existing alias if one was defined

`Gcd -last`

Switches to the most recent git repo that you were working with.


`Gcd -list`

Displays the list of known repositories but does not prompt you to choose one

`Gcd -`

This toggles between your current repo and the one that you were working with immediately prior to the current repo. Repeating this command toggles back.

`Gcd \`
```
Gcd \
Gcd / 
```

If in a directory under a git repo, this will change to the root of the path that is under the repo. Basically, it jumps up to the folder that has the `/.git/` folder as an immediate child.

## Notes: 
- Anytime Gitsh is running and you navigate to a folder that is under a git repo, that repo will be added to tracking automatically along with a hit count and a date time.  The latter are used for different purposes based on the switches provided

