# What is a Method Stereotype?

A **method stereotype** is a concise high-level description of the role of a method in a software system. It is a simple form of documentation that is used to provide additional information about the behavioral aspects and responsibilities of a method. Method stereotype information can be used to lay the foundation of more sophisticated forms of documentations and design recovery <sup>[1][2]</sup>.

Some uses of method stereotype information include improving the precision of metrics calculations <sup>[1]</sup>, creating signature descriptors for software systems <sup>[2]</sup>, measuring the level of improvement or degradation of a method when its role changes <sup>[3]</sup>, improving feature location in source code <sup>[4]</sup>, determining the stereotypes of classes <sup>[5]</sup>, generating natural language summaries for methods <sup>[6]</sup>, characterizing commits on version control systems into different types <sup>[7]</sup>, enhancing object-oriented software comprehension <sup>[8]</sup>, among many others.

# Taxonomy of Method Stereotypes

Method stereotypes can be classified into five main categories depending on the role of a method. It is worth noting that a method can be labeled with one or more stereotypes from each category. Stereocode reads no const specifier in the accessor rules and states the conditions of each rule, such as the return type, in the comments of `src/rules/stereotype_classifier.cpp`. The section [Data Members and Calls](#data-members-and-calls) states what counts as a data member and how each call counts. A method that fits no rule gets the stereotype unclassified.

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
            <td rowspan=1 style="text-align: left;">Returns a data member</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#predicate>predicate</td>
            <td rowspan=1 style="text-align: left;">Returns Boolean value that is not a data member</td>
        </tr>
        <tr>
            <td style="text-align: center; "><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#property>property</td>
            <td rowspan=1 style="text-align: left;">Returns non-boolean value that is not a data member</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#void-accessor>void-accessor</td>
            <td rowspan=1 style="text-align: left;">Returns information about data members through parameters</td>
        </tr>   
        <tr>
            <td rowspan=3  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#structural-mutators>Structural Mutator</td>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#set>set</td>
            <td style="text-align: left;">Modifies a data member</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#command>command</td>
            <td rowspan=2 style="text-align: left;">Performs a complex change to the object’s state.</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#command>non-void-command</td>
        </tr>
        <tr>
            <td rowspan=4  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#creational>Creational</td>
            <td style="text-align: center;"><a>constructor</td>
            <td rowspan=4 style="text-align: left;">Creates and/or destroys objects</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a>copy-constructor</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a>destructor</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#factory>factory</td>
        </tr>
        <tr>
            <td rowspan=3  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#collaborational>Collaborational</td>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#collaborator>collaborator</td>
            <td style="text-align: left;">Works with objects belonging to 
classes other than itself (parameter, local variable, data member, or return value)
</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#controller>controller</td>
            <td style="text-align: left;">Changes only an external object’s state (not this)</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#wrapper>wrapper</td>
            <td style="text-align: left;">Does not change an object’s state. Has at least one free function call</td>
        </tr>
        <tr>
            <td rowspan=4  style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#degenerate>Degenerate</td>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#incidental>incidental</td>
            <td style="text-align: left;">Does not read/change an object’s state. Has no calls</td>
        </tr>
        <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#stateless>stateless</td>
            <td style="text-align: left;">Does not read/change an object’s state. Has at least one call to other class methods or to a free function</td>
        </tr>
         <tr>
            <td style="text-align: center;"><a href=https://github.com/srcML/stereocode/wiki/Method-Stereotypes#empty>empty</td>
            <td style="text-align: left;">Has no statements</td>
        </tr>
    </tbody>
</table>

TABLE 1. Taxonomy of Method Stereotypes.


# Structural Accessors
A **structural accessor** is a method that returns information about the state of an object. There are four types: get, predicate, property, and void-accessor.

* ### get

A **get** is a method returns the value of some data member

Examples for C++:
```c++
// @stereotype get
double AxisModelBase::getTickStep() const {
  return m_tick_step;
}

// @stereotype get
bool RootBranch::isUseable() const {
  return m_useable;
}
```
Examples for C#:
```c#
// @stereotype get
protected override string GetSourceObjectEventName() 
{
    return _eventName;
}

internal string Namespace 
{
// @stereotype get
    get 
    {
        return this.nameSpace;
    }
}
```

Examples for Java:
```java
// @stereotype get
public final boolean isTimeout() {
    return timeout;
}

// @stereotype get
long cachedEventCount() {
    return size;
}

```
* ### predicate

A **predicate** is a method that computes a Boolean value using data member values and returns it.

Examples for C++:
```c++
// @stereotype predicate 
bool RootBranch::isMultiDimensional() const {
  return !(m_number_elements == 1 );
}

// @stereotype predicate 
bool RepBase::isSelected() const {
  return m_desel == false;
}
```

Examples for C#:
```c#
// @stereotype predicate
internal bool IsPassThruObjectNeeded() 
{
    return (_passThru) && (!this.DidUserSuppressTheOperation) && (!this.JobHadErrors);
}

// @stereotype predicate
internal bool HostInNestedPrompt() 
{
    if (NestedPromptCount > 0) 
    {
        return true;
    }
    else 
    {
        return false;
    }
}

```

Examples for Java:
```java
// @stereotype predicate collaborator
public boolean hasThrowable() {
    return done && error != null;
}

// @stereotype predicate collaborator
public boolean isOnComplete() {
    return value == null;
}
```

* ### property

A **property** is a method that returns information (not Boolean) about an object using data member values.


```c++
// @stereotype property
double Range::fraction(double value) const {
  return (value - m_min)/(m_max - m_min);
}

// @stereotype property
inline double Range::length() const {
  return (m_max - m_min);
}
```

Examples for C#:
```c#
// @stereotype property
public override string ToString()
{
    return "LoadObject(" + (_value ?? "null") + ")";
}

// @stereotype property collaborator
internal int GetSessionsCount()
{
    return this.curCimSessionsById.Count;
}
```
Examples for Java:
```java
// @stereotype incidental
public final int requestFusion(int mode) {
    return mode & ASYNC;
}

// @stereotype property
int calcElementOffset(long index) {
    return (int)index & mask;
}
```

* ### void-accessor

A **void-accessor** is a method that returns information about an object through a parameter. 

Examples for C++:
```c++
// @stereotype void-accessor
inline void visible_cells(int& r1, int& r2, int& c1, int& c2) {
    r1 = toprow;
    r2 = botrow;
    c1 = leftcol;
    c2 = rightcol;
} 
```

Examples for C#:
```c#
// @stereotype predicate wrapper
internal bool IsFuzzyMatch(string candidate, string pattern, out int score)
{
    score = GetDamerauLevenshteinDistance(candidate, pattern);
    return score <= MinimumDistance;
}
```

Examples for Java:
```java
// @stereotype void-accessor
void dequantize(int[] dataUnit, int iComp) {
	int[] qTable = quantizationTables[frameComponents[componentIds[iComp]][TQI]];
	for (int i = 0; i < dataUnit.length; i++) {
		int zzIndex = ZigZag8x8[i];
		dataUnit[zzIndex] = dataUnit[zzIndex] * qTable[i];
	}
}
```

# Structural Mutators
A **structural mutator** is a method that modifies the state of an object. There are three types: set, command, and non-void-command.

* ### set

A **set** method is a mutator that modifies the value of a data member.

Examples for C++;
```c++
// @stereotype set 
void dataSource::setName(const string& name){
  m_ds_name = name;
}

// @stereotype set
void ListTuple::setShape(std::vector<unsigned int>& shape) {
  m_shape = shape;
}
```

Examples for C#:
```c#
// @stereotype set 
protected virtual void Dispose(bool disposing)
{
    if (_disposed)
    {
        return;
    }
    _disposed = true;
}


internal TypeTable TypeTable
{
    // @stereotype set collaborator
    set { _serializer.TypeTable = value; }
}
```

Examples for Java:
```java
// @stereotype set 
public void setDone() 
{
    this.done = true;
}

// @stereotype set 
public void accept(Integer t) 
{
    items++;
}
```

* ### command

A **command** method is a mutator that modifies the state of an object in a complex way. 

Examples for C++:
```c++
// @stereotype command
void DataSource::copyPrivate(const DataSource& other) {
  m_ds_name = other.m_ds_name;
  m_is_null = other.m_is_null;
  m_labels = other.m_labels;
  m_shape = other.m_shape;
  m_title = other.m_title;
}
```

Examples for C#:
```c#
public uint MaxEnvelopeSizeKB
{
    // @stereotype command
    set
    {
        maxenvelopesizekb = value;
        maxenvelopesizekbSet = true;
        base.SetParameter(value, nameMaxEnvelopeSizeKB);
    }
}

```

Examples for Java:
```java
// @stereotype command collaborator
public void setup() {
    flowable = Flowable.just(1);
    observable = Observable.just(1);
    single = Single.just(1);
    maybe = Maybe.just(1);
    completable = Completable.complete();
}

```

* ### factory

A **factory** method is a creational method that creates an object and returns it to the client.

Examples for C++:
```c++
// @stereotype factory stateless
CutRangeRep* CutRangeRep::clone() {
  return new CutRangeRep(*this);
}

```

Examples for C#:
```c#
// @stereotype factory stateless
public LocalGroup Clone()
{
    return new LocalGroup(this);
}
```

Examples for Java:
```java
// @stereotype factory wrapper stateless
public Processor<Integer, Integer> createIdentityProcessor(int bufferSize) {
    UnicastProcessor<Integer> up = UnicastProcessor.create();
    return new RefCountProcessor<>(up);
}
```

# Collaborational
**Collaborational** methods deal with objects of other classes. There are two types: collaborator, and controller.

* ### collaborator

A **collaborator** method works on objects that belong to classes other than itself. These objects are usually passed as parameters, created as local variables, or accessed through some data member(s).

Examples for C++:
```c++
// @stereotype collaborator
void DisplayController::fixLogIfBinned ( const PlotterBase* plotter, DataRep* rep ) const {
  setBinner ( plotter, rep, Axes::X );
  setBinner ( plotter, rep, Axes::Y );
}

```

Examples for C#:
```c#
// @stereotype property collaborator
private LineOutput InstantiateLineOutputInterface()
{
    PrinterLineOutput printOutput = new(_printerName);
    return (LineOutput)printOutput;
}
```

Examples for Java:
```java
// @stereotype command collaborator
public void flowFlatMapIterable1(Blackhole bh) {
    flowFlatMapIterable1.subscribe(new PerfConsumer(bh));
}
```
* ### controller

A **controller** method only changes the state of external objects.

Examples for C++:
```c++
// @stereotype controller
void BinnerAxisXML::setAttributes(XmlElement* tag, const BinnerAxis& binner ) {
  const string & type = binner.name();
  tag->setAttribute ( m_type, type );

  const Range & range = binner.getRange ();
  double high = range.high();
  double low = range.low ();

  tag->setAttribute ( m_high, high );
  tag->setAttribute ( m_low, low );

  double width = binner.getBinWidth ();
  tag->setAttribute ( m_width, width );
}
```

Examples for C#:
```c#
// @stereotype controller
public void TestClearContent()
{
    FileSystemProvider fileSystemProvider = new FileSystemProvider();
    ProviderInfo providerInfoToSet = GetProvider();
    fileSystemProvider.SetProviderInformation(providerInfoToSet);
    fileSystemProvider.Context = new CmdletProviderContext(GetExecutionContext());
    fileSystemProvider.ClearContent(testPath);
    Assert.Empty(File.ReadAllText(testPath));
}

```

Examples for Java:
```java
// @stereotype controller
void subscribe(Flowable<Integer> f, Blackhole bh) {
    PerfAsyncConsumer consumer = new PerfAsyncConsumer(bh);
    f.subscribe(consumer);
    consumer.await(count);
}
```

* ### wrapper

A **wrapper** method does not change an object’s state and has at least one free function call. A call on another object makes the method a controller instead.

Examples for C++:

```c++
// @stereotype wrapper
void OpenGLWindow::flush()
{
  glFinish();
  glXSwapBuffers(m_display,m_window);
}
```

Examples for C#:
```c#
// @stereotype wrapper
protected virtual void Dispose(bool disposing)
{
    if (disposing)
    {
        File.Delete(testPath);
    }
}

```

Examples for Java:
```java
// @stereotype wrapper
public void onSubscribe(@NonNull Disposable d) {
    DisposableHelper.setOnce(upstream, d);
}
```

# Degenerate
A **degenerate** method is a method that has no use of the object's state. There are three types: incidental, stateless, and empty<sup>[8]</sup>

* ### incidental

An **incidental** method is a method that does not read or change an object’s state and has no calls. 

Examples for C++:
```c++
// @stereotype incidental
bool NTupleChiSqFCN::needsIntegrated() const {
  return false;
}

```

Examples for C#:
```c#
// @stereotype incidental
protected override string GetSourceObjectEventName()
{
    return "CimIndicationArrived";
}
```

Examples for Java:
```java
// @stereotype incidental
public long maxElementsFromPublisher() {
    return 1;
}
```

* ### stateless

A **stateless** method is a method that does not read or change an object’s state directly. This method has at least one call to other class methods or to a free function.

Examples for C++:
```c++
// @stereotype wrapper stateless
virtual double errorDef () const {
    return up();
}

```

Examples for C#:
```c#
// @stereotype command
public override void EnterNestedPrompt()
{
    EnterNestedPrompt(null);
}

```

Examples for Java:
```java
// @stereotype controller stateless
public void successDetaches() throws Exception {
    Disposable d = Disposable.empty();
    final WeakReference<Disposable> wr = new WeakReference<>(d);

    TestObserver<Integer> to = new Maybe<Integer>() {
        @Override
        protected void subscribeActual(MaybeObserver<? super Integer> observer) {
            observer.onSubscribe(wr.get());
            observer.onSuccess(1);
            observer.onSuccess(2);
        };
    }
    .onTerminateDetach()
    .test();

    d = null;

    System.gc();
    Thread.sleep(200);

    to.assertResult(1);

    assertNull(wr.get());
}
```

* ### empty

An **empty** is a method that has no statements (except for comments).

Examples for C++:
```c++
// @stereotype empty
void hippodraw::Observer::willDelete(const Observable*) {
  // do nothing, default behaviour
}
```

Examples for C#:
```c#
// @stereotype empty
internal virtual void RemoveCommandTransportManager(Guid powerShellCmdId)
{

}
```

Examples for Java:
```java
// @stereotype empty
public void onSubscribe(Disposable d) 
{

}
```

# Data Members and Calls

Each rule of this page reads two kinds of facts about a method, namely the data members that the method uses or changes and the calls that it makes. Stereocode determines these facts by the conventions of this section.

### Data members

* The data members of a type are its fields and the fields of each parent type that the archive defines.
* A static field counts as a global variable for reads and writes alike. A method that uses only static fields therefore uses no state of the object.
* A Java member class without `static` counts the fields of its enclosing instances as its own data members, also where the code writes `Outer.this.field`.
* The object itself passed to a constructor, as in `new A(this)`, uses no state of the object.
* A C# set accessor returns `void` and receives the new value of its property as its parameter. The type of this parameter counts for collaborator, as the type of any other parameter does.
* A C++ method defined outside its class belongs to the class that its qualified name names, such as `Surface::draw`. Where the class sits in a namespace, a `using namespace` directive before the definition reaches the class, provided that exactly one class of that name fits.

### Calls

* A call to a method of the own type or of a parent type counts by the stereotypes of the called method. A call to an accessor reads the object, while a call that reaches only degenerate methods (incidental, stateless, or empty) counts like a call of a free function. Any other call may change the object. A call reaches every method of its name, overloads included. A call of a virtual method counts by the method that it names, without the methods that override that method.
* A call on a data member counts the same way when the type of the data member is a type of the archive, such as `items.add(x)` for a data member `items` of a class `ItemList` of the archive. Stereocode follows an alias of the type, such as `using ItemPtr = std::unique_ptr<Item>;`, `typedef Item* ItemPtr;`, or a C# directive `using Alias = N.Item;`, as well as the standard smart pointers. A call on a data member of a type outside the archive may change the data member.
* A query method only reads the data member that it is called on. The default query methods are `size`, `empty`, `length`, `count`, `c_str`, `capacity`, and `max_size` in C++, `Count`, `Contains`, `ContainsKey`, `TryGetValue`, `ToString`, `Equals`, and `GetHashCode` in C#, and `size`, `isEmpty`, `length`, `get`, `contains`, `containsKey`, `equals`, `hashCode`, and `toString` in Java. The option `-q` adds query methods.
* The rules ignore the calls that only report or end the program, namely `assert`, `exit`, and `abort` in C++, `Console.WriteLine`, `Console.Write`, `Console.Error.WriteLine`, `Trace.WriteLine`, `Debug.Assert`, `Debug.WriteLine`, `Environment.Exit`, and `nameof` in C#, and `System.out.println`, `System.out.print`, `System.out.printf`, `System.err.println`, and `System.exit` in Java. The option `-c` adds calls to ignore.
* A call through the name of a type, such as `File.Delete(path)` in C# or `Math.max(a, b)` in Java, counts as a call of a free function. A C++ call qualified with the name of the own type or of a parent type, such as `Base::draw()`, calls a method of the object itself.
* A call on a parameter, on a local variable, or on the result of another call, such as `test()` in `Flowable.just(1).test()`, is a call on another object.
* A constructor call with `new` counts toward factory and stateless. The wrapper and controller rules leave such a call out, while a method with such a call is never incidental. `std::make_unique` and `std::make_shared` count as `new`.
* A method group or a method reference of the own type, such as `Start(OnWorkFinished)` in C# or `this::process` in Java, is no call and no use of the object. A method reference of a data member, such as `items::add`, reads the data member.
* A variable passed with `ref` or `out` in C#, such as `count` in `Interlocked.Increment(ref count)`, counts as written by the call, whether the variable is a data member, a parameter, or a static field, since the called method may write the variable.

# References
[1] Dragan, N., Collard, M. L., & Maletic, J. I. (2006, September). Reverse engineering method stereotypes. In 2006 22nd IEEE International Conference on Software Maintenance (pp. 24-34). IEEE.

[2] Dragan, N., Collard, M. L., & Maletic, J. I. (2009, September). Using method stereotype distribution as a signature descriptor for software systems. In 2009 IEEE International Conference on Software Maintenance (pp. 567-570). IEEE.

[3] Decker, M. J., Newman, C. D., Dragan, N., Collard, M. L., Maletic, J. I., & Kraft, N. A. (2018, May). A taxonomy of how method stereotypes change. In Proceedings of the 40th International Conference on Software Engineering: Companion Proceeedings (pp. 337-338).

[4] Alhindawi, N., Dragan, N., Collard, M. L., & Maletic, J. I. (2013, September). Improving feature location by enhancing source code with stereotypes. In 2013 IEEE International Conference on Software Maintenance (pp. 300-309). Ieee.

[5] Dragan, N., Collard, M. L., & Maletic, J. I. (2010, September). Automatic identification of class stereotypes. In 2010 IEEE International Conference on Software Maintenance (pp. 1-10). IEEE.

[6] Abid, N. J., Dragan, N., Collard, M. L., & Maletic, J. I. (2015, September). Using stereotypes in the automatic generation of natural language summaries for c++ methods. In 2015 IEEE International Conference on Software Maintenance and Evolution (ICSME) (pp. 561-565). IEEE.

[7] Dragan, N., Collard, M. L., Hammad, M., & Maletic, J. I. (2011, September). Using stereotypes to help characterize commits. In 2011 27th IEEE International Conference on Software Maintenance (ICSM) (pp. 520-523). IEEE.

[8] Gökmen, R., Heidrich, D., Schreiber, A., & Bichlmeier, C. (2021, August). Stereotypes as design patterns for serious games to enhance software comprehension. In 2021 IEEE Conference on Games (CoG) (pp. 1-3). IEEE.