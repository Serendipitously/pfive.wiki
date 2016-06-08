#System Architecture

PFive will be a data-driven web application to improve the browse and search capabilities of ex-hentai.org.

## Overview of technologies

- Frontend: [React.js](https://facebook.github.io/react/)

    Realistically we can use any modern single-page app frame work (Angular.js, Angular2.js, Ember.js, React.js, to name a few). I'm leaning towards React because I haven't used it in depth before and it would be a good learning experience. The front end is not going to be particularly complicated, pretty much the filter page will be the only non-trivial element, so I'm not worried about the front-end scope getting out of hand. My Dad is currently researching React for his own company so he will be a good source of examples and advice to jump start us.

- Backend: [Django](https://www.djangoproject.com/) (Python) server backend.

    Django is a fully mature python-based server framework. We use it at work and I'd like to make a full application with it from the ground up to learn it better. There are plenty of tutorials out there for setting up a Django RESTful backend.

- Database: [PostgreSQL](https://www.postgresql.org/) Database

    Postgres is the preferred database to use with a Django server, and Django comes with excellent integration with it. It's likely we will use the default SQLlite database that Django comes with out of the box for a bit but I'd like to switch over to Postgres soon. Also Heroku comes with Postgres integration by default anyways so it will make deployment easy.

- Deployment: WIP