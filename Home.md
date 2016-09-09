# SUPERVASION
## Knowledge Acquisition by Abduction for Skills Monitoring: Application to Surgical Skills

In this GitHub entry, we present some features related to the work sent to the ILP congress (26th International Conference on Inductive Logic Programming) that holds in London in September of 2016. This entry shows some of the experiments not included in the paper because of the lack of space. Besides, we have included the Narrative used in the experiments as well as the code in XHAIL used in the experiments.

The files related to the XHAIL code used in the experiments are: 

* Scenario A.lp: that contains the XHAIL code of the Scenario A.
* Scenario B.lp: that contains the XHAIL code of the Scenario B.

Both files contain: the narrative, the Event Calculus dialects and the examples of high-level fluents used to acquire knowledge. 

Besides, it can be also find graphs that show the events and fluents presents in the narrative of the examples. The experiments shown in this entry are wider than the ones explained in the paper sent to ILP 2016. The paper only contains the experiments with the tool _i1_ during the first clip_object sequence. However, this entry shows the experiments done with both tools (_i1_ and _i2_) in a complete sequence: the tool _i1_ takes one bead from bin _g1_ and leaves it in the second bin _g2_ and, then, the second tool _i2_ takes that bead from the second bin _g2_ and leaves it in the first bin. This full sequence can be observed as high-level fluents in blue in the graphs Scenario_A_fluent_graph.pdf (for Scenario A -see Figure 1-) and Scenario_B_fluents.pdf (for Scenario B -see Figure 2-).

![Fluents in scenario A](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_A.png)
_Figure 1.- Low-level (in black) and high-level (in blue) fluents of Scenario A._

![Fluents in Scenario B](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_B.png)
_Figure 2.- Low-level (in black) and high-level (in blue) fluents of Scenario B._

From Scenario A, the knowledge acquisition process learned the initiatesF/2 and terminatesF/2 as:

    initiatesF(clip_object(i1,o1),T) :- holdsAt(open(i1),T), holdsAt(in5(i1,g1),T).
    terminatesF(clip_object(i1,o1),T) :- holdsAt(waiting(i1),T), holdsAt(in5(i1,g2),T).
    initiatesF(clip_object(i2,o1),T) :- holdsAt(open(i2),T), holdsAt(in5(i2,g2),T).
    terminatesF(clip_object(i2,o1),T) :- holdsAt(waiting(i2),T), holdsAt(in5(i2,g1),T).

On the other hand, from Scenario B, the knowledge acquisition process learned the initiatesF/2 and terminatesF/2 of the high-level fluents as:

    initiatesF(clip_object(i1,o1),T) :- holdsAt(in5(i1,g1),T), not holdsAt(towards(i1,g1),T).
    terminatesF(clip_object(i1,o1),T) :- holdsAt(in5(i1,g2),T), not holdsAt(towards(i1,g2),T).
    initiatesF(clip_object(i2,o1),T) :- holdsAt(in5(i2,g2),I1), holdsAt(in5(i1,g2),T), 
         not holdsAt(towards(i1,none),T), not holdsAt(towards(i2,none),T).
    terminatesF(clip_object(i2,o1),T) :- holdsAt(in5(i2,g1),T), not holdsAt(towards(i2,none),T).

If we apply the rules learned in Scenario B to recognise high level fluents in Scenario A we obtain:

![Scenario A with band detection](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_A_detect.png)
_Figure 3.- Initial and ending points of the fluent clip object/2. As can be seen, the InitiatesF/2 and TerminatesF/2 are inside of the corresponding temporal windows (vertical red bars)._

However, if we apply the rules learned in Scenario A to recognise high level fluents in Scenario B we obtain:

![Scenario B with band detection](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_B_detect.png)
_Figure 4.- Initial and ending points of the fluent clip object/2 (vertical red bars). As can be seen, one InitiatesF/2 has not got associated any temporal window._

As Figure 4 shows, the initiatesF(clip_object(i2,o1),T) is not detected in Scenario B using the knowledge acquired in Scenario A. This is because the initiatesF/2 learned in Scenario A requieres that the tool _i1_ is present in bin _g2_ (in5(i1,g2)) meanwhile tool _i2_ is picking up the bead _o1_ from the bin _g2_. Something that does not happen in Scenario B where the execution is "cleaner". Asked the expert on the subject, they assert that this circumstance is not usual (this happens because in the Scenario A tool _i1_ is helping tool _i2_ to pick up the bead). If we remove the mentioned requirement, the new learned rules are:

    initiatesF(clip_object(i1,o1),T) :- holdsAt(in5(i1,g1),T), not holdsAt(towards(i1,g1),T).
    terminatesF(clip_object(i1,o1),T) :- holdsAt(in5(i1,g2),T), not holdsAt(towards(i1,g2),T).
    initiatesF(clip_object(i2,o1),T) :- holdsAt(in5(i2,g2),I1), not holdsAt(towards(i1,none),T),         
         not  holdsAt(towards(i2,none),T).
    terminatesF(clip_object(i2,o1),T) :- holdsAt(in5(i2,g1),T), not holdsAt(towards(i2,none),T).

If we apply these new rules learned from Scenario A to detect high-level fluentes in the Scenario B, we obtain:

![Scenario B with band detection and acquired knowledge supervised by experts](https://github.com/cmonserr/SUPERVASION/blob/master/figures/Scenario_B_detect_modif.png)
_Figure 5.- Initial and ending points of the fluent clip object/2. This is the same graph as the one shown in Figure 4. Nevertheless, in this case, the acquired knowledge modified by the experts is used instead. As can be seen, both endings of the high-level fluents clip_object/2 are detected: they are inside of the corresponding temporal windows._

In addition, the rules modified by the experts are very similar to the rules learned by the system in the Scenario B. In fact, they can be generalised as:

    initiatesF(clip_object(V1,V2),V5):-holdsAt(in5(V1,V3),V5), instrument(V1), 
         target(V3), time(V5).
    terminatesF(clip_object(V1,V2),V5):-holdsAt(in5(V1,V3),V5), instrument(V1), 
         target(V3), time(V5).

These are the rules that can be obtained if we take all the examples together and try to learn general rules for initiatesF/2 and terminatesF/2 using XHAIL. To do that, it is compulsory the use of weights in the examples in order to avoid the overfitting to them that prevents obtaining an answer.