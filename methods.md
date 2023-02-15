## is_toxic 
Identifies toxicity in a text

**params**:

texr (str): text

**return**: 

bool - True if is toxic text, False otherwise

## get_mat
Counting swear words

**param**: 

text: The text to be parsed is given as str. Can be any length

**return**: 

tuple: Returns a tuple. The first cell of which contains the number of swear words,
                                    in the second - the percentage of swear words in the text
                                    and in the third - a lot of swear words.

## emotion

Identifies emotions in text

**params**:

text (str): text

**return**: 

dict: dict of emotions and their confidence 
