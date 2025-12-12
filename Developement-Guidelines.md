# UNDER CONSTRUCTION #

Zeta is a core UI framework of Xyna Factory, and maintaining high code quality is essential. This page provides guidelines for developing within the **Xyna Zeta** codebase. By adhering to general software engineering principles – **code reuse**, **modular design**, and **minimal redundancy** – and following established patterns in the Zeta project (an Angular/TypeScript library), developers can ensure consistency and reliability across the framework. The following sections outline these principles in theory and practice, specific patterns from Zeta’s implementation, coding style expectations (inferred from lint rules), and recommendations for a productive development environment in VS Code.

## General Principles

Effective Zeta development rests on fundamental software design principles that improve maintainability and clarity:

- **Code Reuse**: Write code in a way that avoids duplication by reusing existing solutions or abstracting common logic.
- **Modular Design**: Design components and services with a single, well-defined purpose, and organize the project into distinct modules or sections.
- **Minimal Redundancy**: Prevent redundant code and data definitions; use centralized sources of truth and factor out repeated patterns.

Embracing these concepts leads to cleaner, more reliable code. Below, we detail each principle and illustrate how they apply to Zeta’s architecture.

### Code Reuse

**Definition**: _Code reuse_ means leveraging existing code (libraries, services, components) instead of writing new code for already solved problems. This involves creating generic utilities or base classes for functionality that multiple parts of the application need, and using them everywhere appropriate.

