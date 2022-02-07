# Tournament Organizer Documentation

As of v2.0.0, this package is now [pure ESM](https://gist.github.com/sindresorhus/a39789f98801d908bbc7ff3ecc99d99c). Thus, you can not `require` the package into your project, you must use `import` and add `type: module` to your `package.json`.

When you import the package, you will be importing the [`Manager`]((../wiki/Manager.Manager)) class (it is the default export, so you may name it as you'd like). These two lines are mandatory to start using the package:

```js
import TournamentOrganizer from 'tournament-organizer';

const manager = new TournamentOrganizer();
```

The documentation contains all methods and properties you have access to. The sidebar to the right will take you to each class.