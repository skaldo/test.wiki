# # # # The file structure
[source,python]
`
.
├── app
│   ├── app.ts
│   ├── pages
│   │   ├── page1
│   │   │   ├── page1.html
│   │   │   ├── page1.scss
│   │   │   └── page1.ts
│   │   ├── page2
│   │   │   ├── page2.html
│   │   │   ├── page2.scss
│   │   │   └── page2.ts
│   │   ├── page3
│   │   │   ├── page3.html
│   │   │   ├── page3.scss
│   │   │   └── page3.ts
│   │   └── tabs
│   │       ├── tabs.html
│   │       └── tabs.ts
│   └── theme
│       ├── app.core.scss
│       ├── app.ios.scss
│       ├── app.md.scss
│       ├── app.variables.scss
│       └── app.wp.scss
├── config.xml
├── gulpfile.js
├── hooks
│   ├── README.md
│   └── after_prepare
│       └── 010_add_platform_class.js
├── ionic.config.js
├── ionic.config.json
├── package.json
├── tsconfig.json
├── typings
│   ├── browser
│   │   └── ambient
│   │       └── es6-shim
│   │           └── index.d.ts
│   ├── browser.d.ts
│   ├── main
│   │   └── ambient
│   │       └── es6-shim
│   │           └── index.d.ts
│   └── main.d.ts
├── typings.json
└── www
    ├── build
    │   ├── css
    │   │   ├── app.ios.css
    │   │   ├── app.md.css
    │   │   └── app.wp.css
    │   ├── fonts
    │   │   ├── ionicons.ttf
    │   │   ├── ionicons.woff
    │   │   ├── ionicons.woff2
    │   │   ├── noto-sans-bold.ttf
    │   │   ├── noto-sans-regular.ttf
    │   │   ├── roboto-bold.ttf
    │   │   ├── roboto-bold.woff
    │   │   ├── roboto-light.ttf
    │   │   ├── roboto-light.woff
    │   │   ├── roboto-medium.ttf
    │   │   ├── roboto-medium.woff
    │   │   ├── roboto-regular.ttf
    │   │   └── roboto-regular.woff
    │   ├── js
    │   │   ├── angular2-polyfills.js
    │   │   ├── app.bundle.js
    │   │   ├── app.bundle.js.map
    │   │   └── es6-shim.min.js
    │   └── pages
    │       ├── page1
    │       │   └── page1.html
    │       ├── page2
    │       │   └── page2.html
    │       ├── page3
    │       │   └── page3.html
    │       └── tabs
    │           └── tabs.html
    └── index.html
`