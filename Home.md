Welcome to the MuMufe_no_standard wiki!


# Log for MuMUFE data analysis

Log started: May 1, 2014. 


Sept 24, 2019 [meg_mu_preproc]:
Re-iterating the plan from Nov 18, 2018 (the following is an (almost) exact copy from below)
## To-do re summary values:
1. Identify 4 peak M50-channels in each hemisphere (according to Quiroga et al., preprint) - using all notes, i.e. notes 1-2-3-4 (check a few plots)?
2. Use latencies from Vuust et al. (2011 & 2016) + Hansen et al. (preprint)
(3. Identify peaks for each participant, hemisphere and deviant within a 100-250 ms window - and then average 40 ms around each peak) - maybe for later analyses on more subtle contrasts… [EDITED: Sept 24, 2019]
## To-do re standard in no-std paradigm:
1. Generate plots of different combinations of standards (in both paradigms), i.e. 1, 2 and 4 by themselves and 1-2-4 combined
2. For 1-2-4 combined, test effect of random subset (i.e. run x (e.g. 10,000) different selections 
## To-do re stats:
MMN:
1. Two times 12 one-sample t-tests on the difference waves (i.e. for both paradigms, for each hemisphere and each deviant)
2. Run two 2-by-6 ANOVAs on paradigm by deviants, i.e. ignoring any effects of hemisphere, but analyzing them separately
STDs:
1. What contrasts to run? And still hemispheres separately
Equivalence testing:
See 3) below for October 25, 2018
## To-do re data analysis:
1. Doublecheck whether the settings for rejecting eye blinks (and channel jumps) are kosher - right now, they’ve been tested on 1 CTRL (0003) and 1 ASD (0019) in an adaptive manner to obtain a rejection rate of approx. 10%; that’s not necessarily kosher. [EDITED Sept 24, 2019: A says no need to worry about this right now - might even change a bit when analyses are moved over into FieldTrip…]
2. Re-run maxfilter on 0001 m1
3. Should we try to feed all the info on bad channels (that we have in Line’s excel-sheet) into the maxfiltering? [EDITED Sept 24, 2019: A says no need to worry about this now]
4. Set up epoching to get all the different standards epoched


Jul 3, 2019 []:
NB! Moving analyses over into fieldtrip! In order to more easily process, plot and inspect effects of different baseline windows and standards.

Nov 18, 2018  [meg_pipeline_Mu_ver_3_0.m]:
NB! Now running analyses with notes (aka.) numbers 478-493 and 1811-1817 removed (see ns-sequence-with-comments for details). It’s because we’re now also evaluating the different standards much more closely, and for that we can’t have these mix-up-trials in there (brief comment added to the relevant Jan 31, 2018 comment).

Nov 15, 2018  [meg_pipeline_Mu_ver_3_0.m]:
## Update re data analysis:
Ad 2) re-running Maxfilter on 0001 m1 worked like a charm! Will include 0001 in the next analysis run (i.e. when the contrasts have been fixed)

Nov 1, 2018 [meg_pipeline_Mu_ver_3_0.m]:
## To-do re summary values:
1. Identify 4 peak M50-channels in each hemisphere (according to Quiroga et al., preprint) - using all notes, i.e. notes 1-2-3-4 (check a few plots)?
2. Use latencies from Vuust et al. (2011 & 2016) + Hansen et al. (preprint)
(3. Identify peaks for each participant, hemisphere and deviant within a 100-250 ms window - and then average 40 ms around each peak) - maybe for later analyses on more subtle contrasts… [EDITED: Sept 24, 2019]
## To-do re standard in no-std paradigm:
1. Generate plots of different combinations of standards (in both paradigms), i.e. 1, 2 and 4 by themselves and 1-2-4 combined
2. For 1-2-4 combined, test effect of random subset (i.e. run x (e.g. 10,000) different selections 
## To-do re stats:
MMN:
1. Two times 12 one-sample t-tests on the difference waves (i.e. for both paradigms, for each hemisphere and each deviant)
2. Run two 2-by-6 ANOVAs on paradigm by deviants, i.e. ignoring any effects of hemisphere, but analyzing them separately
STDs:
1. What contrasts to run? And still hemispheres separately
Equivalence testing:
See 3) below for October 25, 2018
## To-do re data analysis:
1. Doublecheck whether the settings for rejecting eye blinks (and channel jumps) are kosher - right now, they’ve been tested on 1 CTRL (0003) and 1 ASD (0019) in an adaptive manner to obtain a rejection rate of approx. 10%; that’s not necessarily kosher.
2. Re-run maxfilter on 0001 m1
3. Should we try to feed all the info on bad channels (that we have in Line’s excel-sheet) into the maxfiltering?
4. Set up epoching to get all the different standards epoched

