# 📌 Expandable Floating Action Button (FAB)

A customizable and expandable Floating Action Button (FAB) for React Native, built with flexibility in mind.

The FAB supports dynamic sub-actions, animated expansion, tap-outside-to-close behavior, and customizable positioning — ideal for scalable and modular design systems.

---

## 🚀 Features

- ✅ Custom icon support (no dependency on specific icon libraries)
- ✅ Expandable/collapsible sub-action buttons
- ✅ Tap-outside-to-close via overlay
- ✅ Left, center, or right alignment
- ✅ Full style overrides
- ✅ Animated transitions

---

## ✨ Usage

```tsx
import { ExpandableFAB } from 'elite-native';
import Icon from 'react-native-vector-icons/MaterialCommunityIcons';

<ExpandableFAB
  mainIcon={<Icon name="plus" size={24} color="white" />}
  fabColor="#007AFF"
  position="right"
  actions={[
    {
      key: "camera",
      icon: <Icon name="camera" size={20} color="white" />,
      onPress: () => console.log("Camera pressed"),
    },
    {
      key: "edit",
      icon: <Icon name="pencil" size={20} color="white" />,
      onPress: () => console.log("Edit pressed"),
    },
  ]}
/>
```

---

## ⚙️ Props

| Prop             | Type                                | Default           | Description                    |
|------------------|-------------------------------------|-------------------|--------------------------------|
| `mainIcon`       | `React.ReactNode`                   | **required**      | Main FAB icon element          |
| `actions`        | `SubAction[]`                       | **required**      | Array of sub actions           |
| `position`       | `"left"` \| `"center"` \| `"right"` | `"right"`         | FAB alignment                  |
| `fabColor`       | `string`                            | `#6200ee`         | FAB background color           |
| `backdropColor`  | `string`                            | `rgba(0,0,0,0.2)` | Background color of overlay    |
| `containerStyle` | `ViewStyle`                         | `undefined`       | Custom style for FAB container |

---

## 📚 SubAction Type

```ts
type SubAction = {
  key: string;
  icon: React.ReactNode;
  onPress: () => void;
  style?: ViewStyle;
}
```

---

## 📘 Notes

- The `mainIcon` and all sub-action `icon` props accept any valid React component — you can use `SVG`, `Image`, or icon libraries like `react-native-vector-icons`.
- Animations use React Native’s built-in `Animated` API.
- Style override support lets you match your brand or UI kit easily.
