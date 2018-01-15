# **Review - Introducing Elixir by Laurent and Eisenberg**

## INTRODUCTION 

From “fun with functions” to playing with processes”,this book is a very basic and good start for someone starting out with functional programming, in Elixir. It teaches the syntax in a story-like manner, also making the user from time to time realise the concepts like data immutability, recursion (which are some of the fundamental concepts in functional programming) in a very natural and obvious manner.

Interesting ways of reading out certain operators and expressions have been mentioned which really ease the process of understanding the work done by them. They have been directly quoted from the book.

A number of interactive shell commands are also given alongside for the user to try out the code simultaneously while reading, with common errors that might be faced. Some of the code snippets have been attached.

It is worth nothing that time and again, through subtle sentences, the reader is always made to know that Elixir is a functional language wherein data immutability is a big invariant.They will be mentioned too.

The book also recommends using Mix, a build tool that comes with Elixir and helps in creation, compilation and testing of the code written.

Side note- The reader should follow the sequence of chapters as 3 then 5 ,then 4 then 6. The current order breaks the flow, because chapter 6 focuses back on recursion.


## CHAPTER 1-GETTING COMFORTABLE
This chapter talks about setting up Erlang and Elixir on the user machine. Basic commands have been explained, as shown-

* Moving through files and directories

`pwd()`

`cd ".."`

* Carrying out elementary arithmetic operations
* We come across the concept of floats and integers, or more broadly 'numbers' in Elixir, and how Elixir handles the precision of the two- it can take massive integers with great precision, but provides limited precision for floats.
* Calling basic math functions are talked about. By default, division operator produces a float result, and the div function should be used for an integer.

`200/15` gives 13.33333333334

while

`div(200,15)` gives 13 

* By using 'v(n)' where n stands for the line number, we can reference the results computed in the previous line numbers(given by n). Being a bit adventurous and trying out negative numbers like -1,-2, we can obtain the previous, and the previous to previous result respectively. This can come handy when trying out things on a small scale.

* Since this might not be always feasible, the concept of variables is introduced.

## CHAPTER 2-FUNCTIONS AND MODULES

Functions are introduced, which are reusable bits of logic in the code.

One way in Elixir is to make use of "anonymous functions" where a function is bound to a variable in the shell, with the help of “fn” as shown- (note- the :math is an atom representing the math library, atoms are discussed later.)

```elixir
fall_velocity = fun (distance) -> :math.sqrt(2 * 9.8 * distance) end
```

For using such functions, the format variableName.(arguments) should be used(note the dot used after the variable name, in contrast to the usage of functions defined in modules, which is shown later ).

```elixir

fall_velocity.(20)

``` 
 gives 19.79898987

It should be noted that the variable name is NOT a function name and hence the anonymity, due to which these are convenient while 'chaining' method calls, as shown below.(not same as passing one function as argument to another function-higher order functions, will be discussed later).

```elixir

mps_to_kph = fn(mps) -> 3.6 * mps end 

```

and then doing 

```elixir 

mps_to_kph.(fall_velocity.(2000))

```

However, we know that as soon as we quit the shell variables and hence functions bound to them vanish which leads us to defining functions in modules wherein the NAMED functions(no more anonymous) can be accessed from anywhere, anytime.

```elixir
defmodule Drop do 

         def fall_velocity(distance) do   
                 :math.sqrt(2 * 9.8 * distance) 
         end

         def mps_to_mph(mps) do  
                  2.23693629 * mps 
         end

         def mps_to_kph(mps) do 
                  3.6 * mps      
         end  

end
```
Note that we need to mention the variable at the end so that it is returned.
   
The def and defp keywords help us determine the scope of the function(defp makes a function in a module private, not accessible by other modules).

A nice syntax feature of Elixir is that it allows us to drop the parentheses when calling a function defined within modules, thus reducing crowding and typing efforts if that appeals to us.

This chapter also introduces BEAM (Bogdans Erlang Abstract Machine) which is an equivalent virtual machine which interprets BEAM code produced after compilation.It can be thought of as an 'equivalent' for JVM ,in case of Java.

## CHAPTER 3-ATOMS,TUPLES AND PATTERN MATCHING

