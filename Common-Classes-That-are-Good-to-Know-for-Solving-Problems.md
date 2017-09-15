# Table of Contents(currently broken)
[java.text.DecimalFormat and java.math.RoundingMode]( #java.txt.DecimalFormat-and-java.math.RoundingMode)

[java.util.HashMap](#java.util.HashMap)

*Please note that I will be adding a lot more to this list as time goes along(add BigInteger, etc)

Some classes are good to know in Java just for the sake of knowing them. In CodeQuest, it is important to know some classes and their methods that could be used to save a lot of time. Here is a list of the classes that I find very useful and use throughout my solutions.

***
## java.text.DecimalFormat and java.math.RoundingMode
***


Before using these, we must import these into the program: 

`import java.text.DecimalFormat;`

`import java.math.RoundingMode;`

Before talking about how to use RoundingMode we must discuss how we could get it configured for the majority of CodeQuest problems. The RoundingMode class is an enum that can be used with a DecimalFormat object. This is done by using `df.setRoundingMode(RoundingMode.selectEnum);` which sets which type of rounding mode should be used. More information about different types of roundings modes can be found [here](https://docs.oracle.com/javase/7/docs/api/java/math/RoundingMode.html). For the sake of our problems, we will use `RoundingMode.HALF_UP`, since this follows basic rounding rules(if number to the right is greater than 5, round up, while also taking other things into account). 
### Instantiating the DecimalFormat object
In order to have the DecimalFormat class work the way we want it to, we must configure it with a certain pattern. This can be configured with a String in the Constructor of the DecimalFormat class. Characters used to configure the pattern can be found [here.](https://docs.oracle.com/javase/7/docs/api/java/text/DecimalFormat.html). For our sake, we will be using the '#' character and sometimes the '0' character, depending on our problem. 

So when a problem asks for a number rounded to x digits, we want the pattern to match that. For example, in ProblemPacket2015, number 4 wants the decimal to the nearest 1 decimal, including zeros after the decimal. So to instantiate the DecimalFormat properly, we use the pattern "0.0", since this will have any number(including zero) before the decimal, and go up to one decimal place, also including zeros: 

`DecimalFormat df = new DecimalFormat("0.0");`

And don't forget to set the rounding mode:
 
`df.setRoundingMode(RoundingMode.HALF_UP);`

### Using the DecimalFormat object
Using the DecimalFormat object once it is configured it easy. This is done by using the format method:

`df.format(doubleAmt);`

In the Prob04(2015) example mentioned earlier, we can using DecimalFormat to round off our long decimal to one place:

    if(scale.equals("C")){
        //Convert from C to F
        double newTemp = (double)(((9.0/5) * origTempDbl + 0.0) + 32);
        System.out.println(line + " = " + df.format(newTemp) + " F");
    } else{
        //Convert from F to C
        double newTemp = (double)((5.0/9)*(origTempDbl - 32));
        System.out.println(line + " = " + df.format(newTemp) + " C");
    }

## [java.util.HashMap](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html)
***

A full explanation of a HashMap can be found [here](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html). A HashMap is a data structure that is a bit different from others. They have great benefits, but also could have weaknesses. A key and a value system is used, where the key could be considered as an index(in something like an ArrayList). A Hashmap has two data sets, which have each key map to a certain value. For example, if you wanted to count the amount of times the String "Meow" has appeared, you can set the hashmap key to "Meow", and the hashmap value to an integer. Every time "Meow" appeared, that value for that specific key would increment. 

In something like an ArrayList, and index could be used to access elements in that list. With a hashmap, you can't use simple integers for indexes. Instead, you can get a value by using its respective key. For example, if there was a hasmap which mapped Strings to integers, I would retreive an integer using a get method and passing a String as an argument.

A common way to approach hashmaps and their data value could be a bit confusing at first, but as it is practiced more it becomes less and less confusing. The way I use hashmaps to store data is to take that bit of data, and check if it exists in the hashmap(`HashMap.hasKey()`). If it does not, create that key and set a value for it(is dependent upon the problem). If it does, then simply change that key's value appropriately(again, is dependent on what the problem is asking).

Before using the HashMap, make sure to import it:

`import java.util.HashMap;`

## Instantiating a HashMap
Instantiation of a HashMap goes like so:

`HashMap<K,V> map = new HashMap<>();`
Where K is a key, and V is a value for that key.

For example, to instantiate a HashMap to store how many times a String appears, we use a String as the K and an Integer as the V:

`HashMap<String, Integer> mappings = new HashMap<>();`

## Quick example
Before getting into the methods of the HashMap class, we must think about a certain problem and how it can be solved using a hashmap. 

    Consider the following data set: {4, 2, 6, 3, 2, 4, 5, 1},
    the number '4' appears (2) time(s)
    the number '2' appears (2) time(s)
    the number '6' appears (1) time(s)
    the number '3' appears (1) time(s)
    the number '5' appears (1) time(s)
    the number '1' appears (1) time(s)

Notice how it didn't repeat "the number 4 appears (2) time(s)" and "the number (2) appears (2) time(s)", simply because of how the hashmap works. To think through how we can do this using a hashmap, lets go back to the above data set. Looping through the data set, we must **check if the number exists in the hashmap**. If it doesn't, we must **place that number in the hashmap**. If it does, simply **increment value for that given key**. 

Notice how I used bold, as these relate to the methods actually used. 

## HashMap methods
Obviously there are important methods to come along with a HashMap. While there are many, I'm going to list the main ones that I use to solve these problems. In [Prob09(2013)](https://github.com/WarrenHighSchool/CodeQuestProblems/blob/master/src/cq2013/Prob09.java), we have to find mean, median and mode. We will be concentrating on the mode part. On the problem packet, it says that if there are multiple modes, they should be listed as well. We can use a hashmap to keep track of how the numbers and how many times certain specific numbers have appeared. 

# containsKey(K);
This method checks the current hashmap for if that get exists. This corresponds to "check if the number exists in the hashmap". If the hashmap does contain the key, it will return true. If the HashMap does not contain the key, it will return false. For our sakes, we will use !containsKey(k), since we are checking if something doesn't exist in the hashmap. If something doesn't exist(hence the '!'), then we will put something in. 

# put(K, V);
This method essentially puts a key for a value. This corresponds to "place that number in the hashmap" and "increment value for that given key". This is because of how hashmaps work and how using put for an already existing key won't make a new key. Instead, it will change the value for that given key. So when I talk about "place that number in the hashmap", I mean that we know the key doesn't exist in the hashmap, so we make a new key and set it's value. When I talk about "increment value for that given key", what I really mean is grabbing the **value** for that key, and then setting that key to the **value plus one**. 

# get(K);
This method gets whatever value that pertains for a certain key. In order to increment our number, we actually need to get that value for that key first, and set the key's value to that plus one. 


## Example
    for(int i = 0; i < numbers.length; i++){
        if(!modeMap.containsKey(numbers[i])){
            modeMap.put(numbers[i], 0);
        }
        int count = modeMap.get(numbers[i]);
        modeMap.put(numbers[i], count + 1);
    }

In this example, I am looping through the numbers array I created, and I have an empty hashmap named `modeMap`. Remember that the key is going to represent the number, and the value is going to represent how many time that number has appeared. The first thing is to check whether that number exists in the hashmap. If it does not, it will put in a key for that number and a value of 0. This is because in the next bit of code that runs, it increments that. Let's say that the key **does** exist in the hashmap, then it will skip the if statement, and simply increment the number. 

The way that it increments the number is it simply **gets** the value for that key, and then sets that key's value to that number plus one. By doing this, you can effectively **not finished**
