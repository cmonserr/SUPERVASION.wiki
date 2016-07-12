# SUPERVASION
## Knowledge Acquisition by Abduction for Skills Monitoring: Application to Surgical Skills

In this GitHub entry, we present some features related to the work sent to the ILP congress (26th International Conference on Inductive Logic Programming) that holds in London in September of 2016. This entry shows some of the experiments not included in the paper because of the lack of space. Besides, we have included the Narrative used in the experiments as well as the code in XHAIL used in the experiments.

The files related to the XHAIL code used in the experiments are: 

* fifteenth_approx.lp: that contains the XHAIL code of the Scenario B.
* ninth_approx.lp: that contains the XHAIL code of the Scenario A.

Both files contain: the narrative, the Event Calculus dialects and the examples of high-level fluents used to acquire knowledge. 

Besides, it can be also find graphs that show the events and fluents presents in the narrative of the examples. The experiments shown in this entry are wider than the ones explained in the paper sent to ILP 2016. The paper only contains the experiments with the tool _i1_ during the first clip_object sequence. However, this entry shows the experiments done with both tools (_i1_ and _i2_) in a complete sequence: the tool _i1_ takes one bead from bin _g1_ and leaves it in the second bin _g2_ and, then, the second tool _i2_ takes that bead from the second bin _g2_ and leaves it in the first bin. This full sequence can be observed as high-level fluents in blue in the graphs real_fluent_graph.pdf (for Scenario A -see Figure 1-) and synthetic_fluents.pdf (for Scenario B -see Figure 2-).

![Fluents in scenario A](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_A.png)
_Figure 1.- Low-level (in black) and high-level (in blue) fluents of Scenario A._

![Fluents in Scenario B](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_B.png)
_Figure 2.- Low-level (in black) and high-level (in blue) fluents of Scenario B._

From Scenario A, the knowledge acquisition process learned the initiatesF/2 and terminatesF/2 as:

    initiatesF(clip_object(i1,o1),V1):-holdsAt(in5(i1,g1),V1),time(V1).
    terminatesF(clip_object(i1,o1),V1):-holdsAt(in5(i1,g2),V1),time(V1).
    initiatesF(clip_object(i2,o1),V1):-holdsAt(in5(i1,g2),V1),holdsAt(in5(i2,g2),V1),time(V1).
    terminatesF(clip_object(i2,o1),V1):-holdsAt(in5(i2,g1),V1),time(V1).

On the other hand, from Scenario B, the knowledge acquisition process learned the initiatesF/2 and terminatesF/2 of the high-level fluents as:

    initiatesF(clip_object(i1,o1),V1):-holdsAt(in5(i1,g1),V1),time(V1).
    terminatesF(clip_object(i1,o1),V1):-holdsAt(in5(i1,g2),V1),time(V1).
    initiatesF(clip_object(i2,o1),V1):-holdsAt(in5(i2,g2),V1),time(V1).
    terminatesF(clip_object(i2,o1),V1):-holdsAt(in5(i2,g1),V1),time(V1).

If we apply the rules learned in Scenario B to recognise high level fluents in Scenario A we obtain:

![Scenario A with band detection](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_A_detect.png)
_Figure 3.- Initial and ending points of the fluent clip object/2. As can be seen, the InitiatesF/2 and TerminatesF/2 are inside of the corresponding temporal windows (vertical bands)._

However, if we apply the rules learned in Scenario A to recognise high level fluents in Scenario B we obtain:

![Scenario B with band detection](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_B_detect.png)
_Figure 4.- Initial and ending points of the fluent clip object/2. As can be seen, one InitiatesF/2 has not got associated any temporal window._

As Figure 4 shows, the initiatesF(clip_object(i2,o1),T) is not detected in Scenario B using the knowledge acquired in Scenario A. This is because the initiatesF/2 learned in Scenario A requieres that the tool _i1_ is present in bin _g2_ (in5(i1,g2)) meanwhile tool _i2_ is picking up the bead _o1_ from the bin _g2_. Something that does not happen in Scenario B where the execution is "cleaner". Asked the expert on the subject, they assert that this circumstance is not usual (this happens because in the Scenario A tool _i1_ is helping tool _i2_ to pick up the bead). If we remove the mentioned requirement, the new learned rules are:

    initiatesF(clip_object(i2,o1,g2,g1),V1):-holdsAt(in5(i2,g2),V1),time(V1).
    terminatesF(clip_object(i2,o1,g2,g1),V1):-holdsAt(in5(i2,g1),V1),time(V1).

If we apply these new rules learned from Scenario A to detect high-level fluentes in the Scenario B, we obtain:

![Scenario B with band detection and acquired knowledge supervised by experts](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_B_detect_modif.png)
_Figure 5.- Initial and ending points of the fluent clip object/2. This are the same graph as the one shown in Figure 4. Nevertheless, in this case, the acquired knowledge modified by the experts are used instead. As can be seen, both endings of the high-level fluents clip_object/2 are detected (they are inside of the corresponding temporal windows)._


3.- real_fluent_graph.pdf: a graph that shows the low-level fluents (in black) and high-level fluents (blue) contained in the narrative and the examples provided in scenario B.

4.- real_fluent_graph_detect.pdf: a graph that shows the vertical bands that are the temporal windows for the initiatesF/2 (the left one in each high-level fluent) and for the terminatesF/2 (the right one in each high-level fluent) obtained from the rules learned in scenario A.

5.- synthetic_events.pdf: a graph that shows the low-level events contained in the narrative of the scenario A.

6.- synthetic_fluents.pdf: a graph that shows the low-level fluents (in black) and high-level fluents (blue) contained in the narrative and the examples provided in scenario A.

7- synthetic_fluents_detect.pdf: a graph that show the vertical bands that are the temporal windows for the initiatesF/2 (the left one in each high-level fluent) and for the terminatesF/2 (the right one in each high-level fluent) obtained from the rules learned in scenario B.

8.- synthetic_fluents_detect_mod.pdf: the same graph that synthetic_fluents_detect.pdf shows but removing the presence of the tool i1 from bin g2 in the rules learned from scenario B. This rule modification has suggested by experts and demonstrates the easy supervision of the learning and ease modification of the fules learned. Modification done by experts without deep knowledge in computer programming.