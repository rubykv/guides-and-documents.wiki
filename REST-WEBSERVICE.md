#HOW TO RETRIEVE IMAGE AND VIDEO FROM REST WEB SERVICE USING MONGODB

Retrieving big files from mongoDB was a challenge due to the lack of supported documents and deprecated methods supporting the corresponding tasks.

Here I would post code needed to update / retrieve data from DB and how it could be sent to client through a http call.

Step 1: operations on MongoDB with image and video

1. Save image in DB

            public void saveImageToDB(){
                   // Both methods are deprecated but are needed to implement GridFS
            Mongo mongo = new Mongo("localhost", 27017);
        DB db = mongo.getDB("employeeportal");
        
        try{
          File imageFile = new File("<local path to image>/2.jpg");
          GridFS gfsPhoto = new GridFS(db, "photo");
          GridFSInputFile gfsFile = gfsPhoto.createFile(imageFile);
                            // Set a unique file name for ease of access
          gfsFile.setFilename("ruby");
          gfsFile.save();
        } catch(IOException | MongoException e){
          System.out.println("Error in saving" +e);
        }
        
      }
2. Retrieving image

        public InputStream getImage(String id){
        Mongo mongo = new Mongo("localhost", 27017);
        DB db = mongo.getDB("employeeportal");
        InputStream inputStream = null;
        try{
        String fileName ="ruby";
        GridFS gfsPhoto = new GridFS( db,"photo");
        GridFSDBFile imageForOutput = gfsPhoto.findOne(fileName);
        inputStream = imageForOutput.getInputStream();
        } catch(MongoException m){
          System.out.println("Error" +m);
        }
        return inputStream;
      }

Now, lets save video in the DB

        public void saveVideoToDB(){
        Mongo mongo = new Mongo("localhost", 27017);
        DB db = mongo.getDB("employeeportal");
    
        try{
          File imageFile = new File("<local path>/7534.mp4");
          GridFS gfsPhoto = new GridFS(db, "video");
          GridFSInputFile gfsFile = gfsPhoto.createFile(imageFile);
          gfsFile.setFilename("rubyVideo");
          gfsFile.save();
        } catch(IOException | MongoException e){
          System.out.println("Error in saving" +e);
        }
    
  }

Retrieving video

        public InputStream getVideo(String id){
        Mongo mongo = new Mongo("localhost", 27017);
        DB db = mongo.getDB("employeeportal");
        InputStream inputStream = null;
        try{
        String fileName ="rubyVideo";
        GridFS gfsPhoto = new GridFS( db,"video");
        GridFSDBFile imageForOutput = gfsPhoto.findOne(fileName);
        inputStream = imageForOutput.getInputStream();
        } catch(MongoException m){
          System.out.println("Error" +m);
        }
        return inputStream;
      }

Step 2: Implementing methods for REST API

1. To access image file

           @GET
           @Path("/verify")
           @Produces("image/png")
           //Provide an appropriate method name
           public Response verifyRESTService(InputStream incomingData) {
           InputStream image = mongoDao.getImage("");
           ResponseBuilder response = Response.ok((Object) image);
           response.header("Content-Disposition", "attachment; filename=image_from_server.png");
           return response.build();
           }

2. To access video file

         @GET
         @Path("/video")
         @Produces("video/mp4")
         public Response getVideoFile(InputStream incomingData) {
         InputStream image = mongoDao.getVideo("");
              ResponseBuilder response = Response.ok((Object) image);
              response.header("Content-Disposition", "attachment; filename=image_from_server.mp4");
              return response.build();
        }

Access these methods over http and you can download the image files.

If you interested in delete method as well, here is a sample method to delete file from MongoDB.

    public void deleteImage(){
    Mongo mongo = new Mongo("localhost", 27017);
    DB db = mongo.getDB("employeeportal");
    
    try{
      GridFS gfsPhoto = new GridFS(db, "photo");
      String fileName ="ruby";
      gfsPhoto.remove(gfsPhoto.findOne(fileName));
    } catch( MongoException e){
      System.out.println("Error in saving" +e);
    }
  }

