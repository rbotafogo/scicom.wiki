Author: Rodrigo Botafogo

This paper introduces and compares SciCom with R's S4.  It is a shameless rip off of 
*A '(not so)' Short Introduction to S4*, https://cran.r-project.org/doc/contrib/Genolini-S4tutorialV0-5en.pdf by Christophe Genolini
and follows the same structure and examples presented there.

SciCom is a Ruby Gem (library) that allows very tight integration between Ruby and R.  
It's integration is
much tigher and transparent from what one can get beetween RinRuby or similar solutions in Python
such as PypeR (https://pypi.python.org/pypi/PypeR/1.1.0), rpy2 (http://rpy2.bitbucket.org/) and 
other similar solutions.  SciCom targets the Java Virtual Machine and it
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

We frenquently see on the web people asking: "which is better for data analysis: R or Python?" In
This article we also have the objetive to try to answer this question.  As you will see, our 
point is: "when in doubt about R or Python, use SciCom!"



#### Limitations

Unfortunately, SciCom has three main limitations, and although we think that "use Scicom!" is a 
good catch phrase, at this point we don't see SciCom as being able to substitute R.  The three
limitations are:

* Renjin has implemented all of base R (maybe still some bugs, I don't know!), but there are still
many packages that do not yet work with it.  Renjin is making huge steps forward, but for the
standard R user, chances are that her preferred package does not yet run in Renjin;
* Renjin does not implement any of the graph functionality such as plot or ggplot and has intention
to do so.  Ruby has some graphing libraries, but they are still not "au par" with ggplot nor 
matplotlib;
* SciCom does not have a large user community.  Actually it does not even have a small user 
community.  Without a user community, no free software can survive.  I hope this paper will help
attract some people to this new community.


# Bases of Object Programming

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
    
    #<Trajectories:0x13faa70>
    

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
    
    #<Renjin::Vector:0x16924cb>
    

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
     [1,] "16,287" "16,452" "16,245" "16,337" "16,383" "16,387" "16,789" "16,806" "17,317" "17,401"
     [2,] "16,247" "16,384" "15,941" " 16,26" "16,382" "16,797" "16,899" "17,256" "16,922" "17,544"
     [3,] "16,157" "15,954" " 15,95" "16,416" "16,625" "16,767" "  16,9" "16,827" "17,343" "17,473"
     [4,] "15,649" "15,878" "  16,4" " 16,31" "16,388" " 16,85" " 16,82" "17,147" "16,865" "17,577"
     [5,] "16,234" "16,476" "16,166" "16,539" "16,704" "16,377" "17,046" "16,869" " 17,43" "17,716"
     [6,] "16,033" "15,897" "16,357" "16,613" "16,604" "16,963" "16,876" "16,997" "17,602" " 17,18"
     [7,] "15,865" "16,161" "16,518" "16,701" "16,467" "16,613" "17,265" "17,322" "17,083" "17,073"
     [8,] " 15,92" "16,048" "16,006" "16,356" "17,025" "16,973" "16,619" " 16,99" "16,763" " 17,48"
     [9,] "16,087" "16,346" "16,361" "15,921" "16,616" "16,816" "16,859" "17,245" "17,255" "17,467"
    [10,] "15,619" "16,143" "16,396" "16,637" "16,761" "16,867" "16,887" "16,774" "17,035" "16,965"
    ******* End Show (trajectories) ******* 
    

Our show method has the same problem as SS4, i.e., if an empty trajectories object is created and
we try to 'show' it, it will generate an error.  Let's see it:


    empty_traj = Trajectories.new
    
    > empty_traj.show
    
    *** Class Trajectories, method Show *** 
    times = undefined method `pp' for nil:NilClass
    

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


## Construction

Every class in Ruby has a constructor, if not explicitly defined, at least implicitly.  Method
initialize is the constructor method and the one that coordinates the whole construction process.


### Inspector

There is no default 'inspector' in Ruby as is R, although there is nothing that prevents the 
developer to inspect and validate the imput. For example, in the object Trajectories, one may 
want to check that the number of elements in 'times' is equal to the number of columns in 'matrix'
and if they are not, issue an error.  In order to understand why this is restriction, the user is
again directed to SS4.

Here we show the R code for this validation:


    > setClass(
    + Class="Trajectories",
    + representation(times="numeric",traj="matrix"),
    + validity=function(object){
    + cat("~~~ Trajectories: inspector ~~~ 
    ")
    + if(length(object@times)!=ncol(object@traj)){
    + stop ("[Trajectories: validation] the number of temporal measurements does not correspond
    + }else{}
    + return(TRUE)
    + }
    + )
    
In order to implement this validation we will coordinate it in the initialize method.


    class Trajectories
    
      def initialize(times: nil, matrix: nil)
        @times = times
        @matrix = matrix
    
        # validate the input, to make sure that size of @times and the number of columns in
        # @matrix are the same
        puts ("~~~ Trajectories: inspector ~~~ ")
        raise "[Trajectories: validation] the number of temporal measurements does not correspond with the number of columns in the matrix" if (@times.length.gz != @matrix.ncol.gz)
    
        # show the object just created
        show
        
      end
    
    end
    
    
Let's first create a Trajectories that validades fine, i.e., the number of elements in @times is
equal to the number of columns of the matrix.  In this case, we will show a message saying that
validation was done and then print the object.


    > ok = Trajectories.new(times: R.c(1..2), matrix: R.matrix((1..2), ncol: 2))
    
    ~~~ Trajectories: inspector ~~~ 
    *** Class Trajectories, method Show *** 
    times = [1] 1 2
    * Traj (limited to a matrix 10x10) = 
    [1] "1" "2"
    ******* End Show (trajectories) ******* 
    

Now, if we try to create a Trajectories that does not pass the validation criteria, our code 
will raise an exception.  Exceptions are a standard way to deal with errors in Ruby code and 
many other object oriented languages.  The interested reader should look for further documentation
on exception in the web.


    > error = Trajectories.new(times: R.c(1..3), matrix: R.matrix((1..2), ncol: 2))
    
    ~~~ Trajectories: inspector ~~~ 
    [Trajectories: validation] the number of temporal measurements does not correspond with the number of columns in the matrix
    

The validation above does not consider the case when an empty object is created.  Here we will
check to see if either times or matrix are nil, if either one of them is nil, then we will raise
an exception and interrupt the creation of the object.  We also create a method validate that is
called from our initialize method.


    class Trajectories
    
      def initialize(times: nil, matrix: nil)
        @times = times
        @matrix = matrix
    
        # call method validate to validate our imput
        validate
    
        # show the object just created
        show
        
      end
    
      def validate
    
        # Let's first check that we do not have an empty object
        raise "Neither times nor matrix can be an empty object" if (@times.nil? || @matrix.nil?)
        
        # validate the input, to make sure that size of @times and the number of columns in
        # @matrix are the same
        puts ("~~~ Trajectories: inspector ~~~ ")
        #raise "[Trajectories: validation] the number of temporal measurements does not correspond with the number of columns in the matrix" if (@times&.length != @matrix&.ncol.gz)
        
      end
    
    end
    
Let's try then creating an empty object:


    > error = Trajectories.new
    
    Neither times nor matrix can be an empty object
    

Another example:


    > error = Trajectories.new(times: 1)
    
    Neither times nor matrix can be an empty object
    

The 'initialize' method is called ONLY during the initial creation of the object. If any instance
variable is later modified, no control is done. At this moment though, there is no way to change
the value of any of our instance variables.


    > error.times = R.c(1, 2, 3)
    
    undefined method `times=' for nil:NilClass
    

### The Initializator

As we have seen, method 'initialize' is the main object creator orchestrator.  This method can be
as complex as needed.  So, let's get on with some improvements to our Trajectories class.

It would be rather pleasant that the columns of the matrix of the trajectories have names, the 
names of measurements times. In the same way, the lines could be subscripted by a number of 
individual.

To do this in R, one also uses method initialize:


    > setMethod(
    + f="initialize",
    + signature="Trajectories",
    + definition=function(.Object,times,traj){
    + cat("~~~ Trajectories: initializator ~~~ 
    ")
    + colnames(traj) <- paste("T",times,sep="")
    + rownames(traj) <- paste("I",1:nrow(traj),sep= "")
    + .Object@traj <- traj # Assignment of the slots
    + .Object@times <- times
    + return(.Object) # return of the object
    + }
    + )
    
Let's do this change to our 'initialize' method; however, before that, we need to introduce
a new characteristic of SciCom.  In R, it is possible to assign a value to the result of a 
function.  For example, 'rownames(x) <- c("v1", "v2", "v3")'.  Assigning to functions that way
is not possible in Ruby.  In order to do this assignment we need to introduce method 'fassign'.
The above assignment is then writen in SciCom as 'x.fassign(:rownames, R.c("v1", "v2", "v3")),
where the first argument to function fassign is the function name preceded by ':'.


    class Trajectories
    
      def initialize(times: nil, matrix: nil)
        @times = times
        @matrix = matrix
    
        # call method validate to validate our imput
        validate
    
        # Add row  names
        puts ("~~~ Trajectories: initializator ~~~ ")
        @matrix.fassign(:colnames, R.paste("T", @times, sep: ""))
        @matrix.fassign(:rownames, R.paste("I", (1..@matrix.nrow.gz), sep: ""))
    
        # show the object just created
        show
        
      end
    
    end
    
    > traj = Trajectories.new(times: R.c(1,2,4,8), matrix: R.matrix((1..8),nrow: 2))
    
    ~~~ Trajectories: inspector ~~~ 
    ~~~ Trajectories: initializator ~~~ 
    *** Class Trajectories, method Show *** 
    times = [1] 1 2 4 8
    * Traj (limited to a matrix 10x10) = 
       T1  T2  T4  T8 
    I1 "1" "3" "5" "7"
    I2 "2" "4" "6" "8"
    ******* End Show (trajectories) ******* 
    

Another example:


    > error = Trajectories.new(times: R.c(1,2,4,8), matrix: R.matrix((1..8), nrow: 2))
    
    ~~~ Trajectories: inspector ~~~ 
    ~~~ Trajectories: initializator ~~~ 
    *** Class Trajectories, method Show *** 
    times = [1] 1 2 4 8
    * Traj (limited to a matrix 10x10) = 
       T1  T2  T4  T8 
    I1 "1" "3" "5" "7"
    I2 "2" "4" "6" "8"
    ******* End Show (trajectories) ******* 
    

Note that we still call our 'validate' method and it is still an error to create an empty 
Trajectories or one in which the sizes are wrong:


    > error = Trajectories.new(times: R.c(1, 2, 48), matrix: R.matrix((1..8), nrow: 2))
    
    ~~~ Trajectories: inspector ~~~ 
    ~~~ Trajectories: initializator ~~~ 
    *** Class Trajectories, method Show *** 
    times = [1]  1  2 48
    * Traj (limited to a matrix 10x10) = 
    "subscript out of bounds: "
    private method `format' called for nil:NilClass
    

A constructor does not necessarily take the instance variable of the object as argument. For
example, if we know (that is not the case in reality, but let us imagine so) that the
BMI increases by 0.1 every week, we could build trajectories by providing the number
of weeks and the initial weights.  

First the code in R, we skip the definition of class TrajectoriesBis:


    > setMethod ("initialize",
    + "TrajectoriesBis",
    + function(.Object,nbWeek,BMIinit){
    + traj <- outer(BMIinit,1:nbWeek,function(init,week){return(init+0.1*week)})
    + colnames(traj) <- paste("T",1:nbWeek,sep="")
    + rownames(traj) <- paste("I",1:nrow(traj),sep="")
    + .Object@times <- 1:nbWeek
    + .Object@traj <- traj
    + return(.Object)
    + }
    + )
    
Now, let's make a TrajectoriesBis in SciCom.  Here again, we should point out some characteristics
of our code:

* We made initialize with two positional arguments, instead of named arguments, i.e., the first
argument is the number of weeks and the second bmi_init.  Is this case, when making a new object the
position of the arguments is important and there is no way to pass the argument by name;
* R function outer was called as if a method from bmi_init using dot notation, although one could
use R.outer without problem;
* Function 'outer' expects an R function as its 3rd argument.  In order to build an R function from
SciCom, we need to pass the function definition as a string to R.eval.


    class TrajectoriesBis
    
      attr_reader :times
      attr_reader :matrix
    
      def initialize(number_weeks, bmi_init)
        @matrix = bmi_init.outer((1..number_weeks), 
                                 R.eval("function(init, week) {return(init + 0.1 * week)}"))
        @times = number_weeks
      end
      
    end
    
    traj_bis = TrajectoriesBis.new(4, R.c(16,17,15.6))
    
    > traj_bis.matrix.pp
    
         [,1] [,2] [,3] [,4]
    [1,] 16,1 16,2 16,3 16,4
    [2,] 17,1 17,2 17,3 17,4
    [3,] 15,7 15,8 15,9   16
    

Is is always possible to pass a Ruby variable to any string, by interpolating it into the string.
To interpolate a variable into a string we put the variable inside .  As an example, let's 
assume that we will also require the BMI increase as a parameter for the constructor:


    class TrajectoriesBis
    
      def initialize(number_weeks, bmi_init, increment)
        @matrix = bmi_init.outer((1..number_weeks), 
                                 R.eval("function(init, week) {return(init + #{increment} * week)}"))
        @times = number_weeks
      end
      
    end
    
    traj_bis = TrajectoriesBis.new(4, R.c(16,17,15.6), 0.3)
    
    > traj_bis.matrix.pp
    
         [,1] [,2] [,3] [,4]
    [1,] 16,3 16,6 16,9 17,2
    [2,] 17,3 17,6 17,9 18,2
    [3,] 15,9 16,2 16,5 16,8
    

### Constructors for Users

Many times, it is interesting to have different ways of constructing an object depending on 
what information our users have or want to provide to the constructor.  Although we have only one 
initialize method, we can create multiple methods, that do some preprocessing and then call the 
initialize method to carry out the object building.

In order to do that, we use what are called class methods, instead of instance methods.  all the
methods we've created so far are instance methods, class methods are defined by prepending the 
self keyword to the methods name.  Still using the assumption that the BMI will grow by 0.1 per
week, let's define a regular trajectory without having to define a TrajectoriesBis as above:


    > regularTrajectories <- function(nbWeek,BMIinit) {
    + traj <- outer(BMIinit,1:nbWeek,function(init,week){return(init+0.1*week)})
    + times <- 1: nbWeek
    + return(new(Class="Trajectories",times=times,traj=traj))
    + }
    > regularTrajectories(nbWeek=3,BMIinit=c(14,15,16))
    
Notice how method 'regular' is defined as 'self.regular', making it a class method.  The last
statement of the method definition is actually a call to the Trajectories contructor 'new' passing
the calculated values for times and matrix.

Notice also how method regular is called, similar to the way new is called by adding it after class
Trajectories name: 'Trajectories.regular'. 


    
    class Trajectories
    
      def self.regular(number_weeks: nil, bmi_init: nil)
        matrix = bmi_init.outer((1..number_weeks),
                                R.eval("function(init, week) {return(init + 0.1 * week)}"))
        times = R.c((1..number_weeks))
        Trajectories.new(times: times, matrix: matrix)
      end
      
    end
    
    
    > regular = Trajectories.regular(bmi_init: R.c(14, 15, 16), number_weeks: 3)
    
    ~~~ Trajectories: inspector ~~~ 
    ~~~ Trajectories: initializator ~~~ 
    *** Class Trajectories, method Show *** 
    times = [1] 1 2 3
    * Traj (limited to a matrix 10x10) = 
       T1     T2     T3    
    I1 "14,1" "14,2" "14,3"
    I2 "15,1" "15,2" "15,3"
    I3 "16,1" "16,2" "16,3"
    ******* End Show (trajectories) ******* 
    

We have already seen that constructors can be as complex as needed, calling other methods and doing
calculations on the received parameters.  On this last example, we will check if the times 
variable was provided. If it is not provided, then we will use matrix columns to define the times:


    
    class Trajectories
    
      def self.init(times: nil, matrix: nil)
        times = R.c((1..matrix.ncol.gz)) if times.nil?
        Trajectories.new(times: times, matrix: matrix)
      end
    
    end
        
    
    > traj = Trajectories.init(matrix: R.matrix((1..8), ncol: 4))
    
    ~~~ Trajectories: inspector ~~~ 
    ~~~ Trajectories: initializator ~~~ 
    *** Class Trajectories, method Show *** 
    times = [1] 1 2 3 4
    * Traj (limited to a matrix 10x10) = 
       T1  T2  T3  T4 
    I1 "1" "3" "5" "7"
    I2 "2" "4" "6" "8"
    ******* End Show (trajectories) ******* 
    

## Accessors



