> These instructions are for advanced users only.
> Usually, you don't need them

Warning: This requires that you've installed https://nodejs.org/en/ and https://yarnpkg.com/ on your system.

## Step 1: Clone the repository:

```bash
$ git clone https://github.com/manuel-rw/jellyfin-discord-music-bot.git
$ cd jellyfin-discord-music-bot/
```

## Step 2: Install dependencies:

```bash
$ yarn
```

## Step 3: Start development mode

```bash
$ yarn start:dev
```

<hr/>

There are other startup methods as well:

```bash
# development
$ npm run start

# watch mode
$ npm run start:dev

# production mode
$ npm run start:prod

# unit tests
$ npm run test

# e2e tests
$ npm run test:e2e

# test coverage
$ npm run test:cov
```