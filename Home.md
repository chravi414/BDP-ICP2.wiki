## Welcome to the BDP-ICP2 Word Count using Hadoop Map Reduce wiki!

### Task 1 : Counting the frequency of words in the given input with MapReduce algorithm

Built a jar file for the wordcount java class and run on the input file stored in hadoop file system using the below hadoop jar command.

     `hadoop jar WordCount.jar WordCount user/cloudera/wordcount/input/sample.txt user/cloudera/wordcount/totalcount/`
    
![word count](https://github.com/chravi414/BDP-ICP2/blob/master/output/wordcount.png)

### Task 2: Counting the frequency of words in given text file that starts with letter ‘a’

In this we filtered out the words in the Mapper function with a condition check that the word starts with 'a' and followed the same procedure as in task 1.
 

     `hadoop jar WordCountALetter.jar WordCountALetter user/cloudera/wordcount/input/sample.txt user/cloudera/wordcount/wordcountletter/`
    
![Word letter count](https://github.com/chravi414/BDP-ICP2/blob/master/output/wordcountletter.png)

### Task 3: Determine the prime number in input and print number only once

`hadoop jar PrimeNumber.jar PrimeNumber user/cloudera/wordcount/input/numbers_input.txt user/cloudera/wordcount/prime/`

    ![Prime Number](https://github.com/chravi414/BDP-ICP2/blob/master/output/wordcountletter.png)
