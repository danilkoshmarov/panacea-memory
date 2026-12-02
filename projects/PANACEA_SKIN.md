# Panacea Skin

Status: **Existing project; live implementation requires re-audit.**

## Known repository

`danilkoshmarov/panacea-skin`

## Product direction

A personal skincare tracking application, not a diagnostic medical product.

## Previously discussed features and UX requirements

- facial-zone map;
- calendar and quick diary;
- photo comparisons;
- tracking reactions to skincare products;
- sleep and stress context;
- PWA installation;
- dark theme and in-page palette/gradient customization;
- the user disliked a green-dominant theme;
- an image-analysis sensitivity threshold of 5% was previously discussed.

These are historical requirements; confirm current product priorities before changing the implementation.

## Historical technical architecture notes

A prior discussion described:
- diary, settings, and product/cosmetics data in LocalStorage;
- photos in IndexedDB;
- an AI model/cache in Cache Storage;
- offline-first behavior, with user data intended to remain on-device;
- transfer between phone and PC through an explicit backup/restore flow, not automatic synchronization.

Treat this as a historical design description, not proof that the current code still implements it. Verify actual storage and backup behavior before making claims.

## Safety and product language

Do not present image analysis as a medical diagnosis. Use cautious language and avoid overclaiming model accuracy.

## Next action

Inspect current UI, data model, image workflow, PWA configuration, storage/backup behavior, and tests. Record actual implemented features separately from planned features.
