Why would we add weights to the computation?

* Spell correction: Some letters are more likely to be mistyped than other
* Biology: certain kinds of deletions or insertions are more likely than others
	
For example, a confusion matrix for spelling errors:

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd1.png" alt="wmd1" width="600"/>

<u>**Why sequence aligmnet in biology?**</u>

* Comparing genes or regions from different species
  * Finding important regions
  * Determining function
  * Uncover evolutionary forces
* Assembling fragments to sequence DNA
* Compare individuals to look for mutations

<u>**Aligment in two fields**</u>

* In Natural Language Processing
  * We generally talk about distance (minimized)
    * And weights
* In Computational Biology
  * We generally talk about similarity (maximized)
    * And scores
		
<u>**The needleman-wunsch Algorithm**</u>

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd2.png" alt="wmd2" width="600"/>

Where d is the cost for deletion and insertion, and s the cost for substitutions.

In Biology we have a negative cost for things that need to be changed, and a positive cost for things that match

<u>**A variant of the basic algorithm**</u>

Maybe it is OK to have an unlimited # of gaps  in the beginning and the end. 

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd3.png" alt="wmd3" width="600"/>

If so, we don't want to penalize gaps at the end.

The changes in the algorithm are mostly to remove the penalization at the beginning. So we can start our path at a random point.

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd4.png" alt="wmd4" width="300"/>

And for termination, instead of looking for the right bottom corner, we look for a place where we have a maximum value.

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd5.png" alt="wmd5" width="300"/>

<u>**Graphical comparison between both algorithms**</u>

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd6.png" alt="wmd6" width="600"/>		

<u>**Local Alignment Problem**</u>

Given two strings

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd7.png" alt="wmd7" width="600"/>		
		
Find the substrings x' and y' whose similarity (optimal global alignment value) is maximun

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd8.png" alt="wmd8" width="600"/>

<u>**The Simth-Waterman algorithm**</u>

Idea: Ignore badly aligning regions

Modifications to Needleman-Wunsch:

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd9.png" alt="wmd9" width="400"/>
							
By adding the option of 0, we let ourself to start all over again from 0 if things are very different

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd10.png" alt="wmd10" width="400"/><br>

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd11.png" alt="wmd11" width="600"/>

Example

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd12.png" alt="wmd12" width="600"/>

We fill the matrix following the algorithm, and we see two cells with maximun distance, to trace back from

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd13.png" alt="wmd13" width="600"/>

So for each case

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd14.png" alt="wmd14" width="600"/>

And for the other one

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/wmd15.png" alt="wmd15" width="600"/>
