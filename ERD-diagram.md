# Diagram

```mermaid
erDiagram
    users {
        id uuid
        username varchar
        email varchar
        password varbinary
        confirmed bool
        updated_at timestamp
        created_at timestamp
    }
    admin_users {
        id uuid
        email varchar
        password varbinary
        roles array
        updated_at timestamp
        created_at timestamp
    }
    exercise {
        id uuid
        user_id uuid
        public bool
        visible bool
        cover attachment
        attachments array
        instructions text
        muscle_primary varchar
        muscle_secondary array
        updated_at timestamp
        created_at timestamp
    }
    exercise_ratings {
        id uuid
        user_id uuid
        exercise_id uuid
        rate enum
        updated_at timestamp
        created_at timestamp
    }
    exercise_notes {
        id uuid
        user_id uuid
        exercise_id uuid
        body text
        updated_at timestamp
        created_at timestamp
    }
    exercise_sets {
        id uuid
        planned bool
        user_id uuid
        exercise_id uuid
        workout_id uuid
        type enum
        duration time
        reps integer
        weight float
        updated_at timestamp
        created_at timestamp
    }
    workouts {
        id uuid
        user_id uuid
        duration time
        planned bool
        rate enum
        updated_at timestamp
        created_at timestamp
    }
    workout_tags {
        id uuid
        user_id uuid
        title varchar
        color varchar
        updated_at timestamp
        created_at timestamp
    }
    workout_tags_workout {
        workout_id uuid
        tag_id uuid
        created_at timestamp
    }

    users ||--o| workouts : "user_id"
    exercise ||--o| users : "user_id"
    exercise_notes ||--o| users : "user_id"
    exercise_notes ||--o| exercise : "exercise_id"
    exercise_ratings ||--o| users : "user_id"
    exercise_ratings ||--o| exercise : "exercise_id"
    exercise_sets ||--o| users : "user_id"
    exercise_sets ||--o| exercise : "exercise_id"
    exercise_sets ||--o| workouts : "workout_id"
    workout_tags ||--o| users : "user_id"
    workout_tags_workout ||--o| workouts : "workout_id"
    workout_tags_workout ||--o| workout_tags : "tag_id"

```

![alt text](image.png)

# RAW from dbdiagram.io
```
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table users {
  id uuid [primary key]
  username varchar
  email varchar
  password varbinary
  confirmed bool
  updated_at timestamp
  created_at timestamp
}

Table admin_users {
  id uuid [primary key]
  email varchar
  password varbinary
  roles array
  updated_at timestamp
  created_at timestamp
}

Table exercise {
  id uuid [primary key]
  user_id uuid
  public bool
  visible bool
  cover attachment
  attachments array
  instructions text
  muscle_primary varchar
  muscle_secondary array
  updated_at timestamp
  created_at timestamp
}

Table exercise_ratings {
  id uuid [primary key]
  user_id uuid
  exercise_id uuid
  rate emun
  updated_at timestamp
  created_at timestamp
}

Table exercise_notes {
  id uuid [primary key]
  user_id uuid
  exercise_id uuid
  body text
  updated_at timestamp
  created_at timestamp
}

Table exercise_sets {
  id uuid [primary key]
  planned bool
  user_id uuid
  exercise_id uuid
  workout_id uuid
  type enum
  duration time
  reps integer
  weight float
  updated_at timestamp
  created_at timestamp
}

Table workouts {
  id uuid [primary key]
  user_id uuid
  duration time
  planned bool
  rate emun
  updated_at timestamp
  created_at timestamp
}

Table workout_tags {
  id uuid [primary key]
  user_id uuid
  title varchar
  color varchar
  updated_at timestamp
  created_at timestamp
}

Table workout_tags_workout {
  workout_id uuid
  tag_id uuid
  created_at timestamp
}

Ref: exercise.user_id > users.id // many-to-one
Ref: exercise_notes.user_id > users.id
Ref: exercise_notes.exercise_id > exercise.id

Ref: exercise_ratings.user_id > users.id
Ref: exercise_ratings.exercise_id > exercise.id

Ref: exercise_sets.user_id > users.id
Ref: exercise_sets.exercise_id > exercise.id
Ref: exercise_sets.workout_id > workouts.id

Ref: users.id < workouts.user_id

Ref: workout_tags.user_id > users.id
Ref: workout_tags_workout.workout_id > workouts.id
Ref: workout_tags_workout.tag_id > workout_tags.id



// Ref: users.id < follows.following_user_id

// Ref: users.id < follows.followed_user_id
```