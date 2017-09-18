# Versioning System
The versioning system used by the DOML specification repository is just a variant on the classic `$Major$.$Feature$.$Minor$` i.e. `v1.5.2`.  

The system is as follows `$Major$.$Minor$$Letter$` such as `v1.5b`, the use of a letter encourages that only hotfixes should increment the letter, and that all else really should increment the `$Minor$` or `$Major$` numbers.

So to break it down once more;
- Changes that are major breaking or involve a lot of stability such as `v1.0a` -> Change in `$Major$`
    - Normally will occur before `$Minor$` reaches `vX.9`
- Changes that are additive/small features/small breaking changes -> Change in `$Minor$`
    - Such as the array support that is soon to arrive or perhaps the ability to have `_` in numbers would be a `$Minor$` change such as from `v1.2a` to `v1.3a`.
    - Resets to `0` on every `$Major$` change
- Changes that are bug fixes or stuff like typo fixes -> Change in `$Letter$`.
    - Such as fixing up the ABNF would change perhaps the version from `v0.5a` to `v0.5b`.
    - Resets to `a` on every `$Minor$` change (this includes of course every `$Major$` change)
    - After `a-z` is reached it will go capitals then at that point a minor update is encouraged due to the mass amount of small changes.