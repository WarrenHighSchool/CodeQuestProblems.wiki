Welcome to the CodeQuestProblems wiki!

[CodeQuest Main Website](http://www.lockheedmartin.com/us/who-we-are/community/codequest.html)
# Strategy For Solving CodeQuest Problems:

## Understanding How Problems Are Given and Must Be Solved 
All CodeQuest problems have you read from an input file, and get a certain output(which is created from your code). You can do this either using a `BufferedReader` or a `Scanner`. For my problems, I use a `BufferedReader`to read and parse through input files in my solutions. Each problem is unique to how you must read the input file, but all problems that are past the year 2015 always have the amount of test cases as the first line in the text file. Test cases must be looped through, and generally data from one test case will have no correlation to a different test case. Also, since the BufferedReader sequentially reads line, one must be careful to use loops to call br.readLine() properly.
### The BufferedReader Class
Docs for the BufferedReader class can be found at ([BufferedReader docs](https://docs.oracle.com/javase/7/docs/api/java/io/BufferedReader.html)). Each problem must have an import for both the `BufferedReader` class and the `FileReader` class: 

    import java.io.BufferedReader;
    import java.io.FileReader;

****In order for `IOException` and `FileNotFoundException` to be thrown, either they have to be declared after the header for `main`, or a try-catch method must be used. Refer to the exception throwing wiki for details.

To instantiate a `BufferedReader` instance, we do the following(assuming there is a String variable named filePath properly pointing to the input file)

    BufferedReader br = new BufferedReader(new FileReader(filePath));

### Integer.parseInt() and Double.parseDouble()
The `BufferedReader` always returns a String of what is read, but in a lot of instances, we need an actual integer or double value. If the string value read contains only numbers, we can convert to what we need:

    //Convert from String to int 
    //Read line
    String inLine = br.readLine(); //Contains value that is only integer. For example: "4"
    //Convert to int 
    int testCases = Integer.parseInt(inLine);
    
    //Convert from String to double
    //Read line 
    String inLine = br.readLine(); //Contains value that is a number. For example: "3.14"
    //Convert to double
    double inValue = Double.parseDouble(br.readLine());
which can overall be shortened to: 

    int testCases = Integer.parseInt(br.readLine());
and 

    double inValue = Double.parseDouble(br.readLine());