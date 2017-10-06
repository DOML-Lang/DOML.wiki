# Versioning System
The versioning system used by the DOML specification repository is just a variant on the classic `Major.Minor.Bugfixes` i.e. `v1.5.2`.  

The system is as follows `Conflictive.Additive.BugFixes` such as `v1.5b` (the bug fix number is rather a letter that begins at `a` and goes to `z` - it really should never get further than `z` though if it does it loops back around and becomes `aa` to `az` to `zz` and so on).

The use of a letter encourages that only hotfixes should increment the letter, and that all else really should increment the `Conflictive` or `Additive` numbers.

- `Conflictive` changes are any changes that will cause any currently valid DOML code to be changed (such as the addition of arrays may affect currently valid DOML code).
- `Additive` changes don't invalidate DOML code and the change is simply a download of the new version with little requirement for changes (changes that may occur on individual implementations such as `DOML.net` are separate to the standard spec).

So to break it down once more;
- Changes that are major breaking or involve a lot of stability such as from `v0.4d` to `v1.0a` -> Change in `Conflictive`
    - Normally will occur before `Conflictive` reaches `vX.9`
- Changes that are additive -> Change in `Additive`
    - Such as the ability to have `_` in numbers would be an `Additive` change such as from `v1.2a` to `v1.3a`.
    - Resets to `0` on every `Conflictive` change
- Changes that are bug fixes or stuff like typo fixes such as from `v3.5a` to `v3.5b` -> Change in `Bugfixes`.
    - Such as fixing up the ABNF would change perhaps the version from `v0.5a` to `v0.5b`.
    - Resets to `a` on every `Additive` change (this includes of course every `Conflicitve` change)
    - After `a-z` is reached it will then go `aa-az-zz` (and so on) though after z is reached it is encouraged that an additive change is introduced since the mass amount of small changes to the ABNF and so on can have subtle effects.

## Time Frames
Generally every week the bug fix PRs will be merged to form the new bug fix version, every month or two an additive version may release (again this will slow down dramatically as we approach v1.0) and around every year a new conflictive version will most likely release.  Note: this may not be particularly followed before v1.0, as it is marked as stable each additive change can be conflictive.