#SPRING DATA REST (HYPERMEDIA DRIVEN) WITH H2 DB USING ECLIPSE NEON

This tutorial is based on the spring tutorial published here.

Step 1: Install Spring Tools Suite from Eclipse Marketplace (I used STS for Eclipse 3.8.3.RELEASE).

Step 2: Start a New -> Spring Starter Project and choose below-mentioned dependencies,
H2, JPA,Rest Repositories,Thymeleaf.

Step 3: Coding
1. Create entity class, you can also add @Table but as we do not have an existing table named User in database we leave it to be created on the go.

@Id and @GeneratedValue denotes the primary key and that the value needs to be generated automatically.

    package com.pintravel.entity;
    import javax.persistence.Entity;
    import javax.persistence.GeneratedValue;
    import javax.persistence.GenerationType;
    import javax.persistence.Id;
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
      @Override
      public String toString() {
        return String.format("User[id=%d, firstName='%s', lastName='%s']", id, firstName, lastName);
      }
      public Long getId() {
        return id;
      }
      public void setId(Long id) {
        this.id = id;
      }
      public String getFirstName() {
        return firstName;
      }
      public void setFirstName(String firstName) {
        this.firstName = firstName;
      }
      public String getMiddleName() {
        return middleName;
      }
      public void setMiddleName(String middleName) {
        this.middleName = middleName;
      }
      public String getLastName() {
        return lastName;
      }
      public void setLastName(String lastName) {
        this.lastName = lastName;
      }
    }

2. Create repository class
    package com.pintravel.repository;
    import java.util.List;
    import org.springframework.data.repository.CrudRepository;
    import com.pintravel.entity.User;
    public interface UserRepository extends CrudRepository<User,Long> {
        List<User> findByLastName(String lastName);
    }

CrudRepository contains all default methods needed to perform CRUD operations but you could add your own methods as well. (like findByLastName).

    package com.pintravel.application;
    import org.springframework.boot.CommandLineRunner;
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;
    import org.springframework.boot.autoconfigure.domain.EntityScan;
    import org.springframework.context.annotation.Bean;
    import org.springframework.data.jpa.repository.config.EnableJpaRepositories;
    import com.pintravel.entity.User;
    import com.pintravel.repository.UserRepository;
    @SpringBootApplication
     @EnableJpaRepositories(basePackages="com.pintravel.repository")
    @EntityScan("com.pintravel.entity")   
    public class PinTravelApplication {
      public static void main(String[] args) {
        SpringApplication.run(PinTravelApplication.class);
      }
  
      @Bean
      public CommandLineRunner demo(UserRepository repository) {
       return (args) -> {
        // save user
      repository.save(new User("Chris", "J","Gardner"));
      repository.save(new User("Timothy", "J","Ferriss"));
      // fetch all users
      System.out.println("Customers found with findAll():");
      System.out.println("-------------------------------");
      for (User customer : repository.findAll()) {
        System.out.println(customer.toString());
      }
      // fetch user by last name
      System.out.println("Customer found with findByLastName('Gardner'):");
      System.out.println("--------------------------------------------");
      for (User user : repository.findByLastName("Gardner")) {
        System.out.println(user.toString());
      }
    };
     }
    }

If all your classes are in same package then @SpringBootApplication would suffice to run this application.

Step 4: Run your application as SpringBoot

Step 5: Check output using curl or any similar tool (or browser ofcourse) – I used homebrew to install curl and run command

curl localhost:8080/api

Following output will be generated.

     {
      "_links" : {
       "users" : {
        "href" : "http://localhost:8080/api/users"
       },
       "profile" : {
        "href" : "http://localhost:8080/api/profile"
       }
      }
      }


