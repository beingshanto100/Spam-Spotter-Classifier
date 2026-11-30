# Merge Conflict Notes

## What happened

I made a merge conflict on purpose, as the assignment asked. The README has this line near the top:

```
**Status:** Just started, planning the project.
```

I changed this **same line** on two different branches:

| Branch | New text of the line |
|--------|----------------------|
| `main` | `**Status:** Analysis notebook finished, results are ready.` |
| `proposal` | `**Status:** Proposal written, waiting for review.` |

Both changes started from the same old line, so Git could not know which one to keep.
GitHub showed "This branch has conflicts that must be resolved" on my Pull Request.

## How I found it

From the `proposal` branch I ran:

```bash
git merge main
```

Git printed:

```
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

`git status` showed `README.md` as **both modified**, and the file had conflict markers in it:

```
<<<<<<< HEAD
**Status:** Proposal written, waiting for review.
=======
**Status:** Analysis notebook finished, results are ready.
>>>>>>> main
```

- Between `<<<<<<< HEAD` and `=======` is my `proposal` version.
- Between `=======` and `>>>>>>> main` is the `main` version.

## How I resolved it

Both lines were true, and neither one alone was the full story, so I did not just pick one. I opened `README.md`, deleted the three marker lines and wrote one combined line:

```
**Status:** Proposal written and analysis notebook finished.
```

Then I saved the file and ran:

```bash
git add README.md
git commit -m "Resolve README status conflict between main and proposal"
git push origin proposal
```

After the push, the Pull Request on GitHub showed no conflicts and I merged it.

## What I learned

- A conflict only happens when two branches change the **same lines** of the same file. My other files (`proposal.md`, the notebook) merged by themselves.
- The markers are just text. If I forget to delete them they end up in the README, so I searched the file for `<<<<<<<`, `=======` and `>>>>>>>` before committing.
- It is easier to resolve the conflict locally in the `proposal` branch, so `main` stays clean until the PR is merged.
- Pulling `main` into my branch often would make conflicts smaller.
