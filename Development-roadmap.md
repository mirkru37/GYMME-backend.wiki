# What is already done
- [x] Setup plain project
- [x] Setup docker and docker compose
- [x] Setup CI pipeline
- [x] Make basic API auth
- [ ] Exercise CRUD



# Diagram

```mermaid
flowchart LR
    A(Step 1: Basic Auth, Registration, JWT) --> B(Step 2: CRUD for Exercise);
    B --> C(Step 3: Admin Exercise Management);
    C --> D(Step 4: Workout Functionality);
    D --> E(Step 4.1: Frontend);
    E --> F(Step 5: Statistic);
    F --> G(Step 6: Do everything else);
```

# Roadmap

1. Implement basic auth, registration, jwt token
2. Implement CRUD for exercise
    1. Index with filer public and private
    2. Create
    3. Edit
    4. Remove
3. Implement admin for exercise management
    1. Hide from users
    2. Delete
    3. Create public copy
4. Implement Workout functionality
    1. Create workout planned should containt additional planned reps
    2. Update planned workout
    2. Get prev stats for exercise
4.1 Implement frontend
5. Statistic
    1. Get stats by date for exercive, pers/volume
    2. Get stats by date for workout reps/volume/time
    3. Get max reps/volume for exercive
6. Do everything else