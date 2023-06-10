A **method stereotype** is a concise high-level description of the role of a method in a software system. It is a simple form of documentation that is used to provide additional information about the behavioral aspects and responsibilities of a method. Method stereotype information can be used to lay the foundation of more sophisticated forms of documentations and design recovery.<sup>[1]</sup>

**Uses** of method stereotype information include determining the stereotypes of classes,<sup>[5]</sup> improving the precision of metrics calculations,<sup>[1]</sup> measuring the level of improvement or degradation of a method when its role changes,<sup>[3]</sup> improving feature location in source code,<sup>[4]</sup> generating natural language summaries for methods,<sup>[6]</sup> characterizing  commits on version control systems into different types, <sup>[7]</sup> and creating signature descriptors for software systems.<sup>[8]</sup>

# Taxonomy of Method Stereotypes

Method stereotypes can be classified into five main categories depending on the role of a method<sup>[1]</sup>. 

<table>
    <thead>
        <tr>
            <th>Stereotype Category</th>
            <th>Stereotype</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#structural-accessors>Structural Accessor</td>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#get>get</td>
            <td style="text-align: left;">Returns a data member</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#predicate>predicate</td>
            <td style="text-align: left;">Returns Boolean value that is not a data member</td>
        </tr>
        <tr>
            <td style="text-align: center; "><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#property>property</td>
            <td style="text-align: left;">Returns information based on data members</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#void-accessor>void-accessor</td>
            <td style="text-align: left;">Returns information via a parameter</td>
        </tr>       
        <tr>
            <td rowspan=3  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#structural-mutators>Structural Mutator</td>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#set>set</td>
            <td style="text-align: left;">Sets a data member</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#command>command</td>
            <td style="text-align: left;">Performs a complex change to the object’s state. Doesn't return any value</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#non-void-command>non-void-command</td>
            <td style="text-align: left;">Performs a complex change to the object’s state. Returns a non-boolean value</td>
        </tr>
        <tr>
            <td rowspan=4  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#creational>Creational</td>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#constructor-copy-constructor--destructor>constructor</td>
            <td rowspan=4 style="text-align: left;">Creates and/or destroys objects</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#constructor-copy-constructor--destructor>copy-constructor</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#constructor-copy-constructor--destructor>destructor</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#factory>factory</td>
        </tr>
        <tr>
            <td rowspan=2  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#collaborational>Collaborational</td>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#collaborator>collaborator</td>
            <td style="text-align: left;">Works with objects (parameter, local variable, pointer/reference, or return object)</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#controller>controller</td>
            <td style="text-align: left;">Changes only an external object’s state (not this)</td>
        </tr>
        <tr>
            <td rowspan=3  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#degenerate>Degenerate</td>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#incidental>incidental</td>
            <td style="text-align: left;">Does not read/change the object’s state. No calls to other methods of the same object</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#stateless>stateless</td>
            <td style="text-align: left;">Does not read/change the object’s state. One call to other methods of the same object</td>
        </tr>
         <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#empty>empty</td>
            <td style="text-align: left;">Has no statements</td>
        </tr>
    </tbody>
</table>

TABLE 1. Taxonomy of Method Stereotypes.<sup>[2]</sup>


# Structural Accessors
A **structural accessor** is a read-only method that returns information about the state of an object. An accessor method does not modify or change the state of the object, that is, it keeps the data members as it. There are four types: get, predicate, property, and void-accessor.<sup>[1]</sup>

* ### get

A **get** method is a simple accessor that returns the value of some data member.

```c++
// The class DataSource supplies one or more arrays of data
// @stereotype get
bool DataSource::isNull() const{
   return m_is_null;
}

// @stereotype get
const string& DataSource::getName() const; 
    return m_ds_name;
}
```

* ### predicate

A **predicate** method is an accessor that computes a Boolean value from the data member(s) and returns it.

