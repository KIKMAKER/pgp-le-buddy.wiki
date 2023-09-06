Here we record notes about the application structure and what lead to those decisions. The goal is to ease onboarding of new developers.

## Documentation

Please take care to document your code. If you are making broader decisions about the structure of the app add those as a section in this document.

**Comment generously in your source code!** – remember this project is for learning and will be the first *real* project many graduates work on. Leave your reasoning and knowledge behind. Do not assume the next person to read your code knows what is going on.

## Authentication

We have an obligation to limit our users to Le Wagon alumni to protect the intellectual property of Le Wagon. In order to do so we will limit the login options to only *Login with Github* in order to then check the user's membership of the Le Wagon organisation.

In future version of this application – when we want to display the challenge content or progress in our app – it will also be essential to have access to the user's Github repositories.

## Seeds file

To prevent *development* seed data from making it into *production* while still offering the opportunity to seed in *production* the seeds file was modified to enable the split per environment.

There is a seed file for each environment (*production*, *development*, and *test*) as well as a set of partials. Here is the structure at the time of writing this article:

<img width="186" alt="seed file example" src="https://github.com/KIKMAKER/pgp-le-buddy/assets/6637209/0f6d190a-2c92-4906-a131-7f66a60e61b7">

Please refrain from adding anything to the default ```seeds.rb``` file – rather add it to ```development.rb``` or ```production.rb``` as appropriate. If there are large sets of data to be seeded, make use of a partial – see existing seeds as an example.