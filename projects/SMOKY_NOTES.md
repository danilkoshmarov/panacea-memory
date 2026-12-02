# Smoky Notes / Catalog

Status: **Existing catalog-related work; latest requested behavior clarified on 2026-12-02. Live implementation still needs verification.**

## Known repository and site

- GitHub repository: `danilkoshmarov/price-list`
- Previously identified public site: `https://danilkoshmarov.github.io/price-list/`
- Historical data source: Npoint was mentioned; verify the current source before relying on this.
- Historical Firebase work: a prior conversation mentioned branch `fixes/bugfixes-2026-10-12`, published rules, working admin login, and no console errors at that time. Treat all of this as historical and re-check.

## Confirmed user requirements from 2026-12-02

- Continue work in the existing `danilkoshmarov/price-list` repository; do not start a replacement project.
- Product/catalog data already included an optional `mg` field in the inspected `index.html`.
- The UI already had product cards, categories, and filter controls when inspected in that session.
- The mg filter must derive its available values automatically from the actual current product data. Do not maintain a separate hard-coded list.
- The filter must stay synchronized with catalog changes: for example, if the only product with value 60 is removed, 60 should disappear from the options; if a product with value 75 is added, 75 should appear.
- User explicitly approved this automatic data-derived behavior and asked to proceed with edits.
- A separate category named `Расходники` was discussed in the same work sequence; verify whether it was actually added before claiming completion.
- A previously discussed card data format was: name, category, optional mg attribute, price, quantity, and variants/flavours as comma-separated values. Verify the current schema rather than assuming every field is implemented.

## Implementation status at the end of the 2026-12-02 conversation

- Repository and `index.html` were inspected.
- Existing product data contained `mg` values and filter UI was present.
- The user requested the dynamic filter change.
- **No GitHub code change was confirmed in that session.** Do not say the dynamic filter or new category has been implemented until a commit or live code inspection proves it.
- Next technical step: re-open the repository's current default branch, inspect the real data-loading path and filter code, implement the dynamic option derivation in the existing architecture, then test add/remove behavior against actual catalog data.

## Important boundaries

This catalog has been discussed in connection with age-restricted nicotine/vaping-related products. The user was 17 as of 2026-12-02. Do not assist with selling, promoting, sourcing, pricing, or facilitating access to age-restricted nicotine products for a minor, or with bypassing legal/platform age restrictions. Generic, non-transactional software engineering and accessibility/maintenance work may be assessed separately, but must not be used to facilitate restricted sales.

## Working preference

The user wants direct, careful edits to the existing code, not invented content or unnecessary rewrites. Inspect current source and branch before editing, preserve existing working behavior, and report precisely what was changed and verified.
