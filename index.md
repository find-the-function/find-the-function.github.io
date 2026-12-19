# Find the Function

[![ci-find-the-function](https://github.com/find-the-function/find-the-function/actions/workflows/ci.yml/badge.svg)](https://github.com/find-the-function/find-the-function/actions/workflows/ci.yml)

## GitHub Organization

<https://github.com/find-the-function/>

## Deployed Site

<https://find-the-function.vercel.app/>

## Table of Contents

* [Overview](#overview)
* [User Guide](#user-guide)
* [Development History](#development-history)
* [Feedback](#feedback)
* [Our Team](#our-team)

## Overview

### The Problem

Many UH students come from out of state. Once they arrive here,
they don't have their own community or friends.
It's difficult for them to experience the fun parts of campus life.

### The Solution

Find the Function provides an easy way for incoming and current students
to discover a community that shares their interests.

## User Guide

This section documents the features and functionality available to users.

### Landing Page

When a new or signed-out user visits the site, they are greeted by the landing page.
Here, they can sign in or register a new account.
![landing page](/img/landing-page-m3.jpg)

### User Homepage

After signing in, users are taken to the user homepage.
Here, they can see upcoming and ongoing events posted
by other users or themselves.
They can use the filter button to show different events
or search for events during a certain time period.
Note that updating the filter will not affect the user's
saved interests.
![user homepage](/img/user-home-m3.png)

### Posting a New Event

Users can click on "New Post" to post a new event.
If they have an external image link, they can include it
in the image URL field.
![post event form page](img/add-event-m3.png)

### My Events

Users can view and manage their posts on the My Events page.
This page allows them to edit or delete their posts.
![my events list page](img/my-events-m3.png)

### Editing an Event's Details

Clicking on the button to edit an event takes the user to
the edit form. Here they can update any event details
that have changed or contain errors.
![edit event form page](img/edit-event-m3.png)

### User Interest Page

Here, users can update their interests.
These interests are used to personalize their homepage
by filtering the list to only show events that match
their interests by default.
![user interest page](/img/interests-page-m3.png)

### Admin Dashboard Page

This page allows users with the Admin role to view all
events on the database, including past events. They can
modify any event, such as to remove inappropriate content.
They can also see all users who have signed up from this page.
The page can be accessed by clicking on the admin user's email
from the navbar and then clicking "Admin Dashboard".
![admin home page](/img/admin-home-m3.png)

## Developer Guide

Want to run the system yourself or contribute to development? Follow the steps below!

### Installation and Setup

1. Install (or verify you have installed)
   [PostgreSQL](https://www.postgresql.org/download/) and [Node.js](https://nodejs.org/).

2. Create a database for your application.

    ```console
    
    $ createdb find-the-function
    Password:
    $
    
    ```

    Alternatively, you may also use a cloud Postgres database
    with a provider such as [Neon](https://neon.com).

3. Clone the [Find the Function repository](https://github.com/find-the-function/find-the-function/)
   to your machine.
4. Open the project in your IDE and run `pnpm i` to install the dependencies.
   If you do not have pnpm installed, you may install it with `npm install -g pnpm`.
5. Create a file called `.env` in the root of the project.
   Fill it with the follow information (replace the bracketed info
   with the credentials for the Postgres user used to create the database):

   ```dotenv
   DATABASE_URL="postgresql://[username]:[password]@localhost:5432/find-the-function?schema=public"
   
   # Auth Secret
   AUTH_SECRET=Xmtn263YTsiFyQufW7V5YmfYGa3pZMsc
   AUTH_URL=http://localhost:3000
   ```

   Note: if using a cloud database, replace the entire URL
   with the one from your provider,
   ensuring you maintain the surrounding quotation marks.
6. Run `pnpm prisma migrate dev` to apply the database migrations.
7. Generate the Prisma client with `pnpm prisma generate`.
8. Seed the database with some development data using `pnpm run seed`.

### Running the System

If you have set everything up correctly,
you should now be able to run the system with `pnpm run dev`:

```console
   
   $ pnpm run dev
   
      > next dev
   
      ▲ Next.js 16.4.6 (Turbopack)
      - Local:         http://localhost:3000
      - Network:       http://XXX.XXX.XXX.XXX:3000
      - Environments: .env
        ✓ Ready in XXXms
        ✓ Running next.config.mjs took XXXms
   
```

View the site by going to <http://localhost:3000> in your browser.
You may log in with the credentials provided in `config/settings.development.json`
or create a new account.

#### Building the Production Site

To build the system for a production environment, run `pnpm run build`.

To run the production server, run `pnpm run start`.

#### Running the Test Suite

Find the Function uses Playwright for integration testing. To run the tests,
follow the steps below:

1. Run `pnpm run build` to build the site,
   or have an active dev or production site running in another console session.
2. If you are running the tests for the first time,
   run `pnpm exec playwright install` to install
   the browsers used for testing.
3. Run the tests with `pnpm run playwright`.

### Making Modifications

If you would like to make modifications, begin by [forking the repository](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo).

Our project generally follows the [Next.js project structure](https://nextjs.org/docs/app/getting-started/project-structure).
In particular, application code is contained in the `src` folder
and components are stored in a folder at the same level as `app`.

#### Updating the Database Models

The database object models are stored in `prisma/schema.prisma`.
If you have made changes to the schema, be sure to:

1. Run `pnpm prisma migrate dev`
   and pick a descriptive name for your migration.
   This generates a new migration in the migrations folder and is how prisma
   keeps track of schema changes.
   The generated migration should be committed with your schema changes.
   Note: this command should only be run on a development database.
2. Run `pnpm prisma generate` to update the Prisma client.

## Development History

Find the Function was developed according to [Issue-Driven Project Management guidelines](https://courses.ics.hawaii.edu/ics314f26/morea/project-management/reading-guidelines-idpm.html).

### Milestone 1: Mockup Development

The goal of Milestone 1 was to implement mockup versions of our primary pages.

<https://github.com/orgs/find-the-function/projects/2/views/1>

### Milestone 2: Implement Post Functionality

Milestone 2 involved creating posts and viewing them, which involved
creating the post data model, implementing a form to create posts,
and an interface for displaying individual posts.

<https://github.com/orgs/find-the-function/projects/3>

### Milestone 3: Event Filtering and Polish

Milestone 3 focused on implementing the last bits of required functionality:
allowing users to save their interests and automatically filter posts
based on those interests.

In addition, we polished up the appearance,  improved the event listing by
sorting by date and hiding past events, fixed bugs,
and implemented availability tests for all pages.

On the non-technical side, we improved our documentation and obtained feedback
from UH community members (documented below).

<https://github.com/orgs/find-the-function/projects/4/views/2>

### Feedback

Emersen Van Horn

It's very simplistic, could use more refined looks

## Our Team

* **Jordan Wong** is a Computer Science major in his second year at UH Mānoa.
He likes playing video games in his free time.
* **Jordan Shiroma** is a Computer Science major in his third year at UH Mānoa.
* **Stephanie Ching** is a Computer Science major in her third year at UH Mānoa.
She likes reading and looks forward to gaining more experience in forming
and running computer science projects.
* **Andrew Ishida** is a Computer Science major in their third year at UHM.
They dedicate their free time to writing and playing games.

### Team Contract

<https://docs.google.com/document/d/1ViUTyt8nWkhRRo5YUq3vbI1vyt_uwAQ-d9fYtBFMDrk/edit?usp=sharing>