Oct 25, 2018 [meg_pipeline_Mu_ver_3_0.m]:
Major update: A is setting up the pipeline to run in spm12 - work in progress, but should be ready to submit within the hour or by the end of the day.
Agenda/future to-do for C & A:
1. Discuss latencies from the literature [C has made google doc]
2. Make plan for summary values, i.e. [C makes flow-chart]
	i. Decide on approach (individual peaks vs. common TOI) - separate for MMN or not? vs. difference in MMN?
	ii. Identify SOI and search-TOI
	iii. Discuss approach for how to compare the different standard definition (in the no-std paradigm)
3. Decide on absolute vs. effect size SESOIs for the comparison between std and no-std MMNs and standard responses 

Oct 15, 2018 [meg_pipeline_Mu_ver_2_4.m]:
Quick update:
CECILIE IS ONBOARD! We are stoked!
C & A will meet on Oct 25 to catch up on data analyses and visualization.
All three of us will have tri-weekly Skype-meetings (on Nov 1 and Nov 19, from 20.30-21.30) to maintain a steady pace on the progress of the first paper - which we plan to submit (and preprint) on Dec 13 after a full day writing session at MIB (C books a room) on Dec 12, 8-15.
Several strategies for the first “no-standard validation” paper were discussed > three main points:
1. This should be a relatively “tight and simple” paper - hence, focus on the story that the MuMUFE is great, and now it’s even greater cuz you can do it in half the time
2. While this is the main focus, we should still to the proper ground work and lay out the effects of the different potential uses of “standards”
3. We’ll proceed with classic MMN statistics, i.e. a time-window-approach

To-do:
A will attempt to transfer the analysis-script to spm12 and give an update on this on Oct 25
C will set up a google doc for us to get started on working towards a manuscript submission on Dec 13
C will scout the literature for MEG (and EEG) MuMUFE papers so that we can make an informed decision on a SOI (gradiometers) and a TOI

Outstanding issues:
The scratch-folder is in the “safe zone” with a 2.37 scratch/raw-ratio (A did some substantial cleaning-up around early March after the last meeting), so we should be fine for now
We need to think of a way to define our SESOI (i.e. smallest effect size of interest, see Lakens, Scheel & Isager, 2018; https://doi.org/10.1177/2515245918770963) for the equivalence tests. In other words, how small should a difference between the MMN amplitudes in the paradigms be for us to consider the MMNs of the two paradigms “practically identical” - can be in fT/cm or effect size.
What outlet are aiming for? Clinical Neurophysiology, or something more open-access’y, such as PeerJ or the like? 
See below for further points that we didn’t have time to catch up on this time around.


Feb 28, 2018 [meg_pipeline_Mu_ver_2_3.m]:
Quick update
Re to-do (from Feb 22):
ad 1.)	Stats should be on their way (as in they should be done later tonight, i.e. Feb 28)
ad 2.)	This is done (still waiting for troubleshooting on id0001) - A will produce a few interesting pdfs for us to browse

