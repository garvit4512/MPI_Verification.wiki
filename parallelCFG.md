The documentation for the ROSE compiler framework can be found here: http://rosecompiler.org/ROSE_UserManual/ROSE-UserManual.pdf

The original implementation was very basic which only worked for two communication calls and used a lot of memory. The latest implementation comments out any code irrelevant to the MPI analysis and adds new variables to the pCFG node for non-deterministic MPI programs.

1) Each pCFG node contains a stack of DataflowNode which helps to run a reachability analysis for non-deterministic programs.
2) A `visited` vector tells which process set Dataflow has been visited, this helps to do dfs on the pCFG graph for the reachability analysis
3) `prev_send` and `prev_recv` are integers which tell the last Send/Recv call that has been matched

The pCFG implementation has two main source files (and headers) which have been extended - pCFG.c and pCFGIterator.c
The important function in pCFG.c is the advanceOut function -
`void pCFGNode::advanceOut(unsigned int pSet)`
This function advances the given process set to the only outgoing descendant of its current dataflow node, and is called whenever a process set is released to progress forward after being blocked on a communication call.

For pCFGIterator.c, there are many functions of interest -

1) `bool pCFGIterator::runAnalysis_pCFG(const Function& func, NodeState* state, pCFG_Checkpoint* chkpt)`
This is the main function for pCFG, it marks the beginning of the pCFG analysis and constructs the pCFG graph for the MPI program.

2) `bool pCFGIterator::filterSendRecv(pCFGNode& pcfgn, set<unsigned int>& blockedPSets, 
                                  set<unsigned int>& sendPSets,
                                  set<unsigned int>& recvPSets,
                                  set<unsigned int>& activePSets,
                                  set<unsigned int>& releasedPSets)`
This function is used to find the MPI_Send and MPI_Recv calls in the MPI program, so that they can be added to the possible matchable sets (sendPSets and recvPsets) and their corresponding processes could be blocked.

3) `bool pCFGIterator::matchSendRecv(pCFGNode& pcfgn,
                                 set<unsigned int>& sendPSets,
                                 set<unsigned int>& recvPSets,
                                 set<unsigned int>& blockedPSets,
                                 set<unsigned int>& activePSets,
                                 set<unsigned int>& releasedPSets)`
This function does the actual matching of the MPI_Send and MPI_Recv calls. It runs a loop over the sendPSets and recvPSets and returns true when a matching is found, releasing the corresponding processes

4) `bool pCFGIterator::matchStar(pCFGNode& pcfgn,
                                 set<unsigned int>& sendPSets,
                                 set<unsigned int>& recvPSets,
                                 set<unsigned int>& blockedPSets,
                                 set<unsigned int>& activePSets,
                                 set<unsigned int>& releasedPSets)`
This function is implemented to support non-determinism. It works similar to `matchSendRecv`, with the difference that it determines the possible matchable calls from the stack information stored for each pCFG node, and returns true if it finds a matching

All the other functions are the same as in the original implementation.