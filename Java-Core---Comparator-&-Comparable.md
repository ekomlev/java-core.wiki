`Colections.sort()` can sort List<Strings> or List<Integer> **but not complex objects**

In order to sort complex objects using `Colections.sort()` (or `Arrays.sort()`) we need to implement `Comparable<>` interface.

Classic approach:

```java
  HouseComparable implements Comparable<House> {
    String city;
    int price;
    int area;

    @Override
    public int compareTo(HouseComparable anotherHouse) {
        if (this.area == anotherHouse.area) { 
          return 0;
        } else if (this.area < anotherHouse.area) {
          return -1;
        } else {
          return 1;
        }
    }
  }
```

or the same:
```java
      return this.area - anotherHouse.area; // will return 0 if areas equal, -1 if this.area is less than anotherHouse.area
```


`String`, `Integer` implements interface `Comparable`, so in the override method we could just call `compareTo()` object


```java
  HouseComparable implements Comparable<House> {
    String city;
    Integer area;
    int price;

    @Override
    public int compareTo(HouseComparable anotherHouse) {
        if (this.area == anotherHouse.area) { 
          return 0;
        } else if (this.area < anotherHouse.area) {
          return -1;
        } else {
          return 1;
    }
  }
```

or

```java
      return this.city.compareTo(anotherHouse.city);
```

We can use method `Integer.compare()`


```java
  HouseComparable implements Comparable<House> {
    String city;
    int price;
    int area;

    @Override
    public int compareTo(HouseComparable anotherHouse) {
        return Integer.compare(this.area, anotherHouse.area);
    }
  }
```