Other issues:
1.	Troubleshooting of id0015 is now fixed - it turned out that id0015 in m2 is probably THE only file where there are NO spurious triggers - unfortunately when calling the badtrials-function in SPM8 with an empty input for the list to mark bad, it marks ALL trials as bad?! Who woulda thunk that?! Anywho, that’s fixed - and funnily enough, that led to the discovery of another bug (that didn’t have any effect - at least to the best of As knowledge), namely that
2.	… there was a peculiar bug in the epoching routine where we hadn’t updated the check-routine after implementing Cecilie’s awesome hack for identifying spurious triggers (basically the check-variable hadn’t been updated to “spurious” from what it was before, so the spurious triggers were never double-checked). This has been fixed now and everything has been re-run, but it doesn’t seem to have changed anything - which just means that all the identified spurious triggers were, indeed, spurious triggers.
3.	In order to combine the gradiometers, we’ve had to import a few functions from SPM12 (yes, we should just move the whole pipeline to SPM12, but that’s not happening now). This can be seen in the pipeline-script where a scripts-folder is added right before and removed right after those switch functions that make use of them. The SPM12 scripts are located in ~/scripts/MEG/combine_planar. NB! There’s some issue in displaying the combined gradiometers: SPM8 doesn’t recognize the channel-type, and SPM12 has problems some of the outdated formats in the files that are originally SPM8-files. Current suggestion for a hack is to rename the channel-types for visualization purposes - A will try this shortly.
4.	Finally, the spm_eeg_convert2images routine should produce outputs to two separate folders, namely ‘grads’ and ‘mags’ in order to facilitate the stats on the different sets of images. NB! This isn’t fully fixed yet.

Next up is getting a good look at the CTRL-grandmean of the combined gradiometers and the stats outputs (if they make sense/work), and then decide on a way forward in order to produce some useful results rather sooner than later.

NB! We need to clean up the scratch-folder soon!


Feb 22, 2018 [meg_pipeline_Mu_ver_2_3.m]:
Different kinds of troubleshooting - especially related to spm_eeg_combineplanar

To-do:
1.	Get as far as possible in generating useful (stats) outputs
2.	Grandmean of combined gradiometers


Jan 31, 2018 [meg_pipeline_Mu_ver_2_2.m]:
Skype-meeting:
NB! This next point is an important methodological decision!
1.	Check up on point 2 from Dec 20, i.e. what about the extra “fake” triggers (see final sequences doc for more info)
i	We have now established once and for all that these are okay because they are duplications they don’t mess up the 3:4:end-sequencing except for for those few bars where they occur, so all that happens is that the deviants in those bars are not used in our epoching (which they shouldn’t anyways). And hence, no need for more action on that account NB! This has changed! See comment for Nov 18, 2018 for more details!
ii	Then there is the issue of the no-standards-standards where we use the average of all the 1, 2, and 4-tones as the standard. These do include some of the tones surrounding these “fake” triggers/tone placements, but given the amount of other “noise” (e.g. changes in tonality and differences in places within the bar) in that standard measure (and also the total number of trials), it shouldn’t affect the stability of this standard measure.
⁃	Due to the above-mentioned noise sources in the no-standard-standards we have therefore decided to use the average of ALL the “other” tones in the no-standard-paradigm as the standard, and not just a subset matching the number of standards in the classical MuMUFE-paradigm.

To-do (due to the above decision and stuff that just hasn’t been fixed yet):
1.	Fix the code by deleting ALL notions of the subset-standards
⁃	And then re-run EVERYTHING!
2.	And then troubleshoot id0001 and id0015!
3.	Combine gradiometers (and more - see point iv. below)

Jan 26, 2018 [meg_pipeline_Mu_ver_2_2.m]:
To do:
1.	Status
2.	Look at the data
3.	Figure for PV (see 1.ii from Dec 20 below)
4.	Future plans

NB! For future reference, data should be accessed with SPM8, but stats should be inspected/corrected with SPM12
Small nb! A checks with Martin Dietz whether non-stationarity should be flagged in SPM12 when correcting the stats-images…
ad 1)	Data status:
i.	SPM has been run all the way thru
ii.	id0001, id0007, and id0015 are still disorderly - i.e., A hasn’t troubleshooted yet why they’re not being processed
iii.	A has NOT checked up on the points (except for number 3) from last meeting (Dec 20), so that would be a good place to start
iv.	Set up SPM stats for gradiometers (log-transform gradiometers? If so, before late baseline-correction; but if possible on the diff wave, then maybe log-transform isn’t necessary)
⁃	NB! The gradiometers need to be combined first
ad 2)	We have 10 mins for this now (hopefully L will soon get her RM VPN set up so that she can do this from home)
ad 3)	2 mins
ad 4)	Date for evening skype-meeting