```c++
// @stereotype predicate 
bool DataSource::isValidLabel(const string& label) const{
  vector<string>::const_iterator first = find(m_labels.begin(), m_labels.end(), label);
  bool yes = first != m_labels.end();

  return yes;
}
```

* ### property

A **property** method is an accessor that returns information about an object using data member values. It can compute a result, compare objects, or convert a class object.

```c++
// @stereotype property
unsigned int DataSource::columns () const{
  return static_cast<unsigned int>(m_labels.size());
}

// @stereotype property
int indexOfMin(int index) const {
    int minIndex = 0;
    for (int i = 0; i < data.size(); ++i) {
        if (data[i] < data[minIndex])
            minIndex = i;
    }
    
    return minIndex;
}
```

* ### void-accessor

A **void-accessor** method is an accessor that returns information about an object through a parameter. 

```c++
// @stereotype void-accessor
void minElement(Element& element) const {
    int minIndex = 0;
    for (int i = 0; i < data.size(); ++i) {
        if (data[i] < data[minIndex])
            minIndex = i;
    }
    
    element = data[minIndent];
}
```

# Structural Mutators
A **structural mutator** is a method that modifies the state of an object. There are three types: set, command, and non-void-command.<sup>[1]</sup>

* ### set

A **set** method is a mutator that modifies the value of a data member.

```c++
// @stereotype set 
void DataSource::setName(const string& name){
  m_ds_name = name;
  notifyObservers ();
}

// @stereotype set
void setLabels(const vector<string>& v){
  m_labels = v;
  notifyObservers ();
}

```

* ### command

A **command** method is a mutator that modifies the state of an object in a complex way. A command method does not return any value.

```c++
// stereotype command
void clear(); 

// @stereotype command
void draw(int x, int y);

// @stereotype command
virtual void reserve(int count ); 
```

* ### non-void-command

A **non-void-command** method is a mutator that modifies the state of an object in a complex way and returns a non-boolean value.

```c++
// @stereotype non-void-command
int reshape(int x, int y);

```

# Creational
A **creational** method is a method that creates and/or destroys objects. There are four types: constructor, copy-constructor, destructor, and factory<sup>[1]</sup>

* ### constructor, copy-constructor, & destructor

```c++
// The class DisplayController is an interface between a graphic user interface and the displays
// @stereotype constructor
DisplayController();

// @stereotype copy-constructor
DisplayController(const DataSource&);
	
// @stereotype destructor
~DisplayController();
```

* ### factory

A **factory** method is a creational method that creates an object and returns it to the client.

```c++
// @stereotype factory
PlotterBase* DisplayController::createDisplay(const string& name){
  DataRepController* controller = DataRepController::instance();
  DataRep* rep = controller->createDataRep(name);

  return createDisplay(rep);
}
```

# Collaborational
**Collaborational** methods deal with objects of other classes. There are two types: collaborator, and controller<sup>[1]</sup>

* ### collaborator

A **collaborator** method works on objects that belong to classes other than itself. These objects are usually passed as parameters, created as local variables, or accessed indirectly through a pointer/reference from some data member.

```c++
// @stereotype collaborator
bool DisplayController::hasControlPoints(const PlotterBase* plotter) const{
  bool yes = false;
  const BinToColor* rep = plotter->getValueRep();
  if (rep != 0) {
    yes = rep->hasControlPoints();
  }

  return yes;
}
```
* ### controller

A **controller** method works **only** on objects that belong to classes other than itself.

```c++
// @stereotype controller
void DisplayController::setBinner(PlotterBase* plotter, hippodraw::Axes::Type axis){
  int number = plotter->getNumDataReps();
  for (int i = 0; i < number; i++) {
    DataRep* datarep = plotter->getDataRep(i);
    setBinner(plotter, datarep, axis);
  }
}
```

# Degenerate
A **degenerate** method is a method that has no use of the object's state. There are three types: incidental, stateless, and empty<sup>[8]</sup>

* ### incidental

An **incidental** method is a method that does not read or change an object’s state directly nor indirectly and does not make calls to other methods of the same class.

