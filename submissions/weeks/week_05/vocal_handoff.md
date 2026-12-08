# HANDOFF — ButterflAI Week 5: Neural fields

I completed the Week 5 notebook and ran the CPU `taste` profile. I compared three neural variants with the Week 4 parametric champion over \(s\in[-6,11]\) years, keeping the emission rule and integration mesh fixed. Each fold excluded the scored cycle from its warm-start fit and neural training. I chose the official epoch budgets without using the scored cycles and ran the checkpoint leakage diagnostic separately.

| My prediction | What the run showed |
|---|---|
| The neural field would score higher in sample. | **Wrong.** FiLM scored **3.409 lower** than the champion at its chosen budget. |
| Held-out scores would be about the same. | **A provisional tie under my seed-spread rule.** FiLM averaged **−4.066** relative to the champion, within the **4.437** seed spread measured on cycle 18. The champion still scored higher on both wings: **−2.076** on 18N and **−6.056** on 19N, expressed as neural minus champion. |
| Concatenation would be the best neural variant. | **Wrong.** FiLM led concatenation by **19.615** on held-out scores. |
| Letting the scored wing pick its checkpoint would add about **+0.300**. | **Right direction, wrong size.** On the same training run, it inflated the reported score by **+2.810**. |

All score differences are in **nats per hemicycle-year**.

The revised plots show the fold-specific Week 3 warm-start belt, the parametric champion, and the learned FiLM ridge. FiLM mostly followed the starting belt through the middle of both cycles and reached lower latitudes late in the window. Before interpreting the sharp early jump on 18N, I’d check the predicted event rate there: a ridge can jump even when the field is weak across all latitudes.

**What I’m carrying forward:** FiLM changed the ridge without improving held-out event predictions in this run. The result covers only two northern wings, and their observed events were used to align their clocks. Next I’d repeat the comparison on the full development profile to see whether the ranking holds across more cycles and both hemispheres. Cycles 16, 20, and 22 remain sealed.