Dec 20, 2017 [meg_pipeline_Mu_ver_2_2.m]:
7 ASDs (0053 + ) completed after we made the final adjustments to the script last time.
And once Line discovered A’s poor spelling abilities ALL participants (except for id0001 and id0015) are done!
We will try to get the SPM-stats-scripts up and running before we leave today.
Still left to do:
1.	troubleshoot id0001 and id0015
2.	double-check that all the trials that should be discarded are discarded (cf. “notes in the sequence file”)
3.	SPM stats [under way]
4.	[Not relevant anymore] NB! Double-check whether using the exact same random sequence of no-standard-stds for ALL participants generates reliable effects (i.e. what if the sequence differed as an effect of subject ID)
5.	make grandmeans

We discussed the analysis plan. The current paper overview is as follows and the analysis plans are outlined for each paper separately:
1.	“No-standard validation” paper:
i.	[Contrast of interest:] Test for MMNm in all features in both paradigms ONLY for CTRL - using SPM; potentially with supplementary materials/analyses from the more “classical approach” (define SOI and TOI on the basis of previous MuMUFE-MEG studies [NCH + others?]) [NB! Using within-paradigm-stds for each paradigm]
ii.	[Contrast of interest:] Compare MMNm between no-standard and classic MuMUFE for each feature; still using within-paradigm-stds for subtraction, but ALSO comparing the deviants directly which would address the issue of using the same MuMUFE-stds on both paradigms (i.e. would a potential difference between the paradigms be due to the different kind of standards rather than differences in the deviant responses) [NB! New null/equivalence testing possible in SPM? I.e. in order to show that the two paradigms are not “significantly different”, e.g. 10%]
⁃	plotting thoughts: plot difference wave ERFs for both paradigms on top of each other (features separately) from peak channel-pair in each hemisphere - as well as plot-compare deviants directly
iii.	[More validation-like, i.e. pseudo-add-on to (ii)] Compare no-standard-stds and classic-MuMUFE-stds for “validation” of no-standard-stds as stds for subtraction in future no-standard studies [AGAIN new null/equivalence testing necessary]
2.	“ASD no-standard” paper:
i.	[Purely for validation] Test for MMNm in all features in both paradigms for BOTH groups - using SPM [identical to 1.i. except for now both groups]
ii.	[Contrast of interest:] Test for the interaction effect of Group*Paradigm for each feature (this can be done in SPM, though, the potential main effect of Group must be tested independently (i.e. with two-sample t-tests))
iii.	[Contrast of interest:] Test for differences between the two groups in their variances for the deviants (and standards) for each feature (and each paradigm?)


Dec 14, 2017:
Nothing to report - everything’s fine (*cough, cough*)


