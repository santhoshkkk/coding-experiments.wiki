# New Java features by version
## Java 9
* Modular System – Jigsaw Project
```
module com.company.java9.modules.car {
    requires com.company.java9.modules.engines;
    exports com.company.java9.modules.car.handling;
}
```
* Interface Private Method
```
```

* HTTP client
```
HttpResponse<String> response = HttpClient.newHttpClient()
  .send(request, HttpResponse.BodyHandler.asString());
```
* Process API improvements
Process APIs are used for managing operating system process

* Immutable Set
```Set<String> strKeySet = Set.of("key1", "key2", "key3");```

* Optional to Stream
```List<String> filteredList = listOfOptionals.stream()
  .flatMap(Optional::stream)
  .collect(Collectors.toList());```

## Java 10
