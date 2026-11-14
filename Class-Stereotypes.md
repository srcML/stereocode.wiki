A **class stereotype** is a simple description of the role of a class in a software system. Class stereotypes can be useful for a variety of software maintenance and evolution tasks. For example, class stereotype information can give clues on how different classes are interacting with each other.<sup>[1]</sup>

# Taxonomy of Class Stereotypes
Class stereotypes can be classified into the following categories:

<table>
    <thead>
        <tr>
            <th>Class Stereotype</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#entity>entity</td>
            <td>Encapsulates data and behavior. Keeper of data model and/or business logic. No controller methods.</td>
        </tr>       
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#minimal-entity>minimal-entity</td>
            <td>Special case of Entity. Consists only of get, set, and command methods</td>
        </tr>   
           <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#data-provider>data-provider</td>
            <td>Encapsulates data and consists mainly of accessor methods</td>
        </tr>       
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#commander>commander</td>
            <td>Encapsulates behavior and consists mainly of mutator methods</td>
        </tr>   
         <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#boundary>boundary</td>
            <td>Communicator with a large percentage of collaborational methods and a low percentage of controller methods. It also doesn't have many factory methods
</td>
        </tr>       
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#factory>factory</td>
        <td>Creator of objects and has mostly factory methods</td>
        </tr>   
         <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#controller>controller</td>
        <td>Provides functionality to control external objects. Consists mostly of controller and factory methods</td>
        </tr>   
           <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#pure-controller>pure-controller</td>
        <td>Special case of controller. Consists only of controller and factory methods</td>
        </tr>       
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#large-class>large-class</td>
        <td>Contains a large number of methods that combine multiple roles, such as Data Provider, Commander, Controller, and Factory</td>
        </tr>   
         <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#lazy-class>lazy-class </td>
        <td>Consists mostly of get, set, and degenerates methods. Occurrence of other methods is low</td>
        </tr>       
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#degenerate>degenerate</td>
        <td>Consists mostly of degenerate methods that do not read/write to the object's state
        </tr>  
          <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#data-class>data-class</td>
        <td>Consists only of get and set methods
        </tr>  
          <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#small-class>small-class</td>
        <td>Consists only of one or two methods
        </tr>  
        </tr>  
          <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Class-Stereotypes#empty>empty</td>
        <td>Has no methods
        </tr>  
    </tbody>
</table>

*TABLE 2. Class Stereotype Classification.<sup>[5]</sup>*

A given class may have one or more of these stereotypes. For example, a **boundary data-provider** class consists mostly of accessor and collaborational methods.

For a struct, a union, an enum, or an interface, the stereotypes large-class, lazy-class, data-class, and small-class take the kind of the type in place of class, such as data-struct, small-union, or small-enum.

# Rules for Class Stereotype Identification
To determine the stereotypes of classes in a given software system, we start by identifying the method stereotypes. This information is then used to calculate the class signatures. Class stereotypes can then be derived from these class signatures using a set of rules that map the class signatures' characteristics to the class stereotype taxonomy.<sup>[1]</sup>

Stereocode labels each named type of the archive, nested types included under their qualified names, such as `Outer::Inner`. Local and anonymous classes get no stereotype. The counts of a type leave out its constructors and destructors. A method counts once in each group that holds one of its stereotypes. A method that appears in several `#if` branches also counts once. Each method that the body of a Java enum constant defines counts as a method of the enum. A type that fits no rule gets the stereotype unclassified.

Notation used in the rules:
* **{stereotype}** is the set of method stereotypes of the type **stereotype**. For example, **{get}** is a set consisting of methods such as get, get collaborator, get incidental, etc.

* **{stereotype category}** is the set of method stereotypes of the category **stereotype category**. For example, **{accessor}** is a set consisting of all accessors (get, predicate, etc) and accessors collaborators (get collaborator, predicate collaborator, etc). The set **{collaborators}** consists of all the collaborational methods (get collaborator, set collaborator, factory collaborator, etc). Thus, the set {non-collaborators} = {methods} - {collaborators}. 

* **{methods}** is the set of all methods in a class.

* **|stereotype|** denotes the cardinality of the set {stereotype}.

### entity
To identify the class stereotype **entity**, the following rules need to be satisfied:

* They contain an accessor besides *get* and a mutator besides *set*<br/>
{accessors} - {get} ≠ ∅ &<br/>
{mutators} - {set} ≠ ∅

* The ratio of collaborational to non-collaborational methods is at most 2:1<br/>
|collaborators| ≤ 2 |non-collaborators|