Dec 7, 2017:
Status meeting (mid-of-the-end-term-evaluation): what to do when - where do we go from here
Outline:
1.	Data processing
2.	Article writing/framing (number of articles)
3.	Time frame - meeting possibilities - communication
Statutes:
ad 1.)	Outstanding issues:
⁃	Troubleshoot 001 and 015
⁃	Check comments in final sequence for ns in terms of whether or not these rejections are all fully integrated in the preprocessing-script
⁃	Decide on which dependent variables to stats on: MMN amplitudes (how to define)? MMN variability (i.e. standard deviation over single trials in the individual - again on amplitude (latency not so optimal))?
⁃	Summary values to be used with mixed models/classic ANOVA
⁃	SPM stats
⁃	MMN definition for ns-paper: use the MuMUFE literature to define either search window or common window for averaging
⁃	The end goal for the proof-of-concept paper is two-fold:
i.	Show that we can elicit significant MMNs with the ns-paradigm
ii.	And that these are not significantly(?) different from MuMUFE-MMNs (using either “equivalence testing” or BFs or the like)
⁃	The end goals for the ASD-CTRL-MMN paper are [MORE WORK TO BE DONE HERE ;)]:
i.	The ultimate original hypothesis: Interaction between Group (ASD vs. CTRL) and Paradigm (with-standard vs. no-standard), so that ASDs would show a larger difference in MMNs between no-standard and with-standard compared to the CTRLs
⁃	This would be supported by the notion that ASDs’ hypothesised reduced priors would be the underlying mechanism behind their hyper-sensitivity, i.e. a reduced ability to use/integrate priors leads to an over-reliance on sensory input/evidence. In this context, that would mean that when the MMN no-standard paradigm doesn’t have a stable standard sound (i.e. the “standard representation” is dependent on extraction of similarity features), the ASDs would process each new sound as a novel rather than in contrast to a build-up of extracted similarities.
ii.	Secondly: There may be a larger variability in the ASDs’ signals (i.e. MMNs) overall, i.e. across paradigms, making it more difficult to 
⁃	This would be supported by the notion that ASDs generally have lower precision weighting (i.e. their priors generation is impaired due to a generally more noisy input signal) - this could be thought-through a bit more along the same lines as in i)
ad 2.)	Get as far in data processing as possible before xmas, since article writing is easier to via email communication
⁃	Regarding article end goals, see above ;p
ad 3.)	As many meetings in December as possible to try to get as far as possible - i.e. both in week 50 and 51
⁃	Expected/wishful outcome of the two meetings in December (both i) and iii) require almost finalised plots already for the meeting next week, otherwise we don’t have much to base our decisions on which we should then finalise at the last meeting):
⁃	Decisions on outcome measures (summary values vs. SPM stats)
i.	regarding the proof-of-concept paper, we will need summary values under all circumstances - cuz that squares with the literature; one option could be to do full analysis in SPM and then for the pedantic old-schoolers report in suppl material that the classic ANOVA-summary-vals-approach show the same
⁃	Finalise preprocessing pipeline (incl. troubleshooting 001 and 015)
⁃	WISHFUL: Decide on how to quantify/look at individual variability


Nov 30, 2017:
Quick report:
⁃	We fixed alternative standard for the ns-paradigm
⁃	NB! We found that ‘labelEpochs’ subfunction in the script only selected standards with values below 19 - this should be “below 20”, and likewise selected pitch deviants with values above 18 (this should be “above 19”) - this shouldn’t have any practical implications (i.e. for the number of relevant trials detected), but it needed to be right.
⁃	We found some comments in the final sequence list for the ns-paradigm for which we have to double-check that the relevant trials/notes are actually removed from the trial lists

Nov 20, 2017:
To do before/during next meeting:
⁃	set up epoching (i.e. re-labelling) so that no-standard-“standards” are epoched as the alternative standards in the ns-paradigm - and this has consequences for some of the downstream functions (weight_contrasts and the like) > contrast two kinds of standards directly, and then also for all the deviants in ns (i.e. two diff-waves for each deviant)
⁃	trouble-shoot 0001 and 0015 
⁃	set spm-stats running
⁃	think about how to set up the variance-analysis coding-wise - perhaps as separate outputs before averaging

Nov 8, 2017:
⁃	L re validation article: There’s a go-signal to publish the controls’ data on the no-standard paradigm separately as a validation of the paradigm. L’s framing: utility of MuMUFE-no_standard is much higher than the “classical” MUFE-no_standard paradigm (Pakarinen et al., 2010) - with the same advantages: short (10 vs. 20 mins), potential to detect auditory profiles (compare with Vuust and other MuMUFE papers + compare with Pakarinen and MUFE papers more generally); and with the added advantages: more ecological valid, somewhat more pleasant (than classical MUFE).
⁃	L re no_standard vs. standard: show that they’re “not different” (A says: equivalence testing or Bayes Factors); make very illustrative figures
⁃	A re individual variation: STD of individual gradiometers and then average two in a pair in order to combine them (most valid cuz the two gradiometers of a pair, in principle, may pick up on different underlying sources); or log-transform RMS values from combined gradiometer pairs and take STD of that (across single trials)
⁃	Maxfilter perhaps fixed.