**In Zeta**: The framework encourages reuse at every layer. For example, common UI behaviors are implemented once and reused across components. The **xc** module contains many ready-made Angular components (prefixed with Xc) that wrap base HTML or Material elements with extra features (e.g. XcButton adds a busy state and ARIA compliance (1). Developers should use or extend these components rather than creating new ones from scratch. Similarly, common services (like ApiService for server communication or AllyService for accessibility) are provided so you don't need to reinvent these mechanisms in each feature.

When adding new functionality, first check if an existing component or service can be utilized or extended. If similar logic exists in the codebase, **refactor it into a shared helper** instead of duplicating it. For instance, if two components require the same data transformation, that logic can be moved into a method in a shared service or utility function which both components call – ensuring that a fix or change updates all usages.

### Modular Design

**Definition:** _Modular design_ entails structuring the software into separate, independent modules, each handling a distinct concern. This yields components and services that are easier to understand, test, and replace without affecting unrelated parts of the system.

**In Zeta:** The project is structured into clearly defined folders/modules, each addressing a specific aspect of the framework (2). Key modules include:

- **a11y**: Accessibility features (centralized in A11yService for focus management, screen-reader support, etc.).
- **api**: Communication with the Xyna Factory backend (the "typed Xyna API" classes for data models and service calls).
- **auth**: Authentication and session management (login dialog, credential & smart card handling).
- **nav**: Navigation and routing with rights management (for controlling UI routes and access permissions).
- **i18n**: Internationalization (translation utilities and language switching support).
- **styles**: Styling (shared SCSS styles, theming constants, ensuring consistent look and feel).
- **xc**: Framework components (reusable UI components like forms, buttons, tables, etc., often built atop Angular Material).

Each module encapsulates related functionality, enforcing separation of concerns. For example, navigation logic resides in the nav module and does not directly depend on how authentication is implemented in auth – they interact through well-defined APIs. This modular layout makes the codebase easier to navigate and allows development of one area (say, adding a new UI component in xc) without unintended side-effects on others.

When developing new features, organize code into the appropriate existing module. If a new module is truly needed, ensure it has a clear purpose and boundaries. **Avoid large, monolithic classes or components** that handle multiple unrelated jobs – instead, split them into focused units or rely on services for cross-cutting concerns. This way, each piece of code has a single responsibility, aligning with Angular's component and service architecture.

### Minimal Redundancy

**Definition:** _Minimal redundancy_ (related to the DRY principle – "Don't Repeat Yourself") means avoiding duplicate definitions or repeated logic. Every piece of knowledge or functionality should have a single, authoritative representation in the code.

**In Zeta:** Redundancy is reduced by centralizing common logic and using configuration over hard-coding. For example, configuration constants (like theme colors, default settings) are defined in one place (such as a constants file or the **styles** and **assets** modules) and referenced throughout the framework, rather than duplicating literal values. The project's lint rules and code reviews are geared to catch copy-pasted code – instead, contributors are expected to factor out and **reuse functions** or components. If two UI components share a similar pattern, consider abstracting a parent class or reusable sub-component. Zeta's design often uses inheritance or composition to eliminate redundancy: many form components share internal logic via a common base class or by implementing standard Angular interfaces (e.g., many XcForm... components implement Angular's ControlValueAccessor interface to handle form binding uniformly).

**Example:** Zeta provides an **ApiService** (in the **api** module) that wraps all HTTP calls to the backend with a consistent interface. It would be redundant (and error-prone) for each component to implement its own HTTP calls. Instead, components should call **ApiService** methods to fetch or send data. This not only reuses code but also ensures uniform error handling, logging, and data transformation in one location.

By diligently applying these principles – seeking existing solutions in Zeta before coding anew, keeping functionality modular, and not duplicating code or knowledge – developers can maintain the framework’s integrity and avoid bloat.

## Applying Principles in Zeta’s Architecture

How do the above principles manifest in Zeta’s actual design? This section highlights patterns and best practices derived from Zeta’s implementation that contributors should follow.

### Reuse Existing Components and Services

Zeta comes with a rich set of components and services. **Always prefer using or extending them to meet new requirements rather than introducing duplicate functionality.** All UI components in Zeta are prefixed with **XC** (both class name and selector) to indicate they are part of the framework. For example, **XcButton** and **XcCheckbox** provide standardized button and checkbox elements. If you need a button with an icon, there’s already an **XcIconButton** available (3) – use it instead of crafting a new button from scratch. Similarly, for form inputs, Zeta offers components like **XcFormInput**, **XcFormAutocomplete**, etc., which integrate with Angular forms. Using these ensures consistent behavior (styling, validation, accessibility) across the application.

When the provided components don’t cover your exact use case, consider **extending them**. Many XC components are designed for extension or composition. For instance, if a new toggle component is needed, you might extend **XcCheckbox** or compose it with other base components instead of starting from zero. By reusing the base classes, you inherit existing features (like keyboard accessibility from **XcCheckbox**) automatically.

On the services side, core singletons like **ApiService**, **AuthService**, **NavService** (routing), **T18nService** (for translations), etc., should be the go-to choice. **Do not bypass these services** – for example, do not directly use low-level Angular **HttpClient** in a component to call the backend. Instead, add a method in **ApiService** (if one doesn’t exist) and have your component call that. This centralizes API communication logic and keeps components free of networking details. The **ApiService** also ensures all server requests are typed (leveraging the “typed Xyna API” classes) and handled consistently (with unified error handling, loading indicators, etc.), which you get for free by reusing it.

Additionally, Zeta’s **base** module includes foundational utilities (like keyboard event handling, base classes for components, etc.). Leverage these rather than duplicating their logic. For example, if implementing a component that needs global keypress detection, use the existing base functionality for key pressing (4) instead of writing a new listener from scratch.

### Keep Zeta Generic and Configurable

Zeta is used by multiple projects as a shared library, so it must remain **generic**. When contributing, ensure that any new feature or change is broadly applicable or configurable, rather than hard-coding behavior specific to one use-case. In practice, this means:

- **No project-specific logic:** Do not embed assumptions or constants that only make sense in your own project's context. For instance, if your project has a special workflow, don't bake those details into Zeta. Instead, design an extension point (like an output event, a callback, or a configurable setting) that allows project-specific code to hook in outside of Zeta. Keep the Zeta default behavior neutral and flexible. (As a rule of thumb: if some code only makes sense for one particular application, it probably doesn't belong in the core framework.)
- **Use configuration and dependency injection:** Provide options for behavior where appropriate. For example, if adding a feature to a component (say, a max length for XcFormInput), make it an **@Input property** so that different applications can configure it as needed, instead of fixing a value in code. Zeta relies on Angular's dependency injection for swapping implementations; e.g., if a different authentication method is needed, one could provide a different AuthService. Follow this pattern by coding to interfaces and using Angular providers for flexibility.
- **Keep it consistent with existing patterns:** Before introducing a new design pattern or library into Zeta, check if there's an established way to achieve the result. For instance, Zeta uses REST for backend communication – a contribution should not add a completely different RPC mechanism. Likewise, Zeta uses Angular Material components and SCSS for styling; contributions should adhere to the same tech stack (e.g., do not add a random jQuery UI component or a new CSS framework).

By keeping the code generic and extensible, you help Zeta remain a robust foundation for all Xyna frontends.

### Consistent Project Structure

Zeta's structure is intentionally organized to reflect its modular design (2). When adding files or classes, place them in the correct module/folder and follow naming conventions:

- **File and Class Naming:** Use Angular's style conventions. Class names use **PascalCase** and describe their purpose (e.g. MyNewComponent, SomeService). Append conventional suffixes (Component, Service, Directive, etc.) to make the role clear. File names are lowercase with dashes, mirroring the class name (e.g. my-new.component.ts for MyNewComponent). This helps developers quickly locate and identify code.
- **Angular Modules:** If you create a new Angular NgModule within Zeta, ensure it declares and exports the necessary parts (components, directives, pipes) and imports only what it needs. Most Zeta components are likely declared in a central module (perhaps ZetaModule in Zeta.module.ts). Keep related declarations grouped logically. For example, if you add a new component in the xc folder, it should be declared in the Zeta framework module so it's available for use. Maintain the separation of concerns – e.g., don't import the entire ZetaModule into a small feature module if you can import a subset.
- **Folder Organization:** When introducing new components or services, put them in the appropriate directory. A new UI control belongs in **xc** (framework components). A new utility function might go into **base** or a relevant existing service. Follow the examples of existing code to decide on placement. If adding images or other assets, use the **assets** folder. If adding new SCSS, use the **styles** folder or co-locate with the component (as Angular component styles) as needed. Keeping the project tidy in this way upholds the modular design and makes the repository easier to navigate for everyone.

## TypeScript and Angular Development Patterns

Zeta is built with **TypeScript** and **Angular**, so contributors should follow patterns idiomatic to those technologies. The goal is to make the code robust, type-safe, and aligned with Angular's best practices. Here are key development patterns and recommendations drawn from Zeta's implementation:

- **Strong Typing Everywhere:** Utilize TypeScript's type system to the fullest. Define interfaces or classes for data structures instead of using `any`. Zeta's "typed Xyna API" provides TypeScript classes for Xyna data objects (often referred to as Xyna Objects or XOs) (5). Use these classes when handling data from the backend. For example, if `ApiService` returns an `XoOrder` object, make sure your code expects and uses that type, rather than generic maps. This ensures compile-time checking and better documentation of what data is being passed around. Avoid disabling type checks or using `any` unless absolutely necessary – and if you must, consider if the data model can be extended to avoid it.
- **Use Angular's Reactive Patterns:** Angular encourages reactive programming with **Observables** (via RxJS). Zeta likely uses Observables for things like API calls (e.g., `ApiService.getData()` might return an `Observable<Data>` that emits results). When writing new asynchronous code, prefer Observables over callbacks or Promises, especially if the data will be consumed in Angular templates. In components, utilize the `async` pipe in templates or manage subscriptions carefully in code. For example, to handle a stream of updates from a service, you might set a component property as `someService.update$` (an observable) and use `{{ someService.update$ | async }}` in the template to automatically subscribe and unsubscribe. This is cleaner than manually subscribing in the component and having to handle unsubscription on destroy.
- **Manage Subscriptions:** If you do manually subscribe to an Observable in a component or service (for instance, in `ngOnInit`), always manage the subscription's lifecycle. Use Angular's `OnDestroy` to clean up: for example, keep a `Subscription` reference and call `.unsubscribe()` in `ngOnDestroy`, or use RxJS operators like `takeUntil` with a subject that you complete on destroy. This prevents memory leaks. Alternatively, when possible, favor the `async` pipe or RxJS operators that complete (like `firstValueFrom` for one-time results) to avoid the burden of manual unsubscription.
- **Follow Angular Component Communication Practices:** Exchange data between components using **@Input** and **@Output** for parent-child communication, and shared services or the Angular router for broader communication. Avoid reaching into another component's internals or manipulating the DOM directly. Zeta's components likely emit events (using EventEmitters) for important actions (e.g., a login component might emit a "loggedIn" event). Use these outputs to react to events rather than trying to, for example, query a component's state from the outside. This keeps components decoupled and reusable. If you create a new component, think about what inputs configure it and what outputs it should emit to let others know what happened.
- **ControlValueAccessor for Form Components:** Many of Zeta’s form field components implement Angular's ControlValueAccessor interface so they can integrate with `<form>` and `ngModel`. If you are developing a new form-like component (anything that represents a value the user can input or change), implement ControlValueAccessor. This involves writing methods like `writeValue`, `registerOnChange`, etc., so that Angular forms can treat your component like a native form element. You can look at existing components like `XcFormInput` or `XcCheckbox` for a reference on how this is done. By following this pattern, any forms or form builders in applications can include your new component seamlessly. Not implementing it would isolate your component from reactive or template-driven forms - something to avoid unless there’s a compelling reason.
- **Error Handling and Feedback:** Ensure that your code handles error cases gracefully and provides feedback when appropriate. For service calls, use the centralized error handling in `ApiService` if available (for example, it might throw specific exceptions or return error objects that the UI can consume). If you catch errors inside a component, display a user-friendly message or propagate the error in a consistent way. Do not swallow exceptions silently; it’s better to log via a common logger service or at least console (though see list rules about `console.log` below). Consistency in error handling ensures the user has a coherent experience (for example, maybe all errors are shown via a global message service or dialog - use that instead of inventing a new error UI in your component).
- **Performance Considerations:** Follow Angular best practices to keep the UI responsive. For example, use **OnPush change detection** in components that can benefit from it (most of Zeta’s presentational components likely use `ChangeDetectionStrategy.OnPush` to improve performance). If you add such a component, ensure that it only updates via inputs or observable streams. Avoid heavy computation in templates or on every change detection cycle; instead compute once and cache results if needed. When working with lists, use `trackBy` in `*ngFor` to help Angular efficiently update the DOM. These patterns ensure Zeta’s components remain performant even as the application grows.

By adhering to these TypeScript/Angular patterns, you not only make your contributions fit naturally into the existing codebase, but you also leverage the full power of the framework. Code that is type-safe, reactive, and in line with Angular conventions will be easier to maintain and extend.

## Code Style and Linting

Clean, consistent code style is a top priority in Zeta. In fact, “we love clean code” is explicitly stated as a project value (6). The project uses **ESLint** (with TypeScript and Angular-specific rules) to enforce a uniform style. All new code should pass the linter ( `npm run lint`) without warnings or errors. While you don’t need to memorize every rule, keep in mind the following common style expectations (many of which are automatically checked by list rules):

- **Indentation and Spacing:** Use consistent indentation for readability. The codebase uses spaces (not tabs) for indenting; follow the existing convention (typically 2 spaces per indent level for TypeScript/HTML, which is standard for Angular projects). Curly braces `{ }` should be placed according to the list rules (usually opening brace on the same line for class/function, etc.). Insert a space after keywords like `if`, `for` and around operators (`=`, `===`, `+`, etc.) as needed to improve readability.
- **Semicolons and Commas:** Terminate statements with semicolons. The linter will complain if you forget one. Likewise, use trailing commas in multi-line object literals, arrays, or imports when allowed by the rule (this often makes diffs cleaner). For example:

```
const options = {
    enableFeatureX: true,
    retryCount: 3,
};
```

If the linter is configured to enforce or disallow trailing commas, adapt accordingly – but in general, follow the style you see elsewhere in the code.

- **Quotes:** The project likely prefers single quotes for strings in TypeScript (this is common in TS lint configs). Use double quotes only when required (for example, in JSON or to avoid escaping many single quotes). In HTML templates, attribute values can use double quotes as usual. Consistency in string quoting makes the code look uniform.
- **Naming Conventions:** Use **camelCase** for variable and function names. Choose clear, descriptive names – e.g., `retryCount` instead of `n` or `x`. Avoid abbreviations unless they are well-known (e.g., `init` for initialize is fine). Constants (if any) can be UPPER_SNAKE_CASE, but in TypeScript, `const` variables are usually just camelCase as well. For classes, as mentioned, use PascalCase and include a descriptive suffix (Component, Service, etc.). For example, `UserListComponent` is preferable to just `UserList` as a class name, because the suffix clarifies it’s an Angular component.
- **Formatting:** Write clean and simple expressions. Break long lines if they exceed a reasonable length (the project might enforce a max line length, often 120 or 140 characters). Use parentheses to clarify complex expressions even if not strictly needed. For example, prefer `if ((a && b) || c) { … }` if it aids understanding. The linter likely has rules to enforce or suggest some of these, so pay attention to its output. Also, remove trailing whitespace and ensure files end with a newline (common gt/style requirement).
- **Braces and Blocks:** Always use braces for control structures (if, for, while, etc.), even if the block is a single line. This prevents mistakes when adding new lines later. For example:

```
// Good:
if (condition) {
    doSomething();
}

// Avoid:
if (condition) doSomething();
```

Using braces consistently makes the code diff-friendly and avoids lint warnings.

- **No Dead Code:** Remove any unused variables, import statements, or code that is commented out. The lint rules will flag unused variables/imports. If you are still working on something and not using a variable yet, that’s fine during development, but before committing, remove or use all declared variables. Similarly, do not leave large blocks of commented-out old code; use version control to keep history instead. Each source file should contain only the code that's actively used or meant to be there.
- **Avoid `any` and Type Assertions:** As mentioned earlier, refrain from using any type. If you must, consider a more specific type or at least limit its scope. The lint config likely has @typescript-eslint/no-explicit-any rule enabled or at least warns on it. Also avoid excessive type assertions (the as keyword or angle-bracket cast) - if the types are correct, you shouldn't need to frequently assert types. Frequent casting can be a sign the type definitions need improvement.
- **No Console Logging (in committed code):** While debugging, you may use console.log or console.error, but remove these statements before committing. The codebase likely treats console logs as unwanted in production code (and the linter might flag usages of console.log). If logging is needed, consider using a logging service that can be turned off or on depending on environment, but generally, library code (like Zeta) should not produce console output except for genuine errors or warnings. In summary: do not leave console.log/debugger statements in the final code.
- **Commenting and Documentation:** Write comments to explain non-obvious logic, but keep them relevant and up-to-date. Public APIs (exported classes, methods) should have JSDoc comments describing their purpose, parameters, and return values. This is not only helpful for others, but also surfaces in IDE intellisense. The style should be consistent - for example, if other parts of Zeta use JSDoc `/** ... */` comments, do the same. Inline comments can be used sparingly for complex code sections, but avoid obvious comments (don't write `/ loop through list` on a simple for loop, the code speaks for itself). The goal is clear code; comments should supplement that by explaining why something is done if it's not immediately evident, or any caveats a developer should know when using that code.

Running the linter locally (`npm run lint`) will catch many of these issues. It's a good practice to run it before pushing changes. The project maintainers expect PRs to conform to the lint rules - addressing style feedback in code review can slow down the process, so it's best to self-enforce these from the start. In summary, consistency is key: write your code to look like the existing code in Zeta. If in doubt, open a few similar files in the project to see how they format things and follow suit.

*(Note: Many style issues can be automatically fixed by the linter or an IDE plugin - see the VS Code section below for suggestions.)*

## Development Environment (VS Code)

We recommend using Visual Studio Code (VS Code) as the development environment for working on Xyna Zeta. VS Code, combined with the right extensions, can greatly streamline development by catching issues early and providing tools tailored for Angular/TypeScript. This section lists some recommended plugins and setup tips to make your workflow effective. (Plugin names are given as placeholders - you can search the VS Code marketplace for similar names.)

### Recommended VS Code Extensions:

- **[PluginName1]** - _TypeScript/ESLint linter integration_. This plugin will highlight linking errors and warnings in real-time as you write code. Since code style and correctness are so important in Zeta, having an ESLint extension helps ensure you follow the project’s rules. It can automatically fix certain issues on save (if configured), like indentation or quoting, according to Zeta’s `.eslintrc`. Using this, you’ll notice immediately if you, say, declared an unused variable or used a disallowed pattern, rather than discovering it later in CI.
- **[PluginName2]** – Angular language support. An official Angular language service extension provides IntelliSense, error checking, and inline help in Angular templates and TypeScript. This is invaluable for catching template binding errors or misused Angular directives. For example, if you have a typo in an `*ngIf` directive or bind to a property that doesn’t exist on your component, the extension will underline it. It also offers autocompletion for component selectors (`<xc-button>`, etc.) and for translation keys if using Angular’s i18n, making development smoother.
- **[PluginName3]** – SCSS/CSS support (optional). If you will be editing Zeta’s styling (SCSS files), consider an extension that provides SCSS linking or at least syntax highlighting and autocomplete for CSS properties. This can help maintain consistent styling. For instance, if the project uses a certain naming convention for CSS classes or BEM methodology, a style linter extension could enforce that (if a stylelint configuration is present in the project).
- **[PluginName4]** – EditorConfig. If the project provides an `.editorconfig` file (or even if not, one can be added), an EditorConfig plugin ensures that basic formatting settings (indentation, line endings, final newline) are uniformly applied. This prevents common formatting issues such as wrong indent size or line ending differences. It’s a lightweight way to keep your editor aligned with the project’s expected format.

(Replace the placeholder plugin names with the actual names of extensions such as “ESLint”, “Angular Language Service”, etc., as appropriate. The idea is to have linting and Angular support at minimum.)

**Workspace Settings:** It’s a good idea to configure your VS Code workspace to match project conventions. For example, enable `"editor.formatOnSave": true` along with the appropriate default formatter (Prettier or ESLint’s autofix) so that every time you save, minor issues are fixed. Also, enable `"files.trimTrailingWhitespace": true` and `"files.insertFinalNewline": true` to automatically handle some of the style points mentioned (trailing spaces, newline at EOF). If using Prettier as a formatter, ensure its settings align with the lint rules (or simply let ESLint handle formatting via rules). The repository might include a settings JSON for VS Code – check if there’s a `.vscode` directory with recommended settings and use those.

By using VS Code with these tools, you get immediate feedback and assistance:
- Code lint issues show up as you type, so you can correct them before running commits or tests.
- Angular template errors are caught before you even run the application.
- Auto-formatting keeps your code neat and avoids nitpicky style problems in code reviews.

Ultimately, a well-configured editor acts like a co-pilot, enforcing the guidelines you’ve read in this document and thereby freeing you to focus on the actual logic.

## Examples of Best Practices vs. Pitfalls

To solidify the guidelines above, here are some concrete examples drawn in context of Zeta’s patterns. These illustrate common scenarios where following the recommended practice makes a big difference in code quality. For each case, we show a **bad practice** (to avoid) and a **good practice** (to follow):

### Example 1: Avoid Duplicating Code (Use Shared Services)

**Scenario:** Two components need to fetch a list of items from the backend and perform the same processing on the data.

- **Bad Practice**: Each component independently implements the data fetch and processing. This leads to duplicate code, making maintenance harder (any change requires editing both places) and increasing the chance of inconsistency or bugs.

- **Good Practice:** Abstract the data fetching into a shared DataService (or use the existing ApiService in Zeta if one exists for this purpose). The service fetches the items and processes them in one place. Components then simply call the service.

*Good Example - using a shared service:*

```
// data.service.ts (shared service in Zeta framework)
@Injectable({ providedIn: 'root' })
export class DataService {
    constructor(private http: HttpClient) {}
    getItems(): Observable<Item[]> {
        return this.http.get<Item[]>('/api/items').pipe(
            map(result => processItems(result)) // process in one place
        );
    }
}

// Component A
export class ComponentA {
    constructor(private dataService: DataService) {}
    loadItems() {
        this.dataService.getItems().subscribe(items => {
            this.items = items;
        });
    }
}

// Component B
export class ComponentB {
    constructor(private dataService: DataService) {}
    loadItems() {
        this.dataService.getItems().subscribe(items => {
            this.items = items;
        });
    }
}
```

In the good example, **DataService** handles retrieving and processing the items. Components A and B simply call `getItems()` and use the result. This way, if changes are needed, they occur in one place (DataService). It’s also easier to test the logic in isolation. Zeta’s own `ApiService` works similarly – it provides common methods to get data so that components remain lean. Always consider if logic belongs in a shared service or utility rather than in a component.

### Example 2: Integrate with Zeta’s Patterns (Don’t Reinvent the Wheel)

**Scenario:** You want to create a new input component that lets users select an option from a list (essentially a dropdown). Zeta already has `XcFormAutocomplete` / `XcDropdown` components.

- **Bad Practice**: Writing a completely new dropdown component from scratch, ignoring existing ones. This new component might not include all the accessibility, styling, and form integration that the Zeta components have, and it duplicates functionality.

*Bad Example – new component ignoring existing ones:*

```
// Developer creates a custom dropdown component without using XcDropdown
@Component({
    selector: 'my-dropdown',
    template: `
        <select [ngModel]="selectedValue" (ngModelChange)="onChange($event)">
            <option *ngFor="let opt of options" [value]="opt"></option>
        </select>
    `
})
export class MyDropdownComponent {
    @Input() options: string[] = [];
    @Output() selectionChange = new EventEmitter<string>();
    selectedValue: string;

    onChange(value: string) {
        this.selectedValue = value;
        this.selectionChange.emit(value);
    }
}
```

On the surface, this might work as a simple dropdown, but it’s a **pitfall**: this custom component likely misses features that Zeta’s XcFormAutocomplete or XcDropdown provide (for example, keyboard navigation, consistent styling with the rest of the framework, support for complex objects not just strings, etc.). It also doesn’t implement ControlValueAccessor, so it won’t automatically work with Angular forms.

- **Good Practice:** Reuse or extend Zeta’s provided dropdown component. If XcDropdown exists and meets the need, simply use it in your template or wrap it if you need to add minor tweaks. If it doesn’t meet all requirements, consider contributing improvements to XcDropdown itself or creating a new component that leverages it internally.

*Good Example – reusing an existing framework component:*

```
<!-- Using XcFormAutocomplete (or XcDropdown) provided by Zeta -->
<xc-form-autocomplete [options]="options"
                      [(ngModel)]="selectedValue"
                      placeholder="Select an option">
</xc-form-autocomplete>
```

In this good example, the developer simply uses the ready-made xc-form-autocomplete component from Zeta. This ensures the dropdown is consistent with other inputs (in design and behavior). If a new custom behavior is needed (say multi-select or custom filtering), a better approach might be to extend XcFormAutocomplete in TypeScript or add an Input to it (via contribution to Zeta) to support that feature, rather than creating a divergent component.

**Lesson:** Leverage the framework’s components. If you find yourself creating something that seems generic (like a dropdown, table, modal, etc.), chances are Zeta has it or the Angular Material library underneath does. Use those as building blocks. Only implement new components when necessary, and even then, try to use Zeta’s base classes or Angular Material as the foundation.

### Example 3: Consistent Coding Style and Patterns

**Scenario:** Writing a new function inside a Zeta service that processes some data.

- **Bad Practice:** Not following the established code style or patterns, which can lead to confusing or error-prone code.

*Bad Example - style and pattern issues:*

```
// Inside some service
fetchData(id: number) {
    let result;
    this.http.get('/api/data/'+id).subscribe((response) => {
        result = response;
    }, (error) => { console.log(error); });
    return result;
}
```

This code has multiple issues: it doesn't conform to style guidelines (improper spacing, plus string concatenation for URL instead of using a parameter or template literal), it uses `let result` and tries to return a value out of an async subscription (which won't work – the function will return undefined before `result` is set), and it logs an error to console directly. Additionally, it doesn't return an Observable or Promise, making it inconsistent with how other service methods likely work.

- **Good Practice:** Follow the patterns used elsewhere in Zeta for similar tasks. Likely, a service method should return an Observable so that the caller can subscribe to it. Also, handle errors using the centralized approach (maybe by throwing an application-specific error or using an error service, rather than console logging). And of course, write it in a clean style.

*Good Example - aligned with Zeta’s conventions:*

```
// Inside the service (following proper patterns)
fetchData(id: number): Observable<Data> {
    const url = `/api/data/${id}`;
    return this.http.get<Data>(url).pipe(
        catchError(err => {
            // Use a logging service or transform the error
            return throwError(() => new Error('Failed to fetch data'));
        })
    );
}
```

In the good example, we:
- Use template literal for constructing the URL (clearer and avoids issues with string concatenation).
- Specify the expected return type `Observable<Data>` and use generic typing on `http.get<Data>` to get typed response.
- Use RxJS `catchError` operator to handle errors. Instead of logging to console, it converts the error into a user-friendly message or a thrown Error that higher layers can catch. In a real scenario, we might integrate with Zeta’s error handling service to perhaps show a notification.
- The function returns immediately an Observable, which the caller can subscribe to or `await` (if converted to a Promise). This is non-blocking and in line with Angular's reactive style.
- The coding style is consistent: proper spacing, braces on the same line, etc., making it look like it belongs in the codebase.

By adhering to established patterns like these, your code will integrate smoothly with Zeta. Fellow developers will find it familiar and intuitive, and it will minimize the chances of subtle bugs (like the asynchronous issue in the bad example where `result` was returned before the HTTP call completed).

## Conclusion

Following these guidelines will ensure that the Xyna Zeta project remains clean, modular, and robust as it grows. Every contributor plays a part in upholding these standards. By reusing code instead of duplicating it, designing with modularity in mind, eliminating redundancy, and sticking to the framework’s conventions, you help maintain a high-quality codebase that benefits all users of Zeta.

Remember that this document is a living guideline – as the project evolves, some practices may be refined. Always stay updated with any new recommendations in the wiki or CONTRIBUTING notes. Happy coding with Zeta, and thank you for helping make it better! (6)

---

1, 3: XcButton · Xyna-Factory/xyna-zeta Wiki · GitHub https://github.com/Xyna-Factory/xyna-zeta/wiki/XcButton  
2, 4: Home · Xyna-Factory/xyna-zeta Wiki · GitHub https://github.com/Xyna-Factory/xyna-zeta/wiki  
5: GitHub · Xyna-Factory/xyna-zeta: Sources of the Zeta framework, which includes ui-components, a typed Xyna API, a powerful i18n-library and much more. All Xyna frontends rely on this framework. https://github.com/Xyna-Factory/xyna-zeta  
6: Developer Collaboration · Xyna-Factory/xyna-zeta Wiki · GitHub https://github.com/Xyna-Factory/xyna-zeta/wiki/Developer-Collaboration