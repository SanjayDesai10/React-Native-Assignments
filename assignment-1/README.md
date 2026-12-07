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

Main file: `src/app/(tabs)/index.tsx` (moved from `src/app/index.tsx` in Assignment 3)

| Home | Small phone (320px), text typed in search |
|---|---|
| ![Home](docs/screenshots/stage-1-home.png) | ![Small phone (320px), text typed in search](docs/screenshots/stage-1-small-phone.png) |

### Assignment 2: Search and category grid

- Controlled search with `useState`, a clear button and a "Searching for: ..." preview (no filtering yet)
- Typed category data in `src/data/categories.ts`
- Reusable `CategoryCard` with typed props and an `onPress` callback
- Two-column grid built with `categories.map` and `flexWrap`
- Tapping a category shows an alert with its name (replaced by navigation in Assignment 3)

| Category grid from `categories.map` | Clear button and "Searching for" preview |
|---|---|
| ![Category grid from categories.map](docs/screenshots/stage-2-category-grid.png) | ![Clear button and Searching for preview](docs/screenshots/stage-2-search-preview.png) |

### Assignment 3: Category navigation

- Root `Stack` in `src/app/_layout.tsx`, with the Home and Explore tabs in `src/app/(tabs)`
- One dynamic screen, `src/app/category/[id].tsx`, for every category
- Home opens it with `router.push` and passes the category id
- The screen finds the category by id and sets the header title
- An unknown id such as `/category/999` shows "Category not found"

| Category screen opened from Home | Unknown id `/category/999` |
|---|---|
| ![Category screen opened from Home](docs/screenshots/stage-3-category-screen.png) | ![Unknown id /category/999](docs/screenshots/stage-3-category-not-found.png) |

### Assignment 4: Products

- Typed product data in `src/data/products.ts`: 15 products, 2 or 3 in each category
- `product.categoryId` links each product to a `category.id`
- Reusable `ProductCard` with typed props and an `onAdd` callback
- The category screen uses `filter` to show only its own products
- ADD shows an alert with the product name (there is no cart)

| Stationery shows only its products | Late-Night Snacks shows only its products |
|---|---|
| ![Stationery shows only its products](docs/screenshots/stage-4-product-list.png) | ![Late-Night Snacks shows only its products](docs/screenshots/stage-4-other-category.png) |

### Assignment 5: FlatList catalog

- Two-column `FlatList` with `renderItem`, `keyExtractor` and `numColumns`
- Category title and product count in `ListHeaderComponent`
- `ListEmptyComponent` for a valid category with no products
- A separate "Category not found" view for an unknown id

| Two-column `FlatList` with header and count | Valid category with no products | Unknown id, a different view |
|---|---|---|
| ![Two-column FlatList with header and count](docs/screenshots/stage-5-product-list.png) | ![Valid category with no products](docs/screenshots/stage-5-empty-category.png) | ![Unknown id, a different view](docs/screenshots/stage-5-category-not-found.png) |

The empty category was a temporary test category that is not in the final data.

## Navigation flow

```text
Root Stack
├── (tabs)
│   ├── Home (/)
│   └── Explore (/explore)
└── category/[id] (/category/snacks)

Home -> tap a category -> category screen -> Back -> Home
```

## Folder tree

```text
src/
  app/
    _layout.tsx
    (tabs)/
      _layout.tsx
      index.tsx
      explore.tsx
    category/
      [id].tsx
  components/
    CategoryCard.tsx
    ProductCard.tsx
  data/
    categories.ts
    products.ts
```

Other files in `src` come from the Expo starter template.

## TypeScript models

```ts
type Category = {
  id: string;
  name: string;
  image: string;
};

type Product = {
  id: string;
  categoryId: string; // matches Category.id
  name: string;
  price: number; // the UI adds the rupee sign
  quantity: string; // pack size
  image: string;
};
```

## Test scenarios

| Scenario | Expected result |
|---|---|
| Type "pen" in search | Clear button and "Searching for: pen" appear |
| Type only spaces | Clear button appears, preview does not |
| Tap clear | Input empties, clear button and preview disappear |
| Tap each category | Correct title, count and products open |
| Go back | Home returns with the search text kept |
| Switch tabs | Home and Explore both open |
| Tap ADD | Alert names that product |
| Open a category with no products (add a temporary test category) | "No products here yet" |
| Open `/category/999` | "Category not found" |
