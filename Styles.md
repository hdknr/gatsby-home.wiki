## Tailwind CSS + PostCSS

- [tailwindcss](https://tailwindcss.com/)
- [postcss](https://postcss.org/)
- [gatsby-plugin-postcss](https://github.com/gatsbyjs/gatsby/tree/master/packages/gatsby-plugin-postcss)

~~~zsh
% npm i -S tailwindcss postcss gatsby-plugin-postcss
npm WARN @pmmmwh/react-refresh-webpack-plugin@0.3.3 requires a peer of react-refresh@^0.8.2 but none is installed. You must install peer dependencies yourself.
npm WARN acorn-dynamic-import@4.0.0 requires a peer of acorn@^6.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN relay-compiler@10.0.0 requires a peer of graphql@^15.0.0 but none is installed. You must install peer dependencies yourself.

+ postcss@7.0.32
+ gatsby-plugin-postcss@2.3.11
+ tailwindcss@1.5.2
added 26 packages from 52 contributors, updated 1 package and audited 2049 packages in 9.131s
~~~

## Emotion + Styled-Components + TailwindCSS

- [@emotion/core](https://github.com/emotion-js/emotion/tree/master/packages/core)
- [@emotion/styled](https://github.com/emotion-js/emotion/tree/master/packages/styled)
- [gatsby-plugin-emotion](https://www.gatsbyjs.org/packages/gatsby-plugin-emotion/)
- [An Efficient React + TailwindCSS + Styled Components Workflow](https://dev.to/dbshanks/an-efficient-react-tailwindcss-styled-components-workflow-458m)
- [tailwind.macro@next](https://www.npmjs.com/package/tailwind.macro)

~~~zsh
% npm i -S @emotion/core @emotion/styled gatsby-plugin-emotion tailwind.macro@next
npm WARN @pmmmwh/react-refresh-webpack-plugin@0.3.3 requires a peer of react-refresh@^0.8.2 but none is installed. You must install peer dependencies yourself.
npm WARN acorn-dynamic-import@4.0.0 requires a peer of acorn@^6.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN relay-compiler@10.0.0 requires a peer of graphql@^15.0.0 but none is installed. You must install peer dependencies yourself.

+ tailwind.macro@1.0.0-alpha.10
+ @emotion/core@10.0.28
+ gatsby-plugin-emotion@4.3.10
+ @emotion/styled@10.0.27
added 23 packages from 7 contributors and audited 2072 packages in 12.858s
~~~

VSCode:

- [vscode-styled-components](https://marketplace.visualstudio.com/items?itemName=jpoissonnier.vscode-styled-components)

## PurgeCSS

- [PurgeCSS](https://purgecss.com/)
- [gatsby-plugin-purgecss](https://github.com/anantoghosh/gatsby-plugin-purgecss)

~~~zsh
% npm i -S purgecss gatsby-plugin-purgecss
npm WARN @pmmmwh/react-refresh-webpack-plugin@0.3.3 requires a peer of react-refresh@^0.8.2 but none is installed. You must install peer dependencies yourself.
npm WARN acorn-dynamic-import@4.0.0 requires a peer of acorn@^6.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN relay-compiler@10.0.0 requires a peer of graphql@^15.0.0 but none is installed. You must install peer dependencies yourself.

+ purgecss@2.3.0
+ gatsby-plugin-purgecss@5.0.0
added 6 packages from 4 contributors, updated 1 package and audited 2080 packages in 7.407s
~~~

~~~zsh
% npm clean; npm start

....

Removed Selectors:  [
  'main',
  'h1',
  'hr',
  'pre',
  'a',
  'abbr[title]',
  'b',
  'strong',
  'code',
  'kbd',
  'samp',
  'small',
  'sub',
  'sup',
  'sup',
  'img',
  'button',
  'input',
  'optgroup',
  'select',
  'textarea',
  '[type="button"]',
  '[type="reset"]',
  '[type="submit"]',
  'button::-moz-focus-inner',
  '[type="button"]::-moz-focus-inner',
  '[type="reset"]::-moz-focus-inner',
  '[type="submit"]::-moz-focus-inner',
  'button:-moz-focusring',
  '[type="button"]:-moz-focusring',
  '[type="reset"]:-moz-focusring',
  '[type="submit"]:-moz-focusring',
  'fieldset',
  'legend',
  'progress',
  'textarea',
  '[type="checkbox"]',
  '[type="radio"]',
  '[type="number"]::-webkit-inner-spin-button',
  '[type="number"]::-webkit-outer-spin-button',
  '[type="search"]',
  '[type="search"]::-webkit-search-decoration',
  '::-webkit-file-upload-button',
  'details',
  'summary',
  'template',
  '[hidden]',
  'blockquote',
  'dl',
  'dd',
  'h1',
  'h2',
  'h3',
  'h4',
  'h5',
  'h6',
  'hr',
  'figure',
  'p',
  'pre',
  'button:focus',
  'ol',
  'ul',
  'input::placeholder',
  'textarea::placeholder',
  '[role="button"]',
  'table',
  'code',
  'svg',
  'video',
  'canvas',
  'audio',
  'iframe',
  'embed',
  'object',
  '.container',
  '.space-y-0 > :not(template) ~ :not(template)',
  '.space-x-0 > :not(template) ~ :not(template)',
  '.space-y-1 > :not(template) ~ :not(template)',
  '.space-x-1 > :not(template) ~ :not(template)',
  '.space-y-2 > :not(template) ~ :not(template)',
  '.space-x-2 > :not(template) ~ :not(template)',
  '.space-y-3 > :not(template) ~ :not(template)',
  '.space-x-3 > :not(template) ~ :not(template)',
  '.space-y-4 > :not(template) ~ :not(template)',
  '.space-x-4 > :not(template) ~ :not(template)',
  '.space-y-5 > :not(template) ~ :not(template)',
  '.space-x-5 > :not(template) ~ :not(template)',
  '.space-y-6 > :not(template) ~ :not(template)',
  '.space-x-6 > :not(template) ~ :not(template)',
  '.space-y-8 > :not(template) ~ :not(template)',
  '.space-x-8 > :not(template) ~ :not(template)',
  '.space-y-10 > :not(template) ~ :not(template)',
  '.space-x-10 > :not(template) ~ :not(template)',
  '.space-y-12 > :not(template) ~ :not(template)',
  '.space-x-12 > :not(template) ~ :not(template)',
  '.space-y-16 > :not(template) ~ :not(template)',
  '.space-x-16 > :not(template) ~ :not(template)',
  '.space-y-20 > :not(template) ~ :not(template)',
  '.space-x-20 > :not(template) ~ :not(template)',
  ... 13823 more items
]
...
~~~

## Links

- https://github.com/hdknr/gatsby-home/pull/2
- https://github.com/hdknr/gatsby-home/tree/gatsby-styling