This chapter introduces another data type-atoms which make our code much more readable by the virtue of a pattern matching.They are identified by the following syntax- `:atom_name` .

Elixir provides pattern matching on atoms as well as function names,wherein each version is called a &quot;different function clause&quot;, &quot;different processing paths for the same function&quot;.(worth quoting).

```elixir

defmodule Drop do 

        def fall_velocity(:earth, distance) do   
                :math.sqrt(2 * 9.8 * distance)  
        end

        def fall_velocity(:moon, distance) do 
                :math.sqrt(2 * 1.6 * distance) 
        end
  
        def fall_velocity(:mars, distance) do  
                :math.sqrt(2 * 3.71 * distance) 
        end

end
```

Inspite of conditionals which can be used inside function bodies,guards are introduced which are to be included in the function header itself ,significant for choosing among the function &quot;clauses&quot; about which we have talked above.

```elixir

defmodule Drop do

        def fall_velocity(:earth, distance) when distance >= 0 do   
                :math.sqrt(2 * 9.8 * distance)  
        end

        def fall_velocity(:moon, distance) when distance >= 0 do
                :math.sqrt(2 * 1.6 * distance)  
        end

        def fall_velocity(:mars, distance) when distance >= 0 do
                :math.sqrt(2 * 3.71 * distance)
        end

end 

```

We can also make use of &quot;dont care variables by using underscore&quot;(?Can be thought of as anonymous variables),which are matched to anything ,hence achieving the &quot;dont care-ness&quot;.

```elixir
        defmodule Drop2 do

                def fall_velocity(_, distance) when distance >= 0 do 
                       :math.sqrt(2 * 9.8 * distance)
                end

        end 
```

Then comes adding structure with tuples,a collection of everything (sort of an 'ArrayList in java' which can hold any type of data.).Tuples have the ability to &quot;enclose&quot; many types, hence can be used to pass on different arguments as a SINGLE entity, rather than a &quot;pile of arguments&quot;.

Using the above,tuples can be used to achieve ABSTRACTION in a very nice way wherein the tuple version of the function will be public which calls the private function having the arguments in separate format . This way, the user gets access to only the interface and NOT the implementation.Captured by the beautiful line- &quot;Make one version public,keep another version with different arity private&quot;. 

The below example shows "encapsulating" arguments with tuples and achieving abstraction.

```elixir

        defmodule Drop do

                   def fall_velocity({planemo, distance}) when distance >= 0 do   
                           fall_velocity(planemo, distance)  
                   end

                   defp fall_velocity(:earth, distance) do
                           :math.sqrt(2 * 9.8 * distance) 
                   end

                   defp fall_velocity(:moon, distance) do 
                           :math.sqrt(2 * 1.6 * distance)
                   end

                   defp fall_velocity(:mars, distance) do
                           :math.sqrt(2 * 3.71 * distance) 
                   end

         end

```

## CHAPTER 4-LOGIC AND RECURSION

We come across more natural way of carrying out pattern matching and comparisons** within **the function body by talking about two constructs-cond and case.

They perform the same thing, just that cond doesnt do pattern matching, it evaluates an expression and then comapres the value.A &quot;simpler cousin&quot; of cond is if else construct.

```elixir

defmodule Drop do

        def fall_velocity(planemo, distance) when distance >= 0 do   
                 gravity = case planemo do   
                         :earth -> 9.8   
                         :moon  -> 1.6   
                         :mars  -> 3.71  
                 end

                 velocity = :math.sqrt(2 * gravity * distance)

                 cond do     
                         velocity == 0 -> :stable 
                         velocity < 5 -> :slow
                         velocity >= 5 and velocity < 10 -> :moving
                         velocity >= 10 and velocity < 20 -> :fast   
                         velocity >= 20 -> :speedy  
                 end

        end

end
```

More readable statements offered by elixir, like &quot;if,&quot; and &quot;unless.

Basic yet elegant examples of recursion are introduced,by using the classic example of calculating the factorial.The counting down technique is illustrated here-(note the use of guards).

```elixir

defmodule Fact do

        def factorial(n) when n > 1 do
                n * factorial(n - 1) 
        end

        def factorial(n) when n <= 1 do
                1  
        end 

end 
```

The reader should try doing the same with a counting up approach.

