# A (not so) Small Introduction to SciCom
Author: Rodrigo Botafogo
Caveat: This article's name is actually a misnomer. This is not really a small introduction to
SciCom, it is actually a comparison between SciCom's object oriented 
features and R S4 object oriented model.  This paper is a shameless rip of of 
*A '(not so)' Short Introduction to S4*, https://cran.r-project.org/doc/contrib/Genolini-S4tutorialV0-5en.pdf by Christophe Genolini.

SciCom is a Ruby Gem that allows very tight integration between Ruby and R.  It's integration is
much tigher and transparent from what one can see beetween RinRuby or similar solutions in Python
such as PyPer (??), RPython and other solutions.  SciCom targets the Java Virtual Machine and it
integrates with Renjin, an R interpreter for Java.  The fact that both SciCom and Renjin are 
native Java libraries allows, as we will see, ...

In this paper, we will start our discussion from Part II of "The (not so) Short Introduction 
to S4", which from now on we will reference as S4. Interested readers are directed to this paper to understand the motivation and example
for that paper.

S4 defines classes by using the setClass function:

    # > setClass(
    # + Class="Trajectories",
    # + representation=representation(
    # + times = "numeric",
    # + traj = "matrix"
    # + )
    # + )
    
In Ruby a class is defined by the keyword 'class'.  Every class should start with a capital 
letter.  S4 'slots' are called 'instance variables' in Ruby.  In the example bellow, we create 
class Trajectories with two instance variables, 'times' and 'matrix'.  We will not go over 
the details of instance variables in Ruby, but here we created those variables with the 
keyword 'attr_reader' and a colomn before the variables name:

    class Trajectories
    
      attr_reader :times
      attr_reader :matrix
    
    end
    
    
In order to create a new instance of object Trajectories we call method new on the class and
we can store the result in a varible (not an instance variable) as bellow:

    traj = Trajectories.new
    
We now have in variable 'traj' a Trajectories object.  In Ruby, printing 'traj' will only print the name,
and some information about the object and not it contents as in R.  To see the contents of an
object, one actually needs to access its components using the '.' operator:

#<Trajectories:0xa0ff63>
