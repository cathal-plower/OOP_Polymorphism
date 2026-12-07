
## Lab 9 Reflection
Why does it fail?

Because first is declared as Printable, and Printable doesn't have a calculatePrice() method. The compiler only allows methods that exist in the declared type.



1. **What is the difference between extends and implements?**  
   `extends` is used to inherit from a class, while `implements` is used to follow an interface contract.

2. **Why is Invoice not a subclass of Product? Why can both Book and Invoice implement Printable?**  
   Invoice is not a type of Product, but both classes can implement Printable because they provide a getDisplayText() method.

3. **Why does Java reject first.calculatePrice() when first is declared as Printable?**  
   Because Printable only contains getDisplayText(). The compiler only checks methods in the declared type.

4. **How does the loop in DisplayService select the correct method for each object?**  
   Java uses polymorphism and calls the correct getDisplayText() method for the object's actual type.

5. **What error did you observe when you removed the interface method from Invoice, and why?**  
   The compiler reported that Invoice must implement getDisplayText() because it implements Printable.

6. **Why could you add Customer without modifying DisplayService?**  
   Customer implements Printable, so DisplayService can use it in the same way as Book and Invoice.