Oct 25, 2017;
Meeting resume: Based on email from Jesper F re scratch history (which can also be seen via StormDb), it seems that the 160 GB MEG-data disappeared from the scratch-folder around Nov 1, 2016. We will discuss this with Patricia once she’s back from maternity leave - we’re of course convinced that this was not intentional.
Line has looked at different measures of variation (aka. individual variability) and decided on going forward with the most straightforward measure, i.e. standard deviation of the standard and deviant responses.
A further point regarding the current status of the epoching: what should count as the “standard” for calculating the MMN response? The no-standard paradigm in isolation only makes sense if you can use all the non-deviant tones (i.e. tone 1, 2 and 4) to represent the standard. Right now, we’re using the standard-tone 3’s from the with-standard-paradigm as standards for both paradigms.

Next meeting’s agenda: 
⁃	A will look at how to get individual standard deviation measures out of the data (that will hopefully soon be re-preprocessed)
⁃	A will get the maxfilter-bug fixed and thus hopefully get the rest of the script running
⁃	A has a thought on the “find the spurious trigger”-procedure that he *may* find the time to look at
⁃	L will look into what measures are needed for publishing the ‘no standard MuMUFE’ story (i.e., how to show that the two paradigms are similar, and how to compare the two kinds of standards - more?)
⁃	L will check with Peter V how far Kliuchko et al. are in their parallel process
⁃	A will think about potentially doing some sort of source localisation (most likely just dipole fitting) of the MMN (or more likely the deviant response) in the two paradigms


Oct 12, 2017(!);
We met, we talked, and we saw that ALL the scratch data were gone – WTF?! Maxfilter-bit of the “old” (but still most updated) code isn’t running properly. Therefore: A will troubleshoot that bit of the code, so we can get our tsss’ed files back (codewise). A will reach out to Jesper irt what might have happened to our data. And L will look at potential measures of variation within each individual – and then A will say: “I don’t know how to calculate that, but we can do this in stead ;p”.
We’ve cloned Martin D’s “search_db.m”-function (earlier known as “search_database(_filter)”) to the project’s script-folder and will run it directly from there. The function is updated on github: meeg-cfin/stormdb-matlab.

Nov 3, 2014;
Found 'std-rhythm' mislabelled as 'std-rhtythm' in sortConditions. Apparently this has not had any effect on our procession whatsoever - the std-rhythm contrast is still labelled 'std-rhythm' AND it is placed as condition/contrast number 16 (as it should after sortConditions). We suspect that this may be due to the fact that the 15 other conditions/contrasts listed in sortConditions matches the original contrast names perfectly, and hence spm has assumed that the last (unmatched) contrast should be placed at the end. We have now tested this, and this is indeed what happens when applying spm_eeg_sort_conditions. We might add that if the less than the full condlist-1 label is given as input to spm_eeg_sort_conditions, the remaining conditions will be sorted according to their original order in the merged file (an order which is not completely intuitive).
We've updated the script so that the typo is no longer there.
New scripts:
New: "meg_pipeline_Mu_ver1_7.m"
Updated: "meg_pipeline_Mu_func.m" (no longer set up to run the shortened version of the pipeline)

Oct-Nov, 2014:
We've run a bunch of t-tests, both within-group and between-groups. We might update this log at some point.
New scripts
second_level_stats_[conds, diff, group, group_indiv].m
submit_second_level_[conds, diff, group, group_indiv].m

Sep 29, 2014:
Fixed too_many-issue by include .time-check for the event-structures.
Set up the grandmean-scripts. They will hopefully be submitted this afternoon.
New scripts:
"grandmean_mu.m"
"submit_mu_GM.m"

