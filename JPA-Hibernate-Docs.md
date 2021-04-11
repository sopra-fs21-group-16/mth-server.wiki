This wiki page contains helpful information regarding the use of Hibernate JPA.

# General
## What is JPA? What is Hibernate? What is JPA Hibernate?

`JPA` is the Java Persistence API, providing an interface for storing Java objects persistently. However, `JPA` only is a specification: You can annotate classes as much as you want, but nothing will happen since there is no implementation to handle these Annotations. 

`Hibernate` provides such an implementation of `JPA`, namely `Hibernate JPA`. It does the under-the-hood work (= JPA provider), connecting the JPA API (e.g. our @Annotations) with the SQL-Database. More on that: [Stackoverflow "JPA vs. Hibernate"](https://stackoverflow.com/questions/9881611/whats-the-difference-between-jpa-and-hibernate)

# Annotations
## `@ElementCollection` & `@CollectionTable`
Just as we are using Annotations for **entities**, e.g. `@OneToMany`,`@ManyToMany`, there also exists an Annotation to map **Basic data types** (e.g. Collection of Strings)/Embeddables: 

`@ElementCollection` maps an object to many Basic types / Embeddables (one-to-many relationship). The `@CollectionTable` annotation is then used to define the table name and the key name, where the Basic types / Embeddables are stored.

- Code Example from [`UserInterests.java`](https://github.com/sopra-fs21-group-16/mth-server/blob/a599abc7bc37694891a22f44acc01cc267dc0441/src/main/java/ch/uzh/ifi/hase/soprafs21/entities/UserInterests.java#L34) 
```java
@ElementCollection(targetClass = ActivityCategory.class)
@CollectionTable(name = "USER_INTERESTS_ACITIVITY", joinColumns = @JoinColumn(name = "userInterestsId"))
@Column
@Enumerated(EnumType.STRING)
private Set<ActivityCategory> activityInterests;
```

- `@OneToMany` vs. `@ElementCollection`: https://stackoverflow.com/a/8969164/5792267
- `@ElementCollection` Examples: https://en.wikibooks.org/wiki/Java_Persistence/ElementCollection