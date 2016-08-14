
* copy the English sources from `en` to your language and then translate line by line
* use a dictionary or Wikipedia to find a good translation
* Keep your PRs small - e.g. submit a PR for each file (The tool https://github.com/wilzbach/split-up-prs might help you)
* Keep the English file names (UTF8 URL's are that well supported anyways)
* Make sure to ping potential reviewers of your language on your PRs (if you know any) - tip: you might find someone on the [D map](https://www.google.com/maps/d/edit?mid=1euIpoA6stFHlmIk1m9qbVHwP_64)
* Don't include the `index.yml` in the beginning - it will just lead to merge conflicts

Seb's workflow
---------------

Start by creating the directory for my language

```sh
cd public/content
mkdir -p de
```

and then copy over all language files to "my" language:

```sh
cp -R en/welcome de
```

Note that if you just want to translate one file, it might be better to select this file directly:

```sh
cp en/welcome/welcome-to-d.md de/welcome/
```

Now I translated it line-by-line (e.g. `vim de/welcome/welcome-to-d.md`) and then submit a PR for each changed file with [`splitup-prs`](https://github.com/wilzbach/splitup-prs):

```sh
splitup-prs --prefix "[german]" -f
```

Read the [guide](https://github.com/wilzbach/splitup-prs) of `splitup-prs` first.
Of course you can follow your used workflow to submit a PR, but please try to submit a PR per file - it makes the life of your reviewers a lot easier and it will also help you to (a) keep track of your work, (b) ensure your changes don't get stalled.

Open questions
-------------

- Would it help reviewers if the first committed version is the English original, s.t. it's easier to compare within a `git diff`?

Known problems
---------------

For now some UI elements are translated, this will be fixed soon and the translation of these elements will be in the main `index.yml`.

Other translate guides
----------------------

https://github.com/golang/tour/blob/master/TRANSLATE