This list (under **Data to work through**) is basically a categorised and annotated list of entries in `lexemes.yaml` that are missing Strongs numbers. The **task** is to, in each case, work out what to put for the `strongs` property under each of those entries. The answer isn't always obvious or uncontroversial.

Here's how this list was put together...

I firstly iterated over `lexemes.yaml` looking for entries without Strongs.

I then looked for those lemmas in the lemmatisation of Nestle 1904 (which has both lemmas and Strongs numbers), in Abbott-Smith (which also gives Strongs for each headword), and in the Strongs Dictionary in XML (which, of course, maps Strongs numbers to lemmas). In what follows, `N` means Nestle 1904 lemmatisation, `AS` means Abbott-Smith, `SD` means Strongs Dictionary. The look-up I did in each of those three was case-insensitive and the lowercase `n`, `as`, and `sd` means the match differed in case but was otherwise equal. It is possible additional matches would be found if other fuzziness was introduced to mapping (e.g. dropping accents or allowing for minor spelling variation). It's not clear to me it's worth the time to implement that versus just manual inspection. 

I then output the results of this mapping (e.g. that `ἀγγέλλω` is `518` according to `{N}` or `ἄγε` is `33` according to `{AS, SD}`).

I then worked through a list provided by Eliran Wong (`EW` in the data below) of missing Strongs and his suggested values to use.

In 125 cases, Eliran agreed with the output from my script. That doesn't mean the number is uncontroversially acceptable, though. It's entirely possible both Eliran's source and my sources are both wrong. For example, is  `4867` really the best Strongs number for `ἀθροίζω`? (See **Broad issues for discussion** below)

In 2 cases, Eliran provided a number but it isn't actually missing in `lexemes.yaml` so we need to just work out the concern or issue there.

In 45 cases, Eliran provided a number that wasn't provided by my sources. This could have just been due to spelling differences or something, but we need to work through them and work out the situation.

In 29 cases, Eliran's number disagrees with the sources I used. In each of these cases we again need to work out what the situation is.

## Broad issues for discussion

More issues may come up as people read this document, but the primary one is simply how we handle various sources' attempts to shoe-horn lexemes into Strongs by conflating different words.

If we do include these (somewhat dubious but still potentially useful) numbers in `lexemes.yaml` perhaps we someone how distinguish them. On a related note, we may want `lexemes.yaml` to include the canonical Strongs headword for the number given (if such a thing is possible). See [[Conflating Strongs]] for some more thoughts.

## Possible process

1. make sure people read through all the above and understand what's been done, what the data is claiming, and what needs to be determined.
2. we have a call to discuss the broad issue(s) and also possibly discuss if there is some further automated queries it would be worth running and sharing with the team before the manual work begins
3. people work through as much or as little as they like solo making their own notes
4. we capture those notes either in a shared Google doc or individual GitHub issues (pros and cons for each. Google doc is easier to scan in full and see the big picture and 201 GitHub issues seems overwhelming. On the other hand, GitHub issues would give us a fine-grained paper-trail for all data).
5. we have another call to go through our input and see if we can get consensus in each case
6. we end up with a version of the data below annotated with our opinions, explanations, and decisions
7. I republish `lexemes.yaml` with due acknowledgement to all contributors

## Homework

