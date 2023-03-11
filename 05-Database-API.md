The database API is a collection of classes, interfaces and methods to handle the use of Firebase.

In order to simplify the logic, the API's methods follow this structure:

```java
void method(
    ...arguments,
    OnSuccessCallback onSuccessCallback,
    OnFailureCallback<T> onFailureCallback
}
void method(
    ...arguments,
    OnSuccessValueCallback<T> onSuccessValueCallback,
    OnFailureCallback<T> onFailureCallback
}
```

With the use of generics and 3 different interfaces, all the logic from Firebase can be used following the same logic.

The following chapters detail examples of how this API can be used.

## Auth:
This interface allows to handle all the logic related with the authentication of the users.
To initialize it, just:
```java
CinehubAuth auth = CinehubAPI.getAuthInstance();
```

#### login:
```java
auth.login(
    "foo@bar.com",
    "foobar123",
    () -> {
        System.out.println("Logged in successfully");
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```

#### signup
```java
auth.signup(
    "test user",
    "test@gmail.com",
    "test123",
    () -> {
        System.out.println("User created");
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```

#### autoLogin
```java
auth.autoLogin(
    email -> {
        System.out.println("Already logged with email: " + email);
    },
    error -> {}
);
```

## DB:
This interface allows to handle all the logic related with the database.
To initialize it, just:

```java
CinehubDB db = CinehubAPI.getDBInstance();
```

### Movies:
#### getMovies:
```java
db.getMovies(
    movies -> {
        System.out.println("Movies:");
        for (Movie movie : movies) {
            // print movie
        }
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```

### Projection:
#### getProjections:
```java
db.getProjections(
    projections -> {
        System.out.println("Projections:");
        for (Projection projection : projections) {
            // print projection
        }
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```

### Reservation:
#### getReservations:
```java
db.getReservations(
    reservations -> {
        System.out.println("Reservations:");
        for (Reservation reservation : reservations) {
            // print reservation
        }
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```

### Room:
#### getRooms:
```java
db.getRooms(
    rooms -> {
        System.out.println("Rooms:");
        for (Room room : rooms) {
            // print room
        }
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```

### RoomConfiguration:
#### getRoomConfigurations:
```java
db.getRoomConfigurations(
    roomConfigurations -> {
        System.out.println("RoomConfigurations:");
        for (RoomConfiguration roomConfiguration : roomConfigurations) {
            // print roomConfiguration
        }
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```

### SeatReservation:
#### getSeatReservations:
```java
db.getSeatReservations(
    seatReservations -> {
        System.out.println("SeatReservations:");
        for (SeatReservation seatReservation : seatReservations) {
            // print seatReservation
        }
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```


### Users:
#### getUsers:
```java
db.getUsers(
    users -> {
        System.out.println("Users:");
        for (User user : users) {
            System.out.println(String.format(
                "Name: %s, Email: %s",
                user.getName(),
                user.getEmail()
            ));
        }
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```
#### getUser:
```java
db.getUser(
    "marta@gmail.com",
    user -> {
        System.out.println("User:");
        System.out.println(String.format(
                "Name: %s, Email: %s",
                user.getName(),
                user.getEmail()
        ));
    },
    (error) -> {
        System.out.println("Error: " + error);
    }
);
```
#### whoami:
```java
db.whoami(
    user -> {
        System.out.println("Me:");
        System.out.println(String.format(
                "Name: %s, Email: %s",
                user.getName(),
                user.getEmail()
        ));
    },
    (error) -> {
        System.out.println("Error at me: " + error);
    }
);
```

#### TODO:
```java
// This section is still in progress.
```

## Storage:
This interface allows to handle all the logic related with the file storage.
To initialize it, just:
```java
// This section is still in progress.
// CinehubStorage auth = CinehubAPI.getStorageInstance();
```
#### TODO:
```java
// This section is still in progress.
```
