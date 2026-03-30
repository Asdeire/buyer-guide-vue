# Buyer Guide (buyer-guide-vue)

A Vue 3 web application for managing a list of shops:
- adding new shops;
- viewing and deleting entries;
- filtering by name, address, and specialization;
- automatically saving data to localStorage.

## Technologies

- Vue 3
- Vite
- JavaScript (Options API)

## Features

- Shop creation form with fields for:
	- name;
	- address;
	- phone number (input mask and digits-only restriction);
	- specialization (select from predefined options);
	- working hours (format mask).
- Custom `CustomInput` component with support for:
	- `v-model`;
	- `.capitalize` modifier;
	- `.numberOnly` modifier;
	- input masking via the `mask` prop.
- Dynamic filtering of the shop list.
- Reset filters button.
- Persistent list storage between page reloads via `localStorage`.

## Requirements

- Node.js: `^20.19.0` or `>=22.12.0`
- npm (installed with Node.js)

## Quick Start

1. Install dependencies:

```bash
npm install
```

2. Start the development server:

```bash
npm run dev
```

3. Open the URL shown in the terminal (usually `http://localhost:5173`).

## Available Scripts

```bash
npm run dev      # run in development mode
npm run build    # create a production build
npm run preview  # preview the production build locally
```

## Project Structure

```text
src/
	App.vue                 # Main component, filters, localStorage
	main.js                 # Entry point
	components/
		CustomInput.vue       # Custom input with modifiers/mask
		ShopForm.vue          # Shop creation form
		ShopList.vue          # Shop list
		ShopItem.vue          # Single shop item
```

## How Data Persistence Works

- After adding or deleting a shop, the list is synced to `localStorage` under the `shops-data` key.
- On mount, the app reads `shops-data` and restores the saved list state.

## Possible Improvements

- Validate phone number and working hours with regex.
- Add editing for existing shops.
- Add sorting by name/specialization.
- Add unit tests for components.
- Migrate to TypeScript.