* read through this document (you can skim the data but make sure you understand the prose)
* read [[Conflating Strongs]] for n further understanding of the nature of the issues we'll be deciding on (again you can skim the raw data but make sure you understand the prose, including the _Possible Solutions_ at the end)
* get broadly familiar with the various mappings I've generated in this repo
* [optional] read Ulrik and my 2006 paper [A New Numbering System for Greek New Testament Lexemes](https://www.academia.edu/19660777/A_New_Numbering_System_for_Greek_New_Testament_Lexemes_2006_) for a broader context (although the task at hand is JUST to add Missing Strongs to `lexemes.yaml`, it will eventually serve the greater goal)

## Data to work through

#### my list and EW agree [125]:

```
ἀγγέλλω 518 {N}
ἄγγος 30 {N}
ἄγε 33 {AS, SD}
ἀθροίζω 4867 {N}
ἀκριβέστερον 197 {SD}
ἀκριβής 196 {N, AS}
ἀλλαχοῦ 237 {N}
ἀλυπότερος 253 {SD}
ἀμφιβάλλω 906 {N}
ἄμωμον 299 {N}
ἀνάγαιον 508 {N, AS}
ἀνεπίλημπτος 423 {N, AS}
ἀνώτερος 511 {N, AS, SD}
Ἀρνί 689 {N}
Ἀσάφ 760 {N, AS}
αὐχέω 3166 {N}
ἀφυστερέω 650 {N}
Ἄψινθος 894 {n, as, sd}
Βαριωνᾶ 920 {N}
βασίλειον 933 {AS, SD}
βέλτιον 957 {AS}
Βόες 1003 {N}
γαμίζω 1061 {N}
δεσμόν 1199 {SD}
διακαθαίρω 1245 {N}
διαπαρατριβή 3859 {N}
διαρρήγνυμι 1284 {N}
διαχλευάζω 5512 {N}
διενθυμέομαι 1760 {N}
δύσις 1424 {N}
ἐάνπερ 1437 {N}
εἰδέα 2397 {N}
ἐκζήτησις 2214 {N}
ἐκθαυμάζω 2296 {N}
ἐλεάω 1653 {N}
ἐλεγμός 1650 {N, AS}
ἕλκω 1670 {N, AS}
ἐμπαιγμονή 1701 {N}
ἕνεκα 1752 {N, AS, SD}
ἐνορκίζω 3726 {N}
ἐξεραυνάω 1830 {N, AS}
ἐξουδενέω 1847 {N, AS}
ἐπάρατος 1944 {N}
ἐπεισέρχομαι 1904 {AS}
ἐπιλείχω 621 {N}
ἐπισκευάζομαι 643 {N}
ἐπισπείρω 4687 {N}
ἐπίστασις 1999 {N}
ἐπιφαύσκω 2017 {N, AS}
ἐραυνάω 2045 {N, AS}
Εὕα 2096 {N}
εὖγε 2095 {N}
εὐθύμως 2115 {N}
εὐρακύλων 2148 {N, AS}
ἐχθές 5504 {N, AS}
ζηλεύω 2206 {N}
ἱερόθυτος 1494 {N}
ἱνατί 2444 {AS, SD}
ἱππικόν 2461 {SD}
Ἰσκαριώθ 2469 {N, as}
Ἰωβήδ 5601 {N, AS}
Ἰωσήχ 2501 {N}
Καναναῖος 2581 {N, AS}
κατευλογέω 2127 {N}
κατοικίζω 2730 {N}
Καῦδα 2802 {N, AS}
καυστηριάζω 2743 {N, AS}
κεφαλιόω 2775 {N, AS}
κημόω 5392 {N}
κίχρημι 5531 {N}
κόπριον 2874 {N}
κρυφαῖος 2927 {N}
κυκλεύω 2944 {N}
κύκλῳ 2945 {N, SD}
κυλισμός 2946 {N}
λακάω 2997 {N}
λῆμψις 3028 {N, AS, SD}
λιθόστρωτος 3038 {N, AS, SD}
Μαγαδάν 3093 {N, AS}
Μαθθαῖος 3156 {N, AS}
Μαθθάτ 3158 {N, AS}
Μαθθίας 3159 {N, AS}
μέγιστος 3176 {AS, SD}
Μεννά 3104 {N, AS}
μενοῦν 3304 {N}
μετάλημψις 3336 {N, AS, SD}
μετατρέπω 3344 {N}
μήτιγε 3386 {N, AS, SD}
μητρολῴας 3389 {N, AS}
μύλινος 3458 {N}
Μωϋσῆς 3475 {N}
Ναζαρά 3478 {N, AS}
Ναζαρέθ 3478 {SD}
νοσσός 3502 {N, AS}
οἰκοδόμος 3618 {N}
ὀρθρινός 3720 {N, AS, SD}
πανταχῇ 3837 {N}
παραβολεύομαι 3851 {N, AS}
παρακαθέζομαι 3869 {N}
παρεδρεύω 4332 {N}
περιάπτω 681 {N}
περισσότερον 4054 {AS, SD}
περισσοτέρως 4056 {SD}
πίμπλημι 4130 {N, AS}
Πόλις 4172 {n, as, sd}
πότερον 4220 {N, SD}
πρόϊμος 4406 {N}
προπάτωρ 3962 {N}
προσαίτης 4319 {N}
πρόσκλισις 4346 {N, AS, SD}
Πύρρος 4450 {N}
Σαλείμ 4530 {N, AS, SD}
Σαρών 4565 {N}
σιρικός 4596 {N, AS}
σιτίον 4621 {N}
στασιαστής 4955 {N, AS}
στιβάς 4746 {N}
συμπίπτω 4098 {N}
συναλλάσσω 4900 {N}
συνοράω 4894 {N}
τρῆμα 5169 {N}
τρίμηνον 5150 {SD}
ὠτάριον 5621 {N, AS}
```

#### in EW's list but lexemes.yaml already has it [2]:

```
ἄπειμι 548
βάτος 942
```

#### missing from my list but EW provides [45]:

```
ἅλα 217
ἀμφιάζω 294
Ἄρειος 697
αὔξω 837
ἄχρις 891
βελόνη 4476
Βηθσαϊδάν 966
βραχύ 1024
δεκαοκτώ 1176
εἵνεκεν 1752
ἑκατόνταρχος 1543
ἐκπηδάω ἐκπηδάω
ἐμπίμπρημι 1714
ἔννυχα 1773
ἔσθω 2068
εὐπάρεδρον 2145
ἐφοράω 1896
θά 3134
Ἰουνία 2456
Ἰωβήλ 5601
καθώσπερ 2509
καταβαρύνομαι 2599
κατήγωρ 2725
κατωτέρω 2736
κορβανᾶς 2878
μαράνα 3134
μήγε 3361
Νέα 3496
ὁμίχλη 887
ὀψία 3798
Πάγος 697
πορρώτερον 4208
προσκλίνομαι 4347
πυκνά 4437
πώς 4452
σκῦλα 4661
στάδιος 4712
συμμορφίζομαι 4833
σύμφορον 4851
συνεπιτίθεμαι 4934
συνιστάνω 4921
τρίτον 5154
τυπικῶς 5179
φάρμακον 5331
ψίξ 5589
```

#### my list and EW disagree [29]:

```
Ἀδμίν 284 {n} vs 689
ἀναπηδάω 1530 {N} vs 450
ἀφθορία 861 {N} vs 90
δέος 1169 {N} vs 127
διόρθωμα 1357 {N, AS} vs 2735
δισμυριάς 3461 {N} vs 1417
δοκιμασία 1382 {N} vs 1381
δυσφημέω 1426 {N, AS} vs 987
ἐγκαυχάομαι 2744 {N} vs 2620
ἐκβαίνω 1545 {N} vs 1831
ἐκπερισσῶς 4057 {N} vs 1537
ἔνθεν 1759 {N} vs 1782
Ζηλωτής 2207 {n} vs 2208 {AS, SD} vs 2207
θορυβάζω 2350 {N} vs 5182
Ἰωδά 2448 {N} vs 2455
καταδίκη 2613 {N} vs 1349
κλινάριον 2826 {N} vs 2825
οἰκετεία 3610 {N} vs 2322
ὀλιγοπιστία 3640 {N} vs 570
ὀλίγως 3641 {N} vs 3689
παρεμβάλλω 3925 {N} vs 4016
περαιτέρω 4008 {N} vs 2012
πραϋπαθία 4240 {N} vs 4236
πρώτως 4413 {N} vs 4412
ταπεινόφρων 5012 {N} vs 5391
Τίτιος 5103 {N} vs 2459
ὑπερεκπερισσοῦ 5228 {N} vs 5240
ὑπερλίαν 5228 {N} vs 5244
ὑπόλειμμα 5275 {N} vs 2640
```