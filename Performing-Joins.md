As said on the main page: q2o will never perform a JOIN for you. You can do this much more efficiently on your own. There are two ways.

### Resolve @OneToOne and @ManyToOne annotated relations

Assume these four entities:
```
   @Entity @Table(name = "LEFT_TABLE")
   public static class Left1 {
      private int id;
      private String type;
      private Middle1 middle;
      private int middleId;

      @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
      public int getId() {
         return id;
      }

      public void setId(int id) {
         this.id = id;
      }

      @OneToOne @JoinColumn(name = "middleId")
      public Middle1 getMiddle() {
         return middle;
      }

      public void setMiddle(Middle1 middle) {
         this.middle = middle;
      }

      @Column(updatable = false, insertable = false) // JPA conform but ignored with q2o
      public int getMiddleId() {
         return middleId;
      }

      public void setMiddleId(int middleId) {
         this.middleId = middle;
      }

      @Column
      public String getType() {
         return type;
      }

      public void setType(String type) {
         this.type = type;
      }

      @Override
      public String toString() {
         return "Left1{" +
            "id=" + id +
            ", type='" + type + '\'' +
            ", middleId=" + middleId +
            ", middle=" + middle +
            '}';
      }
   }

   @Entity @Table(name = "MIDDLE_TABLE")
   public static class Middle1 {
      private int id;
      private String type;
      private int rightId;
      private Right1 right;

      @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
      public int getId() {
         return id;
      }

      public void setId(int id) {
         this.id = id;
      }

      @Column
      public String getType() {
         return type;
      }

      public void setType(String type) {
         this.type = type;
      }

      @OneToOne @JoinColumn(name = "rightId")
      public Right1 getRight() {
         return right;
      }

      public void setRight(Right1 right) {
         this.right = right;
      }

      @Column(updatable = false, insertable = false) // JPA conform but ignored with q2o
      public int getRightId() {
         return rightId;
      }

      public void setRightId(int rightId) {
         this.rightId = rightId;
      }

      @Override
      public String toString() {
         return "Middle1{" +
            "id=" + id +
            ", type='" + type + '\'' +
            ", rightId=" + rightId +
            ", right=" + right +
            '}';
      }
   }

   @Entity @Table(name = "RIGHT_TABLE")
   public static class Right1 {
      private int id;
      private String type;
      private int farRightId;
      private FarRight1 farRight1;

      @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
      public int getId() {
         return id;
      }

      public void setId(int id) {
         this.id = id;
      }

      @Column
      public String getType() {
         return type;
      }

      public void setType(String type) {
         this.type = type;
      }

      @Column(updatable = false, insertable = false) // JPA conform but ignored with q2o
      public int getFarRightId() {
         return farRightId;
      }

      public void setFarRightId(int farRightId) {
         this.farRightId = farRightId;
      }

      @OneToOne @JoinColumn(name = "farRightId")
      public FarRight1 getFarRight1() {
         return farRight1;
      }

      public void setFarRight1(FarRight1 right) {
         this.farRight1 = right;
      }

      @Override
      public String toString() {
         return "Right1{" +
            "id=" + id +
            ", type='" + type + '\'' +
            ", farRightId=" + farRightId +
            ", farRight1=" + farRight1 +
            '}';
      }
   }

   @Entity @Table(name = "FAR_RIGHT_TABLE")
   public static class FarRight1 {
      private int id;
      private String type;

      @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
      public int getId() {
         return id;
      }

      public void setId(int id) {
         this.id = id;
      }

      @Column
      public String getType() {
         return type;
      }

      public void setType(String type) {
         this.type = type;
      }

      @Override
      public String toString() {
         return "FarRight1{" +
            "id=" + id +
            ", type='" + type + '\'' +
            '}';
      }
   }
```
Now perform a join over the first three tables being involved:
```
         Left1 left = Q2Obj.fromSelect(Left1.class, "SELECT * FROM LEFT_TABLE, MIDDLE_TABLE, RIGHT_TABLE where LEFT_TABLE.id = MIDDLE_TABLE.id and MIDDLE_TABLE.RIGHTID = RIGHT_TABLE.ID and LEFT_TABLE.id = ?", 1);
```
Here is what you will get:
```
         assertEquals("Left1{id=1, type='type: left', middleId=1, middle=Middle1{id=1, type='type: middle', rightId=1, right=Right1{id=1, type='type: right', farRightId=0, farRight1=null}}}", left.toString());
```
You must not load all of the fields. But when selecting only some of the fields you can not omit the identity fields.

### Another way to perform a join is to "flatten" the object graph into a new type

or in other words pretend a table per concrete class approach is used.

```SQL
CREATE TABLE customer (
   customer_id INTEGER NOT NULL GENERATED BY DEFAULT AS IDENTITY,
   last_name VARCHAR(255),
   first_name VARCHAR(255),
   email VARCHAR(255)
);

CREATE TABLE order (
   order_id INTEGER NOT NULL GENERATED BY DEFAULT AS IDENTITY,
   customer_id INTEGER NOT NULL,
   CONSTRAINT order_cust_fk FOREIGN KEY (customer_id) REFERENCES customer (customer_id)
);

CREATE TABLE order_items (
   order_id INTEGER NOT NULL,
   product_number VARCHAR(64),
   item_count INTEGER NOT NULL,
   CONSTRAINT item_order_fk FOREIGN KEY (order_id) REFERENCES order (order_id)
);
```
One of the basic tenents of q2o is _SQL-first_ development.  If your application has any hope of scaling, it is
essential that the database schema be _correct_ and completely ignore whatever you might end up doing on the Java-side
to map objects onto it.

You don't necessarily have to have a one-to-one mapping between Java classes and tables, in fact it may be rare that
you do.  You can synthesize a class completely from whole cloth.  Take for example a class used to display an order 
summary.  Let's pull a few more tricks here...
```Java
public class OrderSummary {
   @Column(name = "order_id")
   private int orderId;

   @Column(name = "full_name")
   private String fullName;

   @Column(name = "total_items")
   private int itemCount;
}
```
Notice this class has no ```@Table``` annotation because it does not map to a specific table.  Also, notice that
```full_name``` does not map to any existing column name in the tables, neither ```total_items```.  Using the ```Q2Obj``` class we can populate it like so:
```Java
public OrderSummary getOrderSummary(final int orderId) {
   return Q2Obj.fromSelect(OrderSummary.class, "SELECT order_id, first_name + ' ' + last_name AS full_name, SUM(oi.item_count) AS total_items " +
         "FROM order o, customer c, order_items oi " +
         "WHERE c.customer_id = o.customer_id AND oi.order_id = o.order_id AND o.order_id = ?", orderId);
}
```
The ```Q2Obj``` class will take the column names returned from the query and find the matching class members by their
annotations, and populate the object for you.

**It is important to note that ```OrderSummary``` as an entity cannot be inserted or updated to the database.**  And we think
it's _a positive_, not a negative, that you can see the SQL right in the code; and developers maintaining and changing your code will
appreciate it too.

