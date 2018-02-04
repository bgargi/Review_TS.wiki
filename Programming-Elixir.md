## WORKING WITH MULTIPLE PROCESSES

```elixir
#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Spawn1 do
  def greet do
    receive do
      {sender, msg} ->
        send sender, { :ok, "Hello, #{msg}" }
    end
  end
end

# here's a client
pid = spawn(Spawn1, :greet, [])
send pid, {self(), "World!"}

receive do
  {:ok, message} ->
    IO.puts message
end

send pid, {self(), "Kermit!"}
receive do
  {:ok, message} ->
    IO.puts message
end
  
```
The above is a very simple example of a sample function which is spawned into a process.On running it,we obtain-

``` 
iex> c("spawn2.exs")
Hello World!
.... just sits there ....
```
The first message is sent back and is printed as "Hello World" but the second one is nowhere to be seen. The second receive do construct just waits for the message but the message is never received , because the it is written to only handle a single message, after which it exits.

One way to deal with it would be to exit after a certain "time limit" with the help of an after statement as shown-

```elixir

#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Spawn3 do
  def greet do
    receive do
      {sender, msg} ->
        send sender, { :ok, "Hello, #{msg}" }
    end
  end
end

# here's a client
pid = spawn(Spawn3, :greet, [])

send pid, {self(), "World!"}
receive do
  {:ok, message} ->
    IO.puts message
end

send pid, {self(), "Kermit!"}
receive do
  {:ok, message} ->
    IO.puts message
  after 500 ->
    IO.puts "The greeter has gone away"
end
  
```
This will make the process exit after 500 milliseconds.
However, we may want to handle multiple instructions.An intuition will be repition,using loops or recursion. Since there is no such concept of a loop in elixir, we make use of recursion by adding a function call to self in the definiton only, as shown-

```elixir
defmodule Spawn4 do
  def greet do
    receive do
      {sender, msg} ->
        send sender, { :ok, "Hello, #{msg}" }
        greet()
    end
  end
end
```
Now,after handling a single message, there is another callback to greet itself which will make it wait for another message.
One concern could be the amount of memory used while the recursive call, which could potentially lead to running out of memory in case of multiple messages.However, Elixir implements "tail call implementation". 
This means that if the last statement to be executed in the function is ONLY THE FUNCTION CALL ITSELF,then the runtime "simply jumps back to the start of the function" rather than creating a new stack.
Note that the last statement must be the function call only, nothing else.(Not even an operation,say multiplication,with the function call).

Now,let us understand the concept of process overhead, and what we mean by "low overhead".
The follow code creates n processes,and each proccess receives a number,increments it,and sends it.

```elixir
#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Chain do
  def counter(next_pid) do    
    receive do
      n -> 
        IO.puts("#{inspect self()} sending #{n+1} to #{inspect next_pid}")
        send next_pid, n + 1
    end
  end

  def create_processes(n) do
    last = Enum.reduce 1..n, self(), 
             fn (_,send_to) -> 
               spawn(Chain, :counter, [send_to]) 
             end 

    send last, 0     # start the count by sending a zero to the last process

    receive do       # and wait for the result to come back to us
      final_answer when is_integer(final_answer) -> 
        "Result is #{inspect(final_answer)}"
    end
  end

  def run(n) do
    IO.puts inspect :timer.tc(Chain, :create_processes, [n])
  end
end
```
Let us go through the code piece by piece.
The counter function received the PID of the next process,and on receiving an integer n,it sends the next pid a message containing n+1, which complies with what we want -a number being received by a process and being sent to the next after being incremented.
The major function we see here is the create_processes function.
 
It is passed n,which is the number of processes which we intend to create. While creation, each process created should know about the process created before it to which it can send the updated number to.
That is being done in `last = .... `.
Before we can understand the 'last' variable assignment, lets look into the Enum.reduce function call.

Quoting directly from Elixir Hexdocs-
https://hexdocs.pm/elixir/master/Enum.html#reduce/2
"
`reduce(enumerable, acc, fun)`


The initial value of the accumulator is acc. The function is invoked for each element in the enumerable with the accumulator. The result returned by the function is used as the accumulator for the next iteration. The function returns the last accumulator.

"
Mapping this definition to the code here, we observe the following-

1.The enumerable here is the the range 1...n ,which is basically 1,2,3...n.

2.In each iteration,the accumulator ( with the initial value here i.e. self()) is passed to the function defined next ,which is 

```elixir

fn (_,send_to) -> 
               spawn(Chain, :counter, [send_to]) 
end

``` 


3.In the above function,a new process is spawned each time in which the counter function runs. Note that the third parameter to spawn is the parameter for counter function,which is the next PID.

This function returns the PID for the newly spawned process ,which becomes the accumulators value for the next iteration.
Hence, everytime we spawn the process,we are letting it know of its previous processes PID in the send_to parameter.

4.The reduce function returns the accumulators final value which is the PID of the very last process spawned,and hence is stored in the variable last.

