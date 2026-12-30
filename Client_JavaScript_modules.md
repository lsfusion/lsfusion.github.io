# Client JavaScript modules

A *client JavaScript module* is a file of a project that holds client code: JavaScript that draws [custom views](/Custom_views.md) — parts of the [form design](/Form_design.md) or of the [navigator design](/Navigator_design.md) — in the web client, or that an action calls there.

The components of [React views](/React_views.md), the [render functions](/Render_functions.md) and [edit functions](/Edit_functions.md) of the classic custom views, and the [functions called by `INTERNAL CLIENT` actions](/INTERNAL_CLIENT_functions.md) are all kept in such modules: lsFusion code names each of them by a string, and the web client resolves all these names the same way ([Named exports and auto-registration](#named-exports-and-auto-registration)).

Code in these modules works with a form and the navigator through the [form and navigator controllers](/Form_and_navigator_controllers.md).

When an application needs its own browser JavaScript — a custom view for an object or property, a function bound by an [`INTERNAL CLIENT`](/INTERNAL_operator.md) action, or any other client-side code — that code can be kept as ordinary source files in the project and compiled into the web client at build time. The platform bundles each entry file and registers what it exports, so the application does not write any code to explicitly load it or register its exports. This applies to the web client only.

### File locations[​](#where-the-files-go "Direct link to File locations")

Browser JavaScript is placed under *src/main/web* in the logic module, for example *src/main/web/OrderBoard.jsx* or *src/main/web/util.js*. The files may be *.js*, *.jsx*, *.ts*, or *.tsx*.

During the build, each file under *src/main/web* (outside the *lib* subfolder) is bundled (with [esbuild](https://esbuild.github.io/)) into a single *web/.compiled/\<name>.js* file on the classpath, where *\<name>* comes from the source path (a file in a subfolder becomes *\<subfolder>\_\<name>.js*). The bundle is loaded automatically when a page opens — no entry in the *onWebClientInit* action is needed for it.

A *src/main/web/lib* subfolder is treated as shared helper code: its files are not compiled into bundles of their own, but they can be imported from the entry files and are bundled in.

### Files without a build[​](#without-the-build "Direct link to Files without a build")

A project with no build set up — no esbuild, no `org.mvnpm` dependencies — can still include custom client JS as a plain file under *src/main/resources/web*, used as written: no bundling, no third-party-library resolution. (This is also the path `eval` uses.)

A React view in a *.js* file is therefore written with `React.createElement` against the platform-provided `window.React` instead of JSX (a *.jsx* file keeps the JSX syntax — see the section on *.jsx* files without a build below), and the component is exposed on the global `window` (the fallback described below) instead of as a named export. A `custom` name matching `[A-Z][A-Za-z0-9_$]*` is still inferred as React:

```
function HelloBoard(props) {
    var React = window.React;
    var rows = (props.data.o || {}).list || [];
    return React.createElement("div", { className: "hello-board" }, rows.length + " orders");
}
```

Because it is not bundled, a no-build file cannot `import` other local modules — it shares code only through globals on `window` (the platform provides `window.React` and `window.ReactDOM`). Importing local helpers and npm packages is what the build adds.

A file can load automatically or be registered explicitly.

[]()

**Automatic loading.** Place a standalone script in *src/main/resources/web/init*. When the page opens, the platform registers the following classpath resources without an explicit entry in `onWebClientInit`. Resources with lower numbers load first.

| Classpath directory | Files                              | Load order                                  |
| ------------------- | ---------------------------------- | ------------------------------------------- |
| `/onStarted/`       | All except `.sql`                  | `1`                                         |
| `/web/.compiled/`   | Bundles and their stylesheets      | `99` for `.css`, `100` for `.js`            |
| `/web/init/`        | Standalone scripts and stylesheets | `99` for `.css`, `100` for `.js` and `.jsx` |

```
DESIGN orders {
    BOX(o) { custom = 'HelloBoard'; }   // from resources/web/init/helloBoard.js — nothing else to wire
}
```

Scripts in *web/init* must be **load-order-independent**. They all have the same order, so each must register or define its functions at load time and use other libraries later, when rendering or handling an event.

The server reads these files — and the other files listed in `onWebClientInit[STRING]` — from its classpath (`target/classes`, `out/production/<module>`, another classes directory or a jar it was started with) each time a page is built, and keeps the bytes in memory until the file changes: every classpath directory is watched, and a created, changed or deleted file invalidates the cached copies of the files with its extension.

In development mode the server additionally watches *src/main/resources* and copies a changed file into the build directory, but only for a classpath directory whose path contains `target/classes` or `out/production`, and only when *src/main/resources* exists next to it (a relative classpath entry is resolved against the server's working directory).

So in development mode with a Maven or IntelliJ IDEA layout an edited resource is served on the next page load, without a restart, under a new `file/dev/...?version=<content hash>` URL. With any other layout the server keeps serving the copy staged into the classes directory: edit or replace that copy, and the server serves the changed copy on the next page load as well.

[]()

**Explicit registration.** For a file under *src/main/resources/web* outside the scanned directories, specify its name and an integer load order in the [`onWebClientInit[]` action](/System_SystemEvents.md). The entry can also be set conditionally: the file is then loaded only if the condition holds.

```
onWebClientInit() + {
    onWebClientInit('helloBoard.js') <- 1;
}
```

The build and no-build paths compare as follows:

|                       | Build (*src/main/web*)                  | No-build, auto (*resources/web/init*)       | No-build, explicit (*resources/web*)      |
| --------------------- | --------------------------------------- | ------------------------------------------- | ----------------------------------------- |
| Loading               | bundled to *web/.compiled*, auto-loaded | auto-loaded by folder scan                  | listed in `onWebClientInit`               |
| Source                | *.js*/*.jsx*/*.ts*/*.tsx*, JSX allowed  | *.js* or *.jsx* (transformed when served)   | *.js* or *.jsx* (transformed when served) |
| Registration          | named export                            | name on `window`                            | name on `window`                          |
| Load order            | one order (bundles are self-contained)  | one order (files must be order-independent) | explicit integer order                    |
| Third-party libraries | bundled via `org.mvnpm`                 | loaded separately, used from `window`       | loaded separately, used from `window`     |

### .jsx files without a build[​](#lightweight-jsx "Direct link to .jsx files without a build")

A no-build file can also be written in JSX: a *.jsx* file under *src/main/resources/web* is transformed on the server when it is served, so the JSX syntax works with no `node`, no esbuild, and no build step, and the browser receives a plain script.

Only the syntax changes — the file is still a no-build file: the JSX compiles to `React.createElement` calls against the platform-provided `window.React`, and the file runs as a classic top-level script, so a top-level `function` declaration is already a name on `window` — nothing else is needed. An `import` or `export` in a *.jsx* file is an error, reported in the browser console with the file skipped — importing modules is what the build (*src/main/web*) adds.

Eligible components are also memoized automatically (React Compiler) during the same server-side transformation, so a no-build component re-renders only when its inputs change — no annotations, no build step.

Because that transformation runs on the server, the web server must run on Java 11 through 23 — the JS engine performing it does not support newer JVMs yet. Outside that range a served *.jsx* reports the requirement to the browser console instead of rendering. A plain *.js* resource is unaffected, and so is the compilation of *src/main/web* described below, which places no requirement on the server JVM at all.

A *.jsx* file is loaded the same two ways as a plain *.js*: placed in *resources/web/init*, it loads automatically without explicit registration, and anywhere else under *resources/web* it is listed in `onWebClientInit`:

```
// resources/web/init/helloBoard.jsx — auto-loads, nothing else to wire
function HelloBoard(props) {
    const rows = (props.data.o || {}).list || [];
    return <div className="hello-board">{rows.length} orders</div>;
}
```

```
DESIGN orders {
    BOX(o) { custom = 'HelloBoard'; }
}
```

Load order: a *.jsx* file loads and runs at its position in the resource load order, exactly like a plain *.js* — the `onWebClientInit` order holds verbatim across *.js* and *.jsx* files in both directions, so at load time either kind may read a global defined by any earlier resource. The one reserved range is the platform's own — a *.jsx* registered at an order of -108 or below runs before the platform-provided memoization runtime and is unsupported.

The transformation takes time that grows with the file: a small component takes a fraction of a second, a file of a few hundred kilobytes can take a minute or more. A file is transformed once for each version of its content: the result is kept in the temporary folder of the web server and survives its restart, so only the first page load after the file changes, or after the platform is updated, waits for it.

A page waits for the transformations of its files for at most `jsxTransformTimeout` seconds in total (a [launch parameter](/Launch_parameters.md#jsxtransformtimeout) of the web server, 30 by default). A file not transformed by then is served as a script that only reports it to the browser console, so its component is not registered on that page, and the transformation goes on: a later load of the page gets the transformed file.

A file that cannot be transformed, because of a syntax error for example, is served the same way, and the console gives the reason. A view that names a component of a file served so [says so in its place](#named-exports-and-auto-registration).

### Named exports and auto-registration[​](#named-exports-and-auto-registration "Direct link to Named exports and auto-registration")

Each module exposes its components and functions as **named exports**. At load time every named export is registered into the `window.lsfusion.custom` registry under its export name, and the client resolves a custom name against this registry first. So a `DESIGN` `custom = 'OrderBoard'`, a `CUSTOM 'orderBoard'` object view, or an `INTERNAL CLIENT 'formatSum'` action finds the export with the matching name:

```
export function formatSum(sum) {
    return sum == null ? null : sum.toFixed(2);
}
```

A name placed directly on the global `window` object still works as a fallback, so existing scripts that define `window.OrderBoard = ...` keep working, but named exports are the preferred form.

A name can be in neither place: the file that defines it was not transformed, or the name is misspelled. If the `custom` of a container or a window, or the `CUSTOM` of an object group or a property, specifies such a name, the client shows the message `'OrderBoard' is not a registered component` in place of the view, in an element of the class `lsf-view-error`, and reports it to the browser console. For a property, each of its cells shows the message. What the view would place, such as the children of the container, is not shown; everything outside the view is drawn as usual.

React and ReactDOM are **provided by the platform**: a single vendored production build is loaded before any custom script, and `react`, `react-dom`, and `react-dom/client` imports in a module resolve to it. An application must not bundle its own copy of React or ReactDOM.

### Third-party libraries[​](#adding-a-third-party-library "Direct link to Third-party libraries")

A third-party browser library is added as an ordinary **offline Maven dependency**, using the [mvnpm](https://mvnpm.org/) coordinates (`org.mvnpm:*`, the Maven Central mirror of npm) — there is no npm or yarn step. The dependency is resolved from the local Maven repository like any other, and the library, together with the npm packages it depends on, is bundled into the modules that import it:

```
<dependency>
    <groupId>org.mvnpm</groupId>
    <artifactId>apexcharts</artifactId>
    <version>3.54.1</version>
</dependency>
```

A scoped npm package (`@scope/name`) uses the group `org.mvnpm.at.<scope>` and the bare name as the artifact id. The module then imports the library by its npm name:

```
import ApexCharts from "apexcharts";
```

### Third-party libraries without a build[​](#adding-a-third-party-library-without-the-build "Direct link to Third-party libraries without a build")

Without the build there is no `org.mvnpm` bundling, so a third-party library is loaded as a separate browser script and used from the global name it defines — a build that assigns itself to `window` (a UMD or plain-script build). The component reads it from there (`window.confetti`, `window.dayjs`, …) instead of importing it. There are two ways to supply that script.

Vendored, for an offline project. Place the library's browser build (the *.js* that assigns the global) as a static file under *src/main/resources/web/init* next to the component. Both auto-load, and the component works because it reads the global lazily, at render or on an event — so it does not matter which of the two scripts the scan injects first. Only the committed files are needed — no internet, no `org.mvnpm` dependency, no build:

```
function ConfettiBoard(props) {                        // resources/web/init/confettiBoard.js
    var React = window.React;
    function celebrate() { window.confetti({ particleCount: 200, spread: 120 }); }
    return React.createElement("button", { onClick: celebrate }, "Celebrate");
}
// resources/web/init/confetti.umd.js sets window.confetti — both files auto-load, no onWebClientInit
```

From a URL, when the runtime is allowed to reach the internet. A URL is not a file to place in *web/init*, so it is passed straight to `onWebClientInit`: a value that is not a local *web/* resource and is an absolute URL is loaded as a `<script src>` on the page (the resolution rule is described under [`INTERNAL`](/INTERNAL_operator.md)), before the component that uses it:

```
onWebClientInit() + {
    onWebClientInit('https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js') <- 1;
    onWebClientInit('confettiBoard.js') <- 2;
}
```

### React Compiler[​](#react-compiler "Direct link to React Compiler")

A module's JSX (any *.jsx* or *.tsx* source) is run through the **React Compiler**, general automatic memoization of React components that replaces hand-written `useMemo` / `useCallback` / `React.memo`. It runs whenever the module has JSX — the same as for *.jsx* files without a build — and a component that violates the rules of React is left untouched, so it needs no configuration. A module with only plain *.js*/*.ts* sources is bundled without it.

Like plain bundling, this pass needs no Node and no other external toolchain: the compiler (Babel with `babel-plugin-react-compiler`) is vendored with the build plugin and runs in-process on the JVM. It is a build-time step only — the machine running the application is unaffected.

The pass does require the build JVM to be Java 11 through 23 — the JS engine performing it does not support newer JVMs yet. Outside that range it is skipped with a build warning rather than failing the build: the bundles are still produced and complete, because esbuild performs the JSX transform itself, but components are not auto-memoized.

A *.js*/*.ts*-only module never runs the pass at all, and `-Dlsfusion.web.skip=true` skips the web compile entirely. An offline build (`mvn -o`) works as usual.

The pass is not a substitute for [`window.lsfusion.List`](/React_rendering.md#rendering-rows): the common large-grid performance case — re-rendering only the rows that actually changed — is handled by `List` independently.

### Styles[​](#styles "Direct link to Styles")

A module can `import` CSS. esbuild gathers all CSS reachable from the module — its own `import "./styles.css"` and the CSS of any third-party library it imports — into a sibling *web/.compiled/\<name>.css*, which is loaded automatically together with the bundle (no `onWebClientInit` entry, and no separate registration for a library's CSS). Fonts and images that the CSS references through `url()` are inlined into the compiled stylesheet as data URLs, so it is self-contained. Load large images [separately](#files) to keep the stylesheet from growing.

The class names of a **CSS module** (`import styles from "./Component.module.css"`, used as `className={styles.root}`) are scoped per module, so styles of different components on the same form do not collide. A plain `import "./Component.css"` (or a third-party library's CSS) is global.

For a full styling system beyond static class names, a **runtime CSS-in-JS** library (such as `styled-components` or `@emotion`) works as an ordinary `org.mvnpm` dependency: it is bundled with the module and injects its styles at runtime. Emotion's `css` *prop* (`<div css={...} />`) needs a JSX transform that the build does not run, so it is not available.

CSS preprocessors (Sass/SCSS, Less, Stylus) and utility frameworks that generate CSS from a build step (Tailwind, UnoCSS) are **not** part of this build — plain bundling runs the esbuild binary only, with no Node or plugin phase.

A standalone stylesheet, such as the CSS of a classic custom component, can use [stylesheet loading without a build](/CSS_view_styles.md#stylesheet-loading).

Styles can use the [page’s color-theme attribute](/CSS_view_styles.md#color-theme) to follow the interface theme.

### Images and other files[​](#files "Direct link to Images and other files")

Client code shows an image, or loads any other file, by its address. A file of *src/main/resources/web* has the address `file/<path>`, where `<path>` is the path of the file in *web*. Nothing is registered for it. For example, a component marks a paid order with an image of the project, *src/main/resources/web/icons/paid.png*, and shows an image and a file of the order from the database:

```
paid 'Paid' = DATA BOOLEAN (Order);
photo 'Photo' = DATA IMAGEFILE (Order);
scan 'Scan' = DATA PDFFILE (Order);

FORM orderPictures
    OBJECTS o = Order
    PROPERTIES(o) paid, photo, scan
;

DESIGN orderPictures {
    BOX(o) { custom = 'OrderPictures'; }
}
```

```
function OrderPictures({ data }) {
    const { Image } = window.lsfusion;
    return <div>
        {data.o.list.map(row => <p key={row.key}>
            {row.paid.value && <img src="file/icons/paid.png" alt="Paid"/>}
            <Image value={row.photo.value}/>
            {row.scan.value && <a href={row.scan.value} target="_blank">Scan</a>}
        </p>)}
    </div>;
}
```

The address `file/icons/paid.png` works the same way in a classic custom view, in a `fetch` call and in the markup of a value of the `HTML` class. The path in it is exact: `file/paid.png` is only *web/paid.png*, while `onWebClientInit('paid.png')` finds a resource by its name, whatever folder it lies in.

A browser keeps a file it has got by its address for a day. A changed file is asked for before the day is over when something is added to the address: `file/icons/paid.png?v=2`.

The web server gives these addresses to every user the web client shows its pages to. The action that returns the files, `Utils.getWebFile`, can also be called over HTTP without signing in, so any file of *web* can be read by whoever knows its path. A script is given as it is written, and so is a *.jsx* file, without its [transformation](#lightweight-jsx) into a plain script. A file that only some of the users may see is kept outside the folder. The pages shown before the login do not get the files by these addresses. The addresses `file/static/...`, `file/temp/...` and `file/dev/...` are the web server's own, so a file of the folder *static*, *temp* or *dev* of *web* has no address. A file whose path contains `%`, `;` or `..` has none either. When pages of several application servers are open in one browser, an address may give the file of another of them.

[]()

A relative address in a file — `url(icons/paid.png)` in a stylesheet without a build, `import('./chunk.js')` in a library — leads to a file of *web* when the stylesheet or the library is itself loaded by its address:

```
onWebClientInit() + {
    onWebClientInit('file/app.css') <- 1; // url(icons/paid.png) in web/app.css is the file web/icons/paid.png
}
```

A file that is not in *web* gets its address in other ways:

| File                                                                                                | Address                                                                                                                                                                                      |
| --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A resource named in the *.lsf* code                                                                 | [`$R{resourceName}`](/String_literal.md) in a string the custom view is given: a value of a property, a string of a `JSON` value                                                             |
| A value of a file class                                                                             | the value itself in a [React view](/React_projection.md#values), where [`Image`](/React_rendering.md#image) draws the value of an image class; `LINK(file)` in a string or in a `JSON` value |
| A file client code names at run time                                                                | the [result](/Form_and_navigator_controllers.md#result) of a call of an action that returns the file                                                                                         |
| An image (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`) or a font a module of the build imports | the imported value, a data URL                                                                                                                                                               |
