## How to add features to the development profile

- add the `Environment` bean
- use the following check: `if (environment.acceptsProfiles(Profiles.of("dev")))`