## CHAPTER 5-COMMUNICATING WITH HUMANS
We are introduced with yet another standard data type, which are strings. They are specified within double quotes.

There are a number of operations allowed,for example-

1.Concatenation - <>

`"el" <> "ixir"`   results in "elixir"

2.Interpolation of variables or results into a string - #{}
```elixir
a = "this"
b = "The value of a is #{a}"
b = "The value of a is this"
```
This works for values that can intuitively be interpreted as strings. On the contrary, we want to work with something like tuples, we can use `#{inspect a}`.

3.The chapter also introduces == and === but doesn't really tell what the difference is, which is noticed when comparing integers and floats. (=== is more strict)

4.**An important thing to note is that there are no functions available for changing strings , since we are working with a model where contents of a variable aren't changed but can only be transformed(roots of functional programming)**

5.Multi-line strings(also called heredocs) are introduced-enclosed within triple quotes-""" """.

Now, we may want to interact with the user directly and NOT through the shell. We can use the following functions for the same-

1.The IO.getn function is used for receiving a few characters.

`IO.getn("What is the input?",2)`

The first argument is a prompt message while the second argument specifies the number of characters to be input.
However, if there is a character mismatch, there maybe characters left in the buffer due to which reading lines of input is preferred,leaving the buffer empty.

2.The IO.gets function can be used to get a whole line input from user.Takes input till enter pressed.

`IO.getn("What is the input?")`

## CHAPTER 6-LISTS

Enriching the tuple structure, lists are introduced which are ordered sets of elements. It is suggested that in case of lots of data variation, tuples should be used,else lists.

Some basic operations on lists-

1. List flattening and concatenation to avoid nesting of lists within lists (which is usually not our intention while working with 2 lists).

```elixir

a = [1, [2, 4, 8], 16, 32] 
List.flatten(a) gives [1, 2, 4, 8, 16, 32] 

c = [1, 2, 4] 
d = [8, 16, 32] 
Enum.concat(c, d) gives [1, 2, 4, 8, 16, 32]
c++d also gives [1, 2, 4, 8, 16, 32]

```

The head and tail structure of lists in elixir helps understand the &quot;counting down style&quot; of recursion very clearly, because a list is processed as having a head and a tail.Process the head,extract the rest of the elements i.e. the tail and make a recursive call again so as to again get a head and a tail. This is repeated until we reach the last element. (and the tail becomes empty).

Given below is a code which helps us understand product calculation of elements of a list,using recursion and the concept of head and tail.Note how the extraction of head and tail done through pattern matching is done.

```elixir

 defmodule Overall do 

                 def product([]) do
                         0  
                 end

                 def product(list) do  
                         product(list, 1) 
                 end

                 def product([], accumulated_product) do 
                         accumulated_product  
                 end

                 def product([head | tail], accumulated_product) do  
                         product(tail, head * accumulated_product) 
                 end
end

```

The variable accumulated_product stores the product,and an empty list is assumed to have the value 0. The second function clause acts as a &quot;catcher function&quot;-sort of a &quot;gateway&quot;- which calls the real working function. 

A throw back to the fact that strings in single quotes are lists hence we can pass them to the function too ,though get strange results.

## CHAPTER 7-NAME VALUE PAIRS

Tuples and lists aren't enough because tuples can contain a variety of types which can lead to maintenance issues, on the contrary yet a similar problem is that lists are also &quot;just a sequence of often similar parts&quot;.

This chapter takes us through various ways of organizing data, enriching the structure further and further as we move from tuples to keyword lists and maps, to structures.

**A side note mentions that &quot;all these functions create copies or new versions of the list, as in elixir BEING A FUNCTIONAL language, the original list remains untouched.**

* **Want name value pairs in the most basic sense?-KEYWORD LIST**

It is a list containing key and value pairs,with the intention of "calling out things by name", where the key is usually an atom. Elixir recognizes this format known as the keyword list format .
The KEYWORD module provides various functions for accessing,deleting and adding elements to such a list.


``` elixir

atomic_weights = [hydrogen: 1.008, carbon: 12.011, sodium: 22.99] 

gives

[hydrogen: 1.008, carbon: 12.011, sodium: 22.99]

```
Some of the operations permitted-

