PaperParcel makes the following assumptions about annotated classes: 

- The primary constructor must have public or default visibility as PaperParcel doesn't use reflection. 
- The annotated class' member variable names must equal the primary constructor parameter names (ordering does not matter)
- The number of member variables should equal the number of arguments in the primary constructor. Static and transient member variables are not included in this count. 
- For each member variable, either the member variable must be public (or default) or its accessor method must be named `x()`, `isX()`, `getX()`,  where `x` is the member variable's name. Alternatively, the member variable can be annotated with `@AccessorName` to specify what the actual accessor name is. Additionally, the accessor method must have no parameters.

A misconfigured class will fail with an exception telling you what went wrong.

E.g.:

``` java
@PaperParcel
public final class Example extends PaperParcelable {
  private static final PaperParcelable.Creator<Example> CREATOR = new PaperParcelable.Creator<>(Example.class);

  private final int firstMember;
  private final long secondMember;

  public Example(int firstMember, long secondMember) {
    this.firstMember = firstMember;
    this.secondMember = secondMember;
  }

  public int getFirstMember() {
    return firstMember;
  }

  public long getSecondMember() {
    return secondMember;
  }
}
```

If you can't `extend PaperParcelable`, it's not required. Just `implement Parcelable` instead, and copy implementation for `writeToParcel` and `describeContents` (they're both 1-liners). 

If your app targets Android N+, [paperparcel-java8](https://github.com/grandstaish/paperparcel/tree/master/paperparcel-java8) provides `PaperParcelable` as an interface with `default` methods. 