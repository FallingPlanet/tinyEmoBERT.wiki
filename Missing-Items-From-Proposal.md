Things missing from the Project Proposal:

1: I failed to take into account that we also need to include the time required to tokenize any input into the model since BERT models require tokenized input. This means that we must add the time taken to tokenize each input and how long it takes to run predictions on it.

2: If we fall short of speed requirements we could run the model using MOJO, since even a simple port from python to mojo brings a speedup, we may perform a simple port of the model in general if time permits.