* They can have factory methods but no controller methods<br/>
|controller| = 0

### minimal-entity
To identify the class stereotype **minimal-entity**, the following rules need to be satisfied:

* The only method stereotypes are get, set, and command/non-void-command <br/>
{methods} - ({get}∪ {set} ∪ {command} 
∪ {non-void-command}) = ∅ & |get| ≠ 0 & |set| ≠ 0 & ({command} ∪ {non-void-command}) ≠ ∅

* The ratio of collaborational to non-collaborational methods is at most 2:1<br/>
|collaborators| ≤ 2 |non-collaborators|

### data-provider
To identify the class stereotype **data-provider**, the following rules need to be satisfied:

* It consists mostly of accessors<br/> 
|accessors| > 2 |mutators| 

* Low control of other classes<br/> 
|accessors| > 2 (|controller| + |factory|)

### commander
To identify the class stereotype **commander**, the following rules need to be satisfied:

* It consists mostly of mutators<br/> 
|mutators| > 2 |accessors| 

* Low control of other classes<br/> 
|mutators| > 2 (|controller| + |factory|)

### boundary
To identify the class stereotype **boundary**, the following rules need to be satisfied:

* More collaborators then non-collaborators<br/>
|collaborators| > |non-collaborators| 

* Not all the methods are factory methods<br/>
|factory| < ${1\over2}$ |methods| 

* Low number of controller methods<br/>
|controller| < ${1\over3}$ |methods| 

### factory
To identify the class stereotype **factory**, the following rules need to be satisfied:

* It consists mostly of factory methods<br/>
|factory| > ${2\over3}$ |methods|
 
### controller
To identify the class stereotype **controller**, the following rules need to be satisfied:

* High control of other classes<br/>
|controller| + |factory| > ${2\over3}$ |methods| 

* Accessor or mutator are present<br/> 
|accessors| ≠ 0 ∨ |mutators|≠ 0

### pure-controller
To identify the class stereotype **pure-controller**, the following rules need to be satisfied:

* Only controller and factory methods with no mutator, accessor, collaborator, or wrapper methods<br/>
|controller| + |factory| ≠ 0 &<br/>
|accessors| + |mutators| + |collaborator| + |wrapper| = 0

* There must be at least one controller method<br/> 
|controller| ≠ 0 

### large-class
To identify the class stereotype **large-class**, the following rules need to be satisfied:

* Categories of stereotypes (accessor with mutator) and stereotypes, factory and controller, are approximately in equal proportions<br/>
${1\over5}$ |methods| < |accessors| + |mutators|<br/> < ${2\over3}$ |methods|<br/>  & ${1\over5}$ |methods| < |factory| + |controller|<br/> < ${2\over3}$ |methods| 

* Controller and factory have to be present<br/>
|factory| ≠ 0 & |controller|≠ 0

* Accessor and mutator have to be present<br/>
|accessors| ≠ 0 & |mutators|≠ 0

* Number of methods in a class is high<br/>
|methods| > average + stdev 

Note that **average** and **stdev** of number of methods are calculated per system. Stereocode computes the average and the standard deviation of the method counts of the types of each run, with constructors and destructors left out. The option `-l` sets the threshold in place of average + stdev.

### lazy-class
To identify the class stereotype **lazy-class**, the following rules need to be satisfied:

* It has to contain get/set methods<br/>
|get| + |set| ≠ 0 

* It might have a large number of degenerate methods<br/>
|degenerate|> ${1\over3}$|methods|

* Occurrence of other stereotypes is low<br/>
|methods| – (|get| + |set| + |degenerate|) <= ${1\over5}$|methods|

### degenerate
To identify the class stereotype **degenerate**, the following rules need to be satisfied:

* It consists of many degenerate methods<br/>
|degenerate| > ${1\over2}$|methods|

### data-class
To identify the class stereotype **data-class**, the following rules need to be satisfied:

* Only the simple accessor/mutators get and set are present<br/>
|get| + |set| ≠ 0 & |methods| – (|get| + |set|) = 0

### small-class
To identify the class stereotype **small-class**, the following rules need to be satisfied:

*  Number of methods in a class is at least 1 and less than 3<br/>
0 < |methods| < 3 

### empty
To identify the class stereotype **empty**, the following rules need to be satisfied:

*  Number of methods in a class is 0<br/>
|methods| = 0 


# References
[1] Dragan, N., Collard, M. L., & Maletic, J. I. (2010, September). Automatic identification of class stereotypes. In 2010 IEEE International Conference on Software Maintenance (pp. 1-10). IEEE.
