Author: Rodrigo Botafogo

Caveat: This article's name is actually a misnomer. This is not really a small introduction to
SciCom, it is actually a comparison between SciCom's object oriented 
features and R's S4 object oriented model.  This paper is a shameless rip off of 
*A '(not so)' Short Introduction to S4*, https://cran.r-project.org/doc/contrib/Genolini-S4tutorialV0-5en.pdf by Christophe Genolini
and follows the same structure and examples presented there.

SciCom is a Ruby Gem that allows very tight integration between Ruby and R.  It's integration is
much tigher and transparent from what one can see beetween RinRuby or similar solutions in Python
such as PyPer (??), RPython and other solutions.  SciCom targets the Java Virtual Machine and it
integrates with Renjin (http://www.renjin.org/), an R interpreter for Java.  

From the Renjin page we can get the following description of Renjin and its objectives:

The goal of Renjin 
is to eventually be compatible with GNU R such that most existing R language programs will 
run in Renjin without the need to make any changes to the code. Needless to say, Renjin is 
currently not 100% compatible with GNU R so your mileage may vary. 

The biggest advantage of Renjin is that the R interpreter itself is a Java module which can be 
seamlessly integrated into any Java application. This dispenses with the need to load dynamic 
libraries or to provide some form of communication between separate processes. These types of 
interfaces are often the source of much agony because they place very specific demands on the 
environment in which they run.

In this paper, we will start our discussion from Part II of "The (not so) Short Introduction 
to S4", which from now on we will reference as SS4 for "short S4". Interested readers are directed 
to this paper to understand the motivation and examples in that paper.  In this paper we will
present the S4 code from SS4 and then the same code in Ruby/SciCom.  We will not comment on the
S4 code, as all the comments can be found in SS4, we will only focus on the Ruby/SciCom 
description.

S4 defines classes by using the setClass function:


## Classes Declaration

    # > setClass(
    # + Class="Trajectories",
    # + representation=representation(
    # + times = "numeric",
    # + traj = "matrix"
    # + )
    # + )
    
### Instance Variables

In Ruby a class is defined by the keyword 'class'.  Every class should start with a capital 
letter.  S4 'slots' are called 'instance variables' in Ruby.  Differently from R's S4, 
instance variables in Ruby do not have type information.  It should be clear though, that S4
type information is also not a "compile" time type, since R is not compiled.  The type is 
checked at runtime.  The same checking can be done in Ruby and we will do it later in this 
document.

In the example bellow, we create 
class Trajectories with two instance variables, 'times' and 'matrix'.  We will not go over 
the details of instance variables in Ruby, but here we created those variables with the 
keyword 'attr_reader' and a colomn before the variables name:


    class Trajectories
    
      attr_reader :times
      attr_reader :matrix
    
    end
    
    
In order to create a new instance of object Trajectories we call method new on the class and
we can store the result in a varible (not an instance variable) as bellow:


    > traj = Trajectories.new
    
    

We now have in variable 'traj' a Trajectories object.  In Ruby, printing variable 'traj' will 
only print the class name of the object and not it contents as in R.  


    > puts traj
    
    #<Trajectories:0x371d89>
    

To see the contents of an object, one needs to access its components using the '.' operator:


    > puts traj.times
    
    
    

### Constructor

Since there is no content stored in 'times' nor 'matrix', nil is returned.  In order to add
a value in the variables, we need to add a contructor the class Trajectories.  In R, a 
constructor is build by default, in Ruby, this has to be created by adding a method called
'initialize'.  In the example bellow, we will create the initializer that accepts two values,
a 'times' value and a 'matrix' value and they are used to initialize the value of the 
instance variables:


    
    class Trajectories
      
      attr_reader :times
      attr_reader :matrix
    
      def initialize(times: nil, matrix: nil)
        @times = times
        @matrix = matrix
      end
    
    end
    
    
Up to this point, everything described in pure Ruby code and has absolutely no relationship is R.
We now want to create a Trajectories with a 'times' vector.  Ruby has a vector class and we could
use this class to create a vector and add it to the 'times' instance variable; however, in order
to make use of R's functions, we want to create a R vector to add to 'times'.  In SciCom, 
creating R objects is done using the corresponding R functions by just preceding them with 'R.',
i.e., R functions are all defined in SciCom in the R namespace.

Since SciCom is Ruby and not R, some syntax adjustments are sometimes necessary.  For instance,
in R, a range is represented as '(1:4)', in Ruby, the same range is represented as '(1..4)'. 
When passing arguments to an R funciton in R one uses the '=' sign after the slot name; in R,
one uses the ':' operator after parameter's name as we can see bellow:


    # Create a Trajectories with the times vector [1, 2, 3, 4] and not matrix
    traj = Trajectories.new(times: R.c(1, 2, 3, 4))
    
    # Create a Trajectories with times and matrix
    traj2 = Trajectories.new(times: R.c(1, 3), matrix: R.matrix((1..4), ncol: 2))
    
### Access to Instance Variables (to reach a slot)

In order to access data in an instace variable the operator '.' is used.  In R, a similar
result is obtained by use of the '@' operator, but SS4 does not recomend its use.  In SciCom,
the '.' operator is the recomended way of accessing an instance variable.
 
Now that we have created two trajectories, let's try to print its instance variables to see 
that everything is fine:


    > puts traj.times
    
    #<Renjin::Vector:0x19fbb34>
    

Well this wasn't really what we had expected... as explained before, printing a variable, will
actually only show the class name and vector 'times' in SciCom is actually a Renjin::Vector.
In order to print the content of a SciCom object we use method 'pp' as follows:


    > traj.times.pp
    
    [1] 1 2 3 4
    

We now have the expected value.  Note that the 'times' vector is printed exactly as it would
if we were using GNU R.  Let's now take a look at variable 'traj2':


    > traj2.times.pp
    
    [1] 1 3
    

    > traj2.matrix.pp
    
         [,1] [,2]
    [1,]    1    3
    [2,]    2    4
    

Let's now build the same examples as in SS4:  Three hospitals take part in a 
study. The Pitié Salpêtriere (which has not yet returned its data file, shame on them!),
Cochin and Saint-Anne.  We first show the code in R and the the corresponding SciCom:


    > trajPitie <- new(Class="Trajectories")
    > trajCochin <- new(
    +     Class= "Trajectories",
    +     times=c(1,3,4,5),
    +     traj=rbind (
    +         c(15,15.1, 15.2, 15.2),
    +         c(16,15.9, 16,16.4),
    +         c(15.2, NA, 15.3, 15.3),
    +         c(15.7, 15.6, 15.8, 16)
    +     )
    + )
    > trajStAnne <- new(
    +     Class= "Trajectories",
    +     times=c(1: 10, (6: 16) *2),
    +     traj=rbind(
    +         matrix (seq (16,19, length=21), ncol=21, nrow=50, byrow=TRUE),
    +         matrix (seq (15.8, 18, length=21), ncol=21, nrow=30, byrow=TRUE)
    +     )+rnorm (21*80,0,0.2)
    + )
    
This same code in SciCom becomes:


    trajPitie = Trajectories.new
    
    trajCochin = Trajectories.new(times: R.c(1,3,4,5),
                                  matrix: R.rbind(
                                    R.c(15,15.1, 15.2, 15.2),
                                    R.c(16,15.9, 16,16.4),
                                    R.c(15.2, NA, 15.3, 15.3),
                                    R.c(15.7, 15.6, 15.8, 16)))
    
    trajStAnne =
      Trajectories.new(times: R.c((1..10), R.c(6..16) * 2),
                       matrix: (R.rbind(
                                 R.matrix(R.seq(16, 19, length: 21), ncol: 21,
                                          nrow: 50, byrow: true),
                                 R.matrix(R.seq(15.8, 18, length: 21), ncol: 21,
                                          nrow: 30, byrow: true)) + R.rnorm(21*80, 0, 0.2)))
    
    
Let's check that the 'times' and 'matrix' instace variables were correctly set:


    > trajCochin.times.pp
    
    [1] 1 3 4 5
    

    > trajCochin.matrix.pp
    
         [,1] [,2] [,3] [,4]
    [1,]   15 15,1 15,2 15,2
    [2,]   16 15,9   16 16,4
    [3,] 15,2   NA 15,3 15,3
    [4,] 15,7 15,6 15,8   16
    

    > trajStAnne.times.pp
    
    [1]  1  2  3  4  5  6  7  8  9 10 12 14 16 18 20 22 24 26 28 30 32
    

We will not at this time print trajStAnne.matrix, since this is a huge matrix and the result
would just take too much space.  Later we will print just a partial view of the matrix.


### Default Values

Default values are very useful and quite often used in Ruby programs.  Although SS4 does not
recommend its use, there are many cases in which default values are useful and make code simpler.
We have already seen default values in this document, with the default being 'nil'.  This was
necessary in order to be able to create our constructor and passing it the propoper values.

In the example bellow, a class TrajectoriesBis is created with default value 1 for times and a 
matrix with no elements in matrix.


    class TrajectoriesBis
    
      attr_reader :times
      attr_reader :matrix
    
      def initialize(times: 1, matrix: R.matrix(0))
        @times = times
        @matrix = matrix
      end
      
    end
    
    traj_bis = TrajectoriesBis.new
    
Let's take a look at our new class:


    > traj_bis.times.pp

        undefined method `pp' for 1:Fixnum

Well, not exactly what we had in mind.  We got an error saying that .pp is undefined for 
Fixnum.  In R, numbers are automatically converted to vectors, but this is not the case
in Ruby and SciCom.  In Ruby, numbers are numbers and vectors are vectors.  In the 
initialize method above, we stored 1 in variable @times and 1 is a number.  Method .pp is
only available for R objects.  

In order to fix this, we need to fix our initializer to convert number 1 to a vector with
one element of value 1.  SciCom provides the method R.i to do this conversion.  

When calling an R function that expects a number as argument, this conversion is
automatically done by SciCom; however, in the initialize method, there is no indication 
to SciCom that variable @times is actually a SciCom variable, since there is no type 
information.  In this case, we need to be explicit and use R.i:


    class TrajectoriesBis
    
      attr_reader :times
      attr_reader :matrix
    
      # Use R.i to convert number 1 to a vector
      def initialize(times: R.i(1), matrix: R.matrix(0))
        @times = times
        @matrix = matrix
      end
      
    end
    
    traj_bis = TrajectoriesBis.new
    
    > traj_bis.times.pp
    
    [1] 1
    

    > traj_bis.matrix.pp
    
         [,1]
    [1,]    0
    

### To Remove an Object

As far as I know, there isn't a good way of removing a defined class, but there might be
one and the interested user is directed to google it!  In principle, there should not be
any real need to remove a defined class.  Both in R and SciCom, large programs are usually
written in a file and the file loaded.  If one writes a wrong class, the better solution is
to correct it on and then load it again.  If the class is written directly on the console,
then leaving it there will not have any serious impact.


### The Empty Object

When a Trajectories is created with new, and no argument is given, all its instance variables
will have the default nil value.  Since Ruby has no type information, then there is only one
type (or actually no type) of nil.  To check if a variable is empty, we check it agains the nil
value.


### To See an Object

Ruby has very strong meta-programming features, in particular, one can use instrospection to 
see methods and instance variables from a given class.  Method 'instance_variables' shows all
the instace variables of an object:


    > puts traj.instance_variables
    
    @times
    @matrix
    

The description of all meta-programming features of Ruby is well beyond the scope of this 
document, but it is a very frequent a powerful feature of Ruby, that makes programming in
Ruby a different experience than programming in other languages.


## Methods

Methods are a fundamental feature of object oriented programming. We will now extend our class
Trajectories to add methods to it.  In SS4, a method 'plot' is added to Trajectories.  At this
point, Renjin and SciCom do not yet have ploting capabilities, so we will have to skip this 
method and go directly to the implementation of the 'print' method.

Bellow is the R code for method print:


    > setMethod ("print","Trajectories",
    + function(x,...){
    + cat("*** Class Trajectories, method Print *** 
    ")
    + cat("* Times ="); print (x@times)
    + cat("* Traj = 
    "); print (x@traj)
    + cat("******* End Print (trajectories) ******* 
    ")
    + }
    + )
    
Now the same code for class Trajectories in Scicom.  In general methods are defined in a class
together with all the class definition.  We will first use this approach. Later, we will show
how to 'reopen' a class to add new methods to it.

In this example, we are defining a method named 'print'.  We have being using method 'puts' to
output data.  There is a Ruby method that is more flexible than puts and that we need to use to
implement our function: 'print'. However, trying to use Ruby print inside the definition of 
Trajectories's print will not work, as Ruby will understand that as a recursive call to print. 
Ruby's print is defined inside the Kernel class, so, in order to call Ruby's print inside the
definition of Trajectories's print we need to write 'Kernel.print'.


    class Trajectories
      
      attr_reader :times
      attr_reader :matrix
    
      #
      # 
      #
      def initialize(times: nil, matrix: nil)
        @times = times
        @matrix = matrix
      end
    
      def print
        puts("*** Class Trajectories, method Print *** ")
        Kernel.print("times = ")
        @times.pp
        puts("traj =")
        @matrix.pp
        puts("******* End Print (trajectories) ******* ")
      end
      
    end
    
    > trajCochin.print
    
    *** Class Trajectories, method Print *** 
    times = [1] 1 3 4 5
    traj =
         [,1] [,2] [,3] [,4]
    [1,]   15 15,1 15,2 15,2
    [2,]   16 15,9   16 16,4
    [3,] 15,2   NA 15,3 15,3
    [4,] 15,7 15,6 15,8   16
    ******* End Print (trajectories) ******* 
    

For Cochin, the result is correct. For Saint-Anne, print will display too much
information. So we need a second method.

Show is the default R method used to show an object when its name is written in the
console. We thus define 'show' by taking into account the size of the object: if there are too
many trajectories, 'show' posts only part of them.

Here is the R code for method 'show':


    > setMethod("show","Trajectories",
    + function(object){
    + cat("*** Class Trajectories, method Show *** 
    ")
    + cat("* Times ="); print(object@times)
    + nrowShow <- min(10,nrow(object@traj))
    + ncolShow <- min(10,ncol(object@traj))
    + cat("* Traj (limited to a matrix 10x10) = 
    ")
    + print(formatC(object@traj[1:nrowShow,1:ncolShow]),quote=FALSE)
    + cat("******* End Show (trajectories) ******* 
    ")
    + }
    + )
    
Now, let's write it with SciCom.  This time though, we will not rewrite the whole Trajectories
class, but just reopen it to add this specific method.  The next example has many interesting
features of SciCom, some we have already seen, others will be described now:


  * As we have already seen, to call an R function one uses the R.<function> notation.  There
  is however another way: when the first argument to the R function is an R object such as a
  matrix, a list, a vector, etc. we can use '.' notation to call the function.  This makes the 
  function look like a method of the object.  For instance, R.nrow(@matrix), can be called by
  doing @matrix.nrow;
  * In R, every number is converted to a vector and this can be done with method R.i.  Converting
  a vector with only one number back to a number can be done with method '.gz'.  So if @num is
  an R vector that holds a number, then @num.gz is a number that can be used normally with Ruby
  methods;
  * R functions and Ruby methods can be used freely in SciCom.  We show bellow two different ways
  of getting the minimum of a number, either by calling R.min or by getting the minimum of an 
  array, with the min method;
  * SciCom allows for method 'chaining'. Method chaining, also known as named parameter idiom, is 
  a common syntax for invoking multiple method calls in object-oriented programming languages. 
  Each method returns an object, allowing the calls to be chained together in a single statement 
  without requiring variables to store the intermediate results.  For instance @matrix.nrow.gz, 
  which returns the number of rows of the matrix as a number;
  * Ranges in Ruby are represented by (x..y), where x is the beginning of the range and y its end.
  An R matrix can be indexed by range, object@traj[1:nrowShow,1:ncolShow], the same result is 
  obtained in SciCom by indexing @matrix[(1..nrow_show), (1..ncol_show)].  Observe that this
  statement is then chained with the format function and with the pp method to print the matrix.
  
    class Trajectories
    
      def show
        puts("*** Class Trajectories, method Show *** ")
        Kernel.print("times = ")
        @times.pp
        nrow_show = [10, @matrix.nrow.gz].min
        ncol_show = R.min(10, @matrix.ncol).gz
        puts("* Traj (limited to a matrix 10x10) = ")
        @matrix[(1..nrow_show), (1..ncol_show)].format(digits: 2, nsmall: 2).pp
        puts("******* End Show (trajectories) ******* ")
      end
      
    end
    
    > trajStAnne.show
    
    *** Class Trajectories, method Show *** 
    times = [1]  1  2  3  4  5  6  7  8  9 10 12 14 16 18 20 22 24 26 28 30 32
    * Traj (limited to a matrix 10x10) = 
          [,1]     [,2]     [,3]     [,4]     [,5]     [,6]     [,7]     [,8]     [,9]     [,10]   
     [1,] " 15,96" "16,094" " 16,24" "16,433" "16,594" "16,463" "16,856" " 17,12" "17,226" "17,855"
     [2,] "16,058" "15,952" " 16,36" "16,507" "16,531" "16,928" "16,684" "17,178" " 17,19" "17,312"
     [3,] "16,017" "16,227" "16,253" " 16,58" "16,641" "16,609" "16,684" "16,997" "17,164" "17,217"
     [4,] "16,133" "16,177" "16,441" "16,575" "16,721" "16,335" " 17,16" "17,334" "17,406" "17,274"
     [5,] "15,899" "16,048" "16,493" "16,481" "16,934" "16,578" "16,811" " 17,46" "17,214" "17,156"
     [6,] "16,378" "16,453" "16,295" " 16,06" "16,647" "16,909" "17,224" "16,916" "17,101" "17,067"
     [7,] "16,116" "16,038" "16,476" "16,079" "16,637" " 16,86" "17,059" "16,832" "17,351" "17,288"
     [8,] "16,127" "16,261" "16,149" "16,566" " 16,45" "16,844" "17,194" " 17,32" " 17,21" " 17,48"
     [9,] "16,117" "16,377" " 15,98" "16,665" "16,446" "16,579" "17,042" "17,084" "17,258" "17,271"
    [10,] "16,402" "16,042" "16,155" " 16,66" "16,337" "16,854" "16,759" "16,992" "17,021" "17,278"
    ******* End Show (trajectories) ******* 
    

Our show method has the same problem as SS4, i.e., if an empty trajectories object is created and
we try to 'show' it, it will generate an error.  Let's see it:


    empty_traj = Trajectories.new
    
    > empty_traj.show

    *** Class Trajectories, method Show *** 
times =     undefined method `pp' for nil:NilClass

    NoMethodError: undefined method `pp' for nil:NilClass
         show at :6
       <eval> at :1
         eval at org/jruby/RubyKernel.java:976
      console at T:/Rodrigo/Desenv/SciCom/examples/rbmarkdown.rb:61
        <top> at T:RodrigoDesenvSciComxamples
    ot_so.rb:533
    
In this example, we try to call method .pp on a nil (empty) object and this method is not
defined.  In order to fix this, we can either prevent an empty trajectories class to be created,
or make sure that method show will not choke on the empty object.  We will take the second 
alternative, to follow SS4 and will check if either @times or @matrix are empty.  If either one
of them is nil, then we will print a message saying so. 

Although the first alternative, i.e., not allow for empty objects is a possibility in Ruby, 
it seems that this is not the case for S4.


    class Trajectories
    
      def show
        if (@times.nil? || @matrix.nil?) 
          puts("*** Class Trajectories is empty!! *** ")
          return
        end
        puts("*** Class Trajectories, method Show *** ")
        Kernel.print("times = ")
        @times.pp
        nrow_show = [10, @matrix.nrow.gz].min
        ncol_show = R.min(10, @matrix.ncol).gz
        puts("* Traj (limited to a matrix 10x10) = ")
        puts @matrix.length.gz
        @matrix[(1..nrow_show), (1..ncol_show)].format(digits: 2, nsmall: 2).pp
        puts("******* End Show (trajectories) ******* ")
      end
      
    end
    
    > empty_traj.show
    
    *** Class Trajectories is empty!! *** 
    

### Method count_missing

In R, methods 'print' and 'show' are methods that already exist.  SS4 wants to add a method 
called 'countMissing' which does not exist in R, and thus requires some special preparation. In
Ruby, every method we've created is a new method that exists inside the class.  The fact that
'print' happens to be also a method for class Kernel and 'show' is not, is not of special interest.
Actually we've seen that in order to call method print from the Kernel class we had to call 
Kernel.print.

To create method 'count_missing' we just need to reopen the Trajectories class and add the 
method the same way we've done with method 'show'. Again, let's first look at R's 'countMissing'
and then at Ruby's:


    > setMethod(
    + f= "countMissing",
    + signature= "Trajectories",
    + definition=function(object){
    + return(sum(is.na(object@traj)))
    + }
    + )
    
Here we introduce another particular case of SciCom.  R has many methods that have a '.' in 
there names, such as 'is.na'.  In Ruby, the dot '.' is has a special meaning as it is the way
we call a method on an object.  Doing 'R.is.na' will not work.  So, in SciCom, R functions that
have a dot in then will have the dot substituted by '__'.  So, method is.na in SciCom, becomes 
R.is__na.  In method count_missing we use method chaining and convert the final count to a number.


    class Trajectories
    
      def count_missing
        return @matrix.is__na.sum.gz
      end
    
    end
    
    > puts trajCochin.count_missing
    
    1
    

### To See the Methods

In order to see the methods we have defined so far, we call call on class Trajectories the method
'instace_method' passing it one argument, 'false', as follows:


    > puts Trajectories.instance_methods(false)
    
    count_missing
    times
    print
    show
    matrix
    

It is interesting to observe that we see our three methods 'count_missing', 'print' and 'show', but
we also see two other methods 'times' and 'matrix', but those last two as far as we know are 
just instance variables and not methods, right? More on that when we talk about Accessors.

SciCom and Ruby, do not by default provide a way to see a method's code.  However, if the user uses
a Ruby console such as Pry, then seeing methods and debugging is possible.  Pry, is beyond the
scope of this document.



