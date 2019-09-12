# Mockito

Mockito is a testing framework for Java, used in conjunction with JUnit. Like other mocking frameworks, it allows you to test in isolation by mocking away dependencies from outside the class being tested.

## Dependencies

Gradle:
```
dependencies { 
  testImplementation 'org.mockito:mockito-core:<version>' 
}
```
Maven:
```
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>#.##.#</version>
    <scope>test</scope>
</dependency>
```

## Import library
```
import static org.mockito.Mockito.*;
```

## Using the Mockito API

### Creating a basic mock:

```
Foo foo = mock(Foo.class);
```
Unspecified method calls return "empty" values:
* null for objects
* 0 for numbers
* false for boolean
* empty collections for collections

### Configuring mocks to return something
```
Foo foo = mock(Foo.class);
when(foo.value()).thenReturn("Bar");
```

# ...