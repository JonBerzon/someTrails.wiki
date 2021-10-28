## Organization for Frontend Components:
- Root
    - App
        - `Header`
        - [main component]
        - `Footer`
## If not logged in:
- `/login`
    - `LoginForm`
- `/signup`
    - `SignUpForm`

## If logged in:
- `/users/:userId`
    - `Bio`
    - `Reviews`
    - `Photos`

## Either:
- `/`
    - `SignUp`
    - `LogIn`
    - `LandingPage`
    - `SearchBar`

- `/parks/:parkId`
    - `PhotoNav`
    - `ParkInfo`
    - `MapApi`
    - `TopTrails`
- `/hikes/:hikeId`
    - `PhotoHeader`
    - `HikeNavBar`
        - `Photos`
        - `Directions`
        - `PrintMap`
        - `Share`
    - `Descriptors`
    - `ParkInfo`
    - `WeatherNav`
    - `Reviews`
        - `WriteReview`
- `/hikes/:hikeId/photos/`
    - `photoCollage`
    - `reviewBar`
