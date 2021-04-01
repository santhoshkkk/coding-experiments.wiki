# New Java features by version
## Java 9
### Modular System – Jigsaw Project
```
module com.company.java9.modules.car {
    requires com.company.java9.modules.engines;
    exports com.company.java9.modules.car.handling;
}
```
### Interface Private Method
```
```

### HTTP client
```
HttpResponse<String> response = HttpClient.newHttpClient()
  .send(request, HttpResponse.BodyHandler.asString());
```

* Process API improvements
Process APIs are used for managing operating system process

### Immutable Set
```Set<String> strKeySet = Set.of("key1", "key2", "key3");```

### Optional to Stream
```List<String> filteredList = listOfOptionals.stream()
  .flatMap(Optional::stream)
  .collect(Collectors.toList());
```

## Java 10
### Local variable type inference
```
var idToNameMap = new HashMap<Integer, String>();
```
### Collection.copyOf() & Map.copyOf() returns an unmodifiable list
```
List<Integer> copyList = List.copyOf(someIntList);
```
### Collectors.toUnmodifiable()
```
List<Integer> readOnlyEvenNumbers = someIntList.stream()
      .filter(i -> i % 2 == 0)
      .collect(Collectors.toUnmodifiableList());
```
### Optional.orElseThrow()
Throws NoSuchElementException when optional is empty

### Parallel Full GC for G1

## Java 11

### Oracle Java is not free for commercial use anymore
### New String methods
* isBlank 
* lines 
* strip - remove leading & trailing white spaces
* stripLeading
* stripTrailing
* repeat - repeats the string given number of times
### New Files methods
* readString
* writeString
```
String fileContent = Files.readString(filePath);
```
### Collection to an Array
```
sampleList.toArray(String[]::new);
```
### 'Not' predicate method
```
List withoutBlanks = sampleList.stream()
  .filter(Predicate.not(String::isBlank))
  .collect(Collectors.toList());
```
### Local variable syntax for lambda
```
(var s1, var s2) -> s1 + s2
```
### Running Java Files
```
$ java Hello.java
Hello Java 11!
```

### A No-Op Garbage Collector
```
-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC 
```