```elixir

 Keyword.get(atomic_weights, :hydrogen) 

gives

1.008 

Keyword.has_key?(atomic_weights, :carbon) 

gives

true

Keyword.put_new(atomic_weights, :helium, 4.0026) 

gives

[helium: 4.0026, hydrogen: 1.008, carbon: 12.011, sodium: 15.999]


```
Can further extend to lists of tuples with multiple keys(not necessarily unique).
 

* **Want the keys to be unique?- HASH DICTIONARIES**

```elixir

planemo_hash = Enum.into([earth: 9.8, moon: 1.6, mars: 3.71], HashDict.new())

gives

#HashDict<[earth: 9.8, mars: 3.71, moon: 1.6]> 

```

Similar operations on hash dicitonaries can be used, as was the case with keyword lists.

* **Dont want to traverse a list and have a &quot;direct access&quot; organisation?-MAP**

Even if we are using keyword lists to implement the concept of name value pairs, we are essentially walking through the whole list which might be unnecessary overhead.
Hence,maps.

```elixir

planemo_map = %{:earth => 9.8, :moon => 1.6, :mars => 3.71} 

gives 

%{earth: 9.8, mars: 3.71, moon: 1.6}

```

Also,unlike keyword lists,maps allow any type to be used as keys or values.

```elixir

number_map=%{2 => "two", 3 => "three"} 

gives

%{2 => "two", 3 => "three"}

```

* **Want a map but keep track of key names and not use invalid keys? -STRUCTURE**

```elixir

defmodule Planemo do  
        defstruct name: :nil, gravity: 0, diameter: 0, distance_from_sun: 0 
end 

```

With structures, we can do pattern matching with the whole of the record as well as with individual fields,as shown-

```elixir

defmodule StructDrop do
 
        def fall_velocity(t = %Tower{planemo: planemo, height: distance}) do 
                IO.puts("From #{t.name}'s elevation of #{distance} meters on #{planemo},")    
                IO.puts("the object will reach #{fall_velocity(planemo, distance)} m/s")    
                IO.puts("before crashing in #{t.location}") 
        end

        def fall_velocity(:earth, distance) when distance >= 0 do 
                :math.sqrt(2 * 9.8 * distance) 
        end

        def fall_velocity(:moon, distance) when distance >= 0 do 
               :math.sqrt(2 * 1.6 * distance)
        end
 
        def fall_velocity(:mars, distance) when distance >= 0 do
               :math.sqrt(2 * 3.71 * distance)  
        end 

end

```
 
Here , t is assigned the structure where planemo and distance are this t&#39;s plameno and height fields respectively(thus the direct field matching) while the t itself is a structure as &quot;t.name&quot; is used, hence t has been matched as a whole to the structure tower.

Now,time to add some behavior to the structure with the help of &quot;PROTOCOLS&quot;.

```elixir

defprotocol Valid do 
        def valid?(data) 
end 
```

Here, valid?/1 itself is unimplemented and varies from structure to structure, obviously.An example implementation has been shown-

```elixir

defmodule Planemo do  
        defstruct name: :nil, gravity: 0, diameter: 0, distance_from_sun: 0 
end


defimpl Valid, for: Planemo do 
        def valid?(p) do   
                 p.gravity >= 0 && p.diameter >= 0 &&    p.distance_from_sun >= 0 
        end 
end 
```

A very important note is to observe the use of defimpl instead of def itself, which is not at all explained in the book as of now. It boils down to the basic difference between BEHAVIOR and PROTOCOL,giving way to-polymorphism in elixir.

_**quoting from https://www.djm.org.uk/posts/elixir-behaviours-vs-protocols-what-is-the-difference/**_

Protocols allow the defining of interfaces (a series of functions) which can go on to be implemented by any data type and then used generically; and Behaviours define a common interface to a module, so that modules can be used (Means we can have many defimpl?)

Imagine a scenario where you have a series of varying data types that you need to print information about. Each data type stores its data in a unique way and has unique properties, and you also want the function to be able to work with data types that other developers may bring to the table. Here is where we would write a Protocol, perhaps named Info which contains a function called info that takes one argument - the data type instance to print information about. The various data types would then implement the Info protocol by defining their own implementations of the info function which each print information about the type instance that is helpful to the user.

