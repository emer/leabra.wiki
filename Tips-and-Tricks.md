Leabra Tips and Tricks

## Model doesn't exhibit replicable behavior under repeated testing

* Most likely cause: the exact scaling of synaptic weight strengths depends on average activity over sending layer, and this is updated as the network runs.  So even when learning is completely off, and nothing is changing, this overall weight scaling can be changing, leading typically to small differences in performance.

* To prevent this problem, set `Layer.Inhib.ActAvg.Fixed = true`, and set `Layer.Inhib.ActAvg.Init = <reasonable avg act>` where the reasonable avg act can be obtained by looking at the last column in `Layer.Pools[0]` which has the `ActPAvgEff` value which is used for scaling, after running the model for a bit so it reflects a reasonable number.
