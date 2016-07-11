# SUPERVASION
## Knowledge Acquisition by Abduction for Skills Monitoring: Application to Surgical Skills

In this GitHub entry, we present some features related to the work sent to the ILP congress (26th International Conference on Inductive Logic Programming) that holds in London in September of 2016. This entry shows some of the experiments not included in the paper because of the lack of space. Besides, we have included the Narrative used in the experiments as well as the code in XHAIL used for the experiments.

The files that can be found in this entry are the code in XHAIL used in the experiments: 

* fifteenth_approx.lp: that contains the XHAIL code of the scenario B.
* real_events.pdf: a graph that shows the low-level events contained in the narrative of the scenario B.

Besides, it can be also find graphs that show the events and fluents presents in the narrative of the examples. The experiments shown in this entry are wide than the ones explained in the paper sent to ILP 2016. The paper only contains the experiments with the tool _i1_ during the first clip_object sequence. However, this entry shows the experiments done with both tools (_i1_ and _i2_). 

3.- real_fluent_graph.pdf: a graph that shows the low-level fluents (in black) and high-level fluents (blue) contained in the narrative and the examples provided in scenario B.

4.- real_fluent_graph_detect.pdf: a graph that shows the vertical bands that are the temporal windows for the initiatesF/2 (the left one in each high-level fluent) and for the terminatesF/2 (the right one in each high-level fluent) obtained from the rules learned in scenario A.

5.- synthetic_events.pdf: a graph that shows the low-level events contained in the narrative of the scenario A.

6.- synthetic_fluents.pdf: a graph that shows the low-level fluents (in black) and high-level fluents (blue) contained in the narrative and the examples provided in scenario A.

7- synthetic_fluents_detect.pdf: a graph that show the vertical bands that are the temporal windows for the initiatesF/2 (the left one in each high-level fluent) and for the terminatesF/2 (the right one in each high-level fluent) obtained from the rules learned in scenario B.

8.- synthetic_fluents_detect_mod.pdf: the same graph that synthetic_fluents_detect.pdf shows but removing the presence of the tool i1 from bin g2 in the rules learned from scenario B. This rule modification has suggested by experts and demonstrates the easy supervision of the learning and ease modification of the fules learned. Modification done by experts without deep knowledge in computer programming.