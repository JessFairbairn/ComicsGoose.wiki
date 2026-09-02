FIrst step: Give each comic a unique UUID (good idea, currently only using domain name as the primary key which is bad)

Versioning options:
2. Keep version number logged (may diverge, a version number alone does not guarantee much)
3. Keep a blockchain style change log to show proof of history and detect divergences. The amount of data may go out of control, unsure

For the first version to include sync I think I will skip versioning, possibly to be added in the future.

# Migration strategy
Basically two options:
1. Add UUIDs to all comics on upgrade

```mermaid
flowchart TD
    A([Existing comic updated by user]) --> St[Storage Service updates local data]
    St-->Local[(Local)]
    St --> Sy[Trigger sync] -->sync
    subgraph sync["Sync Service"]

        subgraph uuid ["for each unique UUID in local or sync"]
            IStart((Start)) -->IA   
            IA{Is the UUID in both?} --No --> 
                IB[Copy missing comic to other] --> IEnd
            IA --Yes-->IC
            IC{Are version numbers different?} --Yes-->ID[Take version at triggerer]-->IEnd
            IC--No-->IE[Take local]-->IEnd

            IEnd((Continue))
        end 
        uuid-->finalcomics@{ shape: docs, label: "Final Comic dictionary" }-->DBL3[(Local)]
        finalcomics-->DBS3[(Sync)]

end
```

# Migration Scenarios
## User only uses one machine
No complications

## User uses multiple machines on same Firefox account, follows same comic on both
Risk of getting two duplicate comics. No risk of data loss.

## User Duplicates profile later on after UUIDs generated
Could lead to data loss. This is where a versioning method would be useful but a much bigger piece of work.


