# BufferedReader Throws
The BufferedReader has two exceptions that must be able to be thrown. By default, they aren't, giving you a compile error. The two exceptions for the BufferedReader that must be thrown are the `IOException` and `FileNotFoundException`.
## Impletenting Throws for BufferedReader 
While there may be more ways to throw these exceptions, these are the two that I have come across and use regularly:
### Try-Catch Method
This is the method I used to solve these CQ problems. The try-catch method simply wraps whatever would be inside `main` into try{}, followed by catch(){}:

    //Example of try-catch method 
    public class ExampleClass{
    
        public static void main(String[] args){
            try{
                //Program goes here
                //.......
                //.......
            } catch (Exception e){
                e.printStackTrace();
            }
        }
    }

This will automatically throw both exceptions as needed.
### Adding "throws <exceptions>" in the main header

    //Example of main header method 
    public class ExampleClass2{
        public static void main(String[] args) throws FileNotFoundException,IOException{
            //Program goes here
            //.......
            //.......
        }
    }
Notice how "throws FileNotFoundException,IOException" is added to the `main` header. This will throw the two exceptions as needed. 