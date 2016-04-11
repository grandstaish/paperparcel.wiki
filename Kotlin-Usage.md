### Basic usage:

PaperParcel works by building a `Parcelable` wrapper for each class annotated with `@PaperParcel`, e.g. 

``` java
@PaperParcel
data class Example(
  val test: Int
)
```

Produces:

``` java
public final class ExampleParcel implements TypedParcelable<Example> {
  public static final Parcelable.Creator<ExampleParcel> CREATOR = new Parcelable.Creator<ExampleParcel>() {
    @Override public ExampleParcel createFromParcel(Parcel in) {
      int test = in.readInt();
      Example data = new Example(test);
      return new ExampleParcel(data);
    }
    @Override public ExampleParcel[] newArray(int size) {
      return new ExampleParcel[size];
    }
  };

  public final Example data;

  public ExampleParcel(Example data) {
    this.data = data;
  }

  @Override
  public int describeContents() {
    return 0;
  }

  @Override
  public void writeToParcel(Parcel dest, int flags) {
    int test = this.data.getTest();
    dest.writeInt(test);
  }
}
```

The usage for this is simple, just "wrap" the object and pass it through an `Intent` or `Bundle` like so:

``` java
val example = Example(42)
savedInstanceState.putParcelable("example", new ExampleParcel(example))
```

Then extract it later:

``` java
var example: Example? = null
savedInstanceState?.let {
  example = it.getParcelable<ExampleParcel>("example").data
}
```

### Using PaperParcels to wrap/unwrap your data classes

Rather than needing to use the generated `Parcelable` wrappers directly, it may be preferable to use the convenience class `PaperParcels` to wrap/unwrap your objects instead. 

Simply wrap like so:

``` java
val example = Example(42)
savedInstanceState.putParcelable("example", PaperParcels.wrap(example))
```

And extract using:

``` java
var example: Example? = null
savedInstanceState?.let {
  example = PaperParcels.unwrap(it.getParcelable<TypedParcelable<Example>>("example"))
}
```

### Making data classes Parcelable

When working with wrapper APIs, like described above, it can make it tricky to work with code that you don't control because that code won't know how to unwrap it on the other side. Hence making your data classes actually `Parcelable` themselves is preferred. Luckily, PaperParcel makes this easy using the [PaperParcelable](https://github.com/grandstaish/paperparcel/blob/master/paperparcel-kotlin/src/main/kotlin/nz/bradcampbell/paperparcel/PaperParcelable.kt) interface found in the [paperparcel-kotlin](https://github.com/grandstaish/paperparcel/tree/master/paperparcel-kotlin) module.

PaperParcelable can be used to make your data classes `Parcelable` like so:

``` java
@PaperParcel 
data class Example(
  val test: Int,
  ...
) : PaperParcelable {
  companion object {
    @JvmField val CREATOR = PaperParcelable.Creator(Example::class.java)
  }
}
```

Note that the `CREATOR` field is boilerplate code and is a great candidate for a [Live Template](https://medium.com/google-developers/writing-more-code-by-writing-less-code-with-android-studio-live-templates-244f648d17c7#.q5h975yrd). I wrote a [quick tutorial in the wiki](https://github.com/grandstaish/paperparcel/wiki/Live-template-for-CREATOR) to help set it up.

### Generating a wrapper for a type makes it known to PaperParcel

// TODO

### Having a TypeAdapter for a type makes it known to PaperParcel

// TODO

### Singletons (Kotlin object declarations)

// TODO: type adapter singletons, paperparcelable singletons, regular singletons.

### Real world example

The example apps are currently quite simplistic. For a more real-world example, see [here](https://github.com/grandstaish/four-letters-redux/blob/master/app/src/main/kotlin/nz/bradcampbell/fourletters/redux/state/State.kt)

### Caveats

If you add additional (non-constructor) properties to your data class, ensure to make them transient (via `@Transient`). This is to work around a [bug in kapt](https://youtrack.jetbrains.com/issue/KT-9609) and won't be required once the bug has been fixed. E.g.:

``` java
@PaperParcel
data class Example(
  val test: Int
) : PaperParcelable {
  ...
  @delegate:Transient val somethingElse by lazy { ... }
}
```