## CHAPTER 8-HIGHER ORDER FUNCTIONS AND LIST COMPREHENSIONS

Higher order functions are functions that accept other functions as arguments.This chapter just explains the use of higher order functions and their applications when dealing with lists.

A sample definition-

```elixir

defmodule Hof do  
        def tripler(value, function) do 
                3 * function.(value) 
        end 
end

```

Now, we can see the working as-

```elixir

 Hof.tripler(6, fn(value) -> 20 * value end) 

which gives

360

```

Throwback to chapter 2 where we saw that when assigning functions to variables, the variables.(argument) notation has to be used.

Where do such functions come to our use? Lists.Say we want to square all the values of a list-

1.`  Enum.map(1..3, square) ` which gives `[1, 4, 9]`

2.` for value <- list, do: value * value ` 

which is known as list comprehension.
Worth quoting the way this is meant to be read out-" For each value in list list , create an entry value \* value in a new list.You can also use ranges in a list comprehension: for value ← 1..3, do: value \* value ."

## CHAPTER 9-PLAYING WITH PROCESSES

Processes are independent components built from functions that communicate with each other by sending and receiving messages.It is from here that the we start to feel the real use of elixir. 

Each process has a unique identifier, known as the Process Identifier(PID) , which can be accessed as follows-

` self()  ` gives the shell process PID.

&quot;Elixir much prefers that you treat pids as abstractions.&quot;

Sending a message to a given PID-

`send(self(), :test1)`  gives :test1 on the shell.

The function flush() can be used to see what is remaining in the mailbox. Flushing removes these messages too.

Now,so far we have dealt with synchronous operations. However, that may not be the case when sending and receiving messages simultaneously. Hence,implementing functions asynchronously ,which is the first step to achieve concurrency, is attained by &quot;spawning&quot; processes from modules.

```elixir

defmodule Bounce do  
        def report do    
                receive do     
                        msg -> IO.puts("Received #{msg}")    
                        report()
                end  
        end 
end

```
Now, so as to create a process, we do the following-

` pid = spawn(Bounce, :report, [])`

Calling the spawn function with the module name as the first argument,the function name(as an atom) as the second, and the argument set in list form, will turn the function into a &quot;free standing&quot;process.The PID of this process created is returned from the spawn function and now sending any message to the pid will execute the function ASYNCHRONOUSLY.
Note that an additional recursive call in the definition makes sure that the function run again and again for future incoming messages.


We can also add a parameter to keep track to number of incoming messages.

```elixir

defmodule Bounce do  
        def report(count) do
                new_count = receive do     
                        msg -> IO.puts("Received #{count}: #{msg}")     
                        count + 1    
                end   
                report(new_count)  
        end 
end 

```
Now rather than always wanting to access a given process through a PID, we can associate a PID with an atom through register function.

`pid1 = spawn(Bounce, :report, [1]) `

and

`Process.register(pid1, :bounce) `

Now when we say

`send(:bounce, :hello) `

we get

```
:hello 
Received 1: hello
```
Similarly, we can also get the PID corresponding to a name and also deregister a process.

Passing incorrect arguments to a process will make the shell report an error and the process goes away.Thus,processes are fragile.

Elixir allows processes to be used by the entire system which intuitively seems to go against the thumb rule of &quot;not using global variables&quot;. However, if we look at registered processes as &quot;services&quot;, usable in mulitple contexts,we get useful &quot;entry points&quot; for our programs.

Next, we move on to the communication of processes amongst themselves.Here, we send the PID back to the shell which can be seen in the shell on flushing.The send function defined inside drop sends to the PID specified by &quot;from&quot;, which is received from the shell, specified by self() as shown.

```elixir

defmodule MphDrop do  

        def mph_drop do    
                drop_pid = spawn(Drop, :drop, [])   
                convert(drop_pid) 
        end

        def convert(drop_pid) do    
                receive do      
                        {planemo, distance} ->  
                                send(drop_pid, {self(), planemo, distance})       
                                convert(drop_pid)      
                        {planemo, distance, velocity} ->       
                                mph_velocity = 2.23693629 * velocity   
                                IO.write("On #{planemo}, a fall of #{distance} meters ")
                                IO.puts("yields a velocity of #{mph_velocity} mph.")     
                                convert(drop_pid) 
                end  
        end 
end 

```

