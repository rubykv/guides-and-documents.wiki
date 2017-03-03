#Using LOMBOK

Lombok is a library that generates boilerplate java code that otherwise is a boring task for developers.

Lombok generates getter/setter methods, overrides toString method, hashcode and equals method and generates constructor. If you have explicitly created any constructor then Lombok will not create any additional constructors.

Another way to use all these annotations is to use @Data annotation. @Data is a shortcut annotation that bundles @ToString, @EqualsAndHashCode, @Getter / @Setter and @RequiredArgsConstructor.

1.Add follwoing depedencies into pom.xml file

    <dependency>
      <groupId>org.projectlombok</groupId>
      <artifactId>lombok</artifactId>
      <version>1.16.12</version>
      <scope>provided</scope>
    </dependency>

2. create an entity class

    package com.pintravel.entity;
    import javax.persistence.Entity;
    import javax.persistence.GeneratedValue;
    import javax.persistence.GenerationType;
    import javax.persistence.Id;
    import lombok.Data;
    @Data
    @Entity
    public class User {
      @Id
      @GeneratedValue(strategy = GenerationType.AUTO)
      private Long id;
      private String firstName;
      private String middleName;
      private String lastName;
      protected User() {
      }
      public User(String firstName, String middleName, String lastName) {
        this.firstName = firstName;
        this.middleName = middleName;
        this.lastName = lastName;
      }
    }