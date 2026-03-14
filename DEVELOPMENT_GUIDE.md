# Development Guide — Expo + React Native Apps

A general guide for building mobile apps the same way this repo does: Expo SDK, React Native, file-based routing, centralized state, and GitHub Actions for APK distribution.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Project Setup](#project-setup)
3. [Project Structure](#project-structure)
4. [Architecture Patterns](#architecture-patterns)
5. [Styling & Theming](#styling--theming)
6. [Navigation](#navigation)
7. [State Management](#state-management)
8. [Persistence](#persistence)
9. [TypeScript Conventions](#typescript-conventions)
10. [Testing & QA](#testing--qa)
11. [Building & Exporting an APK](#building--exporting-an-apk)
12. [CI/CD with GitHub Actions](#cicd-with-github-actions)
13. [Common Pitfalls](#common-pitfalls)

---

## Prerequisites

Install these before starting:

- **Node.js** ≥ 18 (LTS recommended)
- **npm** ≥ 9
- **Expo CLI** — installed on-demand via `npx`, no global install needed
- **EAS CLI** (for builds) — `npm install -g eas-cli`
- **Android Studio** (for Android Emulator) or a physical Android device
- **Xcode** (macOS only, for iOS Simulator)
- An **Expo account** at [expo.dev](https://expo.dev) (free tier works)

---

## Project Setup

### 1. Create a new Expo app

```bash
npx create-expo-app@latest MyApp --template blank-typescript
cd MyApp
```

### 2. Add Expo Router (file-based navigation)

```bash
npx expo install expo-router react-native-safe-area-context react-native-screens \
  expo-linking expo-constants expo-status-bar
```

Update `package.json` main entry:

```json
"main": "expo-router/entry"
```

Update `app.json`:

```json
{
  "expo": {
    "scheme": "myapp",
    "web": { "bundler": "metro", "output": "static" },
    "plugins": ["expo-router"]
  }
}
```

### 3. Add gesture + animation support

```bash
npx expo install react-native-gesture-handler react-native-reanimated
```

Wrap your root layout (`app/_layout.tsx`) with `GestureHandlerRootView` and `SafeAreaProvider` — **in that order, outermost first**:

```tsx
import { GestureHandlerRootView } from 'react-native-gesture-handler';
import { SafeAreaProvider } from 'react-native-safe-area-context';

export default function RootLayout() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <SafeAreaProvider>
        {/* your app */}
      </SafeAreaProvider>
    </GestureHandlerRootView>
  );
}
```

### 4. Install dependencies with legacy peer deps

Expo's ecosystem often has peer dep conflicts. Use:

```bash
npm install --legacy-peer-deps
```

### 5. Configure TypeScript path alias

In `tsconfig.json`:

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

Now you can import as `@/components/Foo` instead of `../../components/Foo`.

---

## Project Structure

Organise your project like this:

```
MyApp/
├── app/                    # Expo Router routes (file = route)
│   ├── _layout.tsx         # Root layout (providers, stack/tab navigator)
│   ├── index.tsx           # Home screen (maps to "/")
│   ├── (tabs)/             # Tab group
│   │   ├── _layout.tsx     # Tab bar config
│   │   ├── home.tsx
│   │   └── settings.tsx
│   └── some-modal.tsx      # Modal route
├── components/             # Reusable UI components
│   ├── SomeFeature/        # Group by feature domain
│   └── shared/             # App-wide shared components
├── constants/
│   └── theme.ts            # Colors, Typography, Spacing, Radius tokens
├── context/
│   └── AppContext.tsx      # Global state (useReducer + Context)
├── storage/
│   └── storage.ts          # AsyncStorage wrappers
├── types/
│   └── index.ts            # All shared TypeScript types
├── utils/                  # Pure functions (calculations, formatting, IDs)
├── app.json                # Expo config
├── tsconfig.json
└── package.json
```

---

## Architecture Patterns

### Component styling — `makeStyles`

Never hardcode colors. Always create styles through a factory function that receives the current color palette:

```tsx
import { StyleSheet } from 'react-native';
import { useColors } from '@/constants/theme';
import type { LightColors } from '@/constants/theme';

const makeStyles = (colors: typeof LightColors) =>
  StyleSheet.create({
    container: {
      flex: 1,
      backgroundColor: colors.background,
      padding: Spacing.md,
    },
    title: {
      ...Typography.h2,
      color: colors.text,
    },
  });

export default function MyScreen() {
  const colors = useColors();
  const styles = makeStyles(colors);
  return <View style={styles.container}>...</View>;
}
```

### Collapsible sections

Use this exact pattern for collapsible UI (header tap toggles content):

```tsx
const [collapsed, setCollapsed] = useState(false);

<TouchableOpacity onPress={() => setCollapsed(prev => !prev)} style={styles.header}>
  <Text style={styles.headerText}>Section Title</Text>
  <Ionicons
    name={collapsed ? 'chevron-forward' : 'chevron-down'}
    size={20}
    color={colors.textSecondary}
  />
</TouchableOpacity>
{!collapsed && <View style={styles.content}>...</View>}
```

### ID generation

Always use a shared UUID v4 generator. Create `utils/generateId.ts`:

```ts
import 'react-native-get-random-values'; // must be imported before uuid
import { v4 as uuidv4 } from 'uuid';

export function generateId(): string {
  return uuidv4();
}
```

### Date strings

Always use `"YYYY-MM-DD"` strings in local timezone — never `new Date().toISOString()` (that returns UTC and will give wrong dates near midnight).

```ts
// utils/dateUtils.ts
export function getToday(): string {
  const d = new Date();
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, '0');
  const day = String(d.getDate()).padStart(2, '0');
  return `${y}-${m}-${day}`;
}
```

---

## Styling & Theming

### Design tokens (`constants/theme.ts`)

Define all visual constants here and import from nowhere else:

```ts
export const Colors = {
  light: {
    primary: '#4CAF50',
    background: '#F7F8FA',
    card: '#FFFFFF',
    text: '#1A1A2E',
    textSecondary: '#6B7280',
    border: '#E5E7EB',
    danger: '#EF4444',
  },
  dark: {
    primary: '#4CAF50',
    background: '#1C1C1E',
    card: '#2C2C2E',
    text: '#F2F2F7',
    textSecondary: '#8E8E93',
    border: '#3A3A3C',
    danger: '#FF453A',
  },
};

export type LightColors = typeof Colors.light;

export const Typography = {
  h1: { fontSize: 28, fontWeight: '700' as const },
  h2: { fontSize: 22, fontWeight: '600' as const },
  h3: { fontSize: 18, fontWeight: '600' as const },
  body: { fontSize: 16, fontWeight: '400' as const },
  small: { fontSize: 13, fontWeight: '400' as const },
};

export const Spacing = { xs: 4, sm: 8, md: 16, lg: 24, xl: 32 };
export const Radius = { sm: 8, md: 12, lg: 16 };

import { useColorScheme } from 'react-native';
export function useColors() {
  const scheme = useColorScheme();
  return scheme === 'dark' ? Colors.dark : Colors.light;
}
```

---

## Navigation

### Tab layout (`app/(tabs)/_layout.tsx`)

```tsx
import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';
import { useColors } from '@/constants/theme';

export default function TabLayout() {
  const colors = useColors();
  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: colors.primary }}>
      <Tabs.Screen
        name="index"
        options={{
          title: 'Home',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="home-outline" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="settings"
        options={{
          title: 'Settings',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="settings-outline" size={size} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

### Navigating to a modal

In `app/_layout.tsx`, add the modal to the Stack:

```tsx
<Stack>
  <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
  <Stack.Screen name="my-modal" options={{ presentation: 'modal' }} />
</Stack>
```

Navigate to it from anywhere:

```tsx
import { router } from 'expo-router';
router.push('/my-modal');
```

---

## State Management

### Centralised store with `useReducer` + Context

**`context/AppContext.tsx`:**

```tsx
import React, { createContext, useContext, useReducer, useEffect } from 'react';
import { loadData, saveData } from '@/storage/storage';

// 1. Define your state shape
type AppState = {
  entries: Entry[];
};

// 2. Define discriminated-union actions
type Action =
  | { type: 'LOAD_DATA'; payload: AppState }
  | { type: 'ADD_ENTRY'; payload: Entry }
  | { type: 'DELETE_ENTRY'; payload: string }; // payload = id

// 3. Reducer
function reducer(state: AppState, action: Action): AppState {
  switch (action.type) {
    case 'LOAD_DATA':
      return action.payload;
    case 'ADD_ENTRY':
      return { ...state, entries: [...state.entries, action.payload] };
    case 'DELETE_ENTRY':
      return { ...state, entries: state.entries.filter(e => e.id !== action.payload) };
    default:
      return state;
  }
}

const initialState: AppState = { entries: [] };

// 4. Context
const AppContext = createContext<{
  state: AppState;
  dispatch: React.Dispatch<Action>;
} | null>(null);

// 5. Provider (loads on mount, auto-saves on change)
export function AppProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(reducer, initialState);

  useEffect(() => {
    loadData().then(data => {
      if (data) dispatch({ type: 'LOAD_DATA', payload: data });
    });
  }, []);

  useEffect(() => {
    saveData(state);
  }, [state]);

  return <AppContext.Provider value={{ state, dispatch }}>{children}</AppContext.Provider>;
}

// 6. Hook
export function useApp() {
  const ctx = useContext(AppContext);
  if (!ctx) throw new Error('useApp must be used within AppProvider');
  return ctx;
}
```

Usage in any component:

```tsx
const { state, dispatch } = useApp();
dispatch({ type: 'ADD_ENTRY', payload: newEntry });
```

---

## Persistence

### AsyncStorage wrappers (`storage/storage.ts`)

```ts
import AsyncStorage from '@react-native-async-storage/async-storage';
import type { AppState } from '@/context/AppContext';

const KEYS = {
  entries: 'entries',
  preferences: 'preferences',
};

export async function saveData(state: AppState) {
  await AsyncStorage.setItem(KEYS.entries, JSON.stringify(state.entries));
}

export async function loadData(): Promise<AppState | null> {
  const entries = await AsyncStorage.getItem(KEYS.entries);
  if (!entries) return null;
  return { entries: JSON.parse(entries) };
}
```

Install AsyncStorage:

```bash
npx expo install @react-native-async-storage/async-storage
```

---

## TypeScript Conventions

- All shared types live in `types/index.ts`
- Use discriminated unions for actions and state variants
- Use string union types for enums: `type Mode = 'auto' | 'manual'`
- Enable `"strict": true` in tsconfig — never suppress TS errors with `any`
- Use `@/*` path aliases everywhere — no relative `../../` imports

---

## Testing & QA

> **Note:** This project does not use an automated test runner (no Jest, no Detox config). The primary QA approach is manual testing on device/emulator.

### Running the development server

```bash
npm start
# or with tunnel (for Codespaces / remote dev):
npm run tunnel
```

Metro will show a QR code and interactive menu:

| Key | Action |
|-----|--------|
| `i` | Open iOS Simulator |
| `a` | Open Android Emulator |
| `r` | Reload app |
| `j` | Open JavaScript debugger |
| `c` | Clear Metro cache |

### Physical device testing

1. Install **Expo Go** from the App Store or Play Store
2. Scan the QR code shown by `npm start`
3. The app live-reloads on every file save

> For libraries that require a native build (e.g. `react-native-gesture-handler`), you need a **development build**, not Expo Go. See next section.

### Development builds (for native modules)

```bash
npx expo run:android   # builds & installs on connected device/emulator
npx expo run:ios       # macOS only
```

This compiles native code. Required when adding libraries with native modules that aren't bundled in Expo Go.

### Manual QA checklist

Before shipping any change, test:

- [ ] Light mode and dark mode (`useColorScheme`)
- [ ] Both iOS and Android (layout and gesture differences)
- [ ] Landscape orientation (if supported)
- [ ] Small screen (SE-sized) and large screen (Pro Max / tablet)
- [ ] Data persistence: close and reopen the app, verify state survived
- [ ] Keyboard covers input fields? Use `KeyboardAvoidingView`

### TypeScript checking (no test runner needed)

```bash
npx tsc --noEmit
```

Catches type errors across the whole codebase without emitting output files.

### Linting (optional but recommended)

```bash
npx expo lint
```

Requires `eslint-config-expo` (already present in Expo templates).

---

## Building & Exporting an APK

Expo uses **EAS Build** (Expo Application Services) to compile native Android/iOS binaries in the cloud.

### One-time setup

#### 1. Create an Expo account

Sign up at [expo.dev](https://expo.dev) (free).

#### 2. Install EAS CLI

```bash
npm install -g eas-cli
eas login
```

#### 3. Initialise EAS in your project

```bash
eas init
```

This sets `extra.eas.projectId` in `app.json` and creates `eas.json`.

#### 4. Configure `eas.json`

```json
{
  "cli": { "version": ">= 16.0.0" },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "android": {
        "buildType": "apk"
      },
      "distribution": "internal"
    },
    "production": {
      "android": {
        "buildType": "app-bundle"
      }
    }
  }
}
```

- **`preview`** profile → produces a `.apk` file you can install directly on any Android device (no Play Store needed)
- **`production`** profile → produces an `.aab` (Android App Bundle) for Google Play submission

### Build a downloadable APK (preview)

```bash
eas build --platform android --profile preview
```

- EAS builds in the cloud (~5–10 minutes)
- When done, you get a **download URL** for the `.apk`
- Install it on any Android device: enable "Install from unknown sources" in Android settings, then open the file

### Build for both platforms

```bash
eas build --platform all --profile preview
```

### Local APK build (no cloud)

Requires Android Studio + JDK installed locally:

```bash
npx expo run:android --variant release
```

The APK is written to:
```
android/app/build/outputs/apk/release/app-release.apk
```

> Local builds require you to manage signing keystores yourself. EAS handles this automatically.

---

## CI/CD with GitHub Actions

### Trigger an EAS build on git tag

Create `.github/workflows/release-android.yml`:

```yaml
name: Release Android APK

on:
  push:
    tags:
      - 'v*'   # triggers on tags like v1.0.0

jobs:
  build:
    name: Build APK
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install --legacy-peer-deps

      - name: Setup EAS
        uses: expo/expo-github-action@v8
        with:
          eas-version: latest
          token: ${{ secrets.EXPO_TOKEN }}

      - name: Build APK
        run: eas build --platform android --profile preview --non-interactive

      - name: Get APK URL
        id: apk
        run: |
          URL=$(eas build:list --platform android --limit 1 --json | \
            npx --yes jq -r '.[0].artifacts.buildUrl')
          echo "url=$URL" >> "$GITHUB_OUTPUT"

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          body: |
            ## Download
            [Download APK](${{ steps.apk.outputs.url }})
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Required GitHub secrets

| Secret | How to get it |
|--------|--------------|
| `EXPO_TOKEN` | Go to [expo.dev/settings/access-tokens](https://expo.dev/settings/access-tokens) → Create Token |
| `GITHUB_TOKEN` | Automatically provided by GitHub Actions — no setup needed |

### Trigger a release

```bash
git tag v1.0.0
git push origin v1.0.0
```

GitHub Actions picks up the tag, builds the APK via EAS, and attaches the download link to a GitHub Release.

---

## Common Pitfalls

### `nestedScrollEnabled` on drum pickers

Any `ScrollView` used as a drum/scroll-wheel that is **nested inside another `ScrollView`** must have `nestedScrollEnabled={true}`. Otherwise Android intercepts the touch and the inner scroll won't work.

```tsx
<ScrollView nestedScrollEnabled={true} ... />
```

### SafeAreaView — use the right package

Always import `SafeAreaView` from `react-native-safe-area-context`, **not** from `react-native`:

```tsx
// Correct
import { SafeAreaView } from 'react-native-safe-area-context';

// Wrong — doesn't handle Android status bar correctly
import { SafeAreaView } from 'react-native';
```

### ISO dates vs local dates

`new Date().toISOString()` returns a UTC string — near midnight this gives yesterday's or tomorrow's date depending on timezone. Always use a local-timezone date helper (see `getToday()` above).

### `--legacy-peer-deps` is required

Expo and React Native packages have many overlapping peer dependency declarations. Always install with:

```bash
npm install --legacy-peer-deps
```

### EAS build vs `expo run`

| Command | What it does | When to use |
|---------|-------------|-------------|
| `npm start` | Metro dev server only, no native build | Daily development with Expo Go |
| `npx expo run:android` | Local native build + install | Testing native modules locally |
| `eas build --profile preview` | Cloud APK build | Sharing with testers / distribution |
| `eas build --profile production` | Cloud AAB build | Google Play submission |

### Clearing Metro cache

If you see stale module errors after adding a new dependency:

```bash
npm start -- --clear
# or
npx expo start --clear
```

---

## Quick Reference

```bash
# Dev
npm start                              # Metro dev server
npm run tunnel                         # Dev server + ngrok tunnel
npx expo run:android                   # Local Android native build
npx expo run:ios                       # Local iOS native build (macOS only)

# Type check
npx tsc --noEmit

# EAS builds
eas build --platform android --profile preview     # Downloadable APK
eas build --platform android --profile production  # Play Store AAB
eas build --platform ios --profile production      # App Store IPA

# Release (triggers CI/CD)
git tag v1.x.x && git push origin v1.x.x
```
