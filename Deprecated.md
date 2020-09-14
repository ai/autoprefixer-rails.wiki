# Autoprefixer Rails was Deprecated

**We're currently working on getting this gem undeprecated, see PR #176 #177 for more info.**

It means that if you use `autoprefixer-rails` gem, you will not have the next `10.x` major release.

I know it is always hard to hear when your favorite dependency was deprecated. Unfortunately, we have too many open source projects to maintain and Autoprefixer Rails requires a lot of work in JS—Ruby bridge and not enough users.

## Options

1. The best option is to migrate to the Node.js frontend build system. Here is a good guide: [Part 1](https://evilmartians.com/chronicles/evil-front-part-1), [Part 2](https://evilmartians.com/chronicles/evil-front-part-2), [Part 3](https://evilmartians.com/chronicles/evil-front-part-3).
2. If you have a legacy project, you can write a small Node.js script with `postcss` and `autoprefixer` and call it on CSS files after Sprockets build.
3. If you have enough motivation and free time, you can take [a project maintenance](https://github.com/ai/autoprefixer-rails/issues/168). Be ready, that JS bundling and JS—Ruby bring will break on every dependencies update. For instance, even I didn’t find a time to implement all Node.js’s Autoprefixer features in Ruby port.

You can support Autoprefixer and PostCSS development at [out OpenCollective](https://opencollective.com/postcss/).