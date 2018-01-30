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







 