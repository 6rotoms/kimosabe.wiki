## Overview

Creating a new Repository allows our service layer to easily access/update objects.

## The Model Object

A model object defines a table in SQL.

```java
@Entity // 1
@Table(name = "verification_codes") // 2
@NoArgsConstructor @Getter @Setter
public class VerificationCode {
    @Id // 3
    @Column(name = "verification_code") // 4
    private String verificationCode;

    @ManyToOne(fetch = FetchType.EAGER) @JoinColumn(name="user_id", referencedColumnName = "id") // 5
    private User user;
}
```

1.
2.
3.
4.
5.

## Using JpaRepository

The JpaRepository is a Spring Boot class that allows for an easy method of creating database access objects that allow us to quickly craft queries that are secure and convenient. Spring boot automatically scans the files in the repository for any that extend the JpaRepository interface, and then creates the queries for them.

The basic structure is as follows:

```java
public interface UserRelationshipRepository extends JpaRepository<UserRelationship, UserRelationshipId> { // 1
    Optional<UserRelationship> findByIdAndRelationshipStatus(UserRelationshipId id, RelationshipStatus relationshipStatus); // 2
}
```

1. The Repository must extend JpaRepository. The first type is the model that this JpaRepository will be responsible for. The second is the type of the ID of the model.
2. This function is actually defining an entire complex query behind the scenes. Spring Boot will take the function name and build a query using some predefined grammar. In this case, a search for an object has two conditions that must match, the ID, and the status. More details about this are explained in the documentation [here](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods.query-creation).