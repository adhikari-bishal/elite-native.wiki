# 📦 Carousel

A customizable horizontal carousel component for React Native apps.

---

## ✅ Features

- Horizontally scrollable carousel
- Customizable left/right navigation icons
- Optional scroll event callback
- Arrows are **disabled** at ends
- Responsive to screen width
- Supports any React nodes as children

---

## 🚀 Usage

```tsx
import { Dimensions, View } from "react-native";
import {Carousel} from "elite-native";

const { width } = Dimensions.get("window");

export default function App() {
  return (
    <View style={{ flex: 1 }}>
      <Carousel itemWidth={width}>
        <View style={{ height: 300, backgroundColor: "red" }} />
        <View style={{ height: 300, backgroundColor: "green" }} />
        <View style={{ height: 300, backgroundColor: "blue" }} />
      </Carousel>
    </View>
  );
}
```

---

## ⚙️ Props

| Prop             | Type                      | Default         | Description                            |
|------------------|---------------------------|-----------------|----------------------------------------|
| `children`       | `ReactNode[]`             | _Required_      | Carousel slides (views)                |
| `itemWidth`      | `number`                  | `screen width`  | Width of each slide                    |
| `containerStyle` | `ViewStyle`               | `undefined`     | Optional style for the outer container |
| `onScrollEnd`    | `(index: number) => void` | `() => {}`      | Callback when scroll ends on a slide   |
| `leftIcon`       | `ReactNode`               | `chevron-left`  | Optional custom left arrow icon        |
| `rightIcon`      | `ReactNode`               | `chevron-right` | Optional custom right arrow icon       |

---

## 🧠 Notes

- Carousel scrolls **one item per swipe** (paging).
- Use `onScrollEnd` to track active index for UI updates (dots, progress, etc.).
- Arrows are **always visible** but disabled when on the first/last slide.

---

## 🛠 Dependencies

- `react-native-vector-icons` (MaterialCommunityIcons)

```bash
npm install react-native-vector-icons
```

Make sure to link fonts if using bare React Native:

```bash
npx react-native link react-native-vector-icons
```