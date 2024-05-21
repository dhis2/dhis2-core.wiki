> [!Important]
> ### 🔮 Vision
> Changes or the general direction the feature is likely to take in the future (affecting 🧾: API 🖥️: app) ...
>
> 1. 💭 🧾 the _required_ status is not yet analysed correctly [💬](https://community.dhis2.org/t/api-docs-and-stoplight/57173)
> 2. 💭 Use _oneOf_ type for `WebMessage.response` (once all subtypes are accessible dependency wise)
> 3. 💭 🧾 on-the-fly HTML rendering (UI) 
> 4. 💭 add `@OpenApi.When` annotation to use on declared exceptions to add a description of the reasons  [#16980](https://github.com/dhis2/dhis2-core/pull/16980)
> 5. 💭 add annotation to override the type of enums as _string_ with _pattern_ (avoid long lists)
> 6. 💭 add shared (named) types for date/time patterns?
> 7. 💭 add `@Summary` annotation
> 8. (bug?) uid parameter of a get has same description as the endpoint? 
> 9. defaultValue (for primitives) ?