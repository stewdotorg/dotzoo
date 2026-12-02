dotzoo
======
An exhibition of other people's dotfile repos, for exploration, inspiration and exchange of useful ideas.

- `dotfiles/` — dotfile/config repos
- `extras/` — adjacent repos of interest that aren't strictly dotfiles/configs

### Useful Submodule Commands

Work one level deep: never pass `--recursive` or `--recurse-submodules`.
Some exhibits have submodules of their own, and some of those are private
(ThePrimeagen's `netflix` and `personal`, for example), so recursing fails
partway through and leaves the update half done. The exhibits' own submodules
aren't needed to browse their configs.

Clone and fetch the exhibits:
```bash
git clone https://github.com/yourname/dotzoo.git
cd dotzoo
git submodule update --init --jobs 8
```

Update every exhibit to its latest commit, then record the new versions:
```bash
git submodule update --init --remote --jobs 8
git add dotfiles extras
git commit -m "Update submodules to latest"
```

Add exhibits by their HTTPS URL, not SSH (`git@github.com:...`), so updating
works on any machine, including ones with no GitHub SSH key for that account:
```bash
git submodule add https://github.com/<owner>/<repo>.git dotfiles/<owner>
```

If a nested submodule was registered by an earlier recursive command, git keeps
trying to clone it. Unregister it (config only; nothing is deleted):
```bash
git -C dotfiles/<exhibit> submodule deinit <path>
```
