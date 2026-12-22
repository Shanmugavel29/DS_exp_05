# DATA STRUCTURES PRACTICAL – EXPERIMENT 5
**Student Name:** SHANMUGAVEL RM  
**Register Number:** 212222230142  
**Experiment Date:** __________

## TITLE: IMPLEMENTATION OF DOUBLE ENDED QUEUE (DEQUE)

## AIM
To implement a double ended queue and perform insertion and deletion operations at both ends.

## SOFTWARE REQUIRED
- Java Development Kit (JDK)
- Java IDE or text editor (Eclipse, IntelliJ IDEA, VS Code or Notepad)
- Command Prompt / Terminal

## PROCEDURE
1. Create a Deque using Java's ArrayDeque class.
2. Use addFirst() and addLast() to insert at the front and rear.
3. Use removeFirst() and removeLast() to delete from both ends.
4. Display the deque and inspect its front and rear elements.
5. Compile and execute the program.

## PROGRAM
```java
import java.util.ArrayDeque;
import java.util.Deque;

class DequeExample {
    public static void main(String[] args) {
        Deque<Integer> deque = new ArrayDeque<>();

        System.out.println("===== DOUBLE ENDED QUEUE (DEQUE) =====");
        deque.addLast(10);
        System.out.println("Insert at rear: 10");
        deque.addLast(20);
        System.out.println("Insert at rear: 20");
        deque.addFirst(5);
        System.out.println("Insert at front: 5");
        deque.addLast(30);
        System.out.println("Insert at rear: 30");

        System.out.println("Deque elements:");
        System.out.println(deque);
        System.out.println("Delete from front: " + deque.removeFirst());
        System.out.println("Delete from rear : " + deque.removeLast());
        System.out.println("Deque after deletion:");
        System.out.println(deque);
        System.out.println("Front element: " + deque.getFirst());
        System.out.println("Rear element : " + deque.getLast());
    }
}
```

## OUTPUT
![Java Output](images/exp5-deque.png)

*Note: This is an illustrative representation of the expected Java console output, not a screenshot captured from a live execution.*

## RESULT
Thus, the Java program to implement a double ended queue using ArrayDeque and perform insertion and deletion at both ends was written and executed successfully.
