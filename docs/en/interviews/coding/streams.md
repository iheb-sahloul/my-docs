# Streams

**In plain words:** a stream is an assembly line: take items, filter them, change them, collect the result.

**Real life:** sorting mail: keep the letters for Paris, take the addresses, group them by street.

**Use it when** you hear: "group by", "top per category", "transform this list".

`source → filter / map / sorted → collect`. Nothing runs until the final step (`toList`, `collect`, `sum`).

#### Q63. 🟢 Streams exercises: highest salary per department, employees above average, `List<Employee>` → `Map<Id, Employee>`, partition even/odd, totals by user, sort by salary then name. {#streams-employee-salary-exercises}
**Answer:** Assume `record Employee(int id, String name, String dept, String city, double salary)`:

```java
// highest-paid employee per department
Map<String, Optional<Employee>> top = emps.stream().collect(
    groupingBy(Employee::dept, maxBy(comparingDouble(Employee::salary))));

// group by department; names only
Map<String, List<String>> names = emps.stream().collect(
    groupingBy(Employee::dept, mapping(Employee::name, toList())));

// above average
double avg = emps.stream().mapToDouble(Employee::salary).average().orElse(0);
List<Employee> rich = emps.stream().filter(e -> e.salary() > avg).toList();

// list -> map (merge function handles duplicate ids)
Map<Integer, Employee> byId = emps.stream().collect(toMap(Employee::id, identity(), (a, b) -> a));

// stats, extremes, partition, totals, filters
DoubleSummaryStatistics st = emps.stream().mapToDouble(Employee::salary).summaryStatistics(); // sum, avg, min, max
String longest = emps.stream().map(Employee::name).max(comparingInt(String::length)).orElse("");
Map<Boolean, List<Integer>> evenOdd = nums.stream().collect(partitioningBy(n -> n % 2 == 0));
Map<Integer, Double> totalByUser = orders.stream().collect(groupingBy(Order::userId, summingDouble(Order::amount)));
List<Employee> inCity = emps.stream().filter(e -> "Paris".equals(e.city())).toList();
List<Employee> startsWithA = emps.stream().filter(e -> e.name().startsWith("A")).toList();

// sort by salary desc then name
emps.sort(comparingDouble(Employee::salary).reversed().thenComparing(Employee::name));

// top 5 salaries per department
Map<String, List<Double>> top5 = emps.stream().collect(groupingBy(Employee::dept,
    collectingAndThen(toList(), l -> l.stream().map(Employee::salary).sorted(reverseOrder()).limit(5).toList())));
```
Pitfalls to mention: `toMap` throws on duplicate keys unless you pass a merge function; `maxBy` returns an `Optional`; compare `double`s with `comparingDouble`, never by subtraction.

#### Q64. 🟢 Sort `Shipment` objects by `packageCost` ascending, then `city`. {#comparator-chaining-shipments-package-cost-city}
**Answer:** Chain comparators: `Comparator.comparingDouble(Shipment::packageCost).thenComparing(Shipment::city)`; `list.sort(cmp)`.

```java
record Shipment(String city, double packageCost) {}

Comparator<Shipment> cmp = Comparator
    .comparingDouble(Shipment::packageCost)                 // ascending cost
    .thenComparing(Shipment::city, String.CASE_INSENSITIVE_ORDER);
shipments.sort(cmp);
// descending cost, ascending city: comparingDouble(...).reversed().thenComparing(...)
```
Null-safe variants: `Comparator.nullsLast(...)`. Never write `(a, b) -> (int)(a.cost - b.cost)`: it truncates fractions and can overflow, so it violates the comparator contract.

#### Q65. 🟡 Group appointments by doctor and by date with streams. {#group-appointments-doctor-date-streams}
**Answer:** `Collectors.groupingBy` with a *downstream* collector does it in one pass. For two-level grouping, nest the
collectors: doctor → date → list. Pick the map type deliberately: `TreeMap` for sorted keys (dates in order), `LinkedHashMap`
to keep encounter order, and sort the lists inside (`Comparator.comparing(Appointment::start)`) because `groupingBy` keeps
input order only within each group. Use `mapping` to collect only IDs, `counting()` for totals and `summingInt` for durations;
use `toUnmodifiableList` for read-only results. Model the key explicitly (a small `record DoctorDay(String doctorId, LocalDate
day)`) when you need a single flat map. Time O(n log n) if sorting, O(n) without; memory proportional to the data. Time-zone
trap: derive the date from the instant *in the practitioner's time zone*, not the server's default, or late-evening
appointments land on the wrong day. Edge cases: empty input (empty map, not `null`), `null` fields, and cancelled appointments
(filter first). A parallel stream here needs `groupingByConcurrent`, and is rarely worth it.

**Example:**

```java
record Appointment(String id, String doctorId, Instant start, Duration length, boolean cancelled) {}

Map<String, Map<LocalDate, List<Appointment>>> byDoctorAndDay = appointments.stream()
    .filter(a -> !a.cancelled())
    .collect(Collectors.groupingBy(
        Appointment::doctorId,
        TreeMap::new,                                                    // doctors sorted
        Collectors.groupingBy(
            a -> a.start().atZone(ZoneId.of("Europe/Paris")).toLocalDate(),
            TreeMap::new,                                                // days sorted
            Collectors.collectingAndThen(Collectors.toList(), list -> {
                list.sort(Comparator.comparing(Appointment::start));     // order within the day
                return List.copyOf(list);
            }))));

// Variant: minutes booked per doctor
Map<String, Long> minutes = appointments.stream().filter(a -> !a.cancelled())
    .collect(groupingBy(Appointment::doctorId, summingLong(a -> a.length().toMinutes())));
```

**Why it's a trap:** forgetting the time zone, assuming `groupingBy` returns sorted keys (it returns a `HashMap`), and
mutating a list from inside the stream. Also see the stream pitfalls in [Java Q55](../java-core-jvm.md#common-ways-stream-pipeline-goes).

## 🏋️ Exercises

**Exercise 1.** Count how many words start with each letter.

<details markdown="1">
<summary>Show solution</summary>

```java
static Map<Character, Long> byLetter(List<String> words) {
    return words.stream()
        .collect(Collectors.groupingBy(w -> w.charAt(0), TreeMap::new, Collectors.counting()));
}
```

</details>

**Exercise 2.** Flatten a list of lists, keep the even numbers, sort them, remove duplicates.

<details markdown="1">
<summary>Show solution</summary>

```java
static List<Integer> evens(List<List<Integer>> lists) {
    return lists.stream().flatMap(List::stream).filter(n -> n % 2 == 0).distinct().sorted().toList();
}
```

</details>
