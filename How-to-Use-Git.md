
# Stash
Stash is a way to really quickly save changes when moving through edits. Sometimes you don't want to commit to what you're working on -- instead *Stash*

Example: I'm working on a branch dev/feature1 and I've made some basic configuration changes (like my test IP address), but want to move to check something on another branch dev/release-candidate1 

If I do:

* ```git checkout dev/release-candidate1``` 

it doesn't let me change branches immediately because there are still unstaged changes. 

Well, I can do:

* `git stash`

*Then* move to the branch

* `git checkout dev/release-candidate1`

---

<details>

<summary>Viewing Your Stashes</summary>


At any time, you can view all the stashes you have in possession by doing 

* `git stash list`

You can follow-up with:

* `git stash show [hash-of-stash]`

using the hash that the `stash list` gives you.

</details>

---



If I wanted to, I could pop the changes back in on that branch: 

* `git stash pop`

Or, I can wait until I move back into my dev branch to pop the changes back in:

* `git checkout dev/feature1`
* `git stash pop `
