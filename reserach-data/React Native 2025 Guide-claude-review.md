
# React Native Ecosystem 2025: Comprehensive Deep-Dive Guide

## Table of Contents
1. [Core React Native Architecture](#1-core-react-native-architecture)
2. [Libraries & Frameworks by Use-Case](#2-libraries--frameworks-by-use-case)
3. [Cross-Platform Compatibility](#3-cross-platform-compatibility)
4. [Best Practices & Pitfalls](#4-best-practices--pitfalls)
5. [Alternative Frameworks Comparison](#5-alternative-frameworks-comparison)
6. [Quick Reference Tables](#6-quick-reference-tables)

---

## 1. Core React Native Architecture

### 1.1 The New Architecture (Production-Ready in 2025)

React Native in 2025 features a completely modernized architecture built around JSI (JavaScript Interface), Fabric (rendering), TurboModules (native modules), and Codegen, with Hermes as the default JavaScript engine. As of April 2025, approximately 75% of Expo SDK 52+ projects use the New Architecture.

**Key Components:**

**JSI (JavaScript Interface)**
- Direct synchronous communication between JavaScript and native code
- Eliminates the JSON serialization overhead of the old bridge
- Enables true shared memory between JS and native realms
- Foundation for both Fabric and TurboModules

**Fabric (New Rendering System)**
- Concurrent rendering support (aligned with React 18+)
- Faster layout calculations and UI updates
- Synchronous layout measurements
- Better integration with native UI thread
- Reduced jank and improved animation performance

**TurboModules (Native Module System)**
- Direct JavaScript to native code communication without serialization and lazy loading of native modules to improve startup time
- Type-safe interfaces via Codegen
- On-demand loading (modules loaded only when needed)
- Significantly faster native method calls
- Better memory efficiency

**Hermes JavaScript Engine**
- Optimized for React Native with improved start-up time, decreased memory usage, and smaller app size compared to JavaScriptCore
- Ahead-of-time (AOT) compilation for faster startup
- Smaller bytecode format reduces app bundle size
- Better garbage collection tuned for mobile
- Default engine on both iOS and Android since React Native 0.70

**Codegen**
- Generates type-safe native interface code from TypeScript/Flow specs
- Reduces boilerplate in TurboModules and Fabric components
- Compile-time type checking for native boundaries
- Automatic code generation from spec files

### 1.2 React Native Version Timeline (2024-2025)

- **React Native 0.76** (October 2024): New Architecture recommended
- **React Native 0.77** (January 2025): Further stabilization
- **React Native 0.78** (February 2025): Performance improvements
- **React Native 0.79** (April 2025): Current stable
- **React Native 0.80** (June 2025): Canary/preview release

### 1.3 Expo's Role in the Ecosystem

Expo is an open-source platform for making universal native apps for Android, iOS, and the web with JavaScript and React.

**Modern Expo (2025) Features:**

**Development Experience:**
- Pre-configured development environment (Expo Go for quick prototyping)
- Custom development builds (no longer limited to Expo Go)
- Full access to native modules and custom native code
- Hot reloading and fast refresh optimized
- Web support out of the box

**SDK Structure:**
- React Native 0.77 available with Expo SDK 52
- Expo SDK 53 supports React Native 0.79 as default
- Comprehensive library of pre-built native modules (camera, location, sensors, etc.)
- Regular updates aligned with React Native releases
- Backward compatibility layers for older libraries

**Expo Application Services (EAS):**
- **EAS Build**: Cloud-based build service for iOS/Android
- **EAS Submit**: Automated app store submission
- **EAS Update**: Over-the-air (OTA) updates
- **EAS Metadata**: Manage app store metadata
- Integrated CI/CD workflows
- No Mac required for iOS builds

**When to Use Expo:**
- Rapid prototyping and MVPs
- Teams without native development expertise
- Projects needing web support
- Apps that can work with Expo's module ecosystem
- When you want managed CI/CD and updates

**When to Use Bare React Native:**
- Heavy custom native module requirements
- Existing native code integration
- Very specific native functionality not in Expo SDK
- Maximum control over native build process
- Enterprise apps with strict native requirements

---

## 2. Libraries & Frameworks by Use-Case

### 2.1 State Management

#### **TanStack Query (React Query)** ⭐ RECOMMENDED FOR SERVER STATE
- **Status**: Actively maintained, v5 current
- **React Native Support**: React Query is designed to work out of the box with React Native
- **Pros**:
  - Purpose-built for server/async state (fetching, caching, synchronization)
  - Automatic background refetching and stale-while-revalidate
  - Devtools support (via Flipper or standalone app)
  - Excellent TypeScript support
  - Optimistic updates and mutations
  - Request deduplication and infinite queries
- **Cons**:
  - Learning curve for query keys and cache management
  - Overkill for simple REST APIs
- **Use When**: You have significant server state (APIs, databases), need caching, want automatic refetching

#### **Zustand** ⭐ RECOMMENDED FOR CLIENT STATE
- **Status**: Actively maintained, very popular in 2025
- **React Native Support**: Works seamlessly, no DOM dependencies
- **Pros**:
  - Redux-like store and action concepts but with more simplicity
  - Minimal boilerplate (create store in ~10 lines)
  - No Context providers needed
  - Handles client state like user preferences, UI state, form data, and application-specific logic
  - Works outside React (can use in native modules)
  - Middleware support (persist, devtools, immer)
  - TypeScript-first with excellent inference
- **Cons**:
  - No built-in devtools (needs middleware)
  - Less ecosystem than Redux
- **Use When**: You need simple, flexible global state for UI and client-side data

#### **Redux Toolkit (RTK)**
- **Status**: Actively maintained, still widely used
- **React Native Support**: Full support, no DOM dependencies
- **Pros**:
  - Industry standard with massive ecosystem
  - RTK Query built-in (alternative to TanStack Query)
  - Excellent devtools (Redux DevTools, Flipper integration)
  - Predictable state updates with reducers
  - Middleware ecosystem (saga, observable, persist)
  - Time-travel debugging
- **Cons**:
  - More boilerplate than Zustand
  - Steeper learning curve
  - Can be overkill for simple apps
- **Use When**: Large teams, complex state logic, need strict patterns, or already invested in Redux

#### **Jotai**
- **Status**: Actively maintained, growing adoption
- **React Native Support**: Full support
- **Pros**:
  - Atomic state model (primitive atoms)
  - Minimal API surface
  - Works with React Suspense
  - No Provider boilerplate
  - Excellent TypeScript support
- **Cons**:
  - Different mental model (atoms)
  - Smaller ecosystem
  - Less battle-tested in RN
- **Use When**: You prefer atomic state, want Suspense integration, or coming from Recoil

#### **Recoil**
- **Status**: Maintenance mode (Meta), Jotai recommended instead
- **React Native Support**: Works but has quirks
- **Recommendation**: Consider Jotai or Zustand instead for new projects

#### **MobX**
- **Status**: Actively maintained
- **React Native Support**: Full support
- **Pros**:
  - Observable/reactive model
  - Less boilerplate than Redux
  - Automatic re-renders
  - Class-based or hooks-based API
- **Cons**:
  - Different paradigm (less functional)
  - Smaller community than Redux/Zustand
  - Can be "too magic" for debugging
- **Use When**: You prefer OOP/reactive patterns, migrating from Angular/Vue

**State Management Recommendation Matrix:**

| Use Case | Primary Choice | Alternative |
|----------|---------------|-------------|
| Server/API State | TanStack Query | RTK Query |
| Simple Client State | Zustand | Jotai |
| Complex Client State | Redux Toolkit | Zustand + Immer |
| Form State | React Hook Form | Formik |
| URL State (Web) | Expo Router params | TanStack Router |

### 2.2 Navigation

#### **Expo Router** ⭐ RECOMMENDED FOR NEW PROJECTS
- **Status**: Actively maintained, rapidly growing
- **React Native Support**: Built specifically for RN + Web
- **Pros**:
  - File-based routing (like Next.js)
  - Deep linking built-in
  - Type-safe navigation
  - Shared routes across web/mobile
  - Automatic code-splitting on web
  - Layouts and nested navigation
  - Works with React Navigation under the hood
- **Cons**:
  - Requires Expo
  - Newer than React Navigation (less battle-tested)
  - Different patterns from traditional RN navigation
- **Use When**: Building with Expo, want web support, prefer file-based routing

#### **React Navigation** ⭐ STANDARD CHOICE
- **Status**: v7 current (Jan 2025), actively maintained
- **React Native Support**: The de facto standard
- **Pros**:
  - Most mature navigation library
  - Excellent documentation and examples
  - Stack, tabs, drawer navigators out of the box
  - Deep linking support
  - Works with bare React Native
  - Large ecosystem of plugins
  - Great TypeScript support
- **Cons**:
  - Imperative API can be verbose
  - Manual deep link setup
  - No automatic web routing
- **Use When**: Not using Expo Router, need maximum flexibility, bare React Native

#### **React Native Navigation (Wix)**
- **Status**: Maintained but less popular
- **React Native Support**: Native navigation (100% native)
- **Pros**:
  - True native navigation performance
  - Native animations
  - No JS bridge for navigation
- **Cons**:
  - Requires native code changes
  - More complex setup
  - Smaller community
  - Harder to debug
- **Use When**: Performance is critical, okay with native complexity

**Navigation Recommendation:**
- **With Expo**: Expo Router (modern, file-based)
- **Bare RN or need full control**: React Navigation 7
- **Performance-critical apps**: React Native Navigation

### 2.3 UI Toolkits & Styling Solutions

#### **Tamagui** ⭐ TRENDING IN 2025
- **Status**: Performance-focused, customizable React Native component library and styling solution with compiler optimization
- **React Native Support**: Built for RN, with web support
- **Pros**:
  - Compiler-optimized (extracts styles at build time)
  - Universal components (web + mobile)
  - Excellent performance (minimal runtime overhead)
  - Built-in animations
  - Theme system with variants
  - Modern design tokens
- **Cons**:
  - Newer library (less mature than Paper/NativeBase)
  - Requires build setup for optimization
  - Smaller component library
- **Use When**: Building universal apps, performance critical, want modern styling

#### **React Native Paper**
- **Status**: v5 current, Material Design 3
- **React Native Support**: Built for React Native
- **Pros**:
  - Material Design components
  - Comprehensive component library
  - Theming system
  - Accessibility built-in
  - Works well with React Navigation
  - Large community
- **Cons**:
  - Material Design may not fit all designs
  - Heavier than minimal solutions
- **Use When**: Building Material Design apps, need comprehensive component library

#### **NativeBase**
- **Status**: v3 current, actively maintained
- **React Native Support**: Built for React Native + web
- **Pros**:
  - Large component library
  - Accessibility-first
  - Theme customization
  - Works on web, iOS, Android
- **Cons**:
  - Bundle size can be large
  - Some components feel dated
- **Use When**: Need lots of pre-built components, rapid prototyping

#### **Tailwind for React Native (NativeWind)**
- **Status**: v4 in development, v2 stable
- **React Native Support**: Specifically for React Native
- **Pros**:
  - Tailwind CSS syntax in React Native
  - Utility-first styling
  - Works with Expo
  - Good TypeScript support
  - Similar workflow to web development
- **Cons**:
  - Not true Tailwind (limitations on mobile)
  - Some utility classes don't translate
  - Requires setup
- **Use When**: Familiar with Tailwind, want rapid styling, shared web/mobile code

#### **Dripsy**
- **Status**: Maintained, smaller community
- **React Native Support**: Built for RN with web support
- **Pros**:
  - Theme UI-inspired API
  - Responsive styles
  - Works well with Expo
- **Cons**:
  - Smaller community
  - Less comprehensive than competitors

#### **Shadcn-style Implementations**
- **Status**: Emerging in RN ecosystem (2025)
- Examples: `shadcn-ui-react-native`, community ports
- **Pros**:
  - Copy-paste components (own them)
  - Customizable from the start
  - Radix-like primitives for RN
- **Cons**:
  - Fragmented ecosystem
  - Less mature than web version
  - Manual updates needed

**UI Library Recommendation:**

| Priority | Recommendation |
|----------|---------------|
| Performance + Universal | Tamagui |
| Material Design | React Native Paper |
| Comprehensive Library | NativeBase |
| Tailwind Workflow | NativeWind |
| Copy-Paste Components | Shadcn-style ports |
| Minimal/Custom | StyleSheet + Reanimated |

### 2.4 Animations & Gestures

#### **React Native Reanimated** ⭐ STANDARD FOR ANIMATIONS
- **Status**: v3 current, actively maintained
- **React Native Support**: Built specifically for RN
- **Pros**:
  - Runs on UI thread (60fps animations)
  - Works with New Architecture
  - Declarative API with hooks
  - Layout animations built-in
  - Shared element transitions
  - Excellent performance
  - Great documentation
- **Cons**:
  - Steeper learning curve
  - Some APIs are imperative
- **Use When**: Any complex animations, performance-critical UI

#### **React Native Gesture Handler** ⭐ REQUIRED FOR GESTURES
- **Status**: v2 current, actively maintained
- **React Native Support**: Essential RN library
- **Pros**:
  - Native gesture recognition
  - Works seamlessly with Reanimated
  - Better than built-in PanResponder
  - Supports all gesture types
  - Cancellation and composition
- **Cons**:
  - Must replace some RN built-in components
- **Use When**: Any gestures beyond basic taps

#### **Moti**
- **Status**: Actively maintained
- **React Native Support**: Built on Reanimated
- **Pros**:
  - Declarative animation API
  - Easier than Reanimated for simple cases
  - Great for transitions and loops
  - Good TypeScript support
- **Cons**:
  - Depends on Reanimated
  - Less control than Reanimated directly
- **Use When**: Simple declarative animations, learning curve concerns

#### **Lottie (Lottie-React-Native)**
- **Status**: Actively maintained
- **React Native Support**: Excellent
- **Pros**:
  - Vector animations from After Effects
  - Complex animations without code
  - Small file sizes
  - Cross-platform consistency
- **Cons**:
  - Designer needs After Effects + Bodymovin
  - Limited runtime control
  - Can be performance-intensive
- **Use When**: Designer-created animations, onboarding, illustrations

**Animation Stack Recommendation:**
- **Core**: Reanimated v3 + Gesture Handler v2
- **Simple Animations**: Moti (on top of Reanimated)
- **Designer Animations**: Lottie
- **Avoid**: Animated API (legacy, use Reanimated instead)

### 2.5 Networking & Server State

#### **TanStack Query** ⭐ RECOMMENDED
- See [State Management section](#zustand-recommended-for-client-state) for details
- Primary choice for server state management
- Handles caching, refetching, mutations

#### **Axios**
- **Status**: Actively maintained, v1.x
- **React Native Support**: Works perfectly
- **Pros**:
  - Feature-rich HTTP client
  - Interceptors for auth tokens
  - Request/response transformations
  - Automatic JSON parsing
  - Better error handling than fetch
  - Timeout support
- **Cons**:
  - Extra dependency
  - Slightly larger bundle
- **Use When**: Need interceptors, transformations, or cancellation

#### **Fetch API (Native)**
- **Status**: Built into React Native
- **React Native Support**: Native support
- **Pros**:
  - No dependencies
  - Modern Promise-based API
  - Streaming support
- **Cons**:
  - Less features than Axios
  - No interceptors
  - Manual timeout handling
- **Use When**: Simple requests, minimal dependencies

#### **SWR**
- **Status**: Actively maintained by Vercel
- **React Native Support**: Works in RN
- **Pros**:
  - Similar to TanStack Query
  - Lightweight
  - Good for simple cases
- **Cons**:
  - Less features than TanStack Query
  - Smaller RN community
- **Use When**: Simple data fetching, already using in web app

#### **RTK Query**
- **Status**: Part of Redux Toolkit
- **React Native Support**: Full support
- **Pros**:
  - Integrated with Redux
  - Type-safe API definitions
  - Code generation from OpenAPI
  - Cache management
- **Cons**:
  - Requires Redux Toolkit
  - More boilerplate than TanStack Query
- **Use When**: Already using Redux Toolkit

**Networking Recommendation:**
- **Server State**: TanStack Query
- **HTTP Client**: Axios (for features) or fetch (for simplicity)
- **If using Redux**: RTK Query
- **WebSockets**: Socket.io-client (works in RN)
- **GraphQL**: Apollo Client or urql (both work in RN)

### 2.6 Storage & Persistence

#### **MMKV (react-native-mmkv)** ⭐ RECOMMENDED
- **Status**: Actively maintained, based on WeChat's MMKV
- **React Native Support**: Built for RN with New Architecture support
- **Pros**:
  - Fastest storage solution for RN
  - Synchronous API
  - Encryption built-in
  - JSI-based (no bridge)
  - Simple key-value API
  - Typescript support
- **Cons**:
  - Native dependency
  - Key-value only (no queries)
- **Use When**: Need fast, simple storage; replacing AsyncStorage

#### **AsyncStorage** (legacy, still used)
- **Status**: Community-maintained, stable
- **React Native Support**: Long-time standard
- **Pros**:
  - Simple key-value API
  - No native dependencies in Expo
  - Well-documented
- **Cons**:
  - Slower than MMKV
  - Async-only (can cause issues)
  - No encryption
- **Use When**: Simple storage needs, avoiding native deps

#### **Expo SecureStore**
- **Status**: Part of Expo SDK
- **React Native Support**: Expo projects
- **Pros**:
  - Encrypted storage (Keychain/Keystore)
  - Simple API
  - Perfect for tokens/secrets
  - No extra setup in Expo
- **Cons**:
  - Requires Expo
  - Limited storage size (iOS Keychain limits)
  - Async-only
- **Use When**: Storing sensitive data (tokens, passwords) in Expo apps

#### **React Native Keychain**
- **Status**: Actively maintained
- **React Native Support**: Bare RN and Expo
- **Pros**:
  - Access native Keychain/Keystore
  - Biometric authentication support
  - Encrypted storage
- **Cons**:
  - Native dependency
  - More complex API
- **Use When**: Bare RN apps needing secure storage

#### **WatermelonDB** ⭐ RECOMMENDED FOR DATABASES
- **Status**: Actively maintained, v0.27+
- **React Native Support**: Built for RN, optimized for performance
- **Pros**:
  - Reactive database (Observable)
  - Lazy loading
  - Optimized for complex apps (10k+ records)
  - SQLite-backed
  - Sync support
- **Cons**:
  - Steeper learning curve
  - Setup complexity
  - Overkill for simple storage
- **Use When**: Complex data models, offline-first apps, many records

#### **Realm**
- **Status**: Actively maintained by MongoDB
- **React Native Support**: Full support, New Architecture compatible
- **Pros**:
  - Object-oriented database
  - Reactive queries
  - Cross-platform sync (Atlas)
  - Good performance
  - Encryption built-in
- **Cons**:
  - Large bundle size
  - Proprietary database (not SQLite)
  - Steeper learning curve
- **Use When**: Need object database, MongoDB sync, complex relationships

#### **SQLite (expo-sqlite / react-native-sqlite-storage)**
- **Status**: Stable, low-level
- **React Native Support**: Native support
- **Pros**:
  - Standard SQL database
  - Maximum control
  - Well-understood
- **Cons**:
  - Manual query writing
  - No reactivity
  - More boilerplate
- **Use When**: Need raw SQL, migrating from other platforms

**Storage Recommendation Matrix:**

| Use Case | Solution |
|----------|----------|
| Simple Key-Value | MMKV |
| Secure Data (tokens) | Expo SecureStore or react-native-keychain |
| Small Datasets | MMKV or AsyncStorage |
| Complex Offline App | WatermelonDB |
| Object Database + Sync | Realm |
| Raw SQL | expo-sqlite or react-native-sqlite-storage |

### 2.7 Testing & QA

#### **Jest** ⭐ STANDARD FOR UNIT TESTS
- **Status**: Industry standard, v29+ current
- **React Native Support**: Built-in with RN projects
- **Pros**:
  - Default test runner
  - Snapshot testing
  - Mocking built-in
  - Fast parallel execution
  - Great IDE integration
- **Cons**:
  - Doesn't test native code
  - Can be slow on large codebases
- **Use When**: Unit and integration testing (always)

#### **React Native Testing Library** ⭐ RECOMMENDED FOR COMPONENT TESTS
- **Status**: Actively maintained
- **React Native Support**: Built specifically for RN
- **Pros**:
  - Tests user behavior, not implementation
  - Good practices enforced
  - Works with Jest
  - Encourages accessible components
- **Cons**:
  - Learning curve (different from shallow rendering)
  - Can't test native modules directly
- **Use When**: Testing React Native components (always)

#### **Detox** ⭐ RECOMMENDED FOR E2E
- **Status**: Actively maintained by Wix
- **React Native Support**: Built for RN
- **Pros**:
  - True gray-box E2E testing
  - Runs on real devices/simulators
  - Synchronization built-in (waits for animations)
  - Debug-friendly
  - CI/CD integration
- **Cons**:
  - Setup complexity
  - Slower than unit tests
  - iOS simulator can be slow
- **Use When**: E2E testing React Native apps

#### **Maestro**
- **Status**: Actively maintained by Mobile.dev
- **React Native Support**: Works with RN
- **Pros**:
  - Simpler than Detox
  - YAML-based test definitions
  - Cloud testing support
  - Faster setup
  - Built-in flows
- **Cons**:
  - Less mature than Detox
  - Less control than Detox
  - Different approach (might not fit all needs)
- **Use When**: Simpler E2E needs, cloud testing

#### **Appium**
- **Status**: Mature, WebDriver-based
- **React Native Support**: Works with RN
- **Pros**:
  - Cross-platform (iOS, Android, Web)
  - Language-agnostic
  - Large ecosystem
- **Cons**:
  - Complex setup
  - Not RN-specific
  - Slower than Detox/Maestro
- **Use When**: Multi-platform testing, existing Appium infrastructure

**Testing Strategy Recommendation:**
- **Unit Tests**: Jest + React Native Testing Library
- **E2E Tests**: Detox (full control) or Maestro (simplicity)
- **Visual Regression**: Percy, Chromatic, or Storybook
- **Manual QA**: TestFlight (iOS) + internal testing track (Android)

### 2.8 CI/CD & OTA Updates

#### **EAS Build** ⭐ RECOMMENDED FOR EXPO
- **Status**: Actively maintained by Expo
- **React Native Support**: Expo projects
- **Pros**:
  - Cloud builds (no Mac needed for iOS)
  - Credential management
  - Consistent build environment
  - Easy setup
  - Integrated with EAS ecosystem
- **Cons**:
  - Requires Expo
  - Limited free tier
  - Less control than local builds
- **Use When**: Using Expo, want managed CI/CD

#### **EAS Update** ⭐ RECOMMENDED OTA FOR EXPO
- **Status**: Actively maintained by Expo
- **React Native Support**: Expo projects
- **Pros**:
  - Fast OTA updates
  - Rollback support
  - Branch-based deployments
  - Integrated with EAS Build
  - Preview updates for QA
- **Cons**:
  - Requires Expo
  - Can't update native code
  - Usage-based pricing
- **Use When**: Using Expo, need OTA updates

#### **Fastlane**
- **Status**: Actively maintained by Google
- **React Native Support**: Works with RN (native tool)
- **Pros**:
  - Comprehensive automation
  - Screenshot generation
  - App Store/Play Store deployment
  - Signing management
  - Large plugin ecosystem
- **Cons**:
  - Ruby-based (another language to learn)
  - Complex setup
  - Requires Mac for iOS
- **Use When**: Bare RN, need full control, enterprise requirements

#### **CodePush (Microsoft)**
- **Status**: Maintenance mode (AppCenter retiring)
- **React Native Support**: Works with RN
- **Recommendation**: Migrate to EAS Update or alternative
- **Use When**: Legacy projects, migrating away

#### **GitHub Actions**
- **Status**: Actively maintained
- **React Native Support**: Excellent for RN projects
- **Pros**:
  - Free for public repos, generous free tier
  - Integrated with GitHub
  - Matrix builds (multiple OS/versions)
  - Large action marketplace
- **Cons**:
  - Requires macOS runners for iOS (expensive)
  - Configuration in YAML
- **Use When**: Using GitHub, want flexible CI/CD

#### **Bitrise**
- **Status**: Commercial service
- **React Native Support**: Excellent, RN-specific steps
- **Pros**:
  - Mobile-focused
  - Visual workflow builder
  - Pre-built RN steps
  - iOS signing management
- **Cons**:
  - Pricing can be high
  - Less flexible than GitHub Actions
- **Use When**: Mobile-first teams, GUI workflow preference

**CI/CD Recommendation:**

| Setup | Build | OTA Updates | Deployment |
|-------|-------|-------------|------------|
| Expo | EAS Build | EAS Update | EAS Submit |
| Bare RN + GitHub | GitHub Actions | Custom / Rollup | Fastlane |
| Enterprise | Jenkins + Fastlane | Custom | Fastlane |

---

## 3. Cross-Platform Compatibility

### 3.1 Web Libraries That Work Seamlessly in React Native

These libraries have zero DOM dependencies and work identically in React and React Native:

**State Management:**
- ✅ Zustand (100% compatible)
- ✅ Jotai (100% compatible)
- ✅ Redux Toolkit (100% compatible)
- ✅ MobX (100% compatible)
- ✅ TanStack Query / React Query (designed for RN)

**Utilities:**
- ✅ Lodash (pure JS)
- ✅ date-fns (pure JS)
- ✅ Day.js (pure JS)
- ✅ Zod (validation, pure JS)
- ✅ Yup (validation, pure JS)
- ✅ i18next / react-i18next (with react-native-localize)
- ✅ Immer (immutability, pure JS)
- ✅ React Hook Form (works with RN TextInput)
- ✅ uuid (pure JS)
- ✅ Math.js (pure JS)

**Testing:**
- ✅ Jest (with RN preset)
- ✅ Testing Library (RN version)
- ✅ MSW (Mock Service Worker, for mocking APIs)

**Networking:**
- ✅ Axios (fully compatible)
- ✅ Socket.io-client (WebSocket support in RN)
- ✅ Apollo Client (GraphQL)
- ✅ urql (GraphQL)
- ✅ tRPC (works with RN)

### 3.2 Web Libraries That DON'T Work (DOM/Browser APIs)

These require DOM or browser APIs not available in React Native:

**UI Libraries:**
- ❌ Any web UI library (MUI, Chakra, Ant Design, Radix, etc.)
- ❌ Tailwind CSS (use NativeWind instead)
- ❌ styled-components (use styled-components/native)
- ❌ Emotion (use alternative for RN)

**Animation:**
- ❌ Framer Motion (web-only, use Reanimated or Moti)
- ❌ GSAP (DOM-based)
- ❌ React Spring (web version, RN version exists)

**Routing:**
- ❌ React Router (web-only, use React Navigation or Expo Router)
- ❌ TanStack Router (web-focused)
- ❌ Wouter (web-only)

**Forms:**
- ❌ Formik (works but better alternatives exist)
- ✅ React Hook Form (works with caveats, see below)

**Storage:**
- ❌ localStorage / sessionStorage (use MMKV or AsyncStorage)
- ❌ IndexedDB (use SQLite or Realm)
- ❌ Web Storage API (not available)

**Browser APIs:**
- ❌ Anything using `window`, `document`, `navigator`
- ❌ Web Workers (use worker-threads or hermes workers)
- ❌ Service Workers (no equivalent in RN)
- ❌ Intersection Observer (no equivalent)
- ❌ Resize Observer (use onLayout instead)

### 3.3 Libraries with React Native Versions

These have specific RN implementations:

| Web Library | React Native Alternative |
|-------------|-------------------------|
| styled-components | styled-components/native |
| React Router | React Navigation / Expo Router |
| Tailwind CSS | NativeWind |
| Framer Motion | Reanimated / Moti |
| React Spring | @react-spring/native |
| Lottie | lottie-react-native |
| Chart.js | react-native-chart-kit / Victory Native |
| D3.js | react-native-svg + D3 (partial) |
| React Select | react-native-element-dropdown |
| React Dropzone | react-native-document-picker |
| React Datepicker | react-native-date-picker |

### 3.4 Platform-Specific Code Patterns

**Using Platform API:**
```javascript
import { Platform } from 'react-native';

const styles = {
  padding: Platform.select({
    ios: 20,
    android: 15,
    default: 10 // fallback for web/other
  })
};
```

**File Extensions:**
- `Component.ios.tsx` - iOS only
- `Component.android.tsx` - Android only
- `Component.native.tsx` - iOS & Android
- `Component.tsx` - All platforms (iOS, Android, Web)

**Conditional Imports:**
```javascript
// storage.native.ts
import MMKV from 'react-native-mmkv';
export const storage = MMKV;

// storage.ts (web)
export const storage = localStorage;
```

---

## 4. Best Practices & Pitfalls

### 4.1 Performance Patterns

#### **List Optimization with FlatList**

**DO:**
```javascript
<FlatList
  data={items}
  renderItem={renderItem}
  keyExtractor={item => item.id}
  // Performance optimizations
  removeClippedSubviews={true}
  maxToRenderPerBatch={10}
  updateCellsBatchingPeriod={50}
  initialNumToRender={10}
  windowSize={10}
  getItemLayout={getItemLayout} // if fixed height
/>
```

**DON'T:**
```javascript
// ❌ Avoid .map() for long lists
{items.map(item => <Item key={item.id} />)}

// ❌ Avoid ScrollView for dynamic lists
<ScrollView>
  {items.map(item => <Item key={item.id} />)}
</ScrollView>
```

**Key Points:**
- Use FlatList for dynamic lists (10+ items)
- Use ScrollView only for static, small lists
- Implement `getItemLayout` for fixed-height items (major perf boost)
- Use `keyExtractor` properly (stable IDs)
- Memoize `renderItem` function

#### **Memoization Strategies**

**Component Memoization:**
```javascript
import { memo } from 'react';

const ExpensiveComponent = memo(({ data }) => {
  // Heavy computation
  return <View>...</View>;
}, (prevProps, nextProps) => {
  // Custom comparison
  return prevProps.data.id === nextProps.data.id;
});
```

**Hook Memoization:**
```javascript
import { useMemo, useCallback } from 'react';

function Component({ items }) {
  // Memoize expensive calculations
  const sortedItems = useMemo(() => {
    return items.sort((a, b) => a.value - b.value);
  }, [items]);

  // Memoize callbacks passed to children
  const handlePress = useCallback((id) => {
    // Handle press
  }, []);

  return <List data={sortedItems} onPress={handlePress} />;
}
```

**When to Memoize:**
- ✅ Pure components that re-render often
- ✅ Heavy computations in render
- ✅ Callbacks passed to memoized children
- ❌ Simple components (overhead > benefit)
- ❌ Every component (over-optimization)

#### **Hermes Optimizations**

**Leveraging Hermes:**
- Use numeric IDs instead of strings when possible
- Prefer `for` loops over `.map()` in hot paths
- Hermes has better BigInt performance
- Use `console.time` / `console.timeEnd` for profiling

**Bundle Size:**
- Hermes uses bytecode compilation (smaller bundles)
- Enable minification in production
- Use Expo's bundle analyzer to find bloat

**Memory Management:**
- Hermes has generational GC optimized for mobile
- Avoid large objects in global scope
- Clean up listeners and timers
- Use weak references when appropriate

#### **Image Optimization**

**Best Practices:**
```javascript
import FastImage from 'react-native-fast-image';

<FastImage
  source={{
    uri: imageUrl,
    priority: FastImage.priority.normal,
  }}
  resizeMode={FastImage.resizeMode.cover}
  style={styles.image}
/>
```

**Guidelines:**
- Use `react-native-fast-image` for remote images
- Optimize image sizes (don't load 2000px images for 200px views)
- Use appropriate formats (WebP on Android, HEIF on iOS)
- Implement image caching strategy
- Lazy load images outside viewport

#### **Bundle Size & Code Splitting**

**Expo Router (web):**
- Automatic code splitting per route
- Lazy-load screens with `React.lazy`

**Dynamic Imports:**
```javascript
const HeavyComponent = lazy(() => import('./HeavyComponent'));

function Screen() {
  return (
    <Suspense fallback={<Loading />}>
      <HeavyComponent />
    </Suspense>
  );
}
```

**Analyze Bundle:**
```bash
# With Expo
npx expo export --platform ios --bundle-output

# Analyze with source-map-explorer
npx source-map-explorer bundle.js
```

### 4.2 Project Structure

**Recommended Structure:**

```
src/
├── api/                 # API clients, endpoints
│   ├── client.ts
│   ├── auth.ts
│   └── users.ts
├── components/          # Shared components
│   ├── ui/             # UI primitives (Button, Input)
│   └── features/       # Feature-specific components
├── hooks/              # Custom hooks
│   ├── useAuth.ts
│   └── useDebounce.ts
├── screens/            # Screen components (if not using Expo Router)
│   └── Home/
│       ├── HomeScreen.tsx
│       ├── components/
│       └── hooks/
├── navigation/         # Navigation config (if using React Navigation)
│   └── RootNavigator.tsx
├── stores/             # State management
│   ├── authStore.ts    # Zustand stores
│   └── userStore.ts
├── utils/              # Utility functions
│   ├── date.ts
│   └── validation.ts
├── types/              # TypeScript types
│   └── api.ts
├── constants/          # Constants, theme
│   ├── colors.ts
│   └── config.ts
└── app/                # Expo Router (if using)
    ├── (tabs)/
    │   ├── index.tsx
    │   └── profile.tsx
    └── _layout.tsx
```

**Key Principles:**
- Colocate related files (screen + its components/hooks)
- Keep shared code in root-level folders
- Use index files for cleaner imports
- Separate platform-specific code with `.native` / `.web` extensions

### 4.3 Separating Client vs Server State

**Anti-Pattern:**
```javascript
// ❌ Mixing client and server state
const [user, setUser] = useState(null);
const [isLoading, setIsLoading] = useState(false);

useEffect(() => {
  setIsLoading(true);
  fetchUser().then(data => {
    setUser(data);
    setIsLoading(false);
  });
}, []);
```

**Better Pattern:**
```javascript
// ✅ Server state with TanStack Query
const { data: user, isLoading } = useQuery({
  queryKey: ['user'],
  queryFn: fetchUser
});

// ✅ Client state with Zustand
const selectedTab = useStore(state => state.selectedTab);
const setSelectedTab = useStore(state => state.setSelectedTab);
```

**Guidelines:**
- **Server State**: API data, cached data, async operations → TanStack Query
- **Client State**: UI state, form data, user preferences → Zustand
- Don't duplicate server state in client stores
- Let TanStack Query handle caching, refetching, etc.

### 4.4 Testing Strategies

**Testing Pyramid:**

```
   E2E Tests (10%)
  ──────────────
 Integration (30%)
────────────────────
  Unit Tests (60%)
```

**Unit Testing Example:**
```javascript
import { render, screen, fireEvent } from '@testing-library/react-native';
import { Button } from './Button';

describe('Button', () => {
  it('calls onPress when pressed', () => {
    const onPress = jest.fn();
    render(<Button onPress={onPress}>Click me</Button>);
    
    fireEvent.press(screen.getByText('Click me'));
    expect(onPress).toHaveBeenCalled();
  });
});
```

**Integration Testing (with API mocks):**
```javascript
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { server } from './mocks/server'; // MSW server

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('loads and displays user data', async () => {
  const queryClient = new QueryClient();
  
  render(
    <QueryClientProvider client={queryClient}>
      <UserProfile userId="123" />
    </QueryClientProvider>
  );

  await waitFor(() => {
    expect(screen.getByText('John Doe')).toBeTruthy();
  });
});
```

**E2E Testing (Detox):**
```javascript
describe('Login Flow', () => {
  it('should login successfully', async () => {
    await element(by.id('email-input')).typeText('user@example.com');
    await element(by.id('password-input')).typeText('password');
    await element(by.id('login-button')).tap();
    
    await expect(element(by.id('home-screen'))).toBeVisible();
  });
});
```

### 4.5 Debugging Tools

**React Native Debugger:**
- Standalone app with Redux DevTools, React DevTools
- Network inspection
- Element inspector

**Flipper (Meta):**
- Native debugging tool
- Network inspector
- Layout inspector
- Hermes debugger
- Redux/TanStack Query devtools plugins
- Performance monitoring
- Crash reporting

**Console Logging:**
```javascript
// Use __DEV__ for development-only logs
if (__DEV__) {
  console.log('Debug info:', data);
}

// Performance profiling
console.time('ExpensiveOperation');
// ... operation
console.timeEnd('ExpensiveOperation');
```

**React Native Performance Monitor:**
```javascript
import { enableScreens } from 'react-native-screens';
enableScreens(); // Enable native screen optimization

// Check JS frame drops
import { InteractionManager } from 'react-native';
InteractionManager.runAfterInteractions(() => {
  // Heavy operations after interactions
});
```

**Debugging Crashes:**
- **iOS**: Xcode Console, Symbolicated crash logs
- **Android**: Logcat, Stack traces
- **Sentry / Bugsnag**: Production crash reporting
- **Firebase Crashlytics**: Free crash reporting

### 4.6 Common Pitfalls & Solutions

#### **Pitfall 1: Not Using FlatList for Long Lists**
- **Problem**: Rendering all items at once causes memory issues
- **Solution**: Use FlatList with proper optimization props

#### **Pitfall 2: Memory Leaks from Event Listeners**
- **Problem**: Not cleaning up listeners in useEffect
- **Solution**:
```javascript
useEffect(() => {
  const listener = EventEmitter.addListener('event', handler);
  return () => listener.remove(); // Cleanup
}, []);
```

#### **Pitfall 3: Blocking Main Thread**
- **Problem**: Heavy calculations in render causing jank
- **Solution**: Use `useMemo`, `InteractionManager`, or move to native

#### **Pitfall 4: Over-fetching with TanStack Query**
- **Problem**: Refetching too often, wasting bandwidth
- **Solution**: Configure staleTime and cacheTime appropriately
```javascript
useQuery({
  queryKey: ['data'],
  queryFn: fetchData,
  staleTime: 5 * 60 * 1000, // 5 minutes
  cacheTime: 10 * 60 * 1000, // 10 minutes
});
```

#### **Pitfall 5: Not Handling Keyboard**
- **Problem**: Keyboard covering inputs
- **Solution**: Use `KeyboardAvoidingView` or `react-native-keyboard-controller`

#### **Pitfall 6: Ignoring Platform Differences**
- **Problem**: Assuming iOS and Android behave the same
- **Solution**: Test on both, use Platform.select() for differences

#### **Pitfall 7: Large Bundle Sizes**
- **Problem**: Importing entire libraries when only need subset
- **Solution**: Use tree-shaking, dynamic imports, analyze bundle

---

## 5. Alternative Frameworks Comparison

### 5.1 React Native vs Flutter

**Flutter:**
- **Language**: Dart
- **Rendering**: Skia (custom renderer)
- **Performance**: Generally excellent, native-level
- **Community**: Large, growing rapidly
- **Web Support**: Good (Flutter Web)
- **Desktop Support**: Good (Windows, macOS, Linux)

**Comparison:**

| Aspect | React Native | Flutter |
|--------|--------------|---------|
| **Language** | JavaScript/TypeScript | Dart |
| **Learning Curve** | Easier for web devs | Steeper, new language |
| **Performance** | Good (near-native) | Excellent (native) |
| **UI Paradigm** | Native components | Custom rendering |
| **Hot Reload** | Excellent | Excellent |
| **Package Ecosystem** | Huge (npm + native) | Growing (pub.dev) |
| **Native Access** | Good (TurboModules) | Good (Platform Channels) |
| **Code Sharing (Web)** | Excellent (React) | Good (Flutter Web) |
| **Bundle Size** | Smaller | Larger |
| **Debugging** | Good (Chrome DevTools) | Excellent (DevTools) |
| **Corporate Backing** | Meta | Google |

**When to Choose Flutter:**
- Team comfortable with Dart or learning new language
- Performance is absolutely critical
- Consistent UI across platforms more important than native feel
- Need desktop support
- Building from scratch (no web codebase)

**When to Choose React Native:**
- Team knows JavaScript/TypeScript
- Existing React web codebase to share
- Want truly native look and feel
- Large npm ecosystem is valuable
- Want flexibility in rendering approach

### 5.2 React Native vs Kotlin Multiplatform Mobile (KMM)

**KMM:**
- **Language**: Kotlin
- **Approach**: Shared business logic, native UI
- **Performance**: Native
- **Maturity**: Maturing (2025)

**Comparison:**

| Aspect | React Native | KMM |
|--------|--------------|-----|
| **Shared Code** | UI + Logic | Logic only |
| **UI Development** | JavaScript | Native (Swift/Kotlin) |
| **Learning Curve** | Medium | Steep (3 platforms) |
| **Performance** | Good | Native |
| **Ecosystem** | Massive | Growing |
| **Web Support** | Good | Kotlin/JS (limited) |
| **Hiring** | Easy | Harder |
| **Development Speed** | Fast | Slower (3 codebases for UI) |

**When to Choose KMM:**
- Have native iOS/Android developers
- Want 100% native UI
- Primarily mobile-focused (not web)
- Complex native integrations
- Kotlin expertise in team

**When to Choose React Native:**
- Want to share UI code across platforms
- Web support is important
- Faster development/prototyping
- Team is JavaScript-focused

### 5.3 React Native vs Capacitor/Ionic

**Capacitor:**
- **Approach**: WebView-based (web app in native container)
- **Language**: Any web framework (React, Vue, Angular)
- **Performance**: Web-level (not native)

**Comparison:**

| Aspect | React Native | Capacitor |
|--------|--------------|-----------|
| **Rendering** | Native components | WebView |
| **Performance** | Good | Web-level |
| **Learning Curve** | Medium | Easy (web) |
| **Native Feel** | Excellent | Fair |
| **Code Sharing** | Good | Excellent (100% web) |
| **Plugins** | Large ecosystem | Growing |
| **Best For** | Apps needing performance | Simple apps, web ports |

**When to Choose Capacitor:**
- Have existing web app to port
- Simple app without heavy UI
- Team is web-only
- Rapid prototyping

**When to Choose React Native:**
- Need native performance
- Complex UI interactions
- Gestures, animations critical
- Want native feel

### 5.4 React Native vs NativeScript

**NativeScript:**
- **Language**: JavaScript/TypeScript + Vue/Angular/Svelte support
- **Approach**: Direct access to native APIs
- **Status**: Smaller community than RN

**Comparison:**

| Aspect | React Native | NativeScript |
|--------|--------------|--------------|
| **Community** | Very Large | Small |
| **Performance** | Good | Good |
| **Framework Support** | React only | Vue, Angular, Svelte |
| **Learning Curve** | Medium | Medium |
| **Ecosystem** | Massive | Limited |
| **Corporate Backing** | Meta | None (community) |

**Recommendation**: Choose React Native unless you specifically need Vue/Angular/Svelte.

### 5.5 Emerging: Lynx (2025)

**Lynx** (hypothetical/emerging):
- Native rendering on Android, iOS, and Web
- Smaller runtime than RN
- Potentially faster startup

**Status**: If this is a real emerging framework, it would need significant community adoption before recommending over React Native's mature ecosystem.

### 5.6 Framework Selection Decision Matrix

**Choose React Native if:**
- ✅ Team knows JavaScript/TypeScript
- ✅ Want to share code with React web app
- ✅ Need large ecosystem of libraries
- ✅ Want native performance with JS
- ✅ Meta/community support important
- ✅ Rapid development with near-native performance

**Choose Flutter if:**
- ✅ Performance is top priority
- ✅ Willing to learn Dart
- ✅ Want consistent UI across platforms
- ✅ Need desktop support
- ✅ Starting from scratch

**Choose KMM if:**
- ✅ Have native mobile developers
- ✅ Want 100% native UI
- ✅ Kotlin expertise
- ✅ Mobile-only focus

**Choose Capacitor if:**
- ✅ Have existing web app
- ✅ Simple app requirements
-