
# Design Documents

Over the years I've written a number of design documents. They've ranged from basic CRUD applications that you can probably generate with some scaffolding to crazy complicated distributed systems. Unfortunately, the format of those vary based on whatever organization I've found myself working in. This format is usually some senior/principal engineer's preferred format for reading things and may make sense to me sometimes. The times it doesn't, I usually just play conformist and work to adapt things to my own ... when things don't make sense.

I originally intended to expand on this with my preferred format, things I like to think about, and the like but I've got to play a few games of monster hunter and so I will leave you with my number one tool.

PlantUML. You can find out more about it at plantuml.com. Why plant uml ... because I can type things like:

```
@startuml
Mike -> Alexa: Order me a pizza
Alexa -> Pizza Shop: Orders pizza
Alex -> Mike : Says "I've ordered your pizza"
Pizza Shop -> Pizza Shop : Cooks pizza
Pizza Shop -> Mike : Brings Pizza
@enduml
```

And that should render something like the following:


Hah, it didn't work. I guess I will fix this later.


