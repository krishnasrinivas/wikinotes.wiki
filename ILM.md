ILM will be a separate subsystem. It will have it's own scanning impelentation. (i.e not dependent on healing's scanning)
It will roughly look like:
```
func ILMRoutine() {
 for each bucket {
   if ILM policy is set, scan the specified prefixes for expiration/migration
 }
}
```
For listing xlSets.ListObjects() itself can be used for scanning.

Need to explore how things can be made efficient: for example if a bucket's oldest object (and it's modtime) can be noted in memory and scanning can be skipped next time (as we already know that oldest object would not have expired)
