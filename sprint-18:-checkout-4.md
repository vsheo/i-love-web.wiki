# CSS preprocessors

## css problemen
- scope
- naming things
- volgorde
- cascade
- selectors & specificity
- gebrek aan imports/partials/functions
- variablen
- vendor prefixes - webkit, moz, opera etc; feature flags
- geen programeertaal, te beperkt
- cross browser support
- hoe weet je dat ergens op de site een selector gebruikt wordt


## oplossingen
- pre processors
  - sass/scss in ruby gemaakt, sass documentatie: https://sass-lang.com/
  - less, node package, docu: https://lesscss.org/
  - stylus, docu: https://stylus-lang.com/
- tools boven op pre processors
  - burbon: https://www.bourbon.io/docs/7.3.0/
- CSS methodologien: (ze gebruiken 1 of meerdere om problemen op te lossen)
  - BEM, https://getbem.com/
  - ITCSS, recent, https://developer.helpscout.com/seed/glossary/itcss/
  - SMACSS
  - OOCSS
  - CUBE CSS
- normalize CSS
  - https://github.com/necolas/normalize.css/
  - komt overaal voor
- CSS frameworks/UI toolkits
  - bootstrap, https://getbootstrap.com/
  - bulma, https://bulma.io/
  - tailwind, https://tailwindcss.com/plus
  - foundation
  - shoelace
- utility first frameworks
  - tachyons, https://tachyons.io/ alles is een class in html
  - windi, https://windicss.org/
  - tailwindcss, https://tailwindcss.com/
- CSS-in-JS: styled components, css modules, linaria, styleX
  - styled components, https://styled-components.com/
  - linaria, https://linaria.dev/
- CSS tools; een compiler past je code aan nadat het in de browser beland. op de server. zijn nogsteeds in gebruik
  - postcss, https://postcss.org/ | zit standaart in sveltekit
  -  autoprefixer, https://autoprefixer.github.io/
  - cssnano, https://cssnano.github.io/cssnano/
  - lightning css, https://lightningcss.dev/
- build tools, kan JS module builden, css minify,
  - vite, zit standaard in sveltekit, https://vite.dev/
  - grunt, https://gruntjs.com/ / oud wordt wel gebruikt niet meer geupdate
  - gulp, https://gulpjs.com/docs/en/getting-started/quick-start/ / verbeterd img performance
  - webpack, https://webpack.js.org/
  - rollup, https://rollupjs.org/


## ook JS frameworks hebben zelf specifieke oplossingen verzonnen
- scope is bij overal anders opgelost
  - svelte: :global
  - vue: scoped
  - astro: is:global
  - 11ty: webc:scoped

## standaarden hebben geleerd van al deze tooling, en niet stilgezet
- custom properties
- @scope
- @layer
- CSS nesting
- if()
- meer dan tooling ooit kon: has(), container queries, view transitions, (en custom properties zijn veel krachtiger dan variabelen)

## uitdaging (dit geld ook vaan JS)
- check pacjage.json voor ersie nummers
  - check dan docu en als er bugs zijn van die versie
- blijf zoeken naar dingen simpeler maken, en hoe je met standaarden kunt oplossen
- denk forwards en backwards compatibility
- progressive enhancement begrijpen en uitdragen


