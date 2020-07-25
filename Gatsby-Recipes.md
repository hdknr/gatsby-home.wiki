- [Announcing Gatsby Recipes](https://www.gatsbyjs.org/blog/2020-04-15-announcing-gatsby-recipes/)


## Link

- https://github.com/hdknr/gatsby-home/pull/3

## Receipes

- [TypeScript](TypeScript)
- [Styled-Components](Styled-Components)
- [Emotion](Emotion)
- [React Helmet](React-Helmet)
- [Theme UI](Theme-UI)

## Add Tailwind

~~~zsh
% gatsby recipes

  ╔══════════════════════════════════════════════════════════════════════╗
  ║                                                                      ║
  ║   Thank you for trying the experimental version of Gatsby Recipes!   ║
  ║                                                                      ║
  ╚══════════════════════════════════════════════════════════════════════╝

    Please ask questions, share your recipes, report bugs, and
    subscribe for updates in our umbrella issue at
    https://github.com/gatsbyjs/gatsby/issues/22991


Select a recipe to run
  Add a custom ESLint config
  Add Jest
  Add Gatsby Theme Blog
  Add Gatsby Theme Blog Core
  Add Gatsby Theme Notes
  Add persistent layout component with gatsby-plugin-layout
  Add Theme UI
  Add Emotion
  Add support for MDX Pages
  Add support for MDX Pages with images
  Add Styled Components
>>Add Tailwind
  Add Sass
  Add Typescript
  Add Cypress testing
  Add animated page transition support
  Add plugins to make site a PWA
  Add React Helmet
  Add GitHub Pages deployment with Travis CI
  Add Headless WordPress integration
  Add Storybook - JavaScript
  Add Storybook - TypeScript
  Add AVA
  Add Preact
  Add GitLab CI/CD
~~~

~~~
Setup Gatsby with Tailwind CSS

Tailwind CSS (​https://tailwindcss.com/​) is a highly customizable, low-level CSS framework that gives you all of the building blocks you need to build bespoke designs without any annoying opinio
nated styles you have to fight to override.
~~~

~~~
Step 1 / 3
Install necessary NPM packages

Proposed changes

NPMPackage:
 * Install tailwindcss@latest

NPMPackage:
 * Install gatsby-plugin-postcss@latest
~~~

~~~

Step 1
Install necessary NPM packages

✅ Installed NPM package tailwindcss@1.5.2
✅ Installed NPM package gatsby-plugin-postcss@2.3.11


Step 2 / 3
Install necessary Gatsby Plugins

Proposed changes

GatsbyPlugin:
 * Install gatsby-plugin-postcss in gatsby-config.js
---
- Original  - 1
+ Modified  + 0

@@ -3,7 +3,6 @@
   *
   * See: https://www.gatsbyjs.org/docs/gatsby-config/
   */
-
  module.exports = {
    /* Your site config here */
    plugins: [
---
~~~

~~~
File:
 * Write tailwind.config.js
---
- Original  -  1
+ Modified  + 11

- module.exports = {}
+ module.exports = {
+   purge: [
+     './src/**/*.js',
+   ],
+   theme: {
+     extend: {}
+   },
+   variants: {},
+   plugins: []
+ }
+
---

File:
 * Write src/styles/tailwind.css
---
- Original  - 0
+ Modified  + 5

+ @tailwind base;
+
+ @tailwind components;
+
+ @tailwind utilities;
---

File:
 * Write src/pages/usingtailwind.js
---
- Original  - 0
+ Modified  + 7

+ import React from 'react'
+ import '../styles/tailwind.css'
+
+ export default () => (
+   <h1 className="text-3xl">This is a 3xl text</h1>
+ )
+
---
~~~

~~~
File:
 * Write tailwind.config.js
---
- Original  -  1
+ Modified  + 11

- module.exports = {}
+ module.exports = {
+   purge: [
+     './src/**/*.js',
+   ],
+   theme: {
+     extend: {}
+   },
+   variants: {},
+   plugins: []
+ }
+
---

File:
 * Write src/styles/tailwind.css
---
- Original  - 0
+ Modified  + 5

+ @tailwind base;
+
+ @tailwind components;
+
+ @tailwind utilities;
---

File:
 * Write src/pages/usingtailwind.js
---
- Original  - 0
+ Modified  + 7

+ import React from 'react'
+ import '../styles/tailwind.css'
+
+ export default () => (
+   <h1 className="text-3xl">This is a 3xl text</h1>
+ )
+
---
~~~

## Add Emotion

~~~

Setup Emotion

Emotion (​https://emotion.sh/​) is a powerful CSS-in-JS library that supports both inline CSS styles and styled components. You can use each styling feature individually or together in the same f
ile.

Step 1 / 4
Install necessary NPM packages

Proposed changes

NPMPackage:
 * Install gatsby-plugin-emotion@latest

NPMPackage:
 * Install @emotion/core@latest

NPMPackage:
 * Install @emotion/styled@latest

Step 1
Install necessary NPM packages

✅ Installed NPM package gatsby-plugin-emotion@4.3.10
✅ Installed NPM package @emotion/core@10.0.28
✅ Installed NPM package @emotion/styled@10.0.27

 Step 2 / 4
Install the Emotion plugin in gatsby-config.js

Proposed changes

GatsbyPlugin:
 * Install gatsby-plugin-emotion in gatsby-config.js
---
Compared values have no visual difference.
---

Step 3 / 4
Sweet, now it's ready to go.

Let's also write out an example page you can use to play with Emotion.

Proposed changes

File:
 * Write src/pages/emotion-example.js
---
- Original  -  0
+ Modified  + 14

+ import React from "react"
+
+ export default () => (
+   <div
+     css={{
+       backgroundColor: 'hotpink',
+       '&:hover': {
+         color: 'lightgreen'
+       }
+     }}
+   >
+     This has a hotpink background.
+   </div>
+ )
---


Step 3
Sweet, now it's ready to go.

Let's also write out an example page you can use to play with Emotion.

✅ Wrote file src/pages/emotion-example.js



Step 4 / 4
Read more about Emotion on the official Emotion docs site:

https://emotion.sh/docs/introduction (​https://emotion.sh/docs/introduction​)

--


The recipe finished successfully!

✅ Installed NPM package gatsby-plugin-emotion@4.3.10
✅ Installed NPM package @emotion/core@10.0.28
✅ Installed NPM package @emotion/styled@10.0.27
✅ Installed gatsby-plugin-emotion in gatsby-config.js
✅ Wrote file src/pages/emotion-example.js
~~~

## Add TypeScript

~~~
Setup TypeScript

This recipe helps you start developing with the popular TypeScript language.

Step 1 / 4
Install necessary NPM packages

Proposed changes

NPMPackage:
 * Install typescript@latest

NPMPackage:
 * Install gatsby-plugin-typescript@latest

NPMPackage:
 * Install @typescript-eslint/parser@latest

NPMPackage:
 * Install @typescript-eslint/eslint-plugin@latest


Step 2 / 4
Install the plugin gatsby-plugin-typescript in your gatsby-config.js.

Proposed changes

GatsbyPlugin:
 * Install gatsby-plugin-typescript in gatsby-config.js
---
- Original  - 7
+ Modified  + 1

@@ -6,13 +6,7 @@
  module.exports = {
    /* Your site config here */
    plugins: [
-     {
-       resolve: `gatsby-plugin-typescript`,
-       options: {
-         isTSX: true,
-         allExtensions: true,
-       },
-     },
+     "gatsby-plugin-typescript",
      {
        resolve: `gatsby-plugin-graphql-codegen`,
        options: {
---

Add a tsconfig.json file to control how TypeScript processes your code.

Proposed changes

File:
 * Write tsconfig.json
---
- Original  -  1
+ Modified  + 13

  {
+   "include": ["./src/**/*"],
    "compilerOptions": {
+     "target": "esnext",
+     "module": "commonjs",
+     "lib": ["dom", "es2017"],
+     // "allowJs": true,
+     // "checkJs": true,
+     "jsx": "react",
      "strict": true,
      "esModuleInterop": true,
-     "jsx": "react"
+     "experimentalDecorators": true,
+     "emitDecoratorMetadata": true,
+     "noEmit": true,
+     "skipLibCheck": true,
+     "noImplicitAny": false,
+     "resolveJsonModule": true
    }
  }

---
Step 3
Add a tsconfig.json file to control how TypeScript processes your code.

✅ Wrote file tsconfig.json

Step 4 / 4
TypeScript is now setup!

You can now add TypeScript code, components, and pages in your sites src directory.


---


The recipe finished successfully!

✅ Installed NPM package typescript@3.9.7
✅ Installed NPM package gatsby-plugin-typescript@2.4.16
✅ Installed NPM package @typescript-eslint/parser@3.7.0
✅ Installed NPM package @typescript-eslint/eslint-plugin@3.7.0
✅ Installed gatsby-plugin-typescript in gatsby-config.js
✅ Wrote file tsconfig.json
~~~

## Styled-Components

~~~

Setup Styled Components

Styled Components (​https://styled-components.com/​) is visual primitives for the component age. Use the best bits of ES6 and CSS to style your apps without stress 💅

Step 1 / 4
Install necessary NPM packages

Proposed changes

NPMPackage:
 * Install gatsby-plugin-styled-components@latest

NPMPackage:
 * Install styled-components@latest

NPMPackage:
 * Install babel-plugin-styled-components@latest

✅ Installed NPM package gatsby-plugin-styled-components@3.3.10
✅ Installed NPM package styled-components@5.1.1
✅ Installed NPM package babel-plugin-styled-components@1.10.7

Step 2 / 4
Install the Styled Components plugin in gatsby-config.js

Proposed changes

GatsbyPlugin:
 * Install gatsby-plugin-styled-components in gatsby-config.js
---
- Original  - 0
+ Modified  + 1

@@ -30,6 +30,7 @@
          whitelist: ["emoji"],
        },
      },
+     "gatsby-plugin-styled-components",
    ],
  }

---



Step 3 / 4
Sweet, now it's ready to go.

Let's also write out an example page you can use to play with Styled Components.

Proposed changes

File:
 * Write src/pages/styled-components-example.js
---
- Original  -  0
+ Modified  + 45

+ import React from "react"
+ import styled from "styled-components"
+
+ const Container = styled.div`
+   margin: 3rem auto;
+   max-width: 600px;
+   display: flex;
+   flex-direction: column;
+   align-items: center;
+   justify-content: center;
+ `
+
+ const Avatar = styled.img`
+   flex: 0 0 96px;
+   width: 96px;
+   height: 96px;
+   margin: 0;
+ `
+
+ const Username = styled.h2`
+   margin: 0 0 12px 0;
+   padding: 0;
+ `
+
+ const User = props => (
+   <>
+     <Avatar src={props.avatar} alt={props.username} />
+     <Username>{props.username}</Username>
+   </>
+ )
+
+ export default () => (
+   <Container>
+     <h1>About Styled Components</h1>
+     <p>Styled Components is cool</p>
+     <User
+       username="Jane Doe"
+       avatar="https://s3.amazonaws.com/uifaces/faces/twitter/adel
lecharles/128.jpg"
+     />
+     <User
+       username="Bob Smith"
+       avatar="https://s3.amazonaws.com/uifaces/faces/twitter/vlad
arbatov/128.jpg"
+     />
+   </Container>
+ )
---
Step 3
Sweet, now it's ready to go.

Let's also write out an example page you can use to play with Styled Components.

✅ Wrote file src/pages/styled-components-example.js

Step 4 / 4
Read more about Styled Components on the official docs site:

https://styled-components.com/ (​https://styled-components.com/​)

The recipe finished successfully!

✅ Installed NPM package gatsby-plugin-styled-components@3.3.10
✅ Installed NPM package styled-components@5.1.1
✅ Installed NPM package babel-plugin-styled-components@1.10.7
✅ Installed gatsby-plugin-styled-components in gatsby-config.js
✅ Wrote file src/pages/styled-components-example.js

~~~

## Add React Helmet

~~~
Add React Helmet

React Helmet is a reusable React component will manage all of your changes to the document head.

Helmet takes plain HTML tags and outputs plain HTML tags. It's dead simple, and React beginner friendly.

gatsby-plugin-helmet (​https://www.gatsbyjs.org/packages/gatsby-plugin-react-helmet/?=react%20helmet​) makes it easy to use React Helmet inside Gatsby projects as it automatically adds title and 
meta tags to the HTML during SSR.

Step 1 / 4
Install necessary NPM packages

Proposed changes

NPMPackage:
 * Install gatsby-plugin-react-helmet@latest

NPMPackage:
 * Install react-helmet@latest

Install necessary NPM packages

✅ Installed NPM package gatsby-plugin-react-helmet@3.3.10
✅ Installed NPM package react-helmet@6.1.0


Step 2 / 4
Install the React Helmet plugin in gatsby-config.js

Proposed changes

GatsbyPlugin:
 * Install gatsby-plugin-react-helmet in gatsby-config.js
---
- Original  - 0
+ Modified  + 1

@@ -31,6 +31,7 @@
        },
      },
      "gatsby-plugin-styled-components",
+     "gatsby-plugin-react-helmet",
    ],
  }

---
✅ Installed gatsby-plugin-react-helmet in gatsby-config.js

Step 3 / 4
Great, now it's ready to go!

It's also common to have a <SEO> component which helps ensure pages have the necessary title and meta tags.

We'll write out one now.

Proposed changes

File:
 * Write src/components/seo.js
---
- Original  -  0
+ Modified  + 72

+ import React from "react"
+ import PropTypes from "prop-types"
+ import { Helmet } from "react-helmet"
+ import { useLocation } from "@reach/router"
+ import { useStaticQuery, graphql } from "gatsby"
+ const SEO = ({ title, description, image, article }) => {
+   const { pathname } = useLocation()
+   const { site } = useStaticQuery(query)
+   const {
+     defaultTitle,
+     titleTemplate,
+     defaultDescription,
+     siteUrl,
+     defaultImage,
+     twitterUsername,
+   } = site.siteMetadata
+   const seo = {
+     title: title || defaultTitle,
+     description: description || defaultDescription,
+     image: `${siteUrl}${image || defaultImage}`,
+     url: `${siteUrl}${pathname}`,
+   }
+   return (
+     <Helmet title={seo.title} titleTemplate={titleTemplate}>
+       <meta name="description" content={seo.description} />
+       <meta name="image" content={seo.image} />
+       {seo.url && <meta property="og:url" content={seo.url} />}
+       {(article ? true : null) && <meta property="og:type" 
content="article" />}
+       {seo.title && <meta property="og:title" content={seo.title}
 />}
+       {seo.description && (
+         <meta property="og:description" content={seo.description}
 />
+       )}
+       {seo.image && <meta property="og:image" content={seo.image}
 />}
+       <meta name="twitter:card" content="summary_large_image" />
+       {twitterUsername && (
+         <meta name="twitter:creator" content={twitterUsername} />
+       )}
+       {seo.title && <meta name="twitter:title" 
content={seo.title} />}
+       {seo.description && (
+         <meta name="twitter:description" 
content={seo.description} />
+       )}
+       {seo.image && <meta name="twitter:image" 
content={seo.image} />}
+     </Helmet>
+   )
+ }
+ export default SEO
+ SEO.propTypes = {
+   title: PropTypes.string,
+   description: PropTypes.string,
+   image: PropTypes.string,
+   article: PropTypes.bool,
+ }
+ SEO.defaultProps = {
+   title: null,
+   description: null,
+   image: null,
+   article: false,
+ }
+ const query = graphql`
+   query SEO {
+     site {
+       siteMetadata {
+         defaultTitle: title
+         titleTemplate
+         defaultDescription: description
+         siteUrl: url
+         defaultImage: image
+         twitterUsername
+       }
+     }
+   }
+ `
---

Step 3
Great, now it's ready to go!

It's also common to have a <SEO> component which helps ensure pages have the necessary title and meta tags.

We'll write out one now.

✅ Wrote file src/components/seo.js

Step 4 / 4
Read more about Gatsby React Helmet here: https://www.gatsbyjs.org/packages/gatsby-plugin-react-helmet (​https://www.gatsbyjs.org/packages/gatsby-plugin-react-helmet​)

You can also read about the "SEO" component here: https://www.gatsbyjs.org/docs/add-seo-component/ (​https://www.gatsbyjs.org/docs/add-seo-component/​)

The recipe finished successfully!

✅ Installed NPM package gatsby-plugin-react-helmet@3.3.10
✅ Installed NPM package react-helmet@6.1.0
✅ Installed gatsby-plugin-react-helmet in gatsby-config.js
✅ Wrote file src/components/seo.js
~~~

### @types/react-helmet

~~~zsh
% npm install --save @types/react-helmet
~~~

seo.js -> set.tsx:

~~~zsh
% npm install --global js-to-ts-converter
% nodenv rehash
% js-to-ts-converter  src/components
~~~