## CHAPTER 10-EXCEPTIONS,ERRORS AND DEBUGGING

The most common errors ever ecountered will be (in the order of their difficulty in debugging, from the easiest to most difficult)-

1.Compilation errors and compiler warnings

2.Runtime errors, those enocuntered while the code is running

3.Logical errors, nothing wrong with the syntax and hence even more difficult to diagnose.

We can &quot;try&quot; to implement a piece of code and then &quot;rescue&quot; in case any error is encountered,with the help of the try rescue construct.

```elixir

defmodule Drop do 
       def fall_velocity(planemo, distance) do   
               try do      
                       gravity = case planemo do
                                         :earth -> 9.8        
                                         :moon -> 1.6      
                                         :mars -> 3.71     
                                 end      
                       :math.sqrt(2 * gravity * distance)    
               rescue     
                       ArithmeticError -> {:error, "Distance must be non-negative"}      
                       CaseClauseError -> {:error, "Unknown planemo #{planemo}"}    
               end  
       end 
end 

```

An 'after' clause will always run irrespective of whether an error was encountered or not. It is similar to &quot;finally&quot; in java.

This chapter also introduces &quot;logging&quot; errors, only a small extension of IO.puts to help in debugging,or logging to other places.

Tracing messages with the help of :dbg module

To illustrate tracing function calls and arguments passed,let us examine the factorial function using the counting up technique. 

```elixir

defmodule Fact do

        def factorial(n) when n > 1 do    
                IO.puts("Calling from #{n}.")    
                result = n * factorial(n - 1)    
                IO.puts("#{n} yields #{result}.")    
                result  
        end

        def factorial(n) when n <= 1 do    
                IO.puts("Calling from 1.")    
                IO.puts("1 yields 1.")    
                1  
        end 
end 

```


The following will then help us trace-

`:dbg.tracer()`

` :dbg.tpl(Fact, :factorial, [])`

then 

` Fact.factorial(4) `

will give

```
1 yields 1.
(<0.26.0>) call 'Elixir-Fact':factorial(4) 
(<0.26.0>) call 'Elixir-Fact':factorial(1,4,1) 
2 yields 2. 
(<0.26.0>) call 'Elixir-Fact':factorial(2,4,1)
3 yields 6. 
(<0.26.0>) call 'Elixir-Fact':factorial(3,4,2) 
4 yields 24. 
(<0.26.0>) call 'Elixir-Fact':factorial(4,4,6) 
finished! 
(<0.26.0>) call 'Elixir-Fact':factorial(5,4,24) 
24

```

Note that the trace is happening in a separate process, the lineup is not exactly how we would want it to be.


## CHAPTER 11-STATIC ANALYSIS,TYPESPECS AND TESTING

Static analysis, as the word &quot;static&quot; suggests is the process of debugging code without actually running the program. The use of a tool named (Dialyzer)(DIscepancy AnalYZer for ERlang programs) is discussed.

Type specs, again as the name suggests can help us specify the types of each argument received by the function which makes  work for Dialyzer easier. This is done with the help of @spec notation before each function definition.

```elixir

@spec fall_velocity({atom(), number()}, number()) :: float()   
def fall_velocity({_planemo, gravity}, distance) when distance > 0 do        
        :math.sqrt(2 * gravity * distance)    
end

```

Now comes unit testing.

```elixir

defmodule DropTest do  
use ExUnit.Case, async: true

            test "Zero distance gives zero velocity" do    
                   assert Drop.fall_velocity(:earth,0) == 0 
            end

            test "Mars calculation correct" do    
                   assert Drop.fall_velocity(:mars, 10) == :math.sqrt(2 * 3.71 * 10) 
            end 
end 

```
In the above code,the `async:true` allows tests to run parallely 

Can also have setup and teardown tests, i.e. tests running before and after each test.

## CHAPTER 13-GETTING STARTED WITH OTP

Process Oriented Programming is what we have been doing till now, thought we know that concurrency can give us problems like race conditions.

