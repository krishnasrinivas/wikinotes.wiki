Healing
=======

There will be three heal subsystems:

1) MRF (most recent failed)

Minio server saves into memory a list of all objects for which PutObject and CompleteMultiPart operations failed on atleast one drives.

Memory data structure can be map and we can remember max 10000 entries.

for the map, key can be object name, value can be disk numbers where the operation failed

We can have a loop which loops through the map and heal the objects if the failed disks have come up.


2) GlobalHeal

Each erasure set will have one go-routine responsible for healing that erasure set.
Pseudocode will be:
```
func healErasureSet() {
hold Lock() on the erasure-set (so that only one server heals the set)
heal the erasure set
write to .minio.sys/selfheal/set-number/status information on the time the heal was completed
unlock()
}

func globalHealPerErasureSet() {
  for {
    if (.minio.sys/selfheal/set-number/status exists) {
      find out the last time the erasure set was healed (from ".minio.sys/selfheal/set-number/status")
      if (it has been less than two weeks) {
        sleep for 1 hour
        continue
      }
    }
    // If it has been more than 2 weeks then trigger the heal
    healErasureSet()
  }
}
```

3) New disks detection:

```
func watchForNewDisks() {
  for {
    for all local disks, find out new disks mounted (on missing format.json drives, compare device ID of the export path with that of "/")
    figure out erasure sets that needs to be healed from the new disks
    for each erasure set that needs to be healed, call healErasureSet()
    sleep for 10 minutes
  }
}

```

question: how to figure out which set a new disk belongs to? (Refer to how format.json healing is done currently)

current `mc admin heal` behaves as is and the code can be left as is.


