# User permissions, groups and roles

Certain operations within the system, such as creating an exam,
require that the user attempting to perform the operation has the
appropriate permissions.

We enforce these restriction through _privileges_ that we attach
to specific user groups.

The need for user groups arise since we want certain types of
users to share operations. For instance, we want a teacher to be
able to create an exam while also affording a super-user the same
functionality.

## Naive approach

One approach is defining all possible operations in the super-user
and letting the teacher be a subclass of the superuser and by
overriding the super-user operations to exclude those operations
that may not be performed by the teacher, i.e.

```java
class SuperUser {
    public Exam createExam() {
        ...
    }
}

class Student extends SuperUser {
    @Override
    public Exam createExam() {
        // A student may not create exams
        throw new UnsupportedOperationException();
    }
}

```

### Consequences

The above approach has two ill consequences, where the primary
detractant is that for each new operation that is added to the super
user has the effect that the extending classes that are _not_ allowed
to perform the operation needs to be modified. Additionally the code
is littered with boiler-plate and the DRY-principle is severally
violated.

## User group approach

We define _privileges_ that we attach to user classes at compile time
to indicate the allowed operations. When a user performs an operation
it passes itself along as a parameter and lets the callee require that
the user has the appropriate permissions.

The following code snippet demonstrate the minimal set-up required to
define at compile-time how to afford a teacher to create an exam.

```java
enum Privilege {
    CREATE_EXAM,
}

class User {
    public User(Set<Privilege> privileges) {
        ...
    }
    
    public boolean hasPrivilege(Privilege privelege) {
        ...
    }
}

class Teacher extends User {
    static final ImmutableSet<Privilege> privileges = ImmutableSet.of(Privilege.CREATE_EXAM)
    
    public Teacher() {
        super(privileges);
    }
}

class Exam {
    static Exam createExam(User u) {
        // Fails if the user does not have the specified privilege, 
        // for instance if the user happens to be a student this
        // will explode (obviously we should opt for a more informative
        // exception but it is outside the scope of this example)
        assert(u.hasPrivilege(Privilege.CREATE_EXAM);
        ...
    }
}
```

### Advantages

New user-groups can be added to the privilege enum without affecting
already existing user-groups that has all of the operations that it
needs. Additionally this allows us to allow operations across user
types so that both a super user and a teacher may create an exam.

It also moves the semantics of creating an `Exam` into the
`Exam`-class, and hence this approach is more object-oriented.

## Technical side-note

Ostensibly it is possible to construct a heterogeneous bi-map of
operations and their specific implementations in Java 8 which would
afford us compile-time errors as opposed to run-time exceptions _but_
the mental model is _much_ more complex. The idea is readily
documented in Joshua Blochs book
[Effective Java](http://uet.vnu.edu.vn/~chauttm/e-books/java/Effective.Java.2nd.Edition.May.2008.3000th.Release.pdf)
(second edition, Item 29) and further extended upon by
[Frank Appel](http://www.codeaffine.com/2015/03/04/map-distinct-value-types-using-java-generics/)
which allows multiple keys of the same type.