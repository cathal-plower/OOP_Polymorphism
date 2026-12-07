
1. Reference type vs object type[Book.java](src/main/java/org/example/Book.java)
   The reference type is Product, while the object type is Book. The reference controls what methods can be accessed, and the object type controls which overridden methods run.
2. Why does p.getAuthor() fail?
   Because getAuthor() is not in the Product class. The compiler only checks methods available in the reference type.
3. Why does calculatePrice() return different results?
   Each product type overrides calculatePrice(), so Java runs the correct version for that object.
4. What is @Override used for?
   It tells the compiler a method is overriding a parent method and helps catch mistakes.
5. Why didn't ProductService need changing?
   Because Electronics extends Product, so it works with the existing code through inheritance and polymorphism.
...