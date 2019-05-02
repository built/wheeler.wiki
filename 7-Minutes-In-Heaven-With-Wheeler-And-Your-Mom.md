A brief introduction. (To Wheeler, not your mom.)
-------------------------------------------------

Wheeler is a programming language. It's different. There are no variables, functions, or objects. 

You are alone on an island with a banana, a monkey, and a telescope.


LET THE GAMES BEGIN
-------------------
-------------------

Everything that you can point to, think about, or lick in the known universe is a *Category*. Nouns, verbs, adjectives, gerunds, participles (past, present, up, down, charmed), etc.. Everything.

### LESSON: EVERYTHING IS A CATEGORY.

Brilliant.

The color red is a category. A car is a category. You can say that a car is red. If you do that, you're putting that car into the red Category. Let's say this with Wheeler.

FIRE UP YON BIGWHEEL:

    $ ./bigwheel

    Wheeler 0.1.0
    Type 'exit', 'quit', or 'q' to quit.
    >>

Oooh! Intimidating.

NOW TYPE, MONKEY!! 

    >> car red
    >>

Hear that? It's the sound of silence. What you don't know is that under the hood, behind the scenes, where the sun don't shine, Wheeler has just put 'car' into the 'red' category.

BUT! Did you realize that Wheeler has also put 'red' into the 'car' category? I bet you didn't. But it did. This connecting of things is called a *Relation*.

### LESSON: RELATIONS GO BOTH WAYS.

Not unlike Einstein County. You know, where everyone's relative?


Anywho...

Do you know what they call a Royale with Cheese in France? 

A ROYALE WITH CHEESE! 

Jeez. Keep up.

##### BEHOLD THE CATEGORY ACCELERATOR!

Did you notice how we made that relation between 'car' and 'red'? We just put the two things next to each other. That's it. You do that in a Wheeler statement and ZAP, things are connected, forever, in holy matrimony.

    >> "You" "Your mom"


Ew! You have issues. Seriously. 

Your mom is totally nice though. I imagine.

Back to the category accelerator: We take some categories, put them together in a statement and then SLAM the statement through evaluation.

KABLAMO! 

Fallout? Worse: Side effects!


#### MY GOD, IT'S FULL OF STATE!
<hr>


### LESSON: INTERACTIONS CREATE RELATIONS


By the way, you've just written more Wheeler code that 6.999 billion people. YOU ARE AWESOME.

"HEY WAIT!", you should have said. Are you even reading this sentence right now?

Did you notice back there when we were typing in 'red' and 'car' that we didn't have to declare anything? We just reached out to the universe and plucked our categories from the nothingness. LOOK, SNOZZBERRIES!


### LESSON: EVERY CATEGORY ALREADY EXISTS.

It just might not exist on your particular computer until you mention it. Learn to be okay with that.


----------------
MILEPOST LAZY 8
----------------


Let's review what we know so far. Everything is a category, all categories already exist (conceptually), putting categories together in a statement and evaluating that statement causes interactions between categories, which in turn establish relations between categories, and that's **HOW BABBY GET MADE**.


Fantastic. So if you're still sober, what we're saying is that Wheeler is all about data, and building relationships between pieces of data. Think about your favorite programming language that isn't Wheeler. What does it do with data? Perhaps data structures or objects? And those things connect with other things, right? The crime you've just witnessed is Wheeler's way of dealing with data instead of using data structures or objects.

**NO ONE SAY GRAPH THEORY OR THE GOPHER GETS IT!**


------------
## OK, STRETCH.


Sweet, so you can connect some stuff and then it just sits there. **WHAT AN AWESOME PROGRAMMING LANGUAGE.**


Happily, Buddha provide. Actually, Wheeler provide, but it's more fun to rope in the Buddha so we seem hip and mystical. 

What is actually provided? Categories. **REMEMBER LESSON 1?** C'mon!

---

Quiet! Quiet time. Library voices.


**PONDER THE FOLLOWING CODE WITH GREAT REVERENCE.**

    >> transition (pattern foo) (action bar)

Seriously, you have to believe or it won't work. It's like dowsing. Or nuclear fusion.

This snippet of code is called a *Transition*. No, it won't turn lead into gold or bend genders (either of which could be interesting and/or lucrative). Instead, transitions are how Wheeler gets things done. You'll notice three built-in categories: transition, pattern, and action.

### LESSON: TRANSITIONS ARE COMPOSED OF A PATTERN AND AN ACTION

You'll also notice that some things are in parentheses. 

### LESSON: PARENTHESES LIMIT THE SCOPE OF INTERACTIONS

So in the code, 'action' and 'bar' are now related, but 'bar' and 'transition' are not. Well at least not directly. Shirt-tail relatives, perhaps.

More on that never.


### MIRA, DIEGO! 
(Look, Cornelius!)

    >> transition (pattern fast car) (action print "WORLD'S BIGGEST TRACY CHAPMAN FAN ON BOARD")
    >> fast car
    WORLD'S BIGGEST TRACY CHAPMAN FAN ON BOARD

Now, at this point the gears might start turning in your head.

If relations go both ways...

    >> car fast
    WORLD'S BIGGEST TRACY CHAPMAN FAN ON BOARD


**YOU ARE A GODDAMNED GENIUS PRIVATE! YOU ARE GOING TO BE A GENERAL SOME DAY!**

### LESSON: TRANSITIONS MAKE THINGS HAPPEN.

-------

Hey, wait. Aren't these programming language intros supposed to have a "Hello, world!" program?

**DAMN IT, I FORGOT.**

Sorry. 

Here you go:

    >> print "Hello, world!"
    Hello, world!

Can I go home now? Oh. I should show you how this works. Okay, super-serious time. Everyone have on their super-serious faces?

*CUE SCOOBY-DOO EXPLORING-THE-MANSION MUSIC.*

Wheeler has some built-in categories, including one that lets you print things out. Otherwise things would get boring.

Here's the definition for 'print':

    transition (pattern print (string) ) (action STDOUT)

English translation: Any time the 'print' category interacts with a category that is related to 'string', print that category out on STDOUT.

Lucky for us, Wheeler marks anything in double quotes as being in the 'string' category. So this works:

    >> print "Hello, world!"
    Hello, world!

Ah, there you are being clever again. Yes, this works too:

    >> "Hello, world!" print
    Hello, world!

**TEN POINTS TO WHIFFLEBALL!**

### LESSON: PATTERNS CAN MATCH ON LITERAL OR RELATED CATEGORIES.


----------------
TAU OF WHEELER
----------------

Let's once again review what we know so far:

Everything is a category, all categories exist, putting categories in a statement causes them to interact, and interactions create relations between categories.

AND THEN...

To make something happen, create a transition. Transitions are a coupling of a pattern and an action. Patterns are checked whenever there is an interaction. A pattern can match on a literal category or on a category that is related to some category. If the pattern for a transition sees a match, BLAM, it evaluates the action. Then side effects happen. Hopefully some of those side effects are what you wanted.



----------------
----------------
THE END!
----------------
----------------



*Giggity.*