**Let us summarize it briefly.In the first iteration, the function spawns counter with send_to=self ie. the new process created knows that it will send self() the new message it creates.**
**This process PID is returned to reduce as the next accumulator, say s1. s1 is passed to the new process created in the next iteration and hence it will be the destination for the incoming message sent by the process created next.**
**In this manner,each process created knows about its previous process and hence knows whom the send the message. When the chain starts, the last process starts,keeps sending messages untill it is received by self(). This has been illustrated.**

```
iex(5)> self()
#PID<0.85.0>
iex(6)> Chain.create_processes(5) 
#PID<0.108.0> sending 1 to #PID<0.107.0>
#PID<0.107.0> sending 2 to #PID<0.106.0>
#PID<0.106.0> sending 3 to #PID<0.105.0>
#PID<0.105.0> sending 4 to #PID<0.104.0>
#PID<0.104.0> sending 5 to #PID<0.85.0>
"Result is 5"
```

Note that the self() is the last one to receive the message in accordance with the initial value of the accumulator which is self().

Note that guard clauses can be used inside receive do constructs as well.

Coming back to analysing the process overhead,lets look at the run function.It uses a built in Erlang library i.e. tc, which times a functions execution.On passing it the module,function name and arguments, it returns a tuple containing the execution time in microseconds and the function result.

On running it from the command line we get the following results(have removed the IO.puts statement in counter for more clarity)-
```
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(10)"
{2111, "Result is 10"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(100)"
{2334, "Result is 100"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(1000)"
{4887, "Result is 1000"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(10000)" 
{29116, "Result is 10000"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir -r chain.exs -e "Chain.run(400000)"

11:36:55.497 [error] Too many processes


** (SystemLimitError) a system limit has been reached
    :erlang.spawn(Chain, :counter, [#PID<0.75.8>])
    chain.exs:21: anonymous fn/2 in Chain.create_processes/1
    (elixir) lib/enum.ex:1856: Enum.reduce_range_inc/4
    chain.exs:19: Chain.create_processes/1
    (stdlib) timer.erl:197: :timer.tc/3
    chain.exs:33: Chain.run/1
    (stdlib) erl_eval.erl:670: :erl_eval.do_apply/6
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir --erl "+P 1000000" -r chain.exs -e "Chain.run(400000)
> "
{953754, "Result is 400000"}
bgargi@bgargi-Inspiron-7570:~/Desktop$ elixir --erl "+P 1000000" -r chain.exs -e "Chain.run(1000000)
"
{2370193, "Result is 1000000"}
```

Note that we can change the default value of the maximum number of processes(after the error was encountered).
We note that we ran about a million processes **SEQUENTIALLY** in about 2370.193 ms which is about 3 seconds!

This can help illustrate how lightweight elixir processes are.
It is suggested that the reader should execute the same code on their machines and checkout the time.These results were obtained on a machine with 8GB ram and an Intel i5 quad core processer.














LINKING PROCESSES-

```elixir
#---
# Excerpted from "Programming Elixir ≥ 1.6",
# published by The Pragmatic Bookshelf.
# Copyrights apply to this code. It may not be used to create training material,
# courses, books, articles, and the like. Contact us if you are in doubt.
# We make no guarantees that this code is fit for any purpose.
# Visit http://www.pragmaticprogrammer.com/titles/elixir16 for more book information.
#---
defmodule Link2 do
  import :timer, only: [ sleep: 1 ]

  def sad_function do
    sleep 500
    exit(:boom)
  end
  def run do
    spawn_link(Link2, :sad_function, [])
    receive do
      msg -> 
        IO.puts "MESSAGE RECEIVED: #{inspect msg}"
    after 1000 ->
        IO.puts "Nothing happened as far as I am concerned"
    end
  end
end

Link2.run
```
we will see-
```
$ elixir -r link2.exs
** (EXIT from #PID<0.35.0>) :boom

```
On linking 2 processes,each has information about when the other exits and if the child process dies i.e. exits,it kills the other.
trapping ?

## NODES
Node.self gives the current node name. What is a node? a running erlang VM.
We can set name using --s
rmeote node- PID Format changes
Node.list will give us the list of nodes our node currently knows about
on connecting both of them,we can not only run functions on our node but on the other too.

```
Window #1
$ iex --sname node_one
iex(node_one@light-boy)>
Window #2
$ iex --sname node_two
iex(node_two@light-boy)> Node.list
[]
iex(node_two@light-boy)> Node.connect :"node_one@light-boy"
true
iex(node_two@light-boy)> Node.list
[:"node_one@light-boy"]

iex(node_one@light-boy)> func = fn -> IO.inspect Node.self end
#Function<erl_eval.20.82930912>
We can run this with the spawn function.
iex(node_one@light-boy)> spawn(func)
#PID<0.59.0>

iex(node_one@light-boy)> Node.spawn(:"node_one@light-boy", func)
#PID<0.57.0>
node_one@light-boy
iex(node_one@light-boy)> Node.spawn(:"node_two@light-boy", func)
#PID<7393.48.0>
node_two@light-boy


```





 