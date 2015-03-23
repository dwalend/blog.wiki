# Scala As A Better Java - Case Classes

## A Case Class from [Shrine's data steward]()
```Scala
case class QueryParameters(userIdOption:Option[UserId] = None,
                            stateOption:Option[TopicState] =  None,
                            skipOption:Option[Int] =  None,
                            limitOption:Option[Int] = None,
                            sortByOption:Option[String] = None,
                            sortOrder:SortOrder = SortOrder.ascending
                          )
```

## Decompile with javap -p -cp /Users/david/projects/shrine-trunk/code/steward/target/classes net.shrine.steward.db.QueryParameters

```Java
public class QueryParameters implements Product,Serializable {

//A simple constructor
  public QueryParameters(Option<java.lang.String>, Option<net.shrine.steward.json.TopicState>, Option<java.lang.Object>, Option<java.lang.Object>, Option<java.lang.String>, SortOrder);

//Immutable member variables
  private final Option<java.lang.String> userIdOption;
  private final Option<net.shrine.steward.json.TopicState> stateOption;
  private final Option<java.lang.Object> skipOption;
  private final Option<java.lang.Object> limitOption;
  private final Option<java.lang.String> sortByOption;
  private final SortOrder sortOrder;

//Default values
  public static SortOrder $lessinit$greater$default$6();
  public static Option<java.lang.String> $lessinit$greater$default$5();
  public static Option<java.lang.Object> $lessinit$greater$default$4();
  public static Option<java.lang.Object> $lessinit$greater$default$3();
  public static Option<net.shrine.steward.json.TopicState> $lessinit$greater$default$2();
  public static Option<java.lang.String> $lessinit$greater$default$1();
  public static SortOrder apply$default$6();
  public static Option<java.lang.String> apply$default$5();
  public static Option<java.lang.Object> apply$default$4();
  public static Option<java.lang.Object> apply$default$3();
  public static Option<net.shrine.steward.json.TopicState> apply$default$2();
  public static Option<java.lang.String> apply$default$1();

//Standard creation and decomposition via apply, unapply, tupled, and copy constructors
  public static Option<Tuple6<Option<java.lang.String>, Option<net.shrine.steward.json.TopicState>, Option<java.lang.Object>, Option<java.lang.Object>, Option<java.lang.String>, SortOrder>> unapply(QueryParameters);
  public static QueryParameters apply(Option<java.lang.String>, Option<net.shrine.steward.json.TopicState>, Option<java.lang.Object>, Option<java.lang.Object>, Option<java.lang.String>, SortOrder);
  public static Function1<Tuple6<Option<java.lang.String>, Option<net.shrine.steward.json.TopicState>, Option<java.lang.Object>, Option<java.lang.Object>, Option<java.lang.String>, SortOrder>, QueryParameters> tupled();
  public static Function1<Option<java.lang.String>, Function1<Option<net.shrine.steward.json.TopicState>, Function1<Option<java.lang.Object>, Function1<Option<java.lang.Object>, Function1<Option<java.lang.String>, Function1<SortOrder, QueryParameters>>>>>> curried();
  public QueryParameters copy(Option<java.lang.String>, Option<net.shrine.steward.json.TopicState>, Option<java.lang.Object>, Option<java.lang.Object>, Option<java.lang.String>, SortOrder);
  public Option<java.lang.String> copy$default$1();
  public Option<net.shrine.steward.json.TopicState> copy$default$2();
  public Option<java.lang.Object> copy$default$3();
  public Option<java.lang.Object> copy$default$4();
  public Option<java.lang.String> copy$default$5();
  public SortOrder copy$default$6();

//correct equals(), hashcode(), and a toString() that can be cut and pasted
  public boolean canEqual(java.lang.Object);
  public int hashCode();
  public java.lang.String toString();
  public boolean equals(java.lang.Object);

//public accessors
  public Option<java.lang.String> userIdOption();
  public Option<net.shrine.steward.json.TopicState> stateOption();
  public Option<java.lang.Object> skipOption();
  public Option<java.lang.Object> limitOption();
  public Option<java.lang.String> sortByOption();
  public SortOrder sortOrder();

//Scala Product support
  public java.lang.String productPrefix();
  public int productArity();
  public java.lang.Object productElement(int);
  public collection.Iterator<java.lang.Object> productIterator();

}

//A companion object with more support for apply() and unapply()
public final class QueryParameters$ extends runtime.AbstractFunction6<Option<java.lang.String>, Option<net.shrine.steward.json.TopicState>, Option<java.lang.Object>, Option<java.lang.Object>, Option<java.lang.String>, SortOrder, QueryParameters> implements Serializable {

  //apply() and unapply for construction and deconstruction
  public QueryParameters apply(Option<java.lang.String>, Option<net.shrine.steward.json.TopicState>, Option<java.lang.Object>, Option<java.lang.Object>, Option<java.lang.String>, SortOrder);
  public java.lang.Object apply(java.lang.Object, java.lang.Object, java.lang.Object, java.lang.Object, java.lang.Object, java.lang.Object);
  public Option<Tuple6<Option<java.lang.String>, Option<net.shrine.steward.json.TopicState>, Option<java.lang.Object>, Option<java.lang.Object>, Option<java.lang.String>, SortOrder>> unapply(QueryParameters);
  public Option<java.lang.String> apply$default$1();
  public Option<net.shrine.steward.json.TopicState> apply$default$2();
  public Option<java.lang.Object> apply$default$3();
  public Option<java.lang.Object> apply$default$4();
  public Option<java.lang.String> apply$default$5();
  public SortOrder apply$default$6();
  public Option<java.lang.String> $lessinit$greater$default$1();
  public Option<net.shrine.steward.json.TopicState> $lessinit$greater$default$2();
  public Option<java.lang.Object> $lessinit$greater$default$3();
  public Option<java.lang.Object> $lessinit$greater$default$4();
  public Option<java.lang.String> $lessinit$greater$default$5();
  public SortOrder $lessinit$greater$default$6();


  public static final QueryParameters$ MODULE$;
  public static {};

  public final java.lang.String toString();
  private java.lang.Object readResolve();
  private QueryParameters$();
}

```