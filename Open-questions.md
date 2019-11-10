Questions that might be important and require some analysis.

# What is a realistic update payload distribution? 

At the moment we're using ad-hoc values for:
  - update payload ratio (vs. other types of payload, such as UTxO)
  - commit to reveal payload
  - reveal to vote payload

Are the ad-hoc values good enough for testing purposes, or do we need to find values that would resemble an actual distribution of update payload?

# Do we need to model the __liveness__ assumption of the underlying protocol? 

That is, do we need to model the fact that honest party votes will be eventually committed to the chain. Or is this implicit once we start generating votes uniformly distributed over all the parties (honest and otherwise) 

# What is a realistic distribution for empty blocks?

We currently generate empty blocks as frequently as empty traces are generated (about 5% of the time). Is this fine, or do we need to tune the ratio of empty blocks?