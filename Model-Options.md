### Model Options



***

_Option 1: Statistical Model_


* We create a dataset of variables **x**, which are attributes associated with a specific content id. For instance: 

Popularity Score | Location | Content Size

* To these variables *x *we associate some variable **y**, which is the _label_, the value we are trying to predict. This could correspond to the number of coins gained in a week from hosting content with attributes **x**. We then create pairs of (**x**,**y**) variables.  From this we can fit some statistical model to predict **y** when receiving new attributes **x**. We then weight the probability of selecting some content for a miner by the predicted *y*, that way unpopular content still finds some hosts but _most_ of the time popular content is linked to a miner. 
* Consider for example if the miner has the option of hosting content A, B and C with associated **y** predictions 1000, 500, 10. We would link content A 1000 / (1000 + 500 + 10) = 66% of the time to miners. 
* The alternative is to always serve the content with the highest predicted label **y**
* Architecture: This option requires a modular architecture with a python service communicating with the JS node: (Node) ↔ (Python), where the arrows from the Node to Python Service represent the node sending new data **x** for the model, hosted in the python service, to make a prediction *y* on. The model then picks a content i.d and sends it back to the node (represented by the arrow from the Python Service to the node), which itself then connects this content to a miner . 
* Pros: 
    * Allows for a statistical model to automatically infer which attributes **x** are important. We can throw more and more attributes at it, retrain it, and it will adapt accordingly. As such it can learn and grow automatically as we gather more information.
    *  It allows us to directly optimise for a label **y**. 
    * Architecture is modular so we can just swap out models as we iterate and improve on them. 
* Cons: 
    * Oftentimes picking *y* can be more difficult than one thinks. Do we want to predict the number of filecoins gained after a week, after a month, or even a year ? Or rather do we just want to predict a binary variable where we predict whether the gains from hosting the content are larger than the cost of hosting it, i.e would a miner profit from hosting this content or lose money ? 
    * We need to collect a dataset. 
    * Model development and _maintenance_ can be tricky for people unfamiliar with data-science. Notably statistical models can be notoriously hard to debug and can fail in strange ways. 
    * Modular architecture increases number of possible failures and bugs. 
    * Increases latency in connecting a client to content.


***


_Option 2: Rule based_


* We use common sense to create a rule-based approach. Again, consider the following attributes *x *associated with a content id: 

Popularity Score | Location | Content Size

    * Let’s say we decide as a team that we value content with high popularity scores the _most_.
    * We first rank content by their popularity scores. 
    * If the top content ids have identical popularity scores we then rank by the content’s location. For example we prioritise content that is closer to the miner. 
    * Finally if some content ids still have equal rank we then sort by content size, prioritising smaller content. 
    * If we end up with content that is equal on all attributes we can then select from the remaining content ids at random. 

* This is broadly equivalent to creating a score of the form α*(Popularity Score) + β*(Location) + γ*(Content Size) where we hardcode and tune the parameters α,β,γ. We could then use this score to rank content. 

* Architecture: Unlike Option 1, this wouldn't require a specialised architecture and rules could be hardcoded in the JS node. As we collect more attributes **x** we can then debate internally whether we want to add new rules based on this attribute. 

* Pros: 
    * Easy to implement and debug. 
    * Fast to run. 
    
* Cons: 
    * Based off of intuition.
    * Requires hand-picking attributes **x** which we believe are important. Statistical models learn on their own which **x** are important.
    * Hard to finetune. 
 





