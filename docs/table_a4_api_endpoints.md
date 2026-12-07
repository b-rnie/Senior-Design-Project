# Table A4. Overall API Endpoint Table

  ---------------------------------------------------------------------------------------
  Resource          Method            Route                             Purpose
  ----------------- ----------------- --------------------------------- -----------------
  User              POST              `/api/v1/users`                   Creates a user
                                                                        profile in
                                                                        PostgreSQL after
                                                                        signup using
                                                                        Supabase Auth.

  Users             GET               `/api/v1/users/{usersID}/saved`   Retrieves a
                                                                        user's saved pets
                                                                        or profiles
                                                                        (e.g., a
                                                                        shelter's
                                                                        profile).

  Pets              POST              `/api/v1/pets`                    Creates a new pet
                                                                        profile.

  Pets              GET               `/api/v1/pets/{petID}`            Retrieves pet
                                                                        details,
                                                                        including
                                                                        location, age,
                                                                        and AI tags.

  Pets              DELETE            `/api/v1/pets/{petID}`            Removes a pet
                                                                        profile from the
                                                                        PostgreSQL
                                                                        database.

  Interaction       POST              `/api/v1/pets/{petID}/likes`      Likes or unlikes
                                                                        a video and
                                                                        updates the
                                                                        user's saved
                                                                        videos.

  Interaction       POST              `/api/v1/pets/{petID}/comments`   Posts a comment
                                                                        on a video.

  Media             POST              `/api/v1/media`                   Uploads a video
                                                                        to Node.js, which
                                                                        forwards it to
                                                                        Cloudinary and
                                                                        returns the video
                                                                        URL.

  Media             DELETE            `/api/v1/media/{mediaID}`         Deletes the video
                                                                        from Cloudinary
                                                                        and removes its
                                                                        URL from
                                                                        PostgreSQL.

  Moderation        POST              `/api/v1/reports`                 Submits a report
                                                                        against a video
                                                                        or user.
  ---------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Creating a User Profile

Initializes a new user profile in the PostgreSQL database after signup
with Supabase Auth. Links the Supabase authentication ID to profile
information such as name, location, and biography.

**Route:** `POST /api/v1/users`

**Headers:**

``` http
Content-Type: application/json
Authorization: Bearer <supabase_jwt_token>
```

**Request Body (Sample):**

``` json
{
  "role": "shelter",
  "display_name": "Kansas Human Society",
  "bio": "Helping pets find their forever home.",
  "location": "Wichita, KS",
  "website_url": "https://kshumane.org"
}
```

-   `role`: User role (`adopter`, `shelter`, or `moderator`); string.
-   `display_name`: Display name; string.
-   `bio`: Description or biography; string.
-   `location`: User or organization location; string.
-   `website_url`: Organization website URL; string.

**Response --- Success (201 Created):**

``` json
{
  "user_id": "...",
  "email": "...",
  "role": "...",
  "display_name": "...",
  "bio": "...",
  "location": "...",
  "website_url": "..."
}
```

**Error Responses:**

-   **400 Bad Request**

    ``` json
    { "error": "Missing required fields." }
    ```

-   **401 Unauthorized**

    ``` json
    { "error": "Unauthorized access." }
    ```

-   **409 Conflict**

    ``` json
    { "error": "Username is already taken." }
    ```

------------------------------------------------------------------------

## Viewing a User's Saved Videos and Pages

Retrieves a user's saved videos, pet profiles, or pages.

**Route:** `GET /api/v1/users/{usersID}/saved`

**Headers:**

``` http
Content-Type: application/json
Authorization: Bearer <supabase_jwt_token>
```

**Request Body (Sample):**

``` json
{
  "user_id": "...",
  "saved_pets": [
    {
      "pet_id": "...",
      "name": "...",
      "adoption_status": "...",
      "website_url": "...",
      "pet_details": "..."
    }
  ],
  "saved_videos": [
    {
      "user_id": "...",
      "posted_date": "..."
    }
  ]
}
```

**Response --- Success (200 OK):**

``` json
{
  "pet_id": "...",
  "user_id": "...",
  "saved": true
}
```

**Error Responses:**

-   **400 Bad Request**

    ``` json
    { "error": "Invalid Request." }
    ```

-   **401 Unauthorized**

    ``` json
    { "error": "Unauthorized access." }
    ```

------------------------------------------------------------------------

## Creating a New Pet Profile

Creates a new pet profile that is stored in PostgreSQL.

**Route:** `POST /api/v1/pets`

**Headers:**

``` http
Content-Type: application/json
Authorization: Bearer <supabase_jwt_token>
```

**Request Body:**

``` json
{
  "name": "...",
  "species": "...",
  "breed": "...",
  "age": "...",
  "gender": "...",
  "price": "...",
  "description": "...",
  "website_url": "..."
}
```

**Response --- Success (200 OK):**

``` json
{
  "pet_id": "...",
  "user_id": "...",
  "name": "...",
  "species": "...",
  "breed": "...",
  "age": "...",
  "gender": "...",
  "price": "...",
  "description": "...",
  "website_url": "...",
  "status": "...",
  "days_since_creation": "..."
}
```

**Error Responses:**

-   **400 Bad Request**

    ``` json
    { "error": "Missing Fields." }
    ```

-   **401 Unauthorized**

    ``` json
    { "error": "Unauthorized access." }
    ```

------------------------------------------------------------------------

## Liking or Unliking a Video

A user can like or unlike a video and revisit liked videos under a tab
on their profile.

**Route:** `POST /api/v1/pets/{petID}/likes`

**Headers:**

``` http
Content-Type: application/json
Authorization: Bearer <supabase_jwt_token>
```

**Request Body:**

``` json
{
  "liked": true
}
```

`liked` is a Boolean indicating whether the video is liked.

**Response --- Success (200 OK):**

``` json
{
  "user_id": "...",
  "liked": true
}
```

**Error Responses:**

-   **400 Bad Request**

    ``` json
    { "error": "Invalid Request." }
    ```

-   **401 Unauthorized**

    ``` json
    { "error": "Unauthorized access." }
    ```

------------------------------------------------------------------------

## Uploading a Video

A user creates and posts a video to their profile.

**Route:** `POST /api/v1/media`

**Headers:**

``` http
Content-Type: multipart/form-data
Authorization: Bearer <supabase_jwt_token>
```

**Request Body:**

``` text
Video: <video file>
```

**Response --- Success (201 Created):**

``` json
{
  "cloudinary_video_url": "...",
  "duration": "...",
  "format": "..."
}
```

**Error Responses:**

-   **400 Bad Request**

    ``` json
    { "error": "Video does not meet the requirements." }
    ```

-   **401 Unauthorized**

    ``` json
    { "error": "Unauthorized access." }
    ```

------------------------------------------------------------------------

## Reporting a Video or Profile

A user reports a video or profile for platform misuse, dishonesty,
graphic content, or other policy violations.

**Route:** `POST /api/v1/reports`

**Headers:**

``` http
Content-Type: application/json
Authorization: Bearer <supabase_jwt_token>
```

**Request Body:**

``` json
{
  "report_id": "...",
  "reported_id": "...",
  "reason": "...",
  "details": "...",
  "creation_date": "..."
}
```

**Response --- Success (201 Created):**

``` json
{
  "report_id": "...",
  "reported_id": "...",
  "reason": "...",
  "details": "...",
  "creation_date": "...",
  "status": "..."
}
```

**Error Responses:**

-   **400 Bad Request**

    ``` json
    { "error": "Missing Fields" }
    ```

-   **401 Unauthorized**

    ``` json
    { "error": "Unauthorized access." }
    ```
