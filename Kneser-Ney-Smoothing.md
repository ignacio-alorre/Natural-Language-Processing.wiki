<u>**Absolute Discounting Interpolation**</u>

If we compare the two values of ```c``` obtained so far, we can see there is a difference of around 0.75 units

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/gts9.png" alt="gts9" width="400"/>

* We could save ourselves some time and just subtract 0.75 or some constant ```d``` to the original value of ```c```. Now would could write the probability of getting a word based on the previous word as:

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/kns1.png" alt="kns1" width="400"/>

* Maybe keeping a couple of extra values of d for counts 1 and 2

* But should we really just use the regular unigram P(w)? 

<u>**Kneser-Ney Smoothing**</u>

* Better estimate for probabilities of lower-order unigrams.
  * Let's use an example with the Shannon game, where we need to guess one word based on the previous word:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*I can't see without my reading ________________________?*
  * Problem "Francisco" is a more common unigram than "glasses", but makes less sense in this context.
  * ... but "Francisco almost always follows "San"

* The unigram is useful exactly when we haven't seen this bigram!
* Instead of P(w): "How likely is w"
* Pcontinuation(w): "How likely is w to appear as a novel continuation?"
  * For each word, count the number of bigrams types it completes
  * Every bigram type was a novel continuation the first time it was seen. We add the cardinality => how many words occurred before *this* word

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/kns2.png" alt="kns2" width="400"/>

* How many times does w appear as a novel continuation
* Normalized by the total number of word bigram types

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/kns3.png" alt="kns3" width="500"/>

* Alternative metaphor: The number of # of word types seen to precede w
* Normalized by the # of words preceding all words:

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/kns4.png" alt="kns4" width="500"/>

* For this reason, a word (Francisco) occurring in only one context (San) will have a low continuation probability.

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/kns5.png" alt="kns5" width="500"/>

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/kns6.png" alt="kns6" width="500"/>

The value of λ is giving by:
* The normalized discount
* The number of word types that can follow wi-1 = # of word types we discounted = # of times we applied normalized discount

<u>**Kneser-Ney Smoothing: Recursive formulation**</u>

<img src="/ignacio-alorre/NaturalProcessingLanguage/blob/master/_Images/TextClass/kns7.png" alt="kns7" width="500"/>