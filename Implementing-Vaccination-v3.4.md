This document describes the implementation of vaccination in ADSM 3.4.

# Problem statement

In versions of ADSM up to and including 3.3, the priority system for vaccination was based on production type, reason for vaccination, and time waiting.  This system is fairly static: once a unit is flagged for vaccination, there is not much opportunity for it to move around within the priority system.  The only time a unit’s priority changes is if it is flagged for vaccination again, but for a different reason that outranks the previous reason.

In ADSM 3.4, it will be possible to prioritize vaccination to produce outside-in or inside-out vaccination ring patterns.  The appearance of a new vaccination ring around a newly discovered IP will be able to substantially re-shuffle the priorities for units currently awaiting vaccination.  The internal implementation of priority queues needs to change to handle this new fluidity.

# Background

[Figure 1](#figure-1) shows how pending vaccinations were stored in ADSM 3.3.  The figure shows just the cases where production type has priority over reason.  The queues of pending vaccinations capture the time waiting (older ↔ newer), and the vertical ordering of the queues captures the importance of different production type/reason combinations.

| <a name="figure-1"/><img src="http://navadmc.github.io/ADSM/images/adsm_33_priority_queues_prt1.svg" width="80%"> |
| :-----: |
| Figure 1: The data structure used for priority queues in ADSM 3.3. |

[Figure 2](#figure-2) shows what happens if the modeler sets up a priority scheme where production type is most important, reason for vaccination is next, and time waiting is last.  We consume the entirety of the first queue, then move on to the next one down.

| <a name="figure-2"/><img src="http://navadmc.github.io/ADSM/images/adsm_33_priority_queues_prt2.svg" width="66%"> |
| :-----: |
| Figure 2: Priority order is production type, then reason, then time waiting. |

[Figure 3](#figure-3) shows what happens if the modeler sets up a priority scheme where time waiting is most important, production type is next, and reason is last.  We scan down the queues, peeking at the oldest pending vaccination in each one, and select the overall oldest pending vaccination (ties are resolved by selecting the higher-up one).  Then we repeat.

| <a name="figure-3"/><img src="http://navadmc.github.io/ADSM/images/adsm_33_priority_queues_tpr.svg" width="66%"> |
| :-----: |
| Figure 3: Priority order is time waiting, then production type, then reason. |

Finally, [Figure 4](#figure-4) shows what happens if the modeler sets up a priority scheme where production type is most important, time waiting is next, and reason is last.  We scan down the queues for the first production type, selecting the oldest pending vaccination just for that production type, and repeat.  Once the queues for this production type are empty, we skip down to the queues for the next production type.

| <a name="figure-4"/><img src="http://navadmc.github.io/ADSM/images/adsm_33_priority_queues_ptr.svg" width="66%"> |
| :-----: |
| Figure 4: Priority order is production type, then time waiting, then reason. |

# Proposed replacement

The proposed replacement will use a generic sorting function.  A sorting function requires two things: a list of items, and a comparison function that, given two items _A_ and _B_, returns either _A<B_, _A>B_, or _A=B_.

In our case the _list of items_ will be a list of scorecards.  The “scorecard” is a data structure that Drew Schwickerath developed for NAADSM 4 and 5.  It holds all the information that the simulated authorities in the scenario would know about a given unit: whether it has been detected, whether it is awaiting vaccination and for what reason, when it was last vaccinated, etc.

The _comparison function_ will be a function that takes 2 scorecards _A_ and _B_ and a chain of _prioritizer_ objects.  Each prioritizer object will compare scorecards based on a single criterion.  For example, the prioritizer may contain an ordered list of production types and return _A>B_ if _A_’s production type is higher in the list.  Or, the prioritizer may compare the sizes of units _A_ and _B_ and return _A>B_ if _A_ contains more animals.

The comparison function will ask the first prioritizer in the chain to compare scorecards _A_ and _B_.  If the prioritizer decides that _A_ has a higher priority than _B_ (or vice versa) then the sort function is finished.  However, if the prioritizer decides that _A_ and _B_ have equal priority, then the sort function will ask the next prioritizer in the chain to break the tie, and so on down the chain.

There are a variety of sorting functions available, for example, the classic quick sort and merge sort.  I propose to start with qsort but also test [Timsort](https://en.wikipedia.org/wiki/Timsort), an algorithm developed in 2002 that is a hybrid of earlier algorithms and reportedly excels in situations when a list may be in nearly-sorted order already (as is likely to be the case for us).  An open-source implementation is [here](https://github.com/patperry/timsort).

## Data structures for priorities

[Figure 5](#figure-5) shows the data structures used. There is a set ([GHashTable](https://developer.gnome.org/glib/stable/glib-Hash-Tables.html)) of units currently awaiting vaccination; this allows for quick lookups of a unit’s status w.r.t. vaccination when a _request to vaccinate_ or a _request to cancel vaccination_ occurs. There is a list ([GPtrArray](https://developer.gnome.org/glib/stable/glib-Arrays.html)) of scorecards, which is sorted into reverse priority order and used to get the units to vaccinate each day.

| <a name="figure-5"/><img src="http://navadmc.github.io/ADSM/images/adsm_34_vaccination_priority_data_structures.svg" width="100%"> |
| :-----: |
| Figure 5: C data structures to store the set of herds currently awaiting vaccination and sort them by priority. |