```c++
// @stereotype incidental
Point add(const Point& n1, const Point& n2) {
  return n1 + n2;
}
```

* ### stateless

A **stateless** method is a method that does not read or change an object’s state directly nor indirectly. This method can make one call to other methods of the same class. 

```c++
// @stereotype stateless
void sort(Point& n1, Point& n2) {
    sort(n1, n2, [](auto n1, auto n2){ return n1 < n2; });
}
```
* ### empty

An **empty** method is a method that has no statements. Probably created to be overridden later. 

```c++
// @stereotype empty
void Point::process() const {

}
```

# Multiple Stereotypes

A method can be labeled with one or more stereotypes. The stereotypes in the categories Accessor, Mutator, and Creational are known as **primary** stereotypes. The stereotypes in the categories Collaborational and Degenerate can be primary as well as **secondary** stereotypes. A method can only have one primary stereotype and one or more secondary stereotypes. For example, a *set-collaborator* is a method that changes an object of another class.<sup>[8]</sup>

```c++
// @stereotype collaborator factory
PlotterBase* DisplayController::createDisplay(const string& name){
  DataRepController* controller = DataRepController::instance();
  DataRep* rep = controller->createDataRep(name);

  return createDisplay(rep);
}
 
// @stereotype collaborator property
const vector<string>& DisplayController::getDisplayTypes() const{
  DataRepFactory* factory = DataRepFactory::instance();

  return factory->names();
}
 
// @stereotype collaborator command
void setIntervalCount (const PlotterBase* plotter, int count){
  int i = activeDataRepIndex(plotter);
  if (i < 0) return;
  DataSource* ds = getDataSource(plotter, i);
  NTuple* ntuple = dynamic_cast <NTuple*> (ds);
  if (ntuple != 0) ntuple->setIntervalCount(count);
} 
```

# References
[1] Dragan, N., Collard, M. L., & Maletic, J. I. (2006, September). Reverse engineering method stereotypes. In 2006 22nd IEEE International Conference on Software Maintenance (pp. 24-34). IEEE.

[2] Guarnera, D., Collard, M. L., Dragan, N., Maletic, J. I., Newman, C., & Decker, M. (2018, September). Automatically Redocumenting Source Code with Method and Class Stereotypes. In 2018 IEEE Third International Workshop on Dynamic Software Documentation (DySDoc3) (pp. 3-4). IEEE.

[3] Decker, M. J., Newman, C. D., Dragan, N., Collard, M. L., Maletic, J. I., & Kraft, N. A. (2018, May). A taxonomy of how method stereotypes change. In Proceedings of the 40th International Conference on Software Engineering: Companion Proceeedings (pp. 337-338).

[4] Alhindawi, N., Dragan, N., Collard, M. L., & Maletic, J. I. (2013, September). Improving feature location by enhancing source code with stereotypes. In 2013 IEEE International Conference on Software Maintenance (pp. 300-309). Ieee.

[5] Dragan, N., Collard, M. L., & Maletic, J. I. (2010, September). Automatic identification of class stereotypes. In 2010 IEEE International Conference on Software Maintenance (pp. 1-10). IEEE.

[6] Abid, N. J., Dragan, N., Collard, M. L., & Maletic, J. I. (2015, September). Using stereotypes in the automatic generation of natural language summaries for c++ methods. In 2015 IEEE International Conference on Software Maintenance and Evolution (ICSME) (pp. 561-565). IEEE.

[7] Dragan, N., Collard, M. L., Hammad, M., & Maletic, J. I. (2011, September). Using stereotypes to help characterize commits. In 2011 27th IEEE International Conference on Software Maintenance (ICSM) (pp. 520-523). IEEE.

[8] Dragan, N., Collard, M. L., & Maletic, J. I. (2009, September). Using method stereotype distribution as a signature descriptor for software systems. In 2009 IEEE International Conference on Software Maintenance (pp. 567-570). IEEE.