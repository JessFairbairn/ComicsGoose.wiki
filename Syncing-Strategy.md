FIrst step: Give each comic a unique UUID (good idea, currently only using domain name as the primary key which is bad)

Versioning options:
2. Keep version number logged (may diverge, a version number alone does not guarantee much)
3. Keep a blockchain style change log to show proof of history and detect divergences. The amount of data may go out of control, unsure

For the first version to include sync I think I will skip versioning, possibly to be added in the future.

# Migration strategy
Basically two options:
1. Add UUIDs to all comics on upgrade
2. Add UUIDs to all comics missing them when sync is activated

Leaning towards 1 as it keeps the migration code better contained

# Migration Scenarios
## User only uses one machine
No complications

## User uses multiple machines on same Firefox account, follows same comic on both
Risk of getting two duplicate comics. No risk of data loss.

## User Duplicates profile later on after UUIDs generated
Could lead to data loss. This is where a versioning method would be useful but a much bigger piece of work.
