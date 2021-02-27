# Annotations

## What are annotations?

Much like in Java, this language supports decorating code with _annotations_ prefixed with the `@` symbol.

Annotations can be a powerful tool for automatic code generation. For example, imagine you have a `class Dog`:

    class Dog {
      field age, weight, height, breed, sex
    }
    dog = Dog()
    dog.age = 5
    dog.weight = 15
    dog.height = 20
    dog.breed = 'Poodle'
    dog.sex = 'Female'

To construct a new `Dog`, you would have to either create a constructor or create setters. This would leave the dog in a semi-constructed state, which might not be benefitial. To assist with this, an annotation `Builder`, from the [build](https://github.com/jeffreymanzione/jeff-vm/blob/master/lib/build.jv) module, creates a builder version of the classes it annotates. The builder class automatically creates setters for all of the class's fields and has a `build()` method which converts it into an instance of the class.

Our dog example becomes:

    import build

    @build.WithBuilder
    class Dog {
      field age, weight, height, breed, sex
    }

    dog = DogBuilder().set_age(5)
        .set_weight(15)
        .set_height(20)
        .set_breed('Poodle')
        .set_sex('Female')
        .build()

## Creating Annotations

Any class can be treated as an annotation as long as it has an `annotate()` method. Something like this:

    class MyAnnotation {
      method annotate(cls) {
        ; Now do something clever.
      }
    }