Sep 25, 2014:
We have identified a few more spots where the save-command (saving some error-message + -variables) came after the error-call, hence causing complete confusion. Luckily, we knew to look for such goofs immediately and solved the confusion relatively quickly.
The reason for m1 and m2 returning wrong total numbers of trials after all the irrelevant trials had  been rejected was that the check-routine was severely flawed (basically condition-names and trial numbers were almost identical to the ns-check, which was not right). We have fixed the numbers and names for that check-routine, and things seem to be running now.
Script versions:
New: "meg_pipeline_Mu_ver1_6.m"
Updated: "meg_pipeline_Mu_func.m" (for now, running a slightly shortened initial preprocessing-routine, will be re-updated later)

Sep 24, 2014:
NB! When processing seems to stop for unidentifiable reasons - consider that the function probably threw an error (i.e. at the cluster-kernel level), which can't be seen at the submission level, and hence seems very odd. The way to fix this is to make the function save a spurious variable right before it throws its error.
NEXT, we have now identified WHY it threw this error. We had included a criterion of numCheck == 6 || numCheck == 7, but this ignored slide-trials with potential spurious triggers (because slide-trials normally have only 4 triggers - this, however, crucially depends on the small latency differences in the triggers: for some reason the post-trigger period of 400 ms includes in the event-structure triggers up to 415 ms after the event-trigger, but not triggers 416 ms after the event-trigger; whether this is due to filtering or something else, we don't know at present; an example of the difference between the two can be seen in efspm8_id0001_m1.mat by comparing the event-structures of trials 14 and 15 with those of trials 126 and 127).
To fix this, we simply run the 
nextEv{1}(1).value == ev{1}(1).value && strcmp(ev{1}(1).type, ev{1}(2).type)
criterion on ALL trials, basta. This doesn't seem to take long, processing-wise, so no efficiency is lost with this fix.
Script versions haven't changed.

Sep 15, 2014:
Line's shell on hyades01 (and on all other tiger-licensed machines) now runs bash. Great.
We identified the mAbortMission-variable as the reason for CTRL-m2 and ASD-m2 not getting further in the processing than rrespm8 (i.e. no downsampling nor filtering). Hence the fdrrespm8 in ns in both(?) groups could not find its m1- and m2-correspondents and therefore combineEpochs was not carried out.
It seems something else happened in CTRL-ns, tho (i.e. it didn't even get that far). Perhaps CTRL-ns, -m1 and ASD-m1 did not get past espm8 because there was some problem with save(D), i.e. the analyses were licensed by hojlund, and if some weird authorization/permission mishap happened at stochastic intervals, then hojlund would NOT be able to overwrite any files in gebauer's project (e.g. (re-)save(D) with certain trials marked as bad). It seems that gebauer was not even allowed to save(D) the epoched files - checking the permissions of the newly created files showed that only the User(u) had write-permissions, not the Group(g). However, the User really ought to be gebauer, but perhaps that still creates some sort of conflict when things are processed via the cluster. If we issued chmod g+w * in the relevant folder then hojlund (from isis) was suddenly allowed to save(D).
NB! when checking permissions, the files should be accessed via /scratch1/MINDLAB2011_14-music-autism/MEG/... - and not /projects/MINDLAB2011_14-music-autism/scratch/...
We've added the following two lines prior to every single save(D)-command in the script:
	cmd = sprintf('!chmod g+w %s%s/%s/%s/*',rootPath,groupNames{o},serieNames{h},extName);      % adding write-permissions for the group for all the files in the relevant folder
	eval(cmd); 
We're awaiting the outputs of a new submission of analyses with all the new amendments implemented to see if our changes have had any effects.
Script versions haven't changed.

Sep 12, 2014:
We've looked at the project’s disk usage, at getting both hojlund and gebauer running via CoRD. This has led to the document gen_tips.rtf.
We haven't really changed anything in the script except for the name - this was in order to be able to compare outputs from this running of the analysis to the outputs from the run on May 28/29, 2014. However, we didn't get any outputs when we ran the analysis script this time around. We'll hopefully know more on Sep 15, 2014.
Script versions:
New: "meg_pipeline_Mu_ver1_5.m"
Updated: "meg_pipeline_Mu_func.m"


May, 28, 2014:
We set up the pipeline-script to use the tsss_mc-files (instead of the trans_ds-files). This was for two reasons: (1) Chris B suggested that the trans_default-transformation maybe wasn't so necessary nor so appealing (the fewer the transformations of one's data, the better); and (2) we need to epoch the data PRIOR to downsampling (and filtering).

Hence, we have also completely outcommented the trans_default-section of the pipeline-script.

Furthermore, we've created a downsampling-section (to 250 Hz) and moved the filtering-section (low-pass at 40 Hz). Both now come right after all the epoching/reject-trials-sections, and right before the merging-section.

Script versions:
New: "meg_pipeline_Mu_ver1_4.m"
Updated: "meg_pipeline_Mu_func.m"


May 8, 2014:
rejectEpochs was not catching ALL the fake trials in e.g. id0019_ns. This was due to the fact that we had asked it to search for any epochs with 6 triggers in it (all normal epochs should contain 5 triggers with the present -50 to 400 ms epoching window, see the script for more details on why it's 5 triggers, and not e.g. 6). But we had failed to take the duration/rhythm trials into account. These trials were shorter than the rest (the SOA was 185 ms or something similar), so all normal epochs containing a duration/rhythm trial would have 6 triggers in them, and hence the fake trials would have 7 triggers, and wouldn't be caught by the rejectEpochs-routine. This has been fixed now (cf. line ca. 329).
Next problem is that id0019 won't merge properly. id0001 merges just fine, so troubleshooting continues (in the blind!).
 

May 2, 2014:
Script seems to have stopped after epoching, i.e. before venturing into rejectEpochs. We are trying to debug this issue.
So far we've identified line 317:
D = badtrials(D,:,0); %(tempfix)
as the potential culprit. We introduced this line because an earlier preprocessing run had introduced epoched datasets where all the epoched trials were flagged as bad – we never solved this issue and therefore just fixed it with this tempfix. With the new run (May 1, 2014), we epoched the datasets anew, and we don't know whether the issue persisted, all we know is that the script never made it further into the 'rejectEpochs'-session. We have therefore commented the potential culprit out of the script and rerun the preprocessing.
It seemed to do the trick.


May 1, 2014:
We fixed 'rejectExtraEpocs'-section (ca. lines 516-553) with regard to the check of the total number of trials (i.e. e.g. if ntrials(D) ~= 1004).
We here re-calculated the right numbers (change mainly due to including the "fake" duration deviant and the addition of a "std-rhythm"). And we added the needed comments in this regard.
We then re-identified the 3/4 wrongly placed deviants in the ns-sequence and added documentation about this to the script.
On this, we could consider discarding a few deviant trials from the ns-condition: Here we are thinking of (1) the deviants following immediately after the few wrongly placed ones (see the script for the relevant lines in the ns-sequence); and (2) perhaps the 2 very first repetitions of each deviant since there is no std-lead-in in the ns-sequence.
This has NOT been implemented in the script yet.

We moved 'std-rhythm' in the 'sortConditions'-section (ca. lines 618-642) from 2nd first to last. This was due to some mock-up in the execution of the previous order. We hope this fixed that issue. This should be doublechecked next time.
We therefore also fixed the 'weightEpochs'-section (ca. lines 723-800) accordingly.

Furthermore, we fixed an issue regarding assigning condition-labels (via 'conditions(D)' ) to the first S.label(1:length(condlist(D))) - here we had to replace curly-brackets ({}) around S.label{1:length(condlist(D))} due to the nature of the output from 'conditions(D)' (the output was 16 cells and therefore weren't compatible with the curly-bracket-indexing).

Finally, we also fixed the 'smoothMagn'- and 'smoothGrad'-sections where the path had not been updated since the old runs ('groupNames{o}, serieNames{h}' needed to replace the old 'sprintf('%03d',h)').

We will now submit the full analysis to the cluster. Epoching at -50:400 ms and converting to imgs for 0:300 ms.

Script versions:
New: "meg_pipeline_Mu_ver1_3.m"
Updated: "meg_pipeline_Mu_func.m"



 
 
