# React Native 2025: Focused Developer Guide

> A comprehensive yet concise guide for experienced developers exploring React Native

## 📖 Table of Contents

1. [What is React Native?](#what-is-react-native)
2. [Modern Architecture (New Architecture)](#modern-architecture-new-architecture)
3. [Do Web Libraries Work?](#do-web-libraries-work)
4. [Essential Libraries by Category](#essential-libraries-by-category)
5. [Expo vs Bare React Native](#expo-vs-bare-react-native)
6. [Best Practices & Patterns](#best-practices--patterns)
7. [Testing Strategy](#testing-strategy)
8. [Performance & Optimization](#performance--optimization)
9. [Alternative Frameworks](#alternative-frameworks)
10. [Learning Resources](#learning-resources)

---

## What is React Native?

React Native is **Meta's framework for building native mobile apps using React and JavaScript/TypeScript**. Unlike hybrid frameworks (Ionic/Capacitor), it renders using real native components, not WebViews.

### Key Characteristics
- **Write Once, Run Everywhere**: Single codebase for iOS, Android, and Web (with Expo)
- **Native Performance**: Uses native UI components, not web views
- **React Paradigm**: Same component model, hooks, and patterns as React
- **JavaScript/TypeScript**: Leverage existing web developer skills and npm ecosystem

### Quick Start
- **Official Docs**: [reactnative.dev](https://reactnative.dev/)
- **GitHub**: [facebook/react-native](https://github.com/facebook/react-native)
- **Learn Basics**: [React Native in 100 Seconds](https://www.youtube.com/watch?v=gvkqT_Uoahw) by Fireship

---

## Modern Architecture (New Architecture)

React Native underwent a major architectural overhaul. As of 2025, the **New Architecture is production-ready and recommended**.

### Core Components

| Component | Purpose | Benefit |
|-----------|---------|---------|
| **Hermes** | Optimized JavaScript engine (default since 0.70) | Faster startup, smaller bundles, better GC |
| **JSI** (JavaScript Interface) | Direct JS ↔ Native communication | Eliminates JSON serialization overhead |
| **Fabric** | New rendering system | Concurrent rendering, synchronous layout, better performance |
| **TurboModules** | Modern native module system | Lazy loading, type-safe, faster native calls |
| **Codegen** | Type-safe code generation | Auto-generates native interfaces from TypeScript |

### Why This Matters
- **60fps animations** on UI thread (with Reanimated)
- **Faster startup times** (Hermes AOT compilation)
- **Better memory efficiency** and smaller app sizes
- **Synchronous native operations** (no bridge bottlenecks)

**Version Timeline**: React Native 0.76+ recommends New Architecture, 0.79 is current stable (April 2025)

📺 **Watch**: [Expo in 100 Seconds](https://www.youtube.com/watch?v=vFW_TxKLyrE) for modern setup overview

---

## Do Web Libraries Work?

### ✅ Libraries That Work Seamlessly

These have **zero DOM dependencies** and work identically in React Native:

**State Management:**
- ✅ **Zustand** - 100% compatible
- ✅ **Redux Toolkit** - 100% compatible
- ✅ **TanStack Query (React Query)** - Designed for React Native
- ✅ **Jotai** - 100% compatible
- ✅ **MobX** - 100% compatible

**Utilities:**
- ✅ **Lodash**, **date-fns**, **Day.js** - Pure JavaScript
- ✅ **Zod**, **Yup** - Validation libraries
- ✅ **i18next** - Internationalization (with react-native-localize)
- ✅ **React Hook Form** - Works with React Native TextInput
- ✅ **Immer** - Immutability helper

**Networking:**
- ✅ **Axios** - Fully compatible
- ✅ **Socket.io-client** - WebSocket support
- ✅ **Apollo Client** / **urql** - GraphQL clients
- ✅ **tRPC** - End-to-end typesafe APIs

**Testing:**
- ✅ **Jest** - With React Native preset
- ✅ **React Testing Library** - React Native version exists
- ✅ **MSW** - Mock Service Worker for API mocking

### ❌ Libraries That DON'T Work

These require **DOM or browser APIs**:

- ❌ **Web UI Libraries** (MUI, Chakra, Ant Design, Radix, shadcn/ui)
- ❌ **Tailwind CSS** (use [NativeWind](https://www.nativewind.dev/) instead)
- ❌ **React Router** (use React Navigation or Expo Router)
- ❌ **Framer Motion** (use Reanimated or Moti)
- ❌ **localStorage** (use MMKV or AsyncStorage)
- ❌ **styled-components** (use styled-components/native)

### 🔄 Libraries with React Native Versions

| Web Library | React Native Alternative |
|-------------|-------------------------|
| Tailwind CSS | [NativeWind](https://www.nativewind.dev/) |
| React Router | [React Navigation](https://reactnavigation.org/) / [Expo Router](https://docs.expo.dev/router/introduction/) |
| Framer Motion | [Reanimated](https://docs.swmansion.com/react-native-reanimated/) / [Moti](https://moti.fyi/) |
| Chart.js | [Victory Native](https://formidable.com/open-source/victory/docs/native/) |
| React Datepicker | [react-native-date-picker](https://www.npmjs.com/package/react-native-date-picker) |

---

## Essential Libraries by Category

### 🗃️ State Management

#### **Zustand** ⭐ *Recommended for Client State*
```typescript
// Simple, minimal boilerplate
const useStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 }))
}));
```
- **Pros**: Minimal API, no providers, works outside React, excellent TypeScript
- **Use When**: UI state, preferences, simple global state
- **Docs**: [zustand](https://github.com/pmndrs/zustand)

#### **TanStack Query** ⭐ *Recommended for Server State*
```typescript
const { data, isLoading } = useQuery({
  queryKey: ['user'],
  queryFn: fetchUser
});
```
- **Pros**: Caching, background refetch, optimistic updates, auto cache invalidation
- **Use When**: Any server data (APIs, databases)
- **Docs**: [tanstack.com/query](https://tanstack.com/query/latest)

#### **Redux Toolkit**
- **Use When**: Large teams, complex state logic, need strict patterns
- **Docs**: [redux-toolkit.js.org](https://redux-toolkit.js.org/)

**State Management Principle**: Separate **client state** (Zustand) from **server state** (TanStack Query). Don't duplicate server data in client stores.

---

### 🧭 Navigation

#### **Expo Router** ⭐ *Recommended for New Expo Projects*
```typescript
// app/(tabs)/index.tsx - File-based routing like Next.js
export default function HomeScreen() {
  return <View>...</View>;
}
```
- **Pros**: File-based routing, type-safe, deep linking built-in, web support
- **Requires**: Expo
- **Docs**: [docs.expo.dev/router](https://docs.expo.dev/router/introduction/)

#### **React Navigation** ⭐ *Standard Choice*
```typescript
<Stack.Navigator>
  <Stack.Screen name="Home" component={HomeScreen} />
  <Stack.Screen name="Details" component={DetailsScreen} />
</Stack.Navigator>
```
- **Pros**: Most mature, works with bare React Native, comprehensive
- **Use When**: Not using Expo Router or need maximum flexibility
- **Docs**: [reactnavigation.org](https://reactnavigation.org/)

---

### 🎨 UI Toolkits & Styling

#### **Tamagui** ⭐ *Trending 2025*
- **Pros**: Compiler-optimized, universal (web + mobile), excellent performance
- **Use When**: Performance critical, building universal apps
- **Docs**: [tamagui.dev](https://tamagui.dev/)

#### **React Native Paper**
- **Pros**: Material Design 3, comprehensive components, great theming
- **Use When**: Material Design apps
- **Docs**: [reactnativepaper.com](https://reactnativepaper.com/)

#### **NativeWind**
- **Pros**: Tailwind CSS utilities in React Native
- **Use When**: Familiar with Tailwind, rapid styling
- **Docs**: [nativewind.dev](https://www.nativewind.dev/)

#### **NativeBase**
- **Pros**: Large component library, accessibility-first
- **Use When**: Rapid prototyping, need lots of components
- **Docs**: [nativebase.io](https://nativebase.io/)

---

### 🎬 Animations & Gestures

#### **React Native Reanimated** ⭐ *Essential*
```typescript
const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ translateX: withSpring(offset.value) }]
}));
```
- **Pros**: Runs on UI thread (60fps), declarative API, layout animations
- **Essential For**: Any complex animations
- **Docs**: [docs.swmansion.com/react-native-reanimated](https://docs.swmansion.com/react-native-reanimated/)

#### **React Native Gesture Handler** ⭐ *Essential*
- **Pros**: Native gesture recognition, works with Reanimated
- **Essential For**: Any gestures beyond basic taps
- **Docs**: [docs.swmansion.com/react-native-gesture-handler](https://docs.swmansion.com/react-native-gesture-handler/)

#### **Moti**
- **Pros**: Declarative animations (built on Reanimated), easier API
- **Use When**: Simple animations, learning curve concerns
- **Docs**: [moti.fyi](https://moti.fyi/)

#### **Lottie**
- **Pros**: Vector animations from After Effects, small file sizes
- **Use When**: Designer-created animations, onboarding
- **Docs**: [github.com/lottie-react-native](https://github.com/lottie-react-native/lottie-react-native)

---

### 💾 Storage & Persistence

#### **MMKV** ⭐ *Recommended for Key-Value*
```typescript
const storage = new MMKV();
storage.set('user.name', 'John'); // Synchronous!
const name = storage.getString('user.name');
```
- **Pros**: Fastest storage, synchronous API, encryption built-in, JSI-based
- **Use When**: Replacing AsyncStorage, need fast simple storage
- **Docs**: [github.com/mrousavy/react-native-mmkv](https://github.com/mrousavy/react-native-mmkv)

#### **Expo SecureStore**
- **Pros**: Encrypted storage (Keychain/Keystore), perfect for tokens
- **Use When**: Storing sensitive data in Expo apps
- **Docs**: [docs.expo.dev/versions/latest/sdk/securestore](https://docs.expo.dev/versions/latest/sdk/securestore/)

#### **WatermelonDB** ⭐ *Recommended for Databases*
- **Pros**: Reactive, lazy loading, optimized for 10k+ records, SQLite-backed
- **Use When**: Complex data models, offline-first apps
- **Docs**: [watermelondb.dev](https://watermelondb.dev/)

#### **Realm**
- **Pros**: Object database, reactive queries, MongoDB sync
- **Use When**: Need object database, complex relationships
- **Docs**: [realm.io](https://www.mongodb.com/docs/realm/)

| Use Case | Solution |
|----------|----------|
| Simple key-value | MMKV |
| Secure data (tokens) | Expo SecureStore / react-native-keychain |
| Complex offline app | WatermelonDB |
| Object database + sync | Realm |

---

### 🧪 Testing & QA

#### **Jest** ⭐ *Standard*
- Built-in with React Native projects
- Unit and snapshot testing
- **Docs**: [jestjs.io](https://jestjs.io/)

#### **React Native Testing Library** ⭐ *Component Testing*
```typescript
const { getByText } = render(<Button onPress={onPress}>Click me</Button>);
fireEvent.press(getByText('Click me'));
expect(onPress).toHaveBeenCalled();
```
- Tests user behavior, not implementation
- **Docs**: [testing-library.com/react-native](https://testing-library.com/docs/react-native-testing-library/intro/)

#### **Detox** ⭐ *E2E Testing*
```typescript
await element(by.id('email-input')).typeText('user@example.com');
await element(by.id('login-button')).tap();
await expect(element(by.id('home-screen'))).toBeVisible();
```
- Gray-box E2E testing on real devices/simulators
- **Docs**: [wix.github.io/Detox](https://wix.github.io/Detox/)

#### **Maestro** *(Alternative E2E)*
- Simpler than Detox, YAML-based, cloud testing
- **Docs**: [maestro.mobile.dev](https://maestro.mobile.dev/)

**Testing Strategy**:
```
E2E Tests (10%)         ← Detox/Maestro
────────────────
Integration (30%)       ← Jest + Testing Library + MSW
────────────────────
Unit Tests (60%)        ← Jest
```

---

### 🚀 CI/CD & OTA Updates

#### **EAS (Expo Application Services)** ⭐ *Recommended for Expo*
- **EAS Build**: Cloud builds (no Mac needed for iOS)
- **EAS Update**: Over-the-air updates
- **EAS Submit**: Automated app store submission
- **Docs**: [docs.expo.dev/eas](https://docs.expo.dev/eas/)

#### **Fastlane**
- Comprehensive automation for bare React Native
- App Store/Play Store deployment, signing management
- **Docs**: [fastlane.tools](https://fastlane.tools/)

#### **GitHub Actions**
- Free for public repos, good for CI/CD
- **Docs**: [github.com/features/actions](https://github.com/features/actions)

| Setup | Build | OTA Updates | Deployment |
|-------|-------|-------------|------------|
| **Expo** | EAS Build | EAS Update | EAS Submit |
| **Bare RN** | GitHub Actions | Custom | Fastlane |

---

## Expo vs Bare React Native

### What is Expo?

Expo is a **framework and toolchain built on top of React Native** that simplifies development with pre-configured setup, managed native code, and cloud services.

### Expo in 2025

Modern Expo (SDK 52+) is **not limiting**:
- ✅ **Full native code access** (via config plugins and custom development builds)
- ✅ **Any native library** can be used
- ✅ **EAS services** for builds, updates, submissions
- ✅ **Web support** out of the box
- ✅ **New Architecture** support

### When to Use Expo

✅ **Choose Expo if you want:**
- Rapid prototyping and MVPs
- Web support (React Native Web)
- No native development expertise needed
- Managed CI/CD and OTA updates (EAS)
- Pre-built modules (camera, location, sensors, etc.)

### When to Use Bare React Native

✅ **Choose Bare React Native if:**
- Heavy custom native module requirements
- Existing native codebase integration
- Maximum control over native build process
- Enterprise apps with strict native requirements

**Reality in 2025**: Most new projects use Expo. You can always "eject" to bare workflow if needed.

📺 **Watch**: [Expo in 100 Seconds](https://www.youtube.com/watch?v=vFW_TxKLyrE)

---

## Best Practices & Patterns

### 1. Separate Client vs Server State

**❌ Anti-Pattern:**
```typescript
const [user, setUser] = useState(null);
const [isLoading, setIsLoading] = useState(false);

useEffect(() => {
  setIsLoading(true);
  fetchUser().then(setUser).finally(() => setIsLoading(false));
}, []);
```

**✅ Better:**
```typescript
// Server state with TanStack Query
const { data: user, isLoading } = useQuery({
  queryKey: ['user'],
  queryFn: fetchUser
});

// Client state with Zustand
const selectedTab = useStore(state => state.selectedTab);
```

### 2. Use FlatList for Long Lists

**❌ Don't:**
```typescript
<ScrollView>
  {items.map(item => <Item key={item.id} />)}
</ScrollView>
```

**✅ Do:**
```typescript
<FlatList
  data={items}
  renderItem={({ item }) => <Item {...item} />}
  keyExtractor={item => item.id}
  removeClippedSubviews={true}
  maxToRenderPerBatch={10}
  windowSize={10}
/>
```

### 3. Memoization for Performance

```typescript
// Memoize expensive calculations
const sortedItems = useMemo(() => 
  items.sort((a, b) => a.value - b.value),
  [items]
);

// Memoize callbacks passed to children
const handlePress = useCallback((id) => {
  // Handle press
}, []);

// Memoize components
const ExpensiveComponent = memo(({ data }) => {
  return <View>...</View>;
});
```

### 4. Platform-Specific Code

```typescript
import { Platform } from 'react-native';

// Platform.select
const padding = Platform.select({
  ios: 20,
  android: 15,
  default: 10
});

// File extensions
// Component.ios.tsx - iOS only
// Component.android.tsx - Android only
// Component.native.tsx - iOS & Android
// Component.tsx - All platforms
```

### 5. Handle Keyboard Properly

```typescript
import { KeyboardAvoidingView, Platform } from 'react-native';

<KeyboardAvoidingView
  behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
  style={{ flex: 1 }}
>
  <TextInput placeholder="Email" />
</KeyboardAvoidingView>
```

### 6. Clean Up Side Effects

```typescript
useEffect(() => {
  const subscription = EventEmitter.addListener('event', handler);
  
  return () => {
    subscription.remove(); // Always cleanup!
  };
}, []);
```

### 7. Project Structure

```
src/
├── api/              # API clients, endpoints
├── components/       # Shared components
│   ├── ui/          # UI primitives
│   └── features/    # Feature components
├── hooks/           # Custom hooks
├── screens/         # Screen components
├── stores/          # Zustand stores
├── utils/           # Utility functions
├── types/           # TypeScript types
├── constants/       # Constants, theme
└── app/             # Expo Router (if using)
```

---

## Testing Strategy

### Unit Tests (60%)
```typescript
import { render, fireEvent } from '@testing-library/react-native';

test('button calls onPress', () => {
  const onPress = jest.fn();
  const { getByText } = render(
    <Button onPress={onPress}>Click me</Button>
  );
  
  fireEvent.press(getByText('Click me'));
  expect(onPress).toHaveBeenCalled();
});
```

### Integration Tests (30%)
```typescript
import { server } from './mocks/server'; // MSW server

test('loads and displays user', async () => {
  const { findByText } = render(<UserProfile userId="123" />);
  await findByText('John Doe');
});
```

### E2E Tests (10%)
```typescript
describe('Login Flow', () => {
  it('should login successfully', async () => {
    await element(by.id('email-input')).typeText('user@example.com');
    await element(by.id('login-button')).tap();
    await expect(element(by.id('home-screen'))).toBeVisible();
  });
});
```

---

## Performance & Optimization

### Key Principles

1. **Use Hermes** (default since React Native 0.70)
   - Faster startup, smaller bundles, better GC

2. **Enable New Architecture** (React Native 0.76+)
   - Fabric for better rendering
   - TurboModules for faster native calls

3. **Optimize Lists**
   - Use FlatList with proper props
   - Implement `getItemLayout` for fixed heights
   - Memoize `renderItem`

4. **Optimize Images**
   - Use `react-native-fast-image` for remote images
   - Resize images to appropriate dimensions
   - Use WebP (Android) / HEIF (iOS)

5. **Animations on UI Thread**
   - Use Reanimated for 60fps animations
   - Avoid Animated API (legacy)

6. **Bundle Size**
   - Analyze with `source-map-explorer`
   - Use dynamic imports for large components
   - Tree-shake unused code

### Debugging Tools

- **Flipper**: Network, layout, Redux/Query devtools
- **React Native Debugger**: Standalone debugging app
- **Hermes Debugger**: Chrome DevTools for Hermes
- **Console**: Use `__DEV__` for development-only logs

### Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Not using FlatList | Use FlatList for lists 10+ items |
| Memory leaks | Clean up listeners in useEffect |
| Blocking main thread | Use useMemo, InteractionManager |
| Over-fetching | Configure TanStack Query staleTime |
| Ignoring platform differences | Test on both iOS and Android |

---

## Alternative Frameworks

### React Native vs Others (2025)

| Framework | Language | Rendering | Pros | Cons | Best For |
|-----------|----------|-----------|------|------|----------|
| **React Native** | JS/TS | Native | Huge ecosystem, React paradigm, web sharing | Setup complexity | JS teams, web code sharing |
| **Lynx** 🆕 | JS/TS | Custom native | Dual-threaded, instant launch, web-centric | New, smaller ecosystem, ByteDance-backed | Performance-critical, web devs, TikTok-scale apps |
| **Flutter** | Dart | Skia (custom) | Excellent performance, consistent UI | New language, larger bundles | Performance-critical, from scratch |
| **Kotlin Multiplatform** | Kotlin | Native UI | 100% native UI, shared logic | Steep curve, 2 UI codebases (3 total) | Native teams, logic sharing |
| **Capacitor/Ionic** | JS/TS | WebView | 100% web code | Web performance | Simple apps, web ports |
| **NativeScript** | JS/TS | Native | Framework flexibility | Smaller community | Vue/Angular teams |

### When to Choose React Native

✅ **Choose React Native if:**
- Team knows JavaScript/TypeScript
- Want to share code with React web app
- Need large ecosystem (npm + native)
- Want native performance with JS
- Rapid development with near-native performance
- Need extensive community support and documentation

### When to Consider Alternatives

**Flutter**: Performance is top priority, willing to learn Dart, consistent UI  
**Kotlin Multiplatform**: Have native developers, want 100% native UI  
**Capacitor**: Simple app, existing web app to port

📺 **Watch**:
- [React Native vs Flutter comparison](https://www.youtube.com/watch?v=X8ipUgXH6jw) by Fireship
- [React Native Isn't as Popular as You Think](https://www.youtube.com/watch?v=E3Yjx0fFeaA) - Context on framework usage
- [TikTok's React Native killer LYNX](https://www.youtube.com/watch?v=-qjE8JkIVoQ) - Emerging alternatives

---

## Learning Resources

### Official Documentation
- 📚 [React Native Docs](https://reactnative.dev/) - Official documentation
- 📚 [Expo Docs](https://docs.expo.dev/) - Expo framework documentation
- 📚 [React Navigation](https://reactnavigation.org/) - Navigation library docs

### Video Learning
- 🎥 [React Native in 100 Seconds](https://www.youtube.com/watch?v=gvkqT_Uoahw) - Quick overview
- 🎥 [Expo in 100 Seconds](https://www.youtube.com/watch?v=vFW_TxKLyrE) - Expo introduction
- 🎥 [React Native vs Flutter](https://www.youtube.com/watch?v=X8ipUgXH6jw) - Framework comparison
- 🎥 [Top React Native Tech Stack 2025](https://www.youtube.com/watch?v=I_J7N0n5YPs) - Current ecosystem
- 🎥 [React Native Popularity Context](https://www.youtube.com/watch?v=E3Yjx0fFeaA) - Industry perspective

### Community
- 💬 [React Native Discord](https://discord.gg/react-native)
- 💬 [Expo Discord](https://chat.expo.dev/)
- 🐙 [GitHub Discussions](https://github.com/facebook/react-native/discussions)

### Key Libraries Documentation
- [TanStack Query](https://tanstack.com/query/latest) - Server state management
- [Zustand](https://github.com/pmndrs/zustand) - Client state management
- [Reanimated](https://docs.swmansion.com/react-native-reanimated/) - Animations
- [React Native Paper](https://reactnativepaper.com/) - Material Design components
- [Tamagui](https://tamagui.dev/) - Universal UI components

---

## Quick Decision Tree

```
Starting a new mobile project?
│
├─ Have existing React web app?
│  └─ YES → React Native (code sharing) + Expo
│
├─ Team knows JavaScript/TypeScript?
│  └─ YES → React Native + Expo
│  └─ NO → Consider Flutter or native development
│
├─ Need maximum performance?
│  └─ Flutter or native development
│
├─ Simple app / web port?
│  └─ Capacitor/Ionic
│
└─ Default recommendation → React Native + Expo
```

---

## TL;DR - Key Takeaways

1. **React Native = Native apps with React & JavaScript** - Not WebViews, real native components
2. **Web libraries work if no DOM** - Zustand, TanStack Query, Redux, Axios all work great
3. **Use Expo for new projects** - Modern Expo (2025) isn't limiting, provides great DX
4. **New Architecture is production-ready** - Hermes, Fabric, TurboModules = better performance
5. **Separate state management** - TanStack Query for server, Zustand for client
6. **Essential stack**: Expo + Expo Router + TanStack Query + Zustand + Reanimated
7. **Testing**: Jest + Testing Library + Detox for E2E
8. **Performance**: Use FlatList, memoization, and Reanimated for animations

---

## Contributing

This guide is based on research from multiple AI tools (ChatGPT, Claude, Gemini, Grok, Perplexity) and community resources as of 2025. Feel free to suggest updates as the ecosystem evolves.

**Last Updated**: October 2025

