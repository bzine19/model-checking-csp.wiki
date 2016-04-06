Welcome to the model-checking-csp wiki!
Kripke structure can express with a natural manner the true concurrency execution of actions
and Labeled Transition system can express only interleaving. A direct translation of labeled
transition system to Kripke structure lack the information of true concurrency . An extension of
labeled transition system with a set of actions on transition instead of a single action can express
a natural transformation to Kripke structure without loss of information.  this compiler
show that this model can express true concurrency furthermore implement an operational
semantics to translate a subset of CSP to this last.


author : bounab zine el abidine
email : bzine19@yahoo.fr

https://github.com/bzine19/model-checking-csp

----------------------This program has been developped for showing the feasibility of our operational semantics only------------------------

This compiler was developped using gentle :http://gentle.compilertools.net/index.html

system requirement :
1- Ubuntu 12.04 or later
2-dotty http://www.graphviz.org/

for compiling :

in terminal session :

./csp filename

dot -Tjpg out.s -o out.jpeg


example : 

./csp testsimple1

dot -Tjpg out.s -o out.jpeg
