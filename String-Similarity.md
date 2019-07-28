
## Types of Algorithms:

**Edit distance based**<br>
This family of algorithms try to compute the number of operations needed to transform one string into another. More number of operations means less similarity between the two strings. Every index character of the string is given equal importance

**Token-based**<br>
In this category, the expected input is a set of tokens, rather than complete strings. The idea is to find the similar tokens in both sets. More number of common tokens means more similarity between the sets. We can transform a sentence into tokens of words or n-grams characters. Keep in mind that tokens of different length have equal importance.

**Sequence-based**<br>
Here the similarity is a factor of common sub-strings between two strings. The algorithm try to find the longest sequence which is present in both strings, the more of these sequences found, higher is the similarity score. Keep in mind that combination of characters of same length have equal importance.

## Edit Distance based Algorithms

### Hamming distance
This distance is computed by overlaying one string over another and finding the places where the strings vary. In case both strings has different lengths, it will be added some prefix or suffix to the shortest one. The logic is to find the total number of places one string is different from the other. Examples:

```scala
// Case 1
println(hammingDistance("text", "test"))
// 1

// Case 2
println(hammingDistanceNormalized("text", "test"))
// 0.75

// Case 3
println(hammingDistance("arrow", "arow"))
// 3

// Case 4
println(hammingDistanceNormalized("arrow", "arow"))
// 0.4
```

* **Case 1**: The two strings vary only at the 3rd position, so the edit distance is 1.
* **Case 2**: Since we have 4 letters and one is different, only 75% are the same
* **Case 3**: There is only one missing r, but that moved left the rest of the characters, so positions 3rd, 4th and 5th are different. So the distance is 3
* **Case 4**: Only 2 out of the 5 letters of the longest string are the same

**Implementation in Scala**

```scala
  def hammingDistance(str1 : String, str2 : String) : Int = {
    // The difference in length between both strings will represent an initial number of variations
    var diffLength = Math.abs(str1.size-str2.size)

    // To avoid null pointer we need to identify the shortest string
    val (shortStr, longStr) = if(str1.size > str2.size) {
      (str2, str1)
    }else{
      (str1, str2)
    }

    // Now we compare the number of variations between the strings
    for(e <- 0 to shortStr.size-1){
      if(shortStr (e) != longStr (e))
        diffLength += 1
    }

    diffLength
  }
```

### Levenshtein distance

This distance is computed by finding the number of edits which will transform one string to another. The transformations allowed are insertion (adding a new character), deletion (deleting a character) and substitution (replace one character by another). By performing these three operations, the algorithm tries to modify first string to match the second one. In the end we get a edit distance. 

Examples:

>> textdistance.levenshtein('arrow', 'arow')
1
>> textdistance.levenshtein.normalized_similarity('arrow', 'arow')
0.8
As evident, if we insert one ‘r’ in string 2 i.e. ‘arow’, it becomes same as the string 1. Hence, the edit distance is 1. Similar with hamming distance, we can generate a bounded similarity score between 0 and 1. The similarity score is 80%, huge improvement over the last algorithm.


Source: https://itnext.io/string-similarity-the-basic-know-your-algorithms-guide-3de3d7346227