# CampusStore

A mobile app for browsing campus essentials: stationery, snacks, study gear, bottles and room essentials. Built with Expo, Expo Router and TypeScript.

## Run the app

```bash
npm install
npx expo start
```

Open it in an Android emulator, iOS simulator or Expo Go.

## Milestones

Screenshots are from the Expo web preview at 390px wide, saved in `docs/screenshots/`. On the Home screen the starter template's web-only tab bar is hidden; on a phone the tabs sit at the bottom. Alerts (category tap in Assignment 2, ADD in Assignments 4 and 5) only appear on a phone or emulator, because React Native Web does not show `Alert.alert`.

### Assignment 1: Home shell

- Header with app name, tagline and campus location, laid out with `flexDirection: 'row'`
- Search `TextInput` with a placeholder (uncontrolled in this milestone)
- `ScrollView` with the "Shop by Category" title and intro text
- `SafeAreaView` for notches and status bars
- All styles in `StyleSheet.create`

Main file: `src/app/index.tsx`

| Home | Small phone (320px), text typed in search |
|---|---|
| ![Home](docs/screenshots/stage-1-home.png) | ![Small phone (320px), text typed in search](docs/screenshots/stage-1-small-phone.png) |

### Assignment 2: Search and category grid

- Controlled search with `useState`, a clear button and a "Searching for: ..." preview (no filtering yet)
- Typed category data in `src/data/categories.ts`
- Reusable `CategoryCard` with typed props and an `onPress` callback
- Two-column grid built with `categories.map` and `flexWrap`
- Tapping a category shows an alert with its name

| Category grid from `categories.map` | Clear button and "Searching for" preview |
|---|---|
| ![Category grid from categories.map](docs/screenshots/stage-2-category-grid.png) | ![Clear button and Searching for preview](docs/screenshots/stage-2-search-preview.png) |
