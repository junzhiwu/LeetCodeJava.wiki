Welcome to the CleanCodeNotes wiki!
## Chapter 2: Meaningful Names
### Use Intention-Revealing Names: tips
1. take time to choose good name and change them when you find better ones (with intended meaning)
2. if a name requires a comment, then the name does not reveal its intent
3. Care both the simplicity and implicity of the code.
   simplicity is the number of operators and constants, and the number of nesting levels.
   implicity is the degree to which the context is not explicit in the code itself. It requires that we know:
   1) what kind of things are in the name?
   2) what is the significance?

### Avoid Disinformation
1. must avoid words whose entrenched meaning leaves false clues that obscure the meaning of the code.
   e.g. hp, aix, sco (Unix platforms or variants)
2. do not refer to a grouping of XXX as an accountList unless it's actually a List, use XXXGroup or buchOfXXX or just XXXs would be better.
3. be aware of using names that vary in small ways. Avoid using disinformative names that including lower-case L or uppercase o as variable names, especially in combination.

### Make Meaningful Distinctions
1. sometimes you can't use the same name to refer to two different things in the same scope, you may be tempted to change one name in an arbitrary way. It's not sufficient to add number series of noise words, they are noninformative: they provide no clue to the author's intention.
2. noise words are another meaningless distinction. e.g. _Info_ and _Data_ are indistinct noise words like a, an and the.
3. There is nothing wrong with using prefix conventions like a(for all local variables) and the (for all function arguments). The problem comes in when you decide to call a variable theXX because you already have another variable named XX.
4. Noise words are redundant. The words variable and table should never appear in a variable name and table name. When you have two names, you should ask yourself: what should you understand as the distinction? 
5. Distinguish names in such a way that the reader knows what the differences offer.

### Use Pronounceable Names
1. make your names pronounceable. if you cannot pronounce a name, you cannot discuss it without sounding like an idiot.

### Use Searchable Name
1. single-letter names and numeric constants have a problem that they are not easy to locate across the body of text. 
2. Single-letter names can ONLY be used as local variables inside short methods. _The length of a name should correspond to the size of its scope._

### Avoid Encodings
Encoding type or scope information into names simply adds an extra burden of deciphering.

### Hungarian Notation (HN)
nowadays HN and other forms of type encodings are simply impediments. 

### Member Prefix
You also don't need prefix member variable _m anymore.

### Interfaces and Implementations
If you are building an interface which will be implemented by a concrete class. Name it by leaving the interface unadorned. If you must encode either the interface or implementation, choose the implementation (nameImp).

### Avoid mental mapping
1. Readers shouldn’t have to mentally translate your names into other names they already know. 
2. in most other contexts a single-letter name is a poor choice; it’s just a place holder that the reader must mentally map to the actual concept.
3. One difference between a smart programmer and a professional programmer is that the professional understands that clarity is king. Professionals use their powers for good and write code that others can understand.

### Class Name
1. Classes and objects should have noun or noun phrase names, and avoid using Manager, Processor, Data, or Info in the name of a class. 
2. A class name should not be a verb.

### Method Name
1. Methods should have verb or verb phrase names.
2. Accessors, mutators, and predicates should be named for their value and prefixed with get,
set, and is according to the javabean standard
3. When constructors are overloaded, use static factory methods with names that describe the arguments
  e.g. Complex fulcrumPoint = Complex.FromRealNumber(23.0); is better than Complex fulcrumPoint = new Complex(23.0);
4. Consider enforcing their use by making the corresponding constructors private

### Don't Use Cute Name (they will be memorable only to people who share the sense of humor and remember the joke)
1. Choose clarity over entertainment value.
2. Don’t tell little culture-dependent jokes. Say what you mean. Mean what you say.

### Pick One Word per Concept
1. Pick one word for one abstract concept and stick with it
2. It’s confusing to have a controller and a manager and a driver in the same code base. 
3. It’s confusing to have fetch, retrieve, and get as equivalent methods of different classes
4. What is the essential difference 

### Don’t Pun
1. Avoid using the same word for two purposes. Using the same term for two different ideas is essentially a pun.
2. we should use a name like insert or append instead. To call the new method add would be a pun.

### Use Solution Domain Names
1. use computer science (CS) terms, algorithm names, pattern names, math terms, and so forth. 
2. It is not wise to draw every name from the problem domain because we don’t want our coworkers to have to run back and forth to the customer asking what every name means when they already know the concept by a different name.

### Use Problem Domain Names
1. when there's no programmer-eese for what you're doing, use the name from the problem domain.
2. separating solution and problem domain concepts is part of the job of a good programmer and designer.
3. The code that has more to do with problem domain concepts should have names drawn from the problem domain.

### Add Meaningful Context
place names in context for your reader by enclosing them in well-named classes, functions, or namespaces. 
Do the variables need a more meaningful con-text?

### Don’t Add Gratuitous Context
Shorter names are generally better than longer ones, so long as they are clear. 
Add no more context to a name than is necessary.
If I need to differentiate between MAC addresses, port addresses, and Web addresses, I might consider PostalAddress, MAC, and URI. 
Precise is the point of all renamings. 