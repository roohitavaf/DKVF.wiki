Welcome to the Distributed Key-Value Framework!


# **Why DKVF?** 
DKVf is mainly designed to help researchers working on distributed data stores to investigate the effect of a given consistency protocol on the performance of the system. It comes with a toolset that makes performing experiments easy for the researcher. 

# **DKVF Design Goal**
We designed DKVF to help protocol designers to only focus on their high-level protocols. Our main goal is to provide a framework that lets researcher in this field implement a prototype of their system by writing a minimal piece of code that is very close to the pseudo codes that they publish in their paper. To see an example of such protocols you can refer to the following papers: 
* Roohitavaf, Mohammad, Murat Demirbas, and Sandeep Kulkarni. "CausalSpartan: Causal Consistency for Distributed Data Stores using Hybrid Logical Clocks." Reliable Distributed Systems (SRDS), 2017 IEEE 36th Symposium on. IEEE, 2017.
* Du, Jiaqing, et al. "Gentlerain: Cheap and scalable causal consistency with physical clocks." Proceedings of the ACM Symposium on Cloud Computing. ACM, 2014.
* Lloyd, Wyatt, et al. "Don't settle for eventual: scalable causal consistency for wide-area storage with COPS." Proceedings of the Twenty-Third ACM Symposium on Operating Systems Principles. ACM, 2011.

Typically, researcher represents their protocol using an _event-driven_ approach. This is the easiest way to express a consistency protocol for distributed data stores. DKVF lets researchers code their prototype in the exact same event-driven approach.  

# **DKVF Paper**
The documentation of DKVF is a work in progress. We will add more tutorial here soon including instructive videos. In addition, you can refer to the DKVF paper at https://arxiv.org/abs/1801.05064. 