For facilitating large scale projects which are meant to be machine and system independent, a set of libraries known as OTP- Open Telecom Platform has been created. Processes and their activities are formalized into  behaviors,most commonly-GenServer (generic server) and Supervisor.

Along with this,the Mix tool can help us encapsulate the OTP code into a single runnable system.

Till now we have been creating processes,sending messages from one process to another and so on.We can neatly implement these functionalities with the help of genserver.

```elixir

defmodule DropServer do  
use GenServer

        defModule State do
             defstruct count: 0  
        end

        # This is a convenience method for startup,sets up the process
 
        def start_link do    
             GenServer.start_link(__MODULE__, [], [{:name, __MODULE__}])  
        end

        # These are the callbacks that GenServer.Behaviour will use  
 
        def init([]) do    
             {:ok, %State{}}  
        end
 
        #Handles synchronous calls,triggered by GenServer.call

        def handle_call(request, _from, state) do    
             distance = request    
             reply = {:ok, fall_velocity(distance)}
             new_state = %State{count: state.count + 1}    
             {:reply, reply, new_state}  
        end

        #Handles asynchronous calls,triggered by GenServer.cast

        def handle_cast(_msg, state) do    
             IO.puts("So far, calculated #{state.count} velocities.")   
             {:noreply, state}  
        end

        #Deals with non OTP random messages

        def handle_info(_info, state) do    
             {:noreply, state}  
        end

        #Cleaning up the process,triggered by failure or shutdown

        def terminate(_reason, _state) do    
             {:ok}  
        end

        #Lets us switch out code without losing state

        def code_change(_old_version, state, _extra) do    
             {:ok, state}  
        end

        # internal function  
        def fall_velocity(distance) do    
              :math.sqrt(2 * 9.8 * distance)  
        end

end 

```
We will go through the above function by function. There are some direct quotes from the book itself.
* The module name should imply that we are going to comply with the genserver model.

* &quot;use genserver&quot; says that we will use the library.

Inside the DropServer module, we have defined another module i.e. a nested module, note the use of def**\M\**odule called &quot;State&quot;.Structure created keeps track of the number of calls made.We can have more than one field regarding the context.

The start\_linkn function isnt really required, will just start up the process.\_\_MODULE\_\_ returns the name of the current module,used as the name for this process.The next argument will be the list of arguments to be passed to the module.Next argument is a list of &quot;options&quot;. Here, it is registered with all associated noted.

Quoting directly because nicely explained-

* init/1 creates a newstate structure instance whose count field is zero—no velocities have yet been calculated.
* The two functions that do most of the work here are handle\_call/3 and handle\_cast/2 .
* For this demonstration, handle\_call/3 expects to receive a distance in meters and returns a velocity for a fall from that height on earth, while handle\_cast/2 is a trigger to report the number of velocities calculated.
* handle\_call/3 makes synchronous communications between Erlang processes simple.

NOTE-init gets called only when start\_link sets up the service. It does not get called if you recompiled the code. If your new code requires any changes to the structure of its state, your code will break the next time it&#39;s called.

Now we talk about process management, for which we have a SUPERVISOR.

```elixir

defmodule DropSup do 
use Supervisor
           # convenience method for startup

           def start_link do    
                     Supervisor.start_link(__MODULE__, [], [{:name, __MODULE__}]) 
           end

           # supervisor callback

           def init([]) do    
                     child = [worker(DropServer, [], [])]    
                     supervise(child, [{:strategy, :one_for_one}, {:max_restarts, 1},      {:max_seconds, 5}]) 
           end

           # Internal functions (none here) 

end

```

* The init/1 function’s job is to specify the process or processes that the supervisor is to keep track of, and specify how it should handle failure.
* The worker/3 function specifies a module that the supervisor should start, its argument list, and any options to be given to the worker’s start_link function. In this example, there is only one child process to supervise, and the options are given as list of key/value tuples.
* The supervise/2 function takes the list of child processes as its first argument and a list of options as its second argument.
The :strategy of :one_for_one tells OTP that it should create a new child process every time a process that is supposed to be :permanent (the default) fails
* The next two values define how often the worker processes can crash before terminating the supervisor itself. 
* The supervise function takes those arguments and creates a data structure that OTP will use. By default, this is a :permanent service, so the supervisor should always restart a